For development/internal use, creating installers without a signature is okay, but for a production app you need to sign your application.

## Windows

On Windows, Internet Explorer's SmartScreen filter will block your app from being downloaded. Many anti-virus vendors will consider your app as malware unless you obtain a valid certificate.

Any certificate valid for "Authenticode Code Signing" will work, but if you get the right kind of code certificate, you can also opt-in to Windows Error Reporting.

If you don't have a certificate, read my blog post about how to get one: [Free code signing certificate for Open-Source Software](http://blog.aluxian.com/free-code-signing-certificate-for-open-source-software/).

#### Sign the installer

The `pack:win32:installer` task uses [Squirrel.Windows](https://github.com/Squirrel/Squirrel.Windows) to create the installer. Squirrel will also sign the app and the installer itself. You just need these env vars:

```batchfile
SET SIGN_WIN_CERTIFICATE_FILE=C:\SuperKit\cert.pfx
SET SIGN_WIN_CERTIFICATE_PASSWORD=DaenerysTargaryen
```

#### Sign the portable app

The `pack:win32:portable` task just creates a zip with all the files in `./build/win32`. But before that, it uses `SignTool.exe` to sign the app executable. Again, make sure you have the env vars listed above set.

## OS X

On OS X, [GateKeeper](https://support.apple.com/en-us/HT202491) will stop users from opening your app if it's not signed with a certificate signed by Apple.

> Note: Electron apps can't yet be uploaded to the Mac App Store. Progress is being tracked [here](https://github.com/Aluxian/electron-superkit/wiki).

If you cannot afford a certificate from Apple (you have to be a Mac Developer, $100/year), I recommend you generate a self-signed one.

Once you have a certificate, set these env vars:

```bash
export SIGN_DARWIN_IDENTITY="Alexandru Rosianu Apps"
export SIGN_DARWIN_KEYCHAIN_NAME="/Users/aluxian/Library/Keychains/CertificatesChain.keychain"
export SIGN_DARWIN_KEYCHAIN_PASSWORD="NaNnullUndefinedWhatever"
```