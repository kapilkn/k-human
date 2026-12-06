# k-human

A Claude skill that rewrites or drafts text so it reads like a person wrote it. Type `/k-human` or ask Claude to humanize a piece of writing.

It is a merge of five public humanizer skills plus my own rules. Detectors are unreliable and no skill can guarantee a pass, so the skill aims at real human voice and says so.

## What is in it

- Flags for purpose mode (academic, medical, legal, business, resume, ux, creative, social, technical), language, audit-only, pass depth, length limits, tone, voice calibration and a second pass.
- A pre-flight check, a document mode that audits before it rewrites, and a severity ranking.
- About 40 numbered patterns: staging, rhythm, inflation, formatting, chatbot leftovers, whole-text patterns and a structural pass.
- A 0-100 self-estimate score. It is not a real detector result.

## Install

Copy `SKILL.md` into a folder named `k-human` in your Claude skills directory, or upload it as a skill in Claude settings.

## Credits

The pattern catalogues and ideas come from these projects. Please see each repo for its own licence.

- [blader/humanizer](https://github.com/blader/humanizer)
- [Aboudjem/humanizer-skill](https://github.com/Aboudjem/humanizer-skill)
- [brandonwise/humanizer](https://github.com/brandonwise/humanizer)
- [runesleo/humanizer-skill](https://github.com/runesleo/humanizer-skill)
- [gencharitaci/humanize-skills](https://github.com/gencharitaci/humanize-skills) (CC BY 4.0)

All of them build on Wikipedia's "Signs of AI writing" guide.

I could only read the README pages of these repos, not every reference file, so some of their detail is not reproduced here.
