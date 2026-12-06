<!--
SPDX-FileCopyrightText: 2026 ShakeWM's Contributors
SPDX-License-Identifier: BSD-2-Clause OR ISC
-->

# ShakeMirror-NixBinCache

Signed Nix binary cache (`x86_64-linux` and `aarch64-linux`) for [ShakeWM](https://github.com/Leitwolf11/ShakeWM).

Stores only `ShakeWM` derivations (dependencies come from `cache.nixos.org`).

## Setup

Add to your `nix.settings` (NixOS `configuration.nix` or `nix.conf`):

```nix
nix.settings = {
  extra-substituters = [ "https://leitwolf11.github.io/ShakeMirror-NixBinCache" ];
  extra-trusted-public-keys = [ "shakewm-cache-1:TwL4f+Yf/f5L7HJR7bg82O2RnAyXNYRAgByWShF3eXQ=" ];
};
```
