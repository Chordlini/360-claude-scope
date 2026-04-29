# 360 Claude Scope

> *"You ever just sit in a party chat at 2am, half a Mountain Dew Code Red on the desk, RoadtoMLG_420 calling no-scopes from across Rust, and think — man, I wish my terminal felt like this?"*

Welcome to **360 Claude Scope**: turning your Xbox 360 Live party chat into Claude Code.

This is the nostalgia pack. The vibes. A small kit of Claude Code hooks that bring back the era of red ring fear, Type 95 quickscope montages, "GET TO THE CHOPPA" soundboards, and headsets that smelled faintly of Doritos dust.

---

## What's in the box

- **`sounds/mw2-hitmarker.mp3`** — the iconic Modern Warfare 2 *ting*. The sound of a successful tag.
- **`hooks/settings.json`** — drop-in Claude Code hooks that play the hitmarker when:
  - Claude finishes a response (`Stop`)
  - Claude needs your approval (`Notification`)

Every prompt you complete is a tag. Every approval prompt is a hitmarker. You're back in the lobby. You're 14. Your mom is yelling about dinner. Nothing else matters.

---

## Install

```bash
# 1. Clone or grab the assets
git clone https://github.com/Chordlini/360-claude-scope.git
cd 360-claude-scope

# 2. Drop the sound somewhere safe
mkdir -p ~/.claude/sounds
cp sounds/mw2-hitmarker.mp3 ~/.claude/sounds/

# 3. Merge hooks/settings.json into ~/.claude/settings.json
#    (or copy it directly if you have no existing hooks)
```

Then in Claude Code, run `/hooks` once to reload — or restart. *Ting.*

---

## The hooks

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "afplay ~/.claude/sounds/mw2-hitmarker.mp3 >/dev/null 2>&1 &",
            "async": true
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "afplay ~/.claude/sounds/mw2-hitmarker.mp3 >/dev/null 2>&1 &",
            "async": true
          }
        ]
      }
    ]
  }
}
```

macOS only out of the box (`afplay`). On Linux swap in `paplay` or `aplay`. On Windows use `powershell -c (New-Object Media.SoundPlayer 'path').PlaySync()`.

---

## Roadmap

- [ ] Killstreak announcer pack (`THREE KILLSTREAK. UAV ONLINE.` after every 3 successful tasks)
- [ ] "Mission failed, we'll get 'em next time" on `PostToolUseFailure`
- [ ] Nuke voiceline when context is fully compacted
- [ ] Lobby music in the background while Claude thinks

---

## Vibes

GamerTags this repo is dedicated to:
- xX_QuickSc0pez_Xx
- MLGPro1337
- TrickShotBilly
- That one kid whose mic was always 200% gain

🎯 *Get tags, not bugs.*
