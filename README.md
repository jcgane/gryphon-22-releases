# Gryphon 22 releases

Installers for Gryphon 22 and the feed its built-in updater reads. The source code is kept elsewhere.

- Windows: `Gryphon-22-Setup-<version>.exe`. Installed copies update themselves.
- Mac: `Gryphon-22-<version>-mac-AppleSilicon.zip` or `-mac-Intel.zip`. The app is unsigned; after copying it to Applications run `xattr -cr` and `codesign --force --deep -s -` on it.
