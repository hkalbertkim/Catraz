# AGENTS.md

Rules for AI agents contributing to the Catraz documentation hub.

## 1. Repository Role

This repository is documentation-first. It defines architecture and specifications used by implementation repositories.

Linked implementation repositories:

- `Catraz-guardian`
- `Catraz-protocol`
- `Catraz-risk-engine`

When specs change here, call out downstream impact to these repositories.

## 2. Source of Truth

Use this precedence for architecture and product intent:

1. `whitepaper.md`
2. focused specs in `docs/*.md`
3. root `README.md`

If information conflicts, align docs and leave a clear rationale in the same change.

## 3. Required Structure

Keep and maintain these paths:

- `docs/`
- `diagrams/`
- `roadmap/`

Do not remove required top-level documentation directories.

## 4. Editing Rules

- Make focused, minimal edits.
- Preserve existing terminology: Guardian Layer, Risk Engine, Policy Engine, Vault Smart Wallet.
- Prefer additive updates over destructive rewrites.
- Avoid placeholder claims presented as confirmed facts.

## 5. Cross-Repository Consistency

For any architecture or interface change:

- specify which of `Catraz-guardian`, `Catraz-protocol`, `Catraz-risk-engine` is impacted
- update corresponding docs in this repo (`architecture.md`, `risk_engine_spec.md`, or `vault_wallet_spec.md`)
- include compatibility notes when behavior changes

## 6. Security and Quality Bar

Because Catraz is security infrastructure:

- treat fail-open behavior as a risk and document it explicitly
- prefer explicit ALLOW/WARN/BLOCK/DELAY semantics
- never include secrets, keys, or credentials in repository files

## 7. Commit and PR Expectations

- Use atomic commits with clear scope.
- Keep doc updates testable by review (clear before/after intent).
- Include a short "Affected Repos" section in PR descriptions when relevant.

## 8. Minimum Pre-Merge Checklist

- Required directories and core docs still exist.
- `README.md` reflects current ecosystem positioning.
- Changes are consistent with `docs/whitepaper.md` or intentionally documented as evolution.
- References to `Catraz-guardian`, `Catraz-protocol`, and `Catraz-risk-engine` are accurate.

## Writing and GitHub documentation

- Lead with the conclusion or recommended action. Use short, direct sentences, active voice, familiar terms, and one main idea per sentence.
- Use consistent terminology, define necessary technical terms, separate facts from assumptions and recommendations, and preserve uncertainty and evidence limits.
- For public founder communication, use claim, proof, differentiation, and action. Never expand a claim beyond verified evidence.
- Begin READMEs with the problem, the project’s purpose, and the main action. Add a problem-oriented contents list when the document is substantial. Verify anchors.
- Keep major sections and separate content blocks visually distinct. Use GitHub-compatible Markdown and `<br />` where necessary. Keep bullet lists and checklists compact. Avoid redundant headings, dense paragraphs, excessive badges, and oversized tables.
- Keep necessary actions and prerequisites easy to find. Move advanced information later without losing factual qualifications, evidence, safety warnings, working commands, or attribution.
- Before publication, read applicable project rules; check paths, images, links, anchors, command evidence, and factual claims. Check real GitHub-rendered desktop and mobile views when possible and clearly mark missing checks as not verified.
- Make focused documentation-only changes through normal review gates. Do not bypass protected branches, approval requirements, release restrictions, or upstream ownership.
