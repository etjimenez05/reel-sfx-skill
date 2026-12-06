# Reel SFX: a Claude skill that makes your edits sound produced

Claude can cut and caption a video, but it can't hear. This skill gives it a free, licence-safe sound library and a way to place real sound effects on the exact frame, mixed under your voice, then tells you the five moments to check by ear.

## Download

**[⬇ Download reel-sfx.zip](https://github.com/etjimenez05/reel-sfx-skill/raw/main/reel-sfx.zip)**

## Install in Claude (web, desktop or mobile app)

1. Open **Customize → Skills** (on the web: claude.ai/customize).
2. Click **+**, then **Create skill → Upload a skill**.
3. Upload `reel-sfx.zip`.
4. Make sure **Code execution and file creation** is turned on.

Best results in **Claude Code**, where Real SFX can run locally: copy the `reel-sfx` folder into `~/.claude/skills/`.

## The 3 free tools it uses

| Tool | Job |
|---|---|
| Openverse | Free recorded sound effects, CC0 only, so you never owe a credit |
| Real SFX (Clipwing) | Puts real sounds on the exact frame and scores the mix |
| FFmpeg | Mixes, ducks under your voice, renders |

## Then

Send Claude a finished edit and say "add sound effects." It lists every moment first and waits for your OK.

## Pairs with

[reel-editor-skill](https://github.com/etjimenez05/reel-editor-skill): cuts, captions and graphics. Edit with that one, then add sound with this one.

---

Made by [@et_jimenez](https://instagram.com/et_jimenez). Uses [Real SFX](https://github.com/Clipwing/skills) by Clipwing and sounds from [Openverse](https://openverse.org).
