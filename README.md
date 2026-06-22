# Claude Slides Skill

A Claude Code skill that builds a fully functional presentation slides app through guided conversation.

## What it does

Asks about your presentation needs, analyzes your content/materials, proposes a complete slide structure for confirmation, then builds everything automatically — either as a deployed online app or a standalone local HTML file.

## Install

```bash
claude skill install https://github.com/chocpink123/claude-slides-skill
```

Or manually copy `create-slides.md` into your `~/.claude/skills/` directory.

## Usage

In any project directory, run:

```
/create-slides
```

Claude will ask you a series of questions, show you a complete plan for confirmation, then build the slides app.

## Two Modes

### Online Mode
- Next.js 14 app deployed to Vercel
- GitHub repository as cloud storage (no database needed)
- Editor page (`/`) + read-only sharing page (`/view`)
- Auto-saves to cloud on every save action
- Sharing URL is publicly accessible (no login required)

**Requirements:** GitHub account + Personal Access Token (repo scope), Vercel account (free tier works)

### Local Mode
- Single self-contained `slides.html` file
- Zero dependencies — open by double-clicking
- Auto-saves to browser localStorage
- Export/import JSON backup
- Export current state as a fresh HTML file

**Requirements:** Just a browser

## What Claude asks

1. Topic and purpose of the slides
2. Online or local deployment
3. Chapter structure and content *(paste your notes/materials — Claude will organize them)*
4. Optional features (image drag-and-drop, free text boxes)
5. Design style (dark tech / light business / minimal)
6. GitHub token + Vercel account (online mode only)

After gathering answers, Claude presents a full confirmation checklist before writing any code.

## Slide Types Available

| Type | Description |
|---|---|
| Cover | Title, subtitle, presenter, date |
| Agenda | Numbered 2-column card grid |
| Content | Title + body cards |
| Two-column | Side-by-side comparison |
| Code | Syntax-highlighted code block |
| Blank canvas | Free drag-and-drop images + text boxes |
| Thanks | Closing slide |
