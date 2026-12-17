# Feed Analysis: LinkedIn

Give Claude one LinkedIn profile link. It reads that person's recent posts and writes a detailed, best-guess markdown analysis of what they think, organised by subject.

It is a Claude skill, packaged as a plugin. There is a sister plugin for Medium (`feed-analysis-medium`), and each one only accepts links for its own platform.

## WARNING

**Automated scrolling of a logged-in LinkedIn session is against LinkedIn's terms and can get an account rate-limited or restricted. Use this for your own personal research, keep runs small, and don't republish other people's text. You are responsible for how you use it. Large time and post overrides mean a lot more scrolling, so they raise the risk.**

## What you get

One file, `<author>-analysis.md`, with:

1. **TL;DR** with the main subjects and positions. The first lines say what was actually covered, so the summary can't be mistaken for more than it is.
2. **Scope**: the date range, how many posts were read, what kinds they were (original, quote-repost, instant repost), what limits were used, and anything missed.
3. **One section per subject**, with the author's reasoning, short quotes and post numbers (P012, P044).
4. **Claims to check**: up to about eight factual claims the author leans on, each labelled "not verified". It reports what they said. It does not fact-check them.
5. **Ignored media**: every image or video it did not use, with a link.

Instant reposts are counted but never treated as the author's own views.

## Requirements

- Claude Code, Cowork or claude.ai with the **Claude in Chrome** extension, in a Chrome where you are signed in to LinkedIn.
- A paid Claude plan with enough room for a long run. Reading is the slow part and a busy author is a lot of text.

## Install

From a shell with Claude Code:

```
claude plugin marketplace add dalecook/feed-analysis-linkedin
claude plugin install feed-analysis-linkedin@dalecook-linkedin-tools
```

Or from inside a session:

```
/plugin install feed-analysis-linkedin --marketplace dalecook/feed-analysis-linkedin
```

## Use

Ask Claude, or call the skill directly, with just the link:

```
Analyse https://www.linkedin.com/in/someone/
```

You don't answer any questions along the way. The defaults are the last **3 months** and at most **60** of the author's own posts, whichever limit comes first. To change either one, just say so in the same message:

```
Analyse https://www.linkedin.com/in/someone/ for the last 12 months
Analyse https://www.linkedin.com/in/someone/ last 100 posts
```

The file always states the limits that were used and whether the time window or the post cap ended the run.

## How it works

- It opens the person's activity page in your signed-in Chrome and checks you are logged in. If you aren't, it stops and tells you what to do. It never asks for or types a password or a verification code, and it never tries to get past a checkpoint or CAPTCHA.
- It scrolls the activity feed and collects every item inside the limits, newest first. LinkedIn only gives relative ages ("3mo"), so the edge of the window is approximate, and the file says so.
- It sorts each item into original, quote-repost, instant repost or media-only.
- It looks at images in the author's own posts, because on LinkedIn a lot of the content is in the image. Videos are ignored and listed.
- It keeps working notes while it reads, writes the analysis from the notes, then checks five specific figures, names or quotes in the finished file against the collected text before delivering.

## Things you should know first

- **LinkedIn's terms.** Automated scrolling of a logged-in LinkedIn session is against LinkedIn's terms and can get an account rate-limited or restricted. Use this for your own personal research, keep runs small, and don't republish other people's text. You are responsible for how you use it. Large time and post overrides mean a lot more scrolling, so they raise the risk.
- **It's an interpretation.** The output is a best guess at someone's views from what they posted. People post for many reasons, and a feed isn't a full picture of what anyone thinks. Treat it as a starting point for your own reading, not as a verdict on a person.
- **Be careful with what you do with it.** It builds a profile of a named person. Don't publish it or act on it without checking the sources yourself, and don't use it to harass or target anyone.
- **Page layouts change.** LinkedIn has more than one feed layout and changes them often. The skill detects which one it is on and adapts, but it can break. If it does, please open an issue with what you saw.
- **One person per run.** It analyses a single member's own feed. Company pages, school pages and any other page that gathers content from many authors are refused.

## Licence

MIT. See `LICENSE`.
