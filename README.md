# k-human

A Claude skill that rewrites or drafts text so it reads like a person wrote it. Type `/k-human` or ask Claude to humanize, de-AI or make a piece of writing sound natural.

**Idea, design and curation by Dr. Kapil Kumar Nagwanshi ([kapilkn](https://github.com/kapilkn)).** It merges five public humanizer skills with my own rules. Detectors are unreliable and no skill can guarantee a pass, so the skill aims at real human voice and says so plainly.

## Contents

| File | What it holds |
|---|---|
| [SKILL.md](SKILL.md) | The skill itself. This is the only file Claude needs. |
| [USAGE.md](USAGE.md) | Every flag, every purpose mode, every tone, document mode, flag combinations and ready-to-copy prompts. |
| [PATTERNS.md](PATTERNS.md) | The 40 numbered patterns, each with what it looks like and a before/after example. |
| [WORKFLOWS.md](WORKFLOWS.md) | Step-by-step recipes: papers, emails, resumes, legal text, social posts, fiction, UI copy, other languages. |
| [LIMITS.md](LIMITS.md) | What the skill cannot do, how detectors behave, and the ethics of disclosure. |

## Install

1. Copy `SKILL.md` into a folder named `k-human` inside your Claude skills directory, or upload it as a skill in Claude settings.
2. Start a chat and type `/k-human` followed by your text, or paste text and say "humanize this".

## Quick start

```
/k-human --academic --strict --careful
[paste your text]
```

```
/k-human --audit
[paste your text]
```

```
/k-human --write --social --tone=social
Announce that our app now supports dark mode.
```

## What it does, in one list

- Removes about 40 families of AI writing tells: staged contrasts, one-line closers, forced triads, dash overuse, inflated significance, stock words, chatbot leftovers, bold decoration, curly quotes, roadmap paragraphs, stated morals and more.
- Works in 10 purpose modes that decide what to keep and what to strip: general, academic, medical, legal, business, resume, ux, creative, social, technical.
- Handles 20 languages by applying the same ideas, not English word lists.
- Matches your own voice if you give it 3 to 5 writing samples.
- Audits without rewriting, scores the text 0 to 100 as a self-estimate, and ranks findings by severity.
- Edits long documents safely: audits first, freezes citations, tables and code, writes to a new file and never overwrites your original.
- Checks its own rewrite so no fact, number, name or citation is lost.

## Flag cheat sheet

| Flag | Short meaning |
|---|---|
| `--general` `--academic` `--medical` `--legal` `--business` `--resume` `--ux` `--creative` `--social` `--technical` | Purpose mode |
| `--lang=xx` | Force a language |
| `--audit` | Diagnose only |
| `--detect` | Pattern list and score only |
| `--strict` / `--light` | Deeper or lighter pass |
| `--free` / `--careful` / `--minimal` | How much the text may shrink |
| `--write` | Draft new text under the rules |
| `--tone=xx` | expert, biz, human, social, landing, article, case |
| `--calibrate` | Match your voice from samples |
| `--redo` | Second pass on the previous output |
| `--iterate` | Up to 3 rescans and rewrites |
| `--keep-dashes` | Allow dashes when your samples use them |

Full detail is in [USAGE.md](USAGE.md).

## Author

Created by Dr. Kapil Kumar Nagwanshi ([kapilkn](https://github.com/kapilkn)). The idea of one merged skill, the name k-human, the flag set and the choice of what to keep from each source are the author's. The text was drafted with help from Claude.

If you use or adapt k-human, please link back to this repo.

## Credits

The pattern catalogues and ideas come from these projects. Please see each repo for its own licence.

- [blader/humanizer](https://github.com/blader/humanizer)
- [Aboudjem/humanizer-skill](https://github.com/Aboudjem/humanizer-skill)
- [brandonwise/humanizer](https://github.com/brandonwise/humanizer)
- [runesleo/humanizer-skill](https://github.com/runesleo/humanizer-skill)
- [gencharitaci/humanize-skills](https://github.com/gencharitaci/humanize-skills) (CC BY 4.0)

All of them build on Wikipedia's "Signs of AI writing" guide. I could only read the README pages of these repos, not every reference file, so some of their detail is not reproduced here.
