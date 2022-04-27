## macOS

Since the App is signed with self-signed certificate, on the first launch, you might see the following messages:

#### *App can't be opened because Apple cannot check it for malicious software*

You can right-click the App and choose `Open`.

#### *"VSCodium.app" is damaged and can’t be opened. You should move it to the Bin.*

The following command will remove the quarantine attribute.

```
sudo xattr -r -d com.apple.quarantine /Applications/VSCodium.app
```