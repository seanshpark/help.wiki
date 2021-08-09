Manual
- http://man.openbsd.org/OpenBSD-current/man1/tmux.1

Status bar color
- https://unix.stackexchange.com/questions/60968/tmux-bottom-bar-color-change

`~/.tmux.conf` file as
```
set -g default-terminal "screen-256color"
set -g status-bg "colour33"
set -g status-fg "white"
```

Lots of history
```
set -g history-limit 8192
```

Use mouse
```
set -g mouse on
```
- mouse selection is not working as it used to. cannot use in os-x

Tmux with multiple window bash script

```
#!/bin/bash

tmux new-session -d -s "one"

tmux new-window -c "/home/maxwell/one" -n "one"
tmux new-window -c "/home/maxwell/one.draft" -n "one.drat"

tmux attach-session -t "one"
```


Tutorial
- https://www.linode.com/docs/networking/ssh/persistent-terminal-sessions-with-tmux/

