# Workflows

Step-by-step recipes. Replace the bracketed text with your own.

## Journal paper or thesis chapter
1. Run an audit first: `/k-human --academic --audit` and paste the text or give the file path.
2. Read the findings. Reference lists, tables and figures are frozen automatically.
3. Apply: `/k-human --academic --strict --careful`.
4. Add what only you have: a fieldwork detail, an interview, a firm position. Detectors react to generic text, and this is the biggest lever.
5. Check the journal's policy on disclosing AI assistance.
6. Fix one paragraph again if needed: `/k-human --redo just section 4`.

## Email
`/k-human --business --light` then paste the draft. The skill puts the point first, keeps one clear ask and removes pleasantries that carry nothing.

## Resume or cover letter
`/k-human --resume --careful`. Give real numbers. The skill never invents results. It replaces "results-driven professional" with the thing you did and the figure it moved.

## Contract or policy text
`/k-human --legal --minimal`. Defined terms, numbering and shall/may stay exactly. Only filler and chatbot residue go. Have a lawyer review the result.

## Clinical or health text
`/k-human --medical --minimal`. Doses and warnings are untouched. A clinician should review the result.

## Social posts and threads
`/k-human --social` for one post. For your own voice, `/k-human --social --calibrate` with 3 to 5 of your past posts.

## Product or landing copy
`/k-human --write --business --tone=landing` and describe the product with real numbers and a real user. Vague input gives vague output.

## Fiction and creative writing
`/k-human --creative --light`. The skill keeps voice and ambiguity and removes stated morals, named emotions and neat arcs.

## UI strings and error messages
`/k-human --ux --minimal`. Labels in sentence case. Errors say what happened and what to do next.

## Technical docs and READMEs
`/k-human --technical --careful`. Code, commands and paths are untouched.

## Non-English text
`/k-human --lang=de --general`. Leave the flag off and the language is detected. The skill uses that language's own quotation marks and says when its coverage is thin.

## Long documents and files
Give a file path or paste a long text. Document mode audits, freezes citations and tables, writes a new file and reports how many sections were reviewed.

## Matching your own voice
1. Collect 3 to 5 real samples of your writing, ideally the same type as the target text.
2. `/k-human --calibrate` and paste the samples, then the text.
3. If your samples use dashes, add `--keep-dashes`.

## Checking before you rewrite
`/k-human --detect` gives the pattern list and a self-estimate score. `/k-human --audit` gives severity-ranked findings. Neither rewrites.

## Drafting from scratch
`/k-human --write [mode] [tone]` and describe what you want. The skill drafts under the rules from the start.
