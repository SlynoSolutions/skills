---
name: caffeinate
description: Toggle keeping this Mac awake on power with the lid open. Use when the user asks to caffeinate, stay awake, or stop the Mac sleeping.
allowed-tools: Bash
---

Toggle a system-wide stay-awake assertion. Never force the display on.

Run this single check-and-toggle:

`if pgrep -x caffeinate >/dev/null; then pkill -x caffeinate && echo "caffeinate OFF"; else nohup caffeinate -imsu >/dev/null 2>&1 & echo "caffeinate ON (PID $!)"; fi`

- If it was running, this stops it and reports OFF.
- If not, it starts it detached (survives this session) and reports ON with the PID.
- Never add -d; the screen should still sleep. This does nothing for a closed lid.
