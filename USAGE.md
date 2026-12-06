# Usage

Flags are typed in your request, not passed to a shell. Put them after `/k-human` or anywhere in the message. Combine as many as make sense. Anything you leave out gets its default.

## 1. Every flag

### Purpose modes
Pick one. Default is `--general`, or inferred from the text (a pasted contract implies `--legal`).

| Flag | Keeps | Strips | Default tone |
|---|---|---|---|
| `--general` | Meaning, facts | Full pass over all patterns | human |
| `--academic` | Claims, evidence-matched hedges, terms of art, citations, required structure | Roadmap and contribution-list filler, inflated significance, stock transitions. Authors say "we" and take positions | human |
| `--medical` | Doses, units, contraindications, warnings, exact clinical wording | Filler and chatbot residue only. Never softens or sharpens a clinical claim | expert |
| `--legal` | Defined terms, clause numbers, shall/may, qualifiers, cross-references | Filler and chatbot residue only. Never changes meaning | expert |
| `--business` | Numbers, decisions, owners, dates | Sales fog, positioning language, adjectives without numbers. Puts the outcome first | biz |
| `--resume` | Roles, dates, measured results | Boilerplate like "results-driven" and "passionate", first-person padding | human |
| `--ux` | Literal meaning, labels, error causes | Friendly filler, title case labels. Errors say what happened and what to do | human |
| `--creative` | Voice, imagery, ambiguity | Stated morals, named emotions that should be shown, tidy arcs, cliche imagery. Fragments allowed | human |
| `--social` | The one idea | Hooks, hashtag stacks, thread scaffolding | social |
| `--technical` | Precise terms, numbers, code, commands | Vague claims. One point per sentence | human |

### Language
`--lang=xx` forces a language. Supported codes: en, zh, es, de, fr, ru, ja, tr, ko, vi, pl, id, uk, ar, pt, it, hi, fa, nl, th. Default is detected from the text. For non-English text the skill applies the same ideas (staged contrasts, closers, triads, inflated significance, stock transitions, stacked hedges, translated-sounding idioms) with that language's own punctuation. It says so when its coverage of a language is weak.

### Mode flags
| Flag | Result |
|---|---|
| `--audit` | Findings only, grouped CRITICAL, HIGH, MEDIUM, LOW. No rewrite. |
| `--detect` | Pattern list with a 0 to 100 self-estimate score. No rewrite. |
| `--write` | Drafts new text under the rules instead of cleaning existing text. |
| `--redo` | Runs a second pass on the skill's own previous output. Can be scoped: "just the second paragraph". |
| `--iterate` | Rescans and rewrites up to 3 rounds. |

### Depth
| Flag | Result |
|---|---|
| `--strict` | Deeper pass: surface and structural patterns, rhythm rebuilt. |
| `--light` | Lighter pass: obvious tells only. |
| none | Self-assessed from how AI-sounding the input is. |

### Length limit
| Flag | Result | Default for |
|---|---|---|
| `--free` | Text may shrink freely as filler goes | Passages |
| `--careful` | Hold output to about 80 to 110 percent of the original length | Documents |
| `--minimal` | Touch unambiguous tells only | Nothing |

### Tone
`--tone=` sets the relational colour. The purpose mode wins any conflict.

| Tone | Sounds like |
|---|---|
| expert | Precise, measured, no flourish |
| biz | Direct, outcome first |
| human | Plain, natural, a little uneven |
| social | Short, casual, one idea |
| landing | Concrete benefits, no hype |
| article | Clear narrative, firm voice |
| case | Facts, sequence, result |

### Voice
| Flag | Result |
|---|---|
| `--calibrate` | Match your voice. Supply 3 to 5 real writing samples. |
| `--keep-dashes` | Allow dashes only when your samples use them. |

If you paste a sample without the flag, the skill still reads it first and matches it. A sample overrides the dash rule and the other style rules.

## 2. Pre-flight check
Every request starts with this.

1. Under about 100 words: skip scoring, just edit.
2. Over about 100 words: estimate a 0 to 100 AI-pattern score. If the text already reads as human, the skill stops with a short diagnosis and no rewrite. Say "rewrite regardless" to force a minimal pass.
3. Infer purpose mode, language and strength when flags are missing.
4. Informal human text is mostly left alone.

## 3. Document mode
Triggered by a file path, about 1,500 words or more, or text with titled sections.

1. Reads the whole current file first, in chunks if long.
2. Audits first and lists findings as (pattern, section, severity). Rewrites after you say to apply fixes, unless you already asked for a rewrite.
3. Freezes headings, tables, figures, code, commands, paths, YAML, data, citations, reference lists and link targets.
4. Skips clean sections.
5. Writes to a new file such as `name.humanized.ext`. Never overwrites the original. For formats it cannot rebuild, such as PDF, it gives a list of changed spans.
6. Reports how many sections were reviewed and names any it could not cover.

## 4. Severity levels (for `--audit`)

| Level | Meaning | Examples |
|---|---|---|
| CRITICAL | Leftovers that expose the machine or break trust | Chatbot residue, placeholders, tracking tags, invented sources, hidden characters |
| HIGH | Tells that identify AI at a glance | Not-X-but-Y, one-line closers, staged run-ups, stated morals, roadmap paragraphs, inflated significance |
| MEDIUM | Rhythm tells | Triads, repeated openings, dashes, uniform sentence length, stacked hedges |
| LOW | Weak alone | Hyphenated pairs, passive voice, curly quotes, bold decoration |

## 5. Flag combinations that work well

| Goal | Prompt |
|---|---|
| Clean a journal paper without gutting it | `/k-human --academic --strict --careful` |
| See what is wrong first | `/k-human --audit` |
| Quick tidy of an email | `/k-human --business --light` |
| Make a thread sound like you | `/k-human --social --calibrate` and paste 3 to 5 of your posts |
| Rewrite then recheck | `/k-human --strict --iterate` |
| Fix only one paragraph again | `/k-human --redo just the third paragraph` |
| Contract cleanup | `/k-human --legal --minimal` |
| Clinical note cleanup | `/k-human --medical --minimal` |
| Spanish blog post | `/k-human --lang=es --article --tone=article` |
| Draft fresh product copy | `/k-human --write --business --tone=landing` |
| Resume bullets | `/k-human --resume --careful` |
| Interface strings | `/k-human --ux --minimal` |
| Fiction scene | `/k-human --creative --light` |
| Documentation | `/k-human --technical --careful` |

## 6. Conflict rules
- Purpose mode beats tone.
- A writing sample beats the default style rules.
- `--audit` and `--detect` never rewrite, even with other flags.
- `--minimal` limits edits to unambiguous tells even if `--strict` is also given. Ask for one or the other.
- `--write` drafts new text, so pre-flight scoring does not apply.
- Medical and legal modes never reword meaning, whatever else you ask.

## 7. Output you can expect
- Default: the final text only, no commentary.
- `--audit` and `--detect`: a findings list or pattern list, plus a score.
- Document mode: findings list, then a new file and a summary of sections reviewed.
- Every rewrite is checked against the original so no fact, number, name, date, quote or citation is lost.
