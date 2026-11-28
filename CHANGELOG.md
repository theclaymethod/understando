# Changelog

## Developer review

Understando now directs review attention to the most consequential gap between intended behavior and verification. PStack supplies the verification tools. The project installer removes the original quiz hook on upgrade.

## Retired source-edit gate

Understando once used a source-edit hook (`gate.sh`, ed3c7aa) to block source changes until a verifier had demonstrated a failure. It retired the hook and briefly enforced the same requirement through a prompt rule in `SKILL.md` and `modes/build.md`. Understando later retired the prompt rule as well.

## The lean cut

Understando became a lightweight, Markdown-first skill modeled on PStack's verification skills, with guidance on what counts as a verifier and which tools to use. At that point, `SKILL.md` routed to `modes/`, `references/`, and thin shell wrappers in `scripts/`. The skill kept no store or state between runs. It wrote directly into the working tree without creating its own branch or patch files.

Removed: the `understando` CLI and its 30 Python scripts (create, discover, build, probe, formalize, maintain, the store and `verify.json` schema, strength, derive, export, coderef, mutation, the formal_* helpers, run_control, testguard, toolprobe, doctor and the rest), `commands/`, `references/adapted/` with the 13 principles, evidence-bars.md, verdicts.md, controls.md, working-rules.md, lean-python.md, tla.md, property.md, `docs/`, the coverage_site hook, `commands.json`, the old fixtures and e2e tests, cosmic-ray, and the Matt Pocock and agent-guards notices (no kept file derives from them). At the time, `references/` held the retained rules.

Tags: `pre-lean` (21f5264) holds the state just before this cut. `pre-strip` (4658387) holds the review tool from before the strip. Check out either one for anything needed back.
