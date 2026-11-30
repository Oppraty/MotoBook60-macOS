# Sleep findings

Tested on the Moto Book 60 machine type `83J7`, Intel Core 7 240H (`8086:A7AB`), using the 1401 USB EFI on 2026-11-30.

## Stable mode: display-only sleep

System sleep is disabled while display sleep remains enabled:

```text
pmset -a sleep 0 displaysleep 5 disksleep 10
```

This turns the panel off after five minutes while macOS stays running. Keyboard and trackpad wake the display without entering the EFI sleep/resume path. A forced display sleep produced no `Entering Sleep state` event and no boot-time change.

During display-only idle, measured state was favorable:

- Intel GPU DC6: 100%
- GPU DC6 exit reasons: 0
- E-core C7 residency: 96.9–99.9%
- Low-power core C6 residency: 99.5–99.9%

Keep this mode if reliable screen-off/wake matters more than suspend power savings.

## True system sleep: unresolved EFI resume failure

Repeated genuine idle and software sleep attempts entered sleep, then failed after the last point of entry:

```text
Entering Sleep state due to 'Idle Sleep' or 'Software Sleep'
HibernateStats hibmode=0 standbydelaylow=0 standbydelayhigh=0
Failure during sleep: 0x0000001F : EFI/Bootrom Failure after last point of entry to sleep
```

Observed across S3/Deep Idle experiments, with 20 total failure records and no successful post-handoff wake. The machine can respond to a button or key only during the first roughly 20 seconds of the transition; after that, late wake attempts do not recover it and a forced restart is required. This timing is consistent with a failure during or immediately after firmware handoff, not a missing display-sleep setting.

Do not close the lid expecting lid-open wake. The Moto lid device (`PNP0C0D`) has no wake GPE. The power button (`PNP0C0C`) has a control-method wake path, and XHCI has a native `_PRW` on GPE `0x6D`, but neither has produced a reliable post-handoff wake.

## Hibernation attempts

The following combinations were tested and all real sleep records still reported `hibmode=0`; `/var/vm/sleepimage` was never rewritten:

- `pmset hibernatemode 3`
- `pmset hibernatemode 25`
- OpenCore `Misc.Boot.HibernateMode = None`
- OpenCore `Misc.Boot.HibernateMode = NVRAM`
- OpenCore `Misc.Boot.HibernateMode = Auto`
- OpenCore `Misc.Boot.HibernateMode = RTC`
- HibernationFixup 1.5.4 with `HibernateMode=NVRAM`, `hibernatemode=25`, and standby/autopoweroff/powernap/proximitywake disabled

The active currentHost plist and root domain reported the requested mode, but hibernate setup never ran before the EFI failure. Changing the mode value alone is not a fix.

## Config guidance

- Keep `sleep 0` until a future EFI/firmware resume fix is proven.
- Test any sleep SSDT from the 1401 USB EFI only.
- Back up `EFI/OC/config.plist` before every ACPI or kext experiment.
- Do not copy Acer or ThinkPad sleep SSDTs without matching their ACPI paths and OEM table IDs.
- The Moto-specific GPRW wrapper experiment did not change the observed wake behavior and is not part of this repository's stable EFI.
