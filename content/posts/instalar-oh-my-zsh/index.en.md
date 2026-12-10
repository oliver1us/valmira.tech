---
title: "Install Oh My Zsh and Powerlevel10k on Ubuntu, Rocky Linux, and AlmaLinux before changing your login shell"
slug: "install-oh-my-zsh"
date: 2026-12-10
description: "Set up Zsh with suggestions, syntax highlighting, and Hack Nerd Font. Try the prompt in a child shell and keep a way back."
tags: ["Linux", "Zsh"]
ShowToc: true
TocOpen: true
---

You can use Oh My Zsh on all three distributions without running `chsh` first. Install the theme and plugins under your account, open Zsh as a child process, and check the prompt. If an icon appears as a square over SSH, choose the font in the terminal in front of you, not on the server.

{{< test-shortcut target="client-font" label="Jump to the client font setting" >}}

**Requirements:** a local account with Bash, access to your distribution’s package repositories and GitHub, `sudo` for package installation, and an interactive terminal. This guide uses the default location for Zsh startup files (no custom `ZDOTDIR`) and a fresh Oh My Zsh installation. Run the Bash blocks as your own user, in order, and keep that session open until you have tested a new login. If a block fails, stop before the next one.

## Install Zsh and save the previous state

Choose the block for your system. **Ubuntu** (including the [Ubuntu 24.04 playground](https://labs.iximiuz.com/playgrounds/ubuntu-24-04) used for the screenshots):

```bash
sudo apt-get update && sudo apt-get install -y zsh git ca-certificates
```

**Rocky Linux 9 or AlmaLinux 9:** `util-linux-user` provides `chsh` for the optional login shell change; `diffutils` provides `cmp` to verify the restored files.

```bash
sudo dnf install -y zsh git ca-certificates util-linux-user diffutils
```

Continue here on all three distributions.

`state` is your private backup directory; `framework` is the standard Oh My Zsh destination. The preparation stops if either destination already contains an installation or backup. Don't delete an existing installation to force this step. Existing configuration files must be regular files, not symlinks.

```bash
state="$HOME/.local/state/zsh-migration"
framework="$HOME/.oh-my-zsh"
(
  set -eu
  umask 077
  test ! -e "$framework" && test ! -L "$framework" || exit 1
  for name in .zshrc .p10k.zsh; do
    test ! -L "$HOME/$name"
    test ! -e "$HOME/$name" || test -f "$HOME/$name"
  done
  mkdir -p "$(dirname "$state")"
  mkdir "$state"
  previous=$(getent passwd "$(id -un)" | cut -d: -f7)
  test -x "$previous"
  grep -Fxq "$previous" /etc/shells
  printf '%s\n' "$previous" > "$state/login-shell.before"
  for name in .zshrc .p10k.zsh; do
    if test -f "$HOME/$name"; then cp -p -- "$HOME/$name" "$state/$name.before"; fi
  done
  touch "$state/backup-complete"
)
```

`getent` reads the shell registered for the account; `$SHELL` can still reflect an older session. If the original shell is not listed in `/etc/shells`, stop here: `chsh` might not let you switch back to it.

## Clone Oh My Zsh, Powerlevel10k, and the plugins

Installing manually keeps an installer from changing your startup files or running `chsh`. The repositories contain code that Zsh will run as your user. The `git` and `sudo` plugins ship with Oh My Zsh; the other two are separate clones.

```bash
(
  set -eu
  test -f "$state/backup-complete"
  git clone --depth 1 https://github.com/ohmyzsh/ohmyzsh.git "$framework"
  custom="$framework/custom"
  git clone --depth 1 https://github.com/romkatv/powerlevel10k.git "$custom/themes/powerlevel10k"
  git clone --depth 1 https://github.com/zsh-users/zsh-autosuggestions.git "$custom/plugins/zsh-autosuggestions"
  git clone --depth 1 https://github.com/zsh-users/zsh-syntax-highlighting.git "$custom/plugins/zsh-syntax-highlighting"
)
```

{{< lab-figure src="instalacion.png" alt="Zsh 5.9, Git 2.43.0, and four messages reporting the start of clones under .oh-my-zsh." caption="The ~/clones.log file, created for this iximiuz Labs screenshot, shows where each repository started cloning, not whether the download finished." >}}

## Configure the prompt and suggestions

Stage both files before installing them. `.p10k.zsh` defines the segments: `ssh` marks a remote session, `dir` shows the directory, and `vcs` shows the branch in a repository. `.zshrc` loads those settings before the theme and puts syntax highlighting last in the plugin list. It doesn't need to read `.bashrc`.

```bash
(
  set -eu
  test -f "$state/backup-complete"
  cat > "$state/p10k.new" <<'ZSH'
typeset -g POWERLEVEL9K_MODE=nerdfont-v3
typeset -ga POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(os_icon ssh dir vcs)
typeset -ga POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(status command_execution_time background_jobs)
typeset -g POWERLEVEL9K_DISABLE_CONFIGURATION_WIZARD=true
ZSH
  cat > "$state/zshrc.new" <<'ZSH'
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"
plugins=(git sudo zsh-autosuggestions zsh-syntax-highlighting)
source "$HOME/.p10k.zsh"
source "$ZSH/oh-my-zsh.sh"
alias ll='ls -alF'
ZSH
  zsh -n "$state/p10k.new"
  zsh -n "$state/zshrc.new"
  install -m 600 "$state/p10k.new" "$HOME/.p10k.zsh"
  install -m 600 "$state/zshrc.new" "$HOME/.zshrc"
)
```

## Set Hack Nerd Font on the client {#client-font}

**Select `Hack Nerd Font Mono` in the profile of the terminal that draws the text.** For SSH, that profile is on your computer. Don't change `sshd_config`. Note the previous font in case you want to switch back.

On a **Linux client** with Bash, `curl`, `unzip`, and Fontconfig, this block installs all four Mono styles of [Hack from Nerd Fonts](https://github.com/ryanoasis/nerd-fonts/releases/tag/v3.5.1). The SHA-256 digest is specific to that archive and release; don't reuse it for another download.

```bash
(
  set -eu
  release=v3.5.1
  digest=fa24da7de7cefe7766614d27762570b20453c852fc1d5b657111666df9a5e449
  dest="$HOME/.local/share/fonts/HackNerdFontMono"
  archive=$(mktemp)
  trap 'rm -f "$archive"' EXIT
  curl -fLsS "https://github.com/ryanoasis/nerd-fonts/releases/download/$release/Hack.zip" -o "$archive"
  printf '%s  %s\n' "$digest" "$archive" | sha256sum -c -
  mkdir -p "$dest"
  unzip -njq "$archive" 'HackNerdFontMono-*.ttf' -d "$dest"
  fc-cache -f "$dest"
  fc-match -f '%{family}\n' 'Hack Nerd Font Mono'
)
```

`fc-match` should name `Hack Nerd Font Mono`, not a fallback. Then select the family in your terminal profile's preferences. **On Windows or macOS**, extract the four `HackNerdFontMono-*.ttf` files from the same `Hack.zip` and install them with the system font manager. In Windows Terminal, open the profile's appearance settings and choose the font face; in the VS Code integrated terminal, set `"terminal.integrated.fontFamily": "Hack Nerd Font Mono"`.

## Test Zsh before using chsh {#test-zsh}

From Bash, open a child process in the same terminal. **Don't use `exec`:** you need to be able to return with `exit`. On first startup, Powerlevel10k may download its `gitstatus` component.

```bash
zsh -il
```

Once in Zsh, run:

```zsh
print -r -- "$ZSH_VERSION $ZSH_THEME"
whence -w p10k _zsh_autosuggest_start _zsh_highlight sudo-command-line ll
bindkey '^[^['
printf '\uF489  \uE0B0  \uF07C\n'
```

Look for a Zsh version and `powerlevel10k/powerlevel10k`, four functions, and one alias. The double-Esc binding should name `sudo-command-line`. The last line should show the terminal, separator, and folder glyphs: `fc-match` alone cannot prove the profile is using that font. To test suggestions, run `echo zsh-demo`, start typing `echo zsh-d` again, and press → to accept the rest. When you're done, type `exit` to return to Bash.

{{< lab-figure src="plugins.png" alt="Zsh recognizes the highlighting, autosuggestion, and sudo functions; double Esc is bound to sudo-command-line." caption="In XTerm in iximiuz Labs, whence identifies the three loaded functions and bindkey shows which command is bound to double Esc." >}}

## Change the login shell and verify a separate session

Only if those checks pass and you want Zsh for future logins, run as your own user:

```bash
zsh_path=$(command -v zsh)
grep -Fxq "$zsh_path" /etc/shells && chsh -s "$zsh_path"
getent passwd "$(id -un)" | cut -d: -f7
```

The last command should return the path you selected. Keep the Bash session open and start **a separate login** (for example, a new SSH connection). `print -r -- "$ZSH_VERSION $ZSH_THEME"` should show the version and theme without you having to invoke `zsh` yourself. If it doesn't, check whether the terminal profile forces a different shell.

{{< lab-figure src="prompt.png" alt="The account has /usr/bin/zsh as its login shell. Zsh 5.9 reports the Powerlevel10k theme, and the terminal, separator, and folder glyphs are visible." caption="All three glyphs are visible in the iximiuz Labs XTerm. When you connect over SSH, their appearance depends on your own terminal profile." >}}

## Restore the previous shell and files {#restore}

From Bash, use the backup from the first step. If you closed that session, open `bash` and set `state` again using the preparation line. This block saves the configuration you're removing under `after`, restores the originals, and leaves each previously absent file absent. It stops if `after` already exists so it won't overwrite an earlier recovery.

```bash
(
  set -eu
  test -f "$state/backup-complete"
  previous=$(cat "$state/login-shell.before")
  test ! -e "$state/after"
  test ! -L "$state/after"
  current=$(getent passwd "$(id -un)" | cut -d: -f7)
  if test "$current" != "$previous"; then chsh -s "$previous"; fi
  mkdir -m 700 "$state/after"
  for name in .zshrc .p10k.zsh; do
    if test -e "$HOME/$name" || test -L "$HOME/$name"; then
      mv -- "$HOME/$name" "$state/after/$name"
    fi
    if test -f "$state/$name.before"; then cp -p -- "$state/$name.before" "$HOME/$name"; fi
  done
  test "$(getent passwd "$(id -un)" | cut -d: -f7)" = "$previous"
  for name in .zshrc .p10k.zsh; do
    if test -f "$state/$name.before"; then
      cmp -- "$state/$name.before" "$HOME/$name"
    else
      test ! -e "$HOME/$name" && test ! -L "$HOME/$name" || exit 1
    fi
  done
  printf 'OK\n'
)
```

This doesn't uninstall packages, repositories, or the client font. You can switch the terminal profile back to its former font without changing the server. `OK` confirms the account lists the original shell and both files match their previous state. Start a new login before closing your rescue session.
