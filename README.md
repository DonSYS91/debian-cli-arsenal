# Debian Server CLI Setup Guide

A complete setup for a productive Debian server CLI environment using Zsh, Oh My Zsh, and a curated set of modern tools.

---

## 1. Install APT Packages

```bash
sudo apt update && sudo apt install -y \
  fzf bat tmux htop ncdu mtr jq ripgrep fd-find tealdeer lsd btop zsh \
  glances lnav multitail git-delta cargo
```

> Note: `tealdeer` is used instead of `tldr` since `tldr` is not available in the Debian repos.

> **Debian quirk:** `fd-find` installs as `fdfind`, not `fd`. The alias below fixes this.
> **Debian quirk:** `tealdeer`'s built-in `--update` is broken on some versions. Use the manual cache step below.

---

## 2. Install Oh My Zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

When prompted, type `Y` to set zsh as your default shell.

---

## 3. Install Zsh Plugins

```bash
# zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-autosuggestions \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

---

## 4. Install Powerlevel10k Theme

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
```

---

## 5. Install External Tools

### Atuin (shell history sync + search)
```bash
curl --proto '=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh
```

### Zoxide (smart cd)
```bash
curl -sSfL https://raw.githubusercontent.com/ajeetdsouza/zoxide/main/install.sh | sh
```

### Lazygit (TUI git client)
```bash
LAZYGIT_VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" \
  | grep '"tag_name"' | sed 's/.*"v\(.*\)".*/\1/')
curl -Lo lazygit.tar.gz \
  "https://github.com/jesseduffield/lazygit/releases/download/v${LAZYGIT_VERSION}/lazygit_${LAZYGIT_VERSION}_Linux_x86_64.tar.gz"
tar xf lazygit.tar.gz lazygit && sudo install lazygit -D -t /usr/local/bin/
rm lazygit.tar.gz lazygit
```

### Bandwhich (network bandwidth per process)
```bash
cargo install bandwhich --locked
# Binary lands in ~/.cargo/bin/ — PATH is set in .zshrc below
```

### yq (YAML processor)
```bash
sudo wget -qO /usr/local/bin/yq \
  https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
sudo chmod +x /usr/local/bin/yq
yq --version
```

### Delta (better git diffs)
```bash
# Installed via apt (git-delta) above — configure git to use it:
git config --global core.pager delta
git config --global delta.navigate true
git config --global delta.line-numbers true
git config --global delta.side-by-side true
```

---

## 6. Apply .zshrc

Replace `~/.zshrc` with the following:

```bash
# Enable Powerlevel10k instant prompt. Should stay close to the top of ~/.zshrc.
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  typeset -g POWERLEVEL9K_INSTANT_PROMPT=quiet
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"

plugins=(git zsh-autosuggestions zsh-syntax-highlighting)

source $ZSH/oh-my-zsh.sh

# To customize prompt, run `p10k configure` or edit ~/.p10k.zsh.
[[ ! -f ~/.p10k.zsh ]] || source ~/.p10k.zsh

# PATH
export PATH="$HOME/.local/bin:$PATH"
export PATH="$HOME/.cargo/bin:$PATH"

# fzf
[ -f ~/.fzf.zsh ] && source ~/.fzf.zsh

# zoxide (must come after PATH)
eval "$(zoxide init zsh)"

# Atuin (must come after PATH)
. "$HOME/.atuin/bin/env"
eval "$(atuin init zsh)"

# Aliases
alias bat="batcat"
alias fd="fdfind"
alias ls='lsd'
alias ll='lsd -la'
alias lt='lsd --tree'

# History
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000
setopt HIST_IGNORE_DUPS
setopt HIST_IGNORE_SPACE
setopt SHARE_HISTORY
setopt APPEND_HISTORY
setopt INC_APPEND_HISTORY
```

Reload:
```bash
source ~/.zshrc
```

---

## 7. Apply tmux Config

```bash
cat > ~/.tmux.conf << 'EOF'
set -g mouse on
set -g history-limit 10000
set -g base-index 1
set -g default-terminal "screen-256color"

# Split panes with | and -
bind | split-window -h
bind - split-window -v

# Reload config
bind r source-file ~/.tmux.conf \; display "Reloaded!"
EOF
```

---

## 8. Fix tealdeer Cache (Manual)

`tldr --update` is broken in some tealdeer builds on Debian. Download the cache manually and fix the directory structure:

```bash
mkdir -p ~/.cache/tealdeer
curl -L "https://github.com/tldr-pages/tldr/releases/latest/download/tldr.zip" \
  -o /tmp/tldr.zip
unzip /tmp/tldr.zip -d ~/.cache/tealdeer/

# tealdeer expects pages at tldr-pages/pages/ but the zip extracts to pages/ directly
mkdir -p ~/.cache/tealdeer/tldr-pages
mv ~/.cache/tealdeer/pages ~/.cache/tealdeer/tldr-pages/pages

tldr tar   # test it works
```

---

---

# Tool Reference

## zsh + Oh My Zsh
Better shell with plugins, themes, and autocompletion.
- Start typing a command → press `→` to accept the autosuggestion
- Commands turn green when valid, red when invalid (syntax highlighting)
- `Ctrl+R` → fuzzy search command history

---

## fzf — Fuzzy Finder
Interactive fuzzy search for anything in the terminal.

| Shortcut | Action |
|---|---|
| `Ctrl+R` | Fuzzy search command history |
| `Ctrl+T` | Fuzzy find a file, paste path into prompt |
| `Alt+C` | Fuzzy jump into a directory |

```bash
# Kill a process interactively
kill -9 $(ps aux | fzf | awk '{print $2}')

# SSH to a host from config
ssh $(grep "Host " ~/.ssh/config | awk '{print $2}' | fzf)
```

---

## Atuin — Shell History
Replaces shell history with a searchable SQLite database. Survives session drops.

| Shortcut | Action |
|---|---|
| `Ctrl+R` | Open Atuin TUI history search |
| `↑` / `↓` | Navigate results |
| `Enter` | Run selected command |
| `Esc` | Cancel |

```bash
atuin stats        # show command usage stats
atuin search nginx # search history for a keyword
```

---

## zoxide — Smart `cd`
Learns your most-visited directories and lets you jump with partial names.
Builds up a database over time — the more you use it, the smarter it gets.

```bash
z log        # jumps to /var/log (after visiting once)
z nginx      # jumps to /etc/nginx
zi           # interactive fuzzy picker (requires fzf)
```

> First visit a directory with `cd` normally — zoxide remembers it on exit.

---

## tmux — Terminal Multiplexer
Keeps sessions alive even when SSH disconnects. Essential for servers.

| Command | Action |
|---|---|
| `tmux new -s work` | Create named session |
| `Ctrl+B, D` | Detach (session keeps running) |
| `tmux attach -t work` | Reattach to session |
| `tmux ls` | List all sessions |
| `Ctrl+B, \|` | Split pane horizontally |
| `Ctrl+B, -` | Split pane vertically |
| `Ctrl+B, arrow` | Move between panes |
| `Ctrl+B, r` | Reload tmux config |

---

## bat — Better `cat`
Syntax-highlighted file viewer with line numbers and git integration.

```bash
bat ~/.zshrc
bat /etc/nginx/nginx.conf
bat docker-compose.yml
bat --plain file.txt    # no line numbers / decorations
```

> Aliased to `bat` (binary is `batcat` on Debian)

---

## lsd — Better `ls`
Colorized `ls` with icons and tree view.

```bash
ls          # colorized listing (alias for lsd)
ll          # long format with hidden files
lt          # tree view of current directory
lt --depth 2  # tree limited to 2 levels
```

---

## ripgrep (rg) — Better `grep`
Fast recursive search. Respects `.gitignore` automatically.

```bash
rg "search_term"                    # search in current directory
rg "wp_enqueue" --type php          # search only PHP files
rg "error" /var/log/nginx -A 2 -B 2 # with 2 lines of context
rg -i "warning" --no-heading        # case insensitive, compact output
```

---

## fd — Better `find`
Faster and friendlier alternative to `find`.

```bash
fd nginx                  # find files named nginx
fd -e php                 # find all .php files
fd -e log /var/log        # find .log files in /var/log
fd --hidden .env          # include hidden files in search
```

> Binary is `fdfind` on Debian — add `alias fd=fdfind` to `.zshrc` if desired.

---

## tealdeer (tldr) — Practical Man Pages
Simplified, example-focused manual pages.

```bash
tldr tar
tldr rsync
tldr systemctl
tldr nginx
tldr --update   # refresh the local cache
```

---

## btop — System Monitor
Beautiful TUI system monitor with CPU, RAM, disk, and network graphs. Mouse-clickable.

```bash
btop
```

| Key | Action |
|---|---|
| `q` | Quit |
| `m` | Toggle memory display |
| `p` | Toggle process list |
| Mouse click | Select/interact |

---

## htop — Process Monitor
Interactive process viewer, lighter than btop.

```bash
htop
```

| Key | Action |
|---|---|
| `F5` | Tree view |
| `F9` | Kill process |
| `F6` | Sort by column |
| `/` | Search processes |

---

## ncdu — Disk Usage
Interactive disk usage explorer. Great for finding what's eating up space.

```bash
ncdu /        # scan entire filesystem
ncdu /var     # scan specific directory
```

| Key | Action |
|---|---|
| `d` | Delete selected item |
| `i` | Show item info |
| `q` | Quit |

---

## mtr — Network Diagnostics
Combines `ping` and `traceroute` into a live view.

```bash
mtr google.com
mtr --report google.com    # non-interactive report
```

---

## jq — JSON Processor
Parse, filter, and format JSON in the terminal.

```bash
cat file.json | jq .                          # pretty print
cat file.json | jq '.users[0].name'           # extract field
curl -s https://api.example.com | jq '.data'  # filter API response
jq -r '.[] | .name' file.json                 # raw output (no quotes)
```

---

## lazygit — TUI Git Client
Full git workflow in a terminal UI.

```bash
lazygit
```

| Key | Action |
|---|---|
| `space` | Stage/unstage file |
| `c` | Commit |
| `p` | Push |
| `P` | Pull |
| `b` | Branch menu |
| `?` | Show all keybindings |

---

## glances — All-in-One Monitor
Overview of CPU, RAM, disk, network, Docker, and processes in one screen.

```bash
glances             # TUI mode
glances -w          # web UI on http://server-ip:61208
```

| Key | Action |
|---|---|
| `q` | Quit |
| `1` | Per-CPU view |
| `d` | Toggle Docker |
| `n` | Toggle network |

---

## lnav — Log Navigator
Advanced log viewer with filtering, regex search, and SQL queries across log files.

```bash
lnav /var/log/nginx/error.log
lnav /var/log/syslog /var/log/nginx/access.log   # multiple files
lnav /var/log/nginx/                              # entire directory
```

| Key | Action |
|---|---|
| `q` | Quit |
| `/` | Search (regex) |
| `?` | Help |
| `;` | Enter SQL query mode |
| `e` / `E` | Jump to next/prev error |
| `w` / `W` | Jump to next/prev warning |

```bash
# Example SQL query in lnav (press ;)
SELECT log_level, count(*) FROM syslog GROUP BY log_level
```

---

## multitail — Watch Multiple Logs
Split-screen view of multiple log files simultaneously.

```bash
multitail /var/log/nginx/access.log /var/log/nginx/error.log
multitail -i /var/log/syslog -i /var/log/mailcow/
```

| Key | Action |
|---|---|
| `q` | Quit |
| `b` | Scroll back in a window |
| `a` | Add another log file |
| `d` | Remove a window |

---

## yq — YAML Processor
Like `jq` but for YAML. Great for docker-compose and config files.

```bash
yq '.services.nginx' docker-compose.yml          # read a field
yq '.services | keys' docker-compose.yml          # list all services
yq '.version = "3.9"' docker-compose.yml          # edit a field
yq -o json docker-compose.yml                     # convert YAML to JSON
yq e '.services.*.image' docker-compose.yml       # all image names
```

---

## bandwhich — Bandwidth per Process
Real-time network usage broken down by process and connection.

```bash
sudo bandwhich
```

| Key | Action |
|---|---|
| `q` | Quit |
| `Tab` | Switch between views |

> Requires `sudo` to inspect per-process traffic.

---

## delta — Better Git Diffs
Syntax-highlighted, side-by-side diffs for `git diff`, `git log`, and lazygit.

Configured globally via `~/.gitconfig` (set up in install steps). Works automatically — no extra commands needed.

```bash
git diff                  # now uses delta automatically
git log -p                # also uses delta
git diff HEAD~1           # compare with previous commit
```