## Linux

#### fonts showing up as rectangles

The following command should help:

```
rm -rf ~/.cache/fontconfig 
rm -rf ~/snap/codium/common/.cache
fc-cache -r
```

#### *graphical artifacts*

You can try the command `rm -rf .config/VSCodium/GPUCache` to clear some chromium cache.

## macOS

Since the App is signed with self-signed certificate, on the first launch, you might see the following messages:

#### *App can't be opened because Apple cannot check it for malicious software*

You can right-click the App and choose `Open`.

#### *"VSCodium.app" is damaged and can’t be opened. You should move it to the Bin.*

The following command will remove the quarantine attribute.

```
xattr -r -d com.apple.quarantine /Applications/VSCodium.app
```