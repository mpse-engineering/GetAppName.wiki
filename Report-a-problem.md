
## Which tool

- [ ] `GetAppName` (DEX, runs through `app_process`, no install) — version: __________
- [ ] `GetAppNameService` (APK plus the `getappnameservice.sh` wrapper) — version: __________

## Your copy

- how you got it:
  - [ ] git clone — `git rev-parse HEAD` = ______________________ and the
        tag/branch (`git describe --tags`): ______________________
  - [ ] ZIP — the exact ZIP filename: ______________________
  - [ ] a file handed to you directly — its md5 (32 chars): ______________________
- md5 of the download against `MD5SUMS`: ______________________
- did the installer's `CHECKSUMS` check pass? yes/no: ____

## Your device

- model (`adb shell getprop ro.product.model`): ______________
- build ID (`adb shell getprop ro.build.display.id`): ______________
- Android version and API level (`ro.build.version.release`,
  `ro.build.version.sdk`): ______________
- rooted? yes/no: ____ (neither tool needs root)

## Your host

- OS and the shell you typed in (Linux/macOS/Git Bash, cmd, PowerShell): ______________
- `adb version` (first line): ______________
- `adb devices` lists the phone as `device`, not `unauthorized`? yes/no: ____

## What happened

1. The exact command, verbatim: ______________________
2. The full output, as text (no screenshot of text):
   ```
   (paste here)
   ```
3. Exit status, if you have it (`echo $?`, `echo %errorlevel%`): ____
4. Did you run it as `adb shell` or `adb exec-out`? ____
5. If you used `--format-json`, what did you pipe it into? ____
6. What you expected, and what you got instead: ______________________

## Device state now

- `GetAppNameService` listed in Settings → Apps? yes/no: ____
- wrapper present (`adb shell ls -l /data/local/tmp/getappnameservice.sh`)? yes/no: ____
- jar present (`adb shell ls -l /data/local/tmp/get_app_name_dex.jar`)? yes/no: ____

## Your judgement

One sentence, what you think went wrong: ______________________

## Privacy (rule, not suggestion)

Package names and labels are not personal data — paste them freely. Keep out
everything else: account names, phone numbers, IMEI or serials. Replace
anything personal with `[redacted]` before posting.
