# /motion-director

A free Claude Code skill that turns one screenshot into your own motion graphic.

Show Claude a style you like. It gives you three different ideas. You pick one, and it makes the video.

## Install it

Open Claude Code and paste this:

```
Install this skill so it works in every project: https://github.com/aryia-creator/motion-director
```

Then start a new chat. If `/motion-director` does not show up, type `/reload-skills`.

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

## Good to know

- **It uses Remotion.** If you do not have it, Claude asks first, then sets it up. It is free for people and companies of up to 3. Bigger companies need a [paid license](https://www.remotion.dev/docs/license/pricing).
- **It needs Node.js,** which is free. Claude helps you get it.
- **Run it on your own computer.** Pick Local in the Claude desktop app, not a cloud session.
- **Files work better than links.** Some links will not download.
- **A screenshot does not move.** Claude comes up with the movement and sound. If you know what you want, say it.
- **Copy the style, not the brand.** It will not reuse logos, footage or words from your screenshot.

## Install it by hand

Mac:

```bash
git clone https://github.com/aryia-creator/motion-director ~/.claude/skills/motion-director
```

Windows (PowerShell):

```powershell
git clone https://github.com/aryia-creator/motion-director "$HOME\.claude\skills\motion-director"
```
