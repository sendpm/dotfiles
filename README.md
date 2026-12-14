# Dotfiles

A development environment configuration repository originally used by [Le Wagon](https://www.lewagon.com) students. It brings together Zsh, Git, Visual Studio Code, SSH, and Ruby tooling preferences to make a consistent workstation setup easier to reproduce.

## What's included

| File | What it configures |
|---|---|
| `install.sh` | Backs up existing configuration files, creates symlinks, installs selected Oh My Zsh plugins, links VS Code settings, and refreshes the shell. |
| `zshrc` | Oh My Zsh theme and plugins; optional integrations for rbenv, nvm, direnv, and the Le Wagon Python virtual environment. |
| `zprofile` | Homebrew PATH setup for Apple Silicon; optional pyenv setup is commented out. |
| `aliases` | Shortcuts for checking external IP, running a speed test, serving the current directory, and opening VS Code. |
| `gitconfig` | Git colors, VS Code editor, useful aliases, push/pull behavior, and default branch settings. |
| `git_setup.sh` | Prompts for Git identity, commits and pushes the current repository, then adds the Le Wagon upstream remote. |
| `settings.json` | VS Code editor, file explorer, Python, Ruby, and workspace preferences. |
| `keybindings.json` | Paste-and-indent keyboard shortcuts for VS Code. |
| `config` | macOS SSH defaults using an Ed25519 identity and Apple Keychain. |
| `irbrc` | Starts Pry automatically from IRB when Pry is installed. |
| `pryrc` | Custom Pry prompt showing the current project and, for Rails, the environment. |
| `rspec` | Enables colored RSpec output with documentation format. |

## Requirements

- Zsh and Git.
- [Oh My Zsh](https://ohmyz.sh/) installed before running the installer.
- [Visual Studio Code](https://code.visualstudio.com/) if you want its settings and keybindings linked.
- Optional tools used by shell integrations: rbenv, nvm, direnv, Ruby, and the Le Wagon Python virtual environment.

The configuration includes platform-specific behavior. The installer detects macOS versus Linux/WSL for VS Code settings. The SSH config and Keychain setup are applied only on macOS. The Homebrew PATH in `zprofile` targets Apple Silicon.

## Installation

Clone the repository and run the installer from its directory:

```sh
git clone https://github.com/Zohaibcode740/dotfiles.git
cd dotfiles
zsh install.sh
```

The installer performs these actions:

1. Backs up existing regular files for the listed dotfiles by moving them to a `.backup` filename.
2. Creates symlinks for `aliases`, `gitconfig`, `irbrc`, `pryrc`, `rspec`, `zprofile`, and `zshrc` in your home directory.
3. Installs `zsh-autosuggestions` and `zsh-syntax-highlighting` into the Oh My Zsh custom plugins directory when the syntax-highlighting plugin is not already present.
4. Links `settings.json` and `keybindings.json` into the detected VS Code user settings directory.
5. On macOS, links the repository's SSH `config` to `~/.ssh/config` and runs `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.
6. Replaces the current shell process with Zsh.

### Important: review before installing

This is not a read-only setup script. It changes files in your home directory and VS Code configuration directory. Existing regular files may be moved to `.backup` names, and the symlinks point back to this cloned repository. Keep the repository in a stable location.

The installer assumes Oh My Zsh already exists. It also expects an Ed25519 SSH key at `~/.ssh/id_ed25519` when running the macOS SSH setup. Review the script and adjust it to your machine before executing it.

## Git identity setup

The optional `git_setup.sh` script can be run from your local clone:

```sh
zsh git_setup.sh
```

It asks for your name and GitHub email, writes them to your **global** Git configuration, stages and commits the current repository, pushes to `origin master`, and adds `lewagon/dotfiles` as the `upstream` remote.

**Use with care:** it assumes your remote and branch are configured for that workflow. It makes a commit and push and changes your global Git identity. Inspect the script first, especially if you are using a fork or a branch other than `master`.

## Customization

- Add personal shell aliases in `~/.aliases`; `zshrc` sources this file when it exists.
- Edit `gitconfig` to change Git aliases, editor, or default behaviors.
- Adjust `settings.json` and `keybindings.json` for your preferred VS Code setup.
- The pyenv initialization lines in `zprofile` and `zshrc` are commented out; enable them only if you use pyenv.
- Review the language-tool integrations in `zshrc` and remove any that do not match your environment.

## Notes

- These are opinionated personal/workshop defaults, not universal settings.
- The VS Code settings file contains a JSONC-style comment and trailing comma; it is intended for VS Code's settings parser rather than strict JSON tooling.
- The `speedtest` alias downloads and executes a Python script from a remote URL. Review it before use if you do not trust that source.
- The `config` file uses the macOS-specific `UseKeychain` option; the installer only links it on macOS.

## License

See [LICENSE](LICENSE).
