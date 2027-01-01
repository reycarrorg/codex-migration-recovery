<div align="center">
  <img src="docs/branding/concepts/a.png" width="112" height="112" alt="Codex Migration Recovery · Two machines">
  <h1>Codex Migration Recovery</h1>
  <p><strong>Check what survived a computer migration before resuming local work.</strong></p>
  <p>Historical standalone package · Python audit helper</p>
  <p><a href="#moved-to-the-skills-collection">Current package</a> · <a href="#recovery-sequence">Recovery sequence</a> · <a href="#audit-helper-and-earlier-ci">Audit helper</a> · <a href="#license">License</a></p>
</div>

## Recovery sequence

For a new installation, go straight to the [maintained package](https://github.com/reycarrorg/skills/tree/main/skills/codex-migration-recovery). This repository preserves the standalone implementation for comparison.

1. **Capture.** Record an immutable baseline of the authorized local project and task state. Keep subsequent changes in separate deltas.
2. **Compare.** Review the manifest against the destination. Report missing files, unreadable paths and mismatches separately so a partial check stays visible.
3. **Decide.** Verify a staged copy before switching computers. Keep the source available until the destination is accepted. Restarting automations requires its own decision.

Read the [original scope](SKILL.md) when interpreting an earlier audit. The package covers local Codex state. It cannot export a ChatGPT account or grant access to a connected service.

## Moved to the skills collection

**The maintained package now lives in [reycarrorg/skills](https://github.com/reycarrorg/skills/tree/main/skills/codex-migration-recovery).**

Canonical folder: `skills/codex-migration-recovery`. Use the collection for installation and future updates. This standalone repository remains available for original source history, provenance, and earlier CI evidence; it is no longer the primary distribution.

The complete audit helper, skill instructions, references, templates, tests, license, and attribution were already carried into the collection. No personal recovery packages or credentials are included. Consolidation does not start a migration, modify live Codex state, or resume restored work.

## Maintenance status

This standalone repository is retained for provenance and historical audit-helper evidence. The maintained skill and installation instructions are in the [skills collection](https://github.com/reycarrorg/skills/tree/main/skills/codex-migration-recovery). The standalone [CI dependency update in PR #1](https://github.com/reycarrorg/codex-migration-recovery/pull/1) is separate from the maintained distribution and does not indicate a new migration or run against live Codex state.

When verifying a recovery, record the exact helper revision, manifest coverage, skipped or inaccessible paths, and hash results. An audit result is not automatic permission to restore or resume work.

## Install with Codex's built-in skill installer

```sh
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo reycarrorg/skills \
  --path skills/codex-migration-recovery \
  --name codex-migration-recovery
```

Do not overwrite an existing destination. Helper location and skill discovery vary by Codex version; follow the [maintained installation guide](https://github.com/reycarrorg/skills/blob/main/docs/INSTALL.md).

## Install manually with Git

Clone the collection into a separate folder, record `git rev-parse HEAD`, and copy its complete `skills/codex-migration-recovery` directory into your agent's documented skills location. Do not install the collection repository root as a single skill. The installation guide covers optional local links and `pull --ff-only` / fast-forward-only updates while preserving local changes.

## Prompt an agent to install it

```text
Install skills/codex-migration-recovery from reycarrorg/skills.
Preserve any existing installation and local changes, run the collection
validator and recovery-helper tests, and report the source commit and installed path.
Do not run a migration, restore live state, or resume automations during installation.
```

## Audit helper and earlier CI

The helper uses only Python's standard library. Its source is preserved in both the original history and the maintained collection.

```sh
python3 scripts/recovery_audit.py --help
python3 -m unittest discover -s tests -v
```

The standalone [CI workflow](.github/workflows/ci.yml) remains for this preserved source. The collection's [validation workflow](https://github.com/reycarrorg/skills/blob/main/.github/workflows/validate.yml) validates the maintained packages. Existing CI evidence describes the revision and environment actually tested, not a new live migration.

## Design and test provenance

Original authoring date: September 11, 2026. Codex Desktop `26.908.40401` (build `8837`); session-start CLI `0.154.0-alpha.6.1`, final bundled CLI readback `0.154.0-alpha.6.2`; recorded model request `gpt-5.6-sol`, reasoning `xhigh`. These are historical request records, not current model requirements or independent backend attestation.

The original [PROVENANCE.json](PROVENANCE.json) is unchanged. See the [maintained skill README](https://github.com/reycarrorg/skills/blob/main/skills/codex-migration-recovery/README.md) for the full reference table and current instructions.

## License

Copyright 2026 Rolando Carreon. [PolyForm Noncommercial 1.0.0](LICENSE.md) and the [required ownership notice](NOTICE) remain unchanged. The skill is source-available for uses allowed by those noncommercial terms; commercial use is not granted. It is not an OSI-approved open-source project.
