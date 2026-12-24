# Phone to head unit: Android Auto and CarPlay (all Android phones and iPhones)

Head unit used here: Android 6.0.1, Open Headunit 3.5.0 (see `HEADUNIT-INTEL.md` §5).

| Phone | Works today? | What to do |
|---|---|---|
| Android | Yes, Android Auto in Headunit Server mode | Follow "Android" below |
| iPhone | Not tested on this unit | Read "iPhone" below |

## Android

### Every Android phone
- Open Headunit **Wireless Mode = Headunit Server** (Native mode needs Bluetooth, which this unit cannot start).
- Phone hotspot on **2.4 GHz**.
- **Never probe port 5277** before connecting (Android Auto treats it as a car and hangs).
- Manual start: Android Auto settings, tap Version 10 times once to unlock developer settings, then three-dot menu, "Start head unit server".

### One-tap start, not rooted (MacroDroid, simulated taps; not tested yet)
1. Install [MacroDroid](https://play.google.com/store/apps/details?id=com.arlosoft.macrodroid) from the Play Store (Android 13+ can block the accessibility service of sideloaded apps) and allow that service.
2. New macro, actions in order:
   - turn the hotspot on (may need extra permissions; do it by hand if it fails)
   - Launch Activity: Android Auto, settings screen
   - wait 2 s
   - UI Interaction: click the three-dot menu
   - wait 1 s
   - UI Interaction: click the text "Start head unit server" (exact wording of your phone's language)
3. Add a MacroDroid home-screen shortcut/widget for the macro.
4. Optional trigger: phone connects to the car's Bluetooth.

The screen must be on and unlocked. Menu names and positions differ between phones and can change after updates.

### One-tap start, rooted
One MacroDroid "Shell Script" (root) action instead of the taps
([source: XDA](https://xdaforums.com/t/android-4-1-proxy-gateway-for-android-auto.3813163/page-163)):

```sh
am start-foreground-service -W com.google.android.projection.gearhead/com.google.android.projection.gearhead.companion.DeveloperHeadUnitNetworkService
```

### Extra settings by brand
- All: set MacroDroid's battery use to unrestricted.
- Xiaomi / Redmi / POCO (MIUI, HyperOS), e.g. Redmi Note 12 Pro+ on Android 14: Autostart on; Other permissions: allow "Display pop-up windows while running in the background" and "Show on Lock screen".

## iPhone
- Android Auto and the steps above **do not apply**: there is no head unit server to start.
- Open Headunit has **experimental** CarPlay support in newer releases than 3.5.0 ([CarPlay guide](https://headunit.andrerinas.com/guides/carplay/)):
  - USB CarPlay dongle: no certificate needed. Probably the option to try; untested on this unit.
  - Native wired or wireless: needs an Apple MFi certificate that the app does not provide. Wireless also needs 5 GHz.
- Before buying a dongle, check the guide for supported models. This unit has 1 GB RAM and Android 6, so performance is unknown.
- Updating Open Headunit on the unit can change the working Android Auto setup: keep the 3.5.0 APK to roll back.

## Downloads
- Open Headunit (head unit): https://github.com/andreknieriem/open-headunit/releases
- Wireless Helper is not needed: with Android Auto 17.4+ it only works with a root workaround.
