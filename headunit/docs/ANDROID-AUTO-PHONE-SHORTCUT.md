# Android Auto: one-tap start from the phone

Goal: stop opening Android Auto settings by hand to tap "Start head unit server".

Status: **not tested yet** on the phone. The head unit side (Open Headunit 3.5.0,
Headunit Server mode) already works, see `HEADUNIT-INTEL.md` §5.

## Keep in mind
- Open Headunit **Wireless Mode = Headunit Server**. Native mode needs Bluetooth, which this unit cannot start.
- Phone hotspot on **2.4 GHz**.
- **Never probe port 5277** before connecting (Android Auto treats it as a car and hangs).

## Phone: Redmi Note 12 Pro+ (Android 14, HyperOS, latest update)
Use Option A (not rooted). Install MacroDroid from the Play Store: Android 13+ can block the accessibility service of sideloaded apps.
If the hotspot action fails, turn the hotspot on by hand first and get the rest of the macro working.

For MacroDroid, in its app info page:
- Autostart: on
- Battery saver: No restrictions
- Other permissions: allow "Display pop-up windows while running in the background" and "Show on Lock screen"
- Accessibility service: on (check it again after any system update)

After a system update, re-test the macro: menu names and positions can change.

## Option A: phone not rooted (MacroDroid, simulated taps)
1. Install [MacroDroid](https://play.google.com/store/apps/details?id=com.arlosoft.macrodroid) and allow its accessibility service.
2. New macro, actions in order:
   - turn the hotspot on (some Android versions need extra permissions)
   - Launch Activity: Android Auto, settings screen
   - wait 2 s
   - UI Interaction: click the three-dot menu
   - wait 1 s
   - UI Interaction: click the text "Start head unit server" (use the exact wording on the phone)
3. Add a MacroDroid home-screen shortcut/widget for the macro.
4. Optional trigger: phone connects to the car's Bluetooth.

The screen must be on and unlocked. On Xiaomi, allow Autostart and remove battery restrictions.

## Option B: rooted phone
One MacroDroid "Shell Script" (root) action instead of the taps
([source: XDA](https://xdaforums.com/t/android-4-1-proxy-gateway-for-android-auto.3813163/page-163)):

```sh
am start-foreground-service -W com.google.android.projection.gearhead/com.google.android.projection.gearhead.companion.DeveloperHeadUnitNetworkService
```

## Head unit side
Check Open Headunit's auto-start settings ("Autostart on WiFi") and let the unit join the phone hotspot automatically.

## Downloads
- MacroDroid (phone): link above.
- Open Headunit (head unit, already installed): https://github.com/andreknieriem/open-headunit/releases/latest
- Wireless Helper is **not needed**: with Android Auto 17.4+ it only works with a root workaround.
