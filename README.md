# Bidrock apt repository

Maskotto client for Debian 12+ and Ubuntu 24.04+ (amd64 and arm64). Install curl and ca-certificates if necessary. Add the source once; its embedded public key is scoped to this repository. Signing fingerprint: `F18A76D93CF62F72082449E19D87F41BA46626CB`.

```sh
sudo curl -fsSL https://bidrock.github.io/apt/bidrock.sources -o /etc/apt/sources.list.d/bidrock.sources
sudo apt update && sudo apt install maskotto
maskotto setup claude-desktop
```

Run setup as your normal user. Desktop profile import requires a compatible Desktop build. Updates are available through normal apt upgrades; package installation and removal never edit a user's AI client configuration. To undo setup, run `maskotto revert claude-desktop` before removing the package. Remove the source by deleting `/etc/apt/sources.list.d/bidrock.sources`.
