# Startup Scripts

- You must have ```#!/usr/bin/bash``` at the top of every startup script

## Delay Autostart apps

1. Goto `~/.config/autostart/` and edit the `.desktop` file you want to delay
2. In `Exec=` set it to `sh -c "sleep Xs"; exec APP"` 
   - **replace X with amount of seconds and APP with the app you want to launch**
3. Add `X-KDE-AutostartCondition=true` to the end of the `.desktop` file