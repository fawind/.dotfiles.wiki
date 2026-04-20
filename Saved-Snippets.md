Collection of useful stuff.

## Slack

**Gruvbox**
```
#3C3836,#282828,#786E64,#EBDBB2,#504945,#EBDBB2,#96BB3B,#FB4934
```

**Light Mode**
```
#F8F8F8,#D7D7DA,#7C7A7F,#3B3B3B
```

## Uni VPN
[Check Point SSL Network Extender](https://aur.archlinux.org/packages/snx/)
* Connect: `snx -s 141.89.226.132 -u firstname.lastname`
* Disconnect: `snx -d`

## Ghostty Config

```
theme = github
title = tty
macos-icon = retro
window-decoration = false
cursor-color = #ff0000
cursor-style = block
shell-integration-features = no-cursor
bell-features = system
```

## Fzf Ctrl+r

```bash
export FZF_CTRL_R_OPTS='--height 8'
[ -f ~/.fzf.zsh ] && source ~/.fzf.zsh
```

## Claude statusline

```bash
#!/bin/bash
# Read JSON data that Claude Code sends to stdin
input=$(cat)

# Extract fields using jq
MODEL=$(echo "$input" | jq -r '.model.display_name')
DIR=$(echo "$input" | jq -r '.workspace.current_dir')
# The "// 0" provides a fallback if the field is null
PCT=$(echo "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
COST=$(echo "$input" | jq -r '.cost.total_cost_usd // 0')
DURATION_MS=$(echo "$input" | jq -r '.cost.total_duration_ms // 0')

COST_FMT=$(printf '$%.2f' "$COST")
DURATION_SEC=$((DURATION_MS / 1000))
MINS=$((DURATION_SEC / 60))
SECS=$((DURATION_SEC % 60))

# Output the status line - ${DIR##*/} extracts just the folder name
echo "$MODEL | ${DIR##*/} | ${PCT}% ctx | $COST_FMT | ${MINS}m ${SECS}s"
```