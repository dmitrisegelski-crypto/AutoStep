# AutoStep Android Release Build

The release workflow creates a signed APK for direct installation and an Android App Bundle (AAB) for Google Play.

## One-time signing key setup (Windows PowerShell)

Keep the keystore and its passwords private. Do not commit the keystore to GitHub and do not send it in chat. Back up the keystore securely: future updates must use the same signing key.

1. Install a Java JDK (the Android workflow uses Java 21).
2. In PowerShell, run:

```powershell
keytool -genkeypair -v -keystore autostep-release.jks -alias autostep -keyalg RSA -keysize 2048 -validity 10000
```

3. Convert the file to one Base64 line for the GitHub secret:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\autostep-release.jks")) | Set-Clipboard
```

4. Open the repository's **Settings → Secrets and variables → Actions → New repository secret** and add these four secrets:

| Secret name | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Base64 text copied in step 3 |
| `ANDROID_KEY_ALIAS` | `autostep` |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password chosen in step 2 |
| `ANDROID_KEY_PASSWORD` | Key password chosen in step 2 |

5. Open **Actions → Build AutoStep Android Release → Run workflow**.

The artifact `AutoStep-Android-Release` will contain a signed APK and an AAB if the workflow succeeds.

## Important

- Google Play Protect may still warn about an app installed outside Google Play; signing alone does not guarantee that warning disappears.
- The AAB is the format to upload to Google Play Console. Publishing and Play review are separate steps.
- Never lose the keystore or passwords. Do not share them or commit them to the repository.
