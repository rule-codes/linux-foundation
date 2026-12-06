# linux-foundation

Shared root namespace for Linux Foundation documents. It declares `LinuxFoundation` and nothing else; a package named `linux-foundation-x` extends it with `LinuxFoundation.X`.

## Laws

- `LinuxFoundation` is an uninhabited namespace. A package named `linux-foundation-x` declares `LinuxFoundation.X` beneath it and depends on this package.
