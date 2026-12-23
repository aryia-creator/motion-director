# /motion-director

A free Claude Code skill that turns one screenshot into your own motion graphic.

Show Claude a style you like. It gives you three different ideas. You pick one, and it makes the video.

## Before you start

- **You need Claude Code.** It comes with paid Claude plans. In the Claude desktop app, open the **Code** tab and pick **Local**. It does not work in normal Claude chat or a cloud session.
- **You need a Mac with macOS 15 or newer, or a Windows PC.**
- **You need about 1 GB of free space.** The first setup can take a few minutes, longer on slow Wi-Fi. Do it before a call, not during one.

Claude checks for the two free tools it needs, Node.js and Git, and helps you get them.

## Install it

Open Claude Code and paste this:

```
Install this skill so it works in every project: https://github.com/aryia-creator/motion-director
Download SKILL.md exactly as it is. Do not rewrite it. If I already have a copy, ask me before you replace it.
```

Then start a new chat.

## Use it

Type this:

```
/motion-director
```

## What happens

1. **It asks for a screenshot** of a motion graphic style you like.
2. **It gives you three ideas.** Each one fills in the same four things:
   - **Tool:** what makes it
   - **Visual:** what is on screen
   - **Movement:** what moves, and how fast
   - **Sound:** what you hear
3. **You pick 1, 2 or 3.** Or pick 4 and give your own direction.
4. **You put in your clips** or links to them.
5. **It makes the video** and asks what to change.

## If it does not show up

1. Type `/reload-skills`.
2. Still nothing? Fully quit Claude Code and open it again.
3. Still nothing? Paste this:

```
Find my motion-director skill. It should be at .claude/skills/motion-director/SKILL.md in my home folder. Tell me what is wrong and fix it.
```

## Good to know

- **It uses Remotion,** which is free for teams of up to 3 people. Bigger teams need a [paid license](https://www.remotion.dev/docs/license/pricing). If you do client work, [read this first](https://www.remotion.dev/docs/license/faq). Contractors and clients can count toward the 3.
- **Files work better than links.** Some links will not download.
- **A screenshot does not move.** Claude comes up with the movement and sound. If you know what you want, say it.
- **Copy the style, not the brand.** Only use clips you have the right to use.
- **You can use this skill for free,** for your own work and for clients.

## Install it by hand

Mac, in Terminal:

```bash
mkdir -p ~/.claude/skills/motion-director && curl -fsSL https://raw.githubusercontent.com/aryia-creator/motion-director/main/SKILL.md -o ~/.claude/skills/motion-director/SKILL.md
```

Windows, in PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\motion-director" | Out-Null; Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/aryia-creator/motion-director/main/SKILL.md -OutFile "$HOME\.claude\skills\motion-director\SKILL.md"
```

These replace any copy you already have.
