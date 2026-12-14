# ethos: working notes

The rule modules in `plugin/modules/` are live on the operator's machine
through symlinks, so an edit takes effect when it is saved. Before
editing them, read `plugin/CLAUDE-maintenance.md`.

## Carve-outs

This repository is public. Pushing `main` to `origin` is authorized
without asking (operator decision, 2026-12-14). The push safeguards
still run, and a commit that is not yours is checked before it goes out.
This covers pushes only, not releases or other publishing.
