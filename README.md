# Everstream

[Download the latest desktop release](https://github.com/excinus/everstream-releases/releases/latest)

| System | Choose |
| --- | --- |
| Mac with Apple silicon | macOS-arm64.zip |
| Mac with Intel processor | macOS-x64.zip |
| Windows 64-bit | Setup installer |
| Windows 64-bit, portable | portable.exe |

On Mac, unzip Everstream and move it to a writable Applications folder before opening it. Keep the Windows portable executable in a writable folder. The Mac app is ad hoc signed and has not been notarized. The Windows builds are unsigned.

Install 1.10.7 or later once to enable update checks. At launch, **Update** downloads the newer version, verifies it, installs it and restarts Everstream. **Skip** dismisses that version. **Settings → Check for updates** works even if you skipped the release or switched off automatic checks.

The app checks a signed manifest named `everstream-update.json`. You do not need to download it yourself. GitHub’s automatically generated source archives contain only this downloads repository.

