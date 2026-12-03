Beeps when Claude completes a task
---

Extremely simple but like a microwave, lets you know when Claude's cooked something up. 

Put this in : `.claude/settings.local.json`

Mac only, but just change 'command' I imagine.


```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff"
          }
        ]
      }
    ]
  }
}
```
[Source](https://velvetshark.com/til/claude-code-sound-notification) : - appreciated!

---
No warranty, no refunds.
