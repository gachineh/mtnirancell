# mtnirancell

An iOS **configuration profile** (`mtnirancellios.mobileconfig`) that installs a cellular (APN) payload for the
Irancell (MTN Irancell) mobile network on iPhone/iPad. Static file, no code, last changed 2024.

## Use
1. Open the raw `.mobileconfig` file on the iOS device (Safari) → "Profile Downloaded".
2. Settings → General → VPN & Device Management → install the profile.
3. To undo: remove the profile in the same screen. iOS refuses the profile if another APN payload is already installed.

Payload type: `com.apple.cellular` (AttachAPN + APNs entries). No secrets in this repo. This repo is public.

## خلاصه فارسی
پروفایل پیکربندی iOS برای تنظیم APN ایرانسل روی آیفون. فایل را در Safari باز کنید و از تنظیمات › عمومی › مدیریت
دستگاه نصب کنید؛ برای حذف همان‌جا پروفایل را پاک کنید.
