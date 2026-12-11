# Neovim config

My Neovim setup, based on [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim). It's set up for C#/Unity, TypeScript and web, Python, C/C++ and Lua.

**To install:** get the [prerequisites](#prerequisites), follow the steps for [Linux](#linux-ubuntudebian) or [Windows](#windows), then do the [first launch](#first-launch).

Plugins, including Telescope, install themselves the first time you open Neovim. You only need to install the tools they depend on.

## Prerequisites

| Tool | Needed for |
| :--- | :--- |
| **Neovim 0.13+** | Everything. Older versions give errors. |
| **Git** | Cloning this repo, installing plugins, Git signs and Neogit |
| **ripgrep** (`rg`) | Telescope text search and file finding |
| **make + gcc** | Telescope's faster sorting (`telescope-fzf-native`) |
| **tree-sitter CLI 0.26.1+** | Building the parsers for syntax highlighting |
| **C compiler** | Building the same parsers. Linux uses gcc, Windows needs Microsoft's C++ Build Tools. |
| **Node.js + npm** | Most language servers (TypeScript, ESLint, Tailwind, CSS, HTML, JSON, Python) |
| **.NET 10 SDK** | C# and Unity (OmniSharp, CSharpier) |
| **curl, tar, unzip** | Downloading and unpacking language servers and parsers |
| **Nerd Font** | Icons |
| **wl-clipboard / xclip** | Linux only: copy and paste with other apps (Wayland / X11) |
| **fd** | Optional: extra Telescope features |

## Linux (Ubuntu/Debian)

> **Don't use `apt` for Neovim or tree-sitter.** Its versions are too old for this config.

**1. Install the basics**

```sh
sudo apt update
sudo apt install git build-essential curl unzip ripgrep fd-find wl-clipboard xclip dotnet-sdk-10.0
```

If apt can't find `dotnet-sdk-10.0`, follow [Microsoft's instructions](https://learn.microsoft.com/dotnet/core/install/linux).

**2. Install Neovim**

```sh
sudo snap install nvim --classic
```

<details><summary>No snap? Use the official download instead</summary>

```sh
curl -fLO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz
echo 'export PATH="$PATH:/opt/nvim-linux-x86_64/bin"' >> ~/.bashrc
```

</details>

**3. Install Node.js**

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
```

**4. Open a new terminal**, then install Node and the tree-sitter CLI

```sh
nvm install --lts
npm install -g tree-sitter-cli
```

**5. Install the font**

```sh
curl -fLo /tmp/JetBrainsMono.zip https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip
mkdir -p ~/.local/share/fonts/JetBrainsMono
unzip -o /tmp/JetBrainsMono.zip -d ~/.local/share/fonts/JetBrainsMono
fc-cache -f
```

Then set your terminal's font to **JetBrainsMono Nerd Font**.

**6. Get this config**

```sh
# Only if you already have a config: back it up first
mv ~/.config/nvim ~/.config/nvim.bak

git clone https://github.com/tman2747/kickstart.nvim.git ~/.config/nvim
```

Now go to [First launch](#first-launch).

## Windows

> These steps haven't been tested on a real Windows machine yet.

**1. Install Neovim and Chocolatey.** Open PowerShell **as administrator**:

```powershell
winget install -e --id Neovim.Neovim
winget install -e --id Chocolatey.Chocolatey
```

> **Don't use Chocolatey for Neovim.** Its version can be too old for this config.

**2. Install everything else.** Close that window, then open a new PowerShell **as administrator**:

```powershell
choco install -y git ripgrep fd unzip 7zip nodejs-lts dotnet-10.0-sdk tree-sitter make mingw nerd-fonts-JetBrainsMono visualstudio2026buildtools visualstudio2026-workload-vctools
```

The C++ Build Tools are a large download, so this takes a while.

**3. Set the font.** In Windows Terminal, go to Settings → your profile → Appearance and choose **JetBrainsMono Nerd Font**.

**4. Get this config.** Open a new, normal PowerShell:

```powershell
# Only if you already have a config: back it up first
Rename-Item "$env:LOCALAPPDATA\nvim" nvim.bak

git clone https://github.com/tman2747/kickstart.nvim.git "$env:LOCALAPPDATA\nvim"
```

Now go to [First launch](#first-launch).

## First launch

1. Run `nvim` and wait a few minutes. It installs plugins, builds parsers and downloads language servers. **OmniSharp will fail, which is expected** (see below).
2. Restart Neovim, then install the tools that aren't automatic:

   ```vim
   :MasonInstall clangd pyright html-lsp css-lsp prettier omnisharp@v1.39.15
   ```

3. Restart once more and run `:checkhealth`. Fix any errors under `nvim-treesitter` or `telescope`. Most other warnings are about optional tools.

**Why OmniSharp fails:** as of December 2026, Mason looks for the wrong filename for OmniSharp v2.0.0 ([fix pending](https://github.com/mason-org/mason-registry/pull/18206)). Installing v1.39.15 avoids it. Once that's fixed, use `:MasonInstall omnisharp` instead.

**Unity projects:** OmniSharp needs the project's `.csproj` files. If they're missing, go to Edit → Preferences → External Tools in Unity and click **Regenerate project files**.

## Updating

| To | Do this |
| :--- | :--- |
| Update plugins | `:Lazy update`, restart, then commit `lazy-lock.json` |
| Undo a plugin update | `git restore lazy-lock.json`, then `:Lazy restore` |
| Update language servers | `:Mason`, then press `U` |
| Sync another computer | `git pull`, then `:Lazy restore` |

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| Icons show as boxes | Set your terminal's font to the Nerd Font |
| Error mentioning `hl_op` when copying | Neovim is older than 0.13. Check with `nvim --version`. |
| No highlighting, or parsers won't build | Check that `tree-sitter --version` is 0.26.1 or newer. On Windows, also check that the C++ Build Tools installed. |
| `node` or `tree-sitter` not found (Linux) | Start Neovim from a terminal where `node --version` works |
| Telescope can't search text | Check that `rg --version` works |
| Copy and paste doesn't work (Linux) | Install `wl-clipboard` (Wayland) or `xclip` (X11) |
| A language server won't start | Open `:Mason` and check that it's installed |
