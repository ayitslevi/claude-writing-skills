# Claude writing skills

12 free skills that make Claude write from your facts. When a fact is missing, Claude writes `[FACT NEEDED]` and leaves the gap for you.

![AI Tell Audit flags 19 of 24 sentences](assets/audit.png)

We asked Claude (Opus 5.6) for a LinkedIn post, then ran `ai-tell-audit` on it. It flagged 19 of its own 24 sentences. One run, 22 December 2026.

## Install

Claude Code:

```
/plugin marketplace add ayitslevi/claude-writing-skills
/plugin install levi-writing-desk@ayitslevi
```

Other agents that read `SKILL.md`:

```
npx skills add ayitslevi/claude-writing-skills
```

Claude app: download the ready-made zip from [Claude Writing Desk](https://levitheblue.gumroad.com/l/claude-writing-desk?utm_source=github) (type 0 as the price), or paste any `SKILL.md` into a chat.

## The skills

| Skill | Use it for |
|---|---|
| `voice-finder` | A profile of how you write, with your own lines quoted as proof |
| `brief-builder` | Turning rough notes into a clear brief |
| `linkedin-post` | LinkedIn posts and announcements |
| `x-post` | X posts and hooks |
| `welcome-email` | Welcome and onboarding emails, with no invented offers |
| `client-reply` | Complaints, delays and refund requests |
| `follow-up` | Proposals, invoices and emails nobody answered |
| `newsletter` | A newsletter issue from your notes |
| `page-copy` | Landing, product and about pages |
| `ai-tell-audit` | Quoting every line that reads like AI |
| `fact-check` | Finding details nobody gave Claude |
| `cut-in-half` | Making a draft shorter |

## Three ways to use it

Ask in plain words. Claude picks the skill.

1. `Write a welcome email for my newsletter. It goes out on Tuesdays and covers bookkeeping for freelancers.` The `welcome-email` skill writes it from those two facts. If you mention a call to action without a link, you get `[FACT NEEDED: link]`.
2. `Run an AI tell audit on this draft:` and paste your text. The `ai-tell-audit` skill quotes each line that reads like AI and says why.
3. `Check this page for details I never gave you:` and paste your notes and the draft. The `fact-check` skill lists every claim that isn't in your notes.

## If something goes wrong

- **A skill doesn't start.** Name it: "Use the client-reply skill."
- **Too many `[FACT NEEDED]` gaps.** Start with `brief-builder`. It asks for what the draft needs.
- **It still sounds generic.** Run `voice-finder` on three things you wrote yourself, then paste the profile with your next request.
- **Anything else, including security.** Open an issue at https://github.com/ayitslevi/claude-writing-skills/issues.

## Privacy

The plugin is 12 text files. It has no server, no scripts, no tracking and no network calls. Your text stays in your Claude chat.

## What these won't do

- Prove who wrote a text, or get past AI detectors
- Invent a number, a quote or an offer to fill a gap
- Run code. Every skill is plain text you can read in a minute

## No install

The [AI slop checker](https://levitheblue.gumroad.com/ai-slop-checker) runs in your browser. The [guide](https://levitheblue.gumroad.com/make-claude-sound-human) has the prompts and the test results.

Made by Levi ([@AyitsLevi](https://x.com/AyitsLevi)). MIT license. Not made or endorsed by Anthropic.
