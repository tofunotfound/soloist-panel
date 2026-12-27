# soloist-panel.el

<img width="1916" height="1046" alt="image" src="https://github.com/user-attachments/assets/79fbc684-439e-449f-b83a-8cc3b1086034" />

## Requirements

- **GNU Emacs** (tested on 31.1; works in both GUI and terminal)
- **[Spotify Soloist](https://github.com/spotify/soloist)**
- `curl`
- **Linux with D-Bus support**

## Installation & Usage

### Standard Emacs Setup

Download `soloist-panel.el` and add it to your Emacs configuration:

```elisp
(add-to-list 'load-path "/path/to/soloist-panel")
(require 'soloist-panel)
```

<details>
<summary><strong>Nix / Home Manager</strong></summary>

If you manage Emacs through Nix, pass this epkgs.trivialBuild derivation to emacsWithPackages (or extraPackages in Home Manager), replacing the placeholder hash with the actual sha256 reported by Nix on the first build.

**Home Manager:**

```nix
programs.emacs = {
  enable = true;
  extraPackages = epkgs: [
    (epkgs.trivialBuild {
      pname = "soloist-panel";
      version = "unstable";
      src = pkgs.fetchurl {
        url = "https://raw.githubusercontent.com/tofunotfound/soloist-panel/main/soloist-panel.el";
        hash = "sha256-AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=";
      })
    ];

  extraConfig = ''
    (require 'soloist-panel)
  '';
};
```
</details>

### Usage

1. Run `M-x soloist-panel-open` in Emacs.
2. On the first launch, an interactive settings menu will open automatically to configure your setup.
3. Press `?` inside the buffer to view available keybindings.

> For live lyrics alongside the player, I personally run [sptlrx](https://github.com/raitonoberu/sptlrx) in a split terminal window using `vterm`.

## About & Disclaimer

I discovered Spotify Soloist and couldn't find an existing client that met my requirements, so I built this native Emacs frontend with the help of an AI.

Published as-is under GPL-3.0 to save someone else a few days of work.

**No support is provided. Issues and pull requests are not accepted. Feel free to fork and modify.**
