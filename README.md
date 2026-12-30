# DuoBar for jinsb - iPhone 15 Pro Max

Fork of [Mr-P0tat00/jinsb-duobar](https://github.com/Mr-P0tat00/jinsb-duobar) (DuoBar by 34306),
tuned for iPhone 15 Pro Max (`iPhone16,2`, 430pt, Dynamic Island) on iOS 27.0.1.

Upstream is already `only: "bar"` in jinsb terms - every non-Duo device, so it
installs on a 15 Pro Max as-is. Version 2.0-beta.2 here only fixes layout/data edge cases
on this device class:

- Right-side glyph scan starts at 64% of the bar width on wide (430pt) bars instead
  of 52%, so items beside the Dynamic Island are not hidden or counted into the
  cluster that positions the circle.
- The circle is clamped inside the bar and clear of the Dynamic Island.
- Circle size is capped by the bar height.
- Battery reading falls back from `mainBatteryEntry` to `batteryEntry`, and a
  0-1 capacity value is normalised to percent, so the ring does not stick at 100%.
- Cellular bars are clamped to 0-4.
- The script logs `DuoBar 2.0-beta.2 <model> <system> <width>x<height>` at start.

## Add as a jinsb source

In jinsb, Sources tab, add:

    https://raw.githubusercontent.com/m1omoe/jinsb-duobar/main/

Then install/update DuoBar (2.0-beta.2). To roll back, disable or uninstall DuoBar in
jinsb, or remove this source and reinstall upstream 2.0-beta.1.
