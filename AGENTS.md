# collage

Collage artwork, mainly single and album covers. One folder per cover in `covers/<slug>/`.

The workflow is the `collage` skill in the `design@home` plugin (Home repo, `domains/design/skills/collage`). Read it in full before working on a cover. It calls `moodboard` for references.

## Rules

- **Licences first.** Every image in a composition has an entry in its cover's `sources.json`, with a licence the skill allows, before it is used. Reference pins are never source material.
- **What is committed:** briefs, recipes, ledgers, compositions, variation rounds and finals. Downloaded source images and reference pins are not (see `.gitignore`); the ledger can fetch the sources again.
- **This repo is public.** Anything committed here is visible to anyone, including unreleased artwork and titles. Ask before committing a cover that hasn't been announced.
- Work in a git worktree, never in the primary checkout.
