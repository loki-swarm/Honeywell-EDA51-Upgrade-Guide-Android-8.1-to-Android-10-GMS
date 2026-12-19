Honeywell-EDA51-Upgrade-Guide-Android-8.1-to-Android-10-GMS

A field-tested guide to upgrading the Honeywell ScanPal EDA51 from Android 8.1 GMS (212.01.00.0031) to Android 10 GMS (215.01.00.0027) offline using ADB and HUpgrader, without touching existing local device backups or relying on cloud updates.

Safety, Power & Package Warning

Keep the EDA51 plugged into power or near a full charge during both OTA flashes, and do not unzip the signed OTA packages. Flash only GMS 212.01.00.xxxx and 215.01.00.xxxx archives matching your device model and SKU—flashing the wrong SKU or Non-GMS image can fail or lock the unit.

Lessons Learned: What Went Wrong vs. What Went Right

What Went Wrong

Trying to Jump Directly to Android 10: Going straight from 212.01.00.0031 to Android 10 (215.01.00.0027) can be rejected on some Android 8.1 builds; staging the intermediate 212.01.00.0032 MR package first keeps the upgrade path clean.

Mixing SDK Zips With OTA Pushes: Leaving Honeywell SDK/utility zips in the same push batch as eda51-ota-*.zip clutters /sdcard/Download/ and wastes device storage during HUpgrader selection.

Pushing Without Applying: Confirming adb push succeeded does not apply the update—the device stays on 212.01.00.0031 (_a) until Provisioning Mode is toggled ON and both packages are selected inside HUpgrader.

What Went Right

Pre-Flight Archive Testing (unzip -t): Verifying both eda51-ota-212.01.00.0032.zip and eda51-ota-215.01.00.0027.zip locally before pushing caught any potential corruption before touching the device.

Clean Staging Separation: Copying non-OTA SDK/tool zips to ~/honeywell_archive/android_sdk_archive/ and OTA zips to ~/eda51_wallpaper/ota_stage/ kept all existing *_backup/ directories untouched.

Verified Built-In Tooling: Confirming com.honeywell.tool.hupgrader, com.honeywell.tools.provisioningmode, and com.honeywell.systemtools.autoinstall were installed via pm list packages let us launch Provisioning Mode and HUpgrader straight from ADB.

Step-by-Step Procedure

    Verify Archive Integrity & Device State
    Before pushing anything

Test both OTA zip files with unzip -t, check the current build ID and active slot on the EDA51, and verify that Honeywell's upgrade packages are present.

Verification: Both unzip -t runs return No errors detected, device reports 8.1.0 / 212.01.00.0031 / _a, and com.honeywell.tool.hupgrader, com.honeywell.tools.provisioningmode, and com.honeywell.systemtools.autoinstall appear in the package list.

    Separate SDKs, Stage OTAs & Push to /sdcard/Download/
    Keep existing backup folders untouched

Sort the 10 SDK/utility archives into ~/honeywell_archive/android_sdk_archive/, copy both eda51-ota-*.zip files into ~/eda51_wallpaper/ota_stage/, and push both intact OTAs to /sdcard/Download/ on the EDA51.

Verification: adb shell ls -lh /sdcard/Download/eda51-ota-*.zip shows both files at roughly 1.0G and 1.1G.

    Enable Provisioning Mode
    Required before running HUpgrader

Launch Provisioning Mode via ADB (or go to Settings -> Honeywell Settings -> Provisioning Mode) and toggle it ON.

Verification: The Provisioning Mode switch stays ON after exiting and reopening the screen.

    Hop 1 — Flash eda51-ota-212.01.00.0032.zip (Android 8.1 MR)
    Apply 0032 before Android 10

Launch HUpgrader, tap Select OTA from storage -> Internal Storage -> Download, select eda51-ota-212.01.00.0032.zip, let it verify and install, and tap OK to reboot.

Verification: After reboot, getprop ro.build.display.id returns 212.01.00.0032.

    Hop 2 — Flash eda51-ota-215.01.00.0027.zip (Android 10 GMS)
    Run after 0032 is active

Confirm Provisioning Mode is still ON, open HUpgrader again, select eda51-ota-215.01.00.0027.zip from Internal Storage -> Download, wait for the Android 10 migration to complete, and tap OK to reboot.

Verification: After reboot, getprop ro.build.version.release returns 10 and getprop ro.build.display.id starts with 215.01.00.0027.

Copy-and-Paste Commands (One Step at a Time)

Replace <DEVICE_SERIAL> with your actual device serial (tested on 22146B47CC).

    Verify Both OTA Archives
    unzip -t ~/Downloads/eda51-ota-212.01.00.0032.zip | tail -n 3 && unzip -t ~/Downloads/eda51-ota-215.01.00.0027.zip | tail -n 3
    Verification: Prints No errors detected in compressed data for both zip files.

    Check Current Build, Slot & Honeywell Upgrade Packages
    adb -s <DEVICE_SERIAL> shell 'getprop ro.build.version.release; getprop ro.build.display.id; getprop ro.boot.slot_suffix; pm list packages | grep -iE "hupgrader|provisioningmode|autoinstall"'
    Verification: Displays 8.1.0, 212.01.00.0031, _a, and the three com.honeywell.* packages.

    Separate SDKs, Stage OTAs & Push Both Packages
    mkdir -p ~/honeywell_archive/android_sdk_archive ~/eda51_wallpaper/ota_stage && for f in ~/Downloads/.zip; do case "$(basename "$f")" in eda51-ota-.zip) cp -n "$f" ~/eda51_wallpaper/ota_stage/ ;; ) cp -n "$f" ~/honeywell_archive/android_sdk_archive/ ;; esac; done && adb -s <DEVICE_SERIAL> push ~/eda51_wallpaper/ota_stage/eda51-ota-212.01.00.0032.zip /sdcard/Download/ && adb -s <DEVICE_SERIAL> push ~/eda51_wallpaper/ota_stage/eda51-ota-215.01.00.0027.zip /sdcard/Download/ && adb -s <DEVICE_SERIAL> shell 'ls -lh /sdcard/Download/eda51-ota-.zip'
    Verification: Prints 1 file pushed for each OTA and lists both zips in /sdcard/Download/.

    Launch Provisioning Mode
    adb -s <DEVICE_SERIAL> shell monkey -p com.honeywell.tools.provisioningmode -c android.intent.category.LAUNCHER 1
    Verification: Opens the Provisioning Mode settings screen on the EDA51 so you can toggle it ON.

    Launch HUpgrader (Use for Hop 1, Then Hop 2)
    adb -s <DEVICE_SERIAL> shell monkey -p com.honeywell.tool.hupgrader -c android.intent.category.LAUNCHER 1
    Verification: Opens HUpgrader so you can select eda51-ota-212.01.00.0032.zip first, reboot, then repeat for eda51-ota-215.01.00.0027.zip.

    Verify Upgraded Build After Reboot
    adb -s <DEVICE_SERIAL> wait-for-device && adb -s <DEVICE_SERIAL> shell 'getprop ro.build.version.release; getprop ro.build.display.id; getprop ro.boot.slot_suffix'
    Verification: Prints 212.01.00.0032 after Hop 1, and 10 with 215.01.00.0027 after Hop 2.

About

A field-tested offline guide to upgrading the Honeywell ScanPal EDA51 from Android 8.1 GMS (212.01.00.0031) to Android 10 GMS (215.01.00.0027) via ADB and HUpgrader—keeping archives isolated and all device backups untouched.
