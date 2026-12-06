# YouTube Agent Skill (`Jakeschincariol/youtube-agent-skill`)

[YouTube Agent Skill](https://github.com/Jakeschincariol/youtube-agent-skill) is an open-source pack of **eleven Claude skills** that run a YouTube channel: scripts written off 21 hook formulas with a scored hook, title + thumbnail linted as one pairing, audience-retention analysis from exports, edit decision lists from transcripts, Shorts detection, and a virality engine.

Free, MIT, no signup, no API key, nothing to connect.

---

## Summary

The pack covers the content pipeline — ideation, scripting, packaging, editing, engagement, planning, and auditing — while keeping a human in the loop at the upload step.

- **It does not publish.** The skills write. You upload. Every skill ends in a block you copy and a question — ship it, or change it?
- **The hook score is a heuristic, not a predictor.** `hookscore.py` was built and calibrated against 74 real short-form hooks (first 15 seconds of auto-captions, top-8 and bottom-8 by views across five channels). It separates deliberately bad hooks from real ones well; it separates a given creator's hits from their own misses barely at all. A low score is a reason to look again; a high score is not a promise.
- **The formula classifier is about the words, not the result.** When `/yt-viral` says a title used The Statistic, that is a judgement about the title you can see, not a claim about why the video got its views.
- **`/yt-viral` reads, it does not scrape.** Public listings only. It never logs in as you and never touches your credentials.
- **Tags barely matter** — the pack says so instead of selling a tag generator.
- **Nothing invents a number.** If a skill wants a figure it does not have, it asks you for it or writes the line without it.

---

## The Eleven Commands

| Command | What it does |
| --- | --- |
| `/yt-script` | One idea into a script. Five hooks off the [21 formulas](https://github.com/Jakeschincariol/youtube-agent-skill/blob/main/skills/yt-script/hooks.json), scored, then the spoken script with the retention beats marked. |
| `/yt-package` | Title and thumbnail as one pairing, linted for truncation, duplication and vagueness. |
| `/yt-edit` | A transcript into an edit decision list: dead air, filler cues, retakes, with timecodes. |
| `/yt-comment` | The comment section triaged into four piles, then replies in your voice. Says which one to pin. |
| `/yt-plan` | A week that fits the hours you actually have. One anchor, one cheap one, three Shorts. |
| `/yt-viral` | What is working in your niche, ranked by multiple over each channel's own median. |
| `/yt-retention` | Your retention export read properly: hook leak, the cliffs, the slide, and what to change. |
| `/yt-shorts` | The Shorts already hiding inside a long video, with a new first line written for each. |
| `/yt-seo` | The description, the tags that are worth having, and the three queries this should win. |
| `/yt-chapters` | Chapters from a transcript, validated against YouTube's own rules so they render. |
| `/yt-audit` | The whole channel, ending in ONE fix rather than twenty. |

---

## The Six Python Tools

Every one of these runs on clean Python 3 with no dependencies. They are the reason the skills are not just prompts.

```bash
python3 skills/yt-script/hookscore.py --hook "one line"        # 5-property hook panel
python3 skills/yt-package/title.py --title "..." --thumb "..." # title + thumbnail linter
python3 skills/yt-edit/deadair.py transcript.srt               # edit decision list
python3 skills/yt-chapters/chapters.py transcript.srt          # validated chapters
python3 skills/yt-retention/retention.py retention.csv         # where they left, and why
python3 skills/yt-viral/swipe.py collected.json --min 2.0      # outliers by own-channel multiple
```

---

## Setup

### Installation

```bash
# Claude Code
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
```

Or as a plugin:

```
/plugin marketplace add Jakeschincariol/youtube-agent-skill
/plugin install youtube-agent
```

Project-local instead of global: copy the same folders into your repo's `.claude/skills/`. No Claude Code at all? Paste any single `SKILL.md` at the top of a chat and it runs as a mode. You lose the six Python tools, which is most of the point of `/yt-script`, `/yt-retention` and `/yt-edit`, but the rest works.

Then spend ten minutes on [`templates/voice.md`](https://github.com/Jakeschincariol/youtube-agent-skill/blob/main/templates/voice.md). Copy it to `~/.claude/youtube/voice.md` and fill it in, or send Claude three of your own videos and say "write my voice.md from these". Every skill reads that file. It matters more here than anywhere else, because you have to say the words out loud.

---

## Common Commands

```bash
# Score hooks for a script
python3 skills/yt-script/hookscore.py --hook "one line"
python3 skills/yt-script/hookscore.py hooks.txt

# Lint a title + thumbnail pairing
python3 skills/yt-package/title.py --title "..." --thumb "..."

# Build an edit decision list from a transcript
python3 skills/yt-edit/deadair.py transcript.srt
python3 skills/yt-chapters/chapters.py transcript.srt

# Read a retention export
python3 skills/yt-retention/retention.py retention.csv

# Rank outliers by each channel's own median multiple
python3 skills/yt-viral/swipe.py collected.json --min 2.0
```

---

## Best For

- Solo or small YouTube creators who want an agent-assisted content pipeline instead of starting from a blank page each video.
- Creators already running Claude Code who want scripts, packaging, retention, and SEO handled as one workflow.
- Channels that publish long-form video plus Shorts and want the cross-cutting analysis (Shorts hiding in long videos, retention cliffs, edit decisions).

## Avoid When

- You need the channel to run unattended — publishing is not built and should not be claimed.
- Simple single-video needs that would not benefit from the full pipeline.
- Working with a model or agent that does not read the `SKILL.md` frontmatter / prompt format this pack uses.

## Resources

- **GitHub Repository:** [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill)
- **Skill source:** [`skills/yt-script/SKILL.md`](https://github.com/Jakeschincariol/youtube-agent-skill/blob/main/skills/yt-script/SKILL.md), [`templates/voice.md`](https://github.com/Jakeschincariol/youtube-agent-skill/blob/main/templates/voice.md)
- **License:** MIT

---

## Status

Status: installed in this repository under `.agents/skills/yt-*` (11 skills + 6 Python tools) with voice template at `.agents/youtube/voice.template.md` (upstream: `Jakeschincariol/youtube-agent-skill`)
