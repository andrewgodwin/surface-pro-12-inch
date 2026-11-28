# suspend

Diagnostics for the spontaneous wakes from suspend, and one fix (the touchscreen wake rule).

- `surface-wake-log` is a systemd-sleep hook, installed in `/usr/lib/systemd/system-sleep/`. Across each suspend, it logs:
  - how long the machine slept;
  - which interrupts fired, as per-IRQ deltas of `/proc/interrupts` with the busiest first;
  - which wakeup sources' event counts went up.
  - Read them with `journalctl -t surface-wake`.
- `90-surface-no-touchscreen-wake.rules` is a udev rule that turns off `power/wakeup` on the touchscreen digitizer. It matches on bind as well as add, because the i2c core sets wakeup when the driver binds. See the 2026-11-27/28 overnight drain below.
- `pm-debug.conf` is a tmpfiles rule that turns on `/sys/power/pm_debug_messages` at boot. With it on, the kernel logs `PM: Triggering wakeup from IRQ N` whenever a registered wake IRQ ends a suspend.

Comparing a deliberate wake (lid open or power button) with a spontaneous one shows the interrupt that's out of place. The deltas also include everything that fires while suspending and resuming (timers, IPIs, display, UFS, Wi-Fi), so it's the difference between the two that matters, not the raw list.

## Notes
- Since at least 2026-11-26, the machine wakes on its own about every 5–5½ h of suspend: after 18424 s on 11-26, then 5 h 25 min and 5 h 20 min on 11-27.
  - The log shows "Checking wakeup interrupts" but no `Triggering wakeup from IRQ`, so no registered wake IRQ was pending. The trigger is something below Linux, or an interrupt that isn't marked as a wake source.
  - KDE re-suspends ~10 s later if the lid is still closed.
  - It's not the lid; the lid IRQ didn't fire.
- On 2026-11-27 the third suspend of the night, at 10:25, never came back. The screen was black and the power button did nothing, until a cold boot ~5 h later. Nothing was logged. Kernel messages from suspend entry and resume only reach the journal after a successful resume, and the cold boot lost them.
  - The battery wasn't drained (99% after ~20 min on the charger), so it was stuck asleep, not running.
  - Each spontaneous wake is a full resume and re-suspend cycle, so each is another chance to hang.
- First hook run, 2026-11-27, on the charger:
  - A suspend woke by itself after 12 s with no kernel wake IRQ (`pm_wakeup_irq` empty). The wakeup sources were `qcom-battmgr-bat` +3, `ucsi-source-psy-pmic_glink.ucsi.01` +3 and `qcom-battmgr-usb` +1. These are battery/charger notifications from the ADSP over pmic_glink, which arrive as messages rather than a GPIO or PMIC interrupt.
  - A lid-close suspend then woke on lid open, with wake IRQ 160 (`gpio_keys`) and wakeup source `gpio-keys` +1.
  - Lead: the spontaneous wakes are battmgr notifications. If an overnight run on battery shows the same sources, try disabling `power/wakeup` on them (losing wake on plug/unplug).
  - `qcom_geni_serial_uart0` fired ~38k times across the lid suspend, compared with ~150/s when awake. That's probably the Bluetooth UART on resume; watch it.
- Second hang, 2026-11-27 at 15:49 on battery: it died after systemd's "Performing sleep operation 'suspend'". That was the third suspend in 4 minutes, and the one before it was a spontaneous wake with charger events. Both hangs happened on battery, during suspend entry or a resume that never finished.
- `s2idle` (tried 2026-11-27, on 7.3.6) is not a workaround:
  - The touchscreen digitizer (`i2c_hid_of 0-0016`, msmgpio 38, level-triggered, IRQ 125) has wakeup enabled, and it never powers down ("failed to change power setting"), so it woke each s2idle sleep within ~3 s. Under `deep` it doesn't wake the machine while it's healthy, but see the overnight drain below.
  - With its wakeup disabled, s2idle slept for 196 s, but cxsd/ddr/aosd stayed at 0 (no CX/DDR collapse). Neither the lid nor the type cover woke it; only the power button (IRQ 193) did.
  - So it's back to `deep`, the kernel's default here.
- Holding the power button for ~10–15 s forces it off.
- Unexplained: before, charging stopped at 80% (UPower "pending-charge"); after that hang it charged to 99%.
- Overnight drain, 2026-11-27 to 11-28 (boot -2): the machine cycled through about 472 suspends, each of which slept about 5 s, until the battery died at about 06:08.
  - About 4 min after the cold boot that followed the 15:49 hang, the digitizer started an IRQ storm: `i2c_hid_get_input: IRQ triggered but there's no data`, and then IRQ 125 fired about 600 times a second.
  - The `deep` suspends aborted in noirq, with `Triggering wakeup from IRQ 125` on a pending wake IRQ. systemd-sleep then fell back to `freeze`, which IRQ 125 woke within about 5 s. KDE then re-suspended because the lid was still closed.
  - 471 of the 472 wakes were IRQ 125.
  - It happened again on the next boots (11-28, about 30 s after boot), and it also survived a full battery drain.
  - The storm doesn't stop touch from working. Each IRQ reads a zero-length input report (`00 00`, the HID-over-I2C "nothing to report / reset done" marker), and real touches still come through in between. hidraw and evdev are silent when the screen isn't touched. An `i2c_reply` trace shows the reads.
  - It isn't a wedge either: it carries on right after a hardware reset (GPIO48, below) and a clean rebind, at about 775/s. The INT line samples as idle-high, so the controller is pulsing it low briefly. That's still unexplained; boot -3 showed no IRQ 125 activity across its suspends.
  - "failed to change power setting" on suspend goes back to boot -4 (2026-11-26).
- Digitizer reset: the DT's `ts0-default-state` pinctrl puts reset-n on **GPIO48** (active-low) and just holds it high. i2c_hid_of never pulses it, so nothing resets the chip, not even a reboot.
  - Unbinding the driver puts the controller to sleep. After that, every write NACKs (`failed to fetch HID descriptor: -6`), though `i2cdetect -r` still sees 0x16, so rebinding fails.
  - To recover: `sudo gpioset -c gpiochip8 -t 20ms,0 48=0` (needs libgpiod-utils), then `echo 0-0016 | sudo tee /sys/bus/i2c/drivers/i2c_hid_of/bind`.
- Kernel bisect, 2026-11-28: the storm is 7.3.6-only. On 7.3.4 IRQ 125 sits at 0/s.
  - Between the two, the touchscreen DT node, i2c-hid (only a shutdown change for panel followers), pinctrl-msm and the kernel config are all effectively unchanged.
  - The one relevant change is stable's `purwa.dtsi` renaming the PDC to `"qcom,x1p42100-pdc", "qcom,pdc"` ("same as X1E80100, but without hardware register bug").
  - `qcom-pdc.c` (identical in both kernels) only enables `x1e_quirk`, its IRQ_ENABLE_BANK write remap, for `qcom,x1e80100-pdc`. So 7.3.6 turned the workaround off, and gpio38 is PDC-routed.
  - Test: `boot/96-surface-uki.install` now puts the old compatible back in our UKI's DTB.
  - Confirmed 2026-11-28: on 7.3.6 with the old compatible, IRQ 125 stays at 0/s past the point where the storm used to start, and Wi-Fi works. Purwa (at least on the SP12) does need the quirk, so this is worth reporting upstream.
