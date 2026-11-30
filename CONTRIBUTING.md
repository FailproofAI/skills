# Contributing skills

This repo is a **collection**: one self-contained skill per folder under
`skills/`. Get the conventions right or an agent will silently skip the skill.

## The rules (so nothing silently breaks)

1. **One folder per skill — we standardize on the flat layout**
   `skills/<name>/SKILL.md`. (The `npx skills` CLI also discovers a one-level
   catalog layout `skills/<category>/<name>/SKILL.md`, and a shallower `SKILL.md`
   shadows nested ones — but keep it flat here unless we deliberately adopt
   categories. Anything deeper than that isn't found without `--full-depth`,
   which is the most common reason a skill silently doesn't load.)
2. **Valid frontmatter, at the very top.** `SKILL.md` must start with `---` on
   line 1 (no blank line or content before it) and define both `name` and
   `description`. A missing/!malformed frontmatter block = silently skipped.
   The skill's identity comes from the `name:` field, not the folder name —
   **keep them matching** to avoid confusion.
3. **Self-contained.** All of a skill's `references/`, `scripts/`, `assets/`
   live inside its own folder and are referenced by relative paths. The
   installer copies the whole folder and nothing outside it — a shared file at
   repo root won't travel. If two skills need the same doc, each gets its own
   copy.
4. **Keep `description` under 1024 characters.** It is the only thing deciding
   whether an agent loads the skill, and over the limit it is **truncated, not
   rejected** — what it loses first is the trailing `NOT for …` scope, so the
   skill doesn't fail, it starts firing on the wrong requests. Measure it by
   parsing the YAML rather than eyeballing the block: an indentation-strip
   shortcut under-counts a block scalar badly. The validator now checks this
   (and warns from 1000).

Run the validator before opening a PR:

```bash
python3 scripts/validate-skills.py
```

## Adding a new skill

1. Scaffold a `SKILL.md` — either `npx skills init skills/<your-skill>` (official
   template) or `cp templates/SKILL.template.md skills/<your-skill>/SKILL.md` — and fill it in.
2. Add any `references/` / `scripts/` / `assets/` **inside** `skills/<your-skill>/`.
3. `python3 scripts/validate-skills.py` until clean.
4. Add a row to the README "Skills" table.
5. Open a PR.

### Staging a work-in-progress skill

To land a skill in the repo without it showing up in normal discovery, add
`metadata.internal: true` to its frontmatter — it's then only listed/installable
with `INSTALL_INTERNAL_SKILLS=1`:

```yaml
---
name: my-wip-skill
description: …
metadata:
  internal: true
---
```

## Synced skills (don't hand-edit these)

Three skills are **mirrored from another repo** and must not be edited here —
edits would be overwritten on the next sync. Their source of truth is listed in
the README "Skills" table.

Each one is a straight one-folder overwrite. **Two upstreams, not one** — the CLI
and Python SDK moved to `FailproofAI/failproofai` with the product rename; the
evaluator did not:

```
failproofai:fp-cloud-cli/skill/  ──▶  skills/fp-cloud-cli/        (this repo: Sync skills from failproofai)
failproofai:sdk/python/skill/    ──▶  skills/failproofai-sdk/     (this repo: Sync skills from failproofai)
agenteye:evaluator-sdk/skill/    ──▶  skills/agenteye-evaluator/  (agenteye: Sync agenteye-evaluator skill)
```

The two failproofai skills are **pulled**: `.github/workflows/sync-from-failproofai.yml`
here clones that public repo once a day, overwrites both folders, runs
`scripts/validate-skills.py`, and opens or refreshes one PR on `sync/failproofai`.
To sync sooner, run it from this repo's Actions tab. Both skills land in that one PR.

`FailproofAI/agenteye` is private; you need push access to the upstream repo to
re-run any of these workflows.

`agenteye-evaluator` is **not** a stale name. It is what the skill, the
distribution (`agenteye-evaluator`) and the module (`agenteye_evaluator`) are
still called upstream — renaming it here breaks the sync.

To change one, edit the source folder upstream. For the failproofai skills, the
next run here picks it up. For the agenteye one, re-run its workflow from that
repo's `main`. Either way the sync refreshes one long-lived PR on a `sync/*`
branch, and its next run overwrites the mirrored folders from upstream. So on top
of not hand-editing the mirrored folder: don't add your own commits to a `sync/*`
branch either. Changes outside the mirrored folders (a README row, this file) go
in a normal PR.

Everything else under `skills/` — `failproofai`, `failproofai-policy-author`,
`failproofai-policy-publish` — is maintained here and
edited normally. If a mirror is wrong, fix it upstream or carry the correction in
one of those three; never patch the mirror in place.
