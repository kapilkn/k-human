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

**Fastest: download the ready-made zip.**
1. Download [dist/k-human.zip](https://github.com/kapilkn/k-human/raw/main/dist/k-human.zip). It holds a `k-human` folder with `SKILL.md` inside.
2. In Claude, open Settings, find the Skills section (it may sit under Customize or Capabilities), choose to add or upload a skill, and select the zip.
3. Switch the skill on. Your plan or organisation settings may limit skill uploads.

**Claude Code (terminal or desktop):**
```
mkdir -p ~/.claude/skills/k-human
curl -L https://raw.githubusercontent.com/kapilkn/k-human/main/SKILL.md -o ~/.claude/skills/k-human/SKILL.md
```
Restart Claude Code.

**Manual:** copy `SKILL.md` into a folder named `k-human` in your Claude skills directory.

Menu names in the app change between versions. Then start a chat and type `/k-human` followed by your text, or paste text and say "humanize this".

**Test it:** send `/k-human --detect` and a paragraph of your own writing. You should get a pattern list and a score back.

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

## Special findings

Findings from real use, kept here because they are not obvious from the skill alone.

- **A self-estimate can be far off.** On a formal academic chapter, the model's own estimate was "lightly AI-touched". A real detector (Turnitin) then flagged 75% of the text. Formal prose, once edited by the model, should get the full structural pass, not a light one.
- **Surface edits did not move the detector much.** Swapping banned words and cutting one roadmap paragraph left most flagged sentences as they were. The flagged text shared one skeleton across paragraphs: topic sentence, definition, parallel clauses, balanced closer. Only a paragraph-level rewrite (section G, item 41) changed that.
- **Check the numbers after a rewrite.** Comparing the set of four-digit years between the original and the draft caught nothing lost in a 55-paragraph rewrite, and is a cheap check to keep.
- **Word files need care.** Replacing a paragraph's text through its first run wipes bold and italic formatting inside that paragraph, for example "Proposition 1" labels. Skip those paragraphs or edit them run by run.
- **Detector results are not proof either way.** A lower score after a rewrite does not prove human authorship, and a high score does not prove machine authorship. Use the report as a prompt to look again, not as a verdict.

## Author

Created by Dr. Kapil Kumar Nagwanshi ([kapilkn](https://github.com/kapilkn)). The idea of one merged skill, the name k-human, the flag set and the choice of what to keep from each source are the author's. The text was drafted with help from Claude.

If you use or adapt k-human, please link back to this repo.

## Licence

[MIT](LICENSE) for this repository's own text and structure. The ideas and pattern lists were adapted from the projects below, which keep their own licences (gencharitaci/humanize-skills is CC BY 4.0). If you reuse this work, keep the copyright notice and credit the sources as well.

## Credits

The pattern catalogues and ideas come from these projects. Please see each repo for its own licence.

- [blader/humanizer](https://github.com/blader/humanizer)
- [Aboudjem/humanizer-skill](https://github.com/Aboudjem/humanizer-skill)
- [brandonwise/humanizer](https://github.com/brandonwise/humanizer)
- [runesleo/humanizer-skill](https://github.com/runesleo/humanizer-skill)
- [gencharitaci/humanize-skills](https://github.com/gencharitaci/humanize-skills) (CC BY 4.0)

All of them build on Wikipedia's "Signs of AI writing" guide. I could only read the README pages of these repos, not every reference file, so some of their detail is not reproduced here.
