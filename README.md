# TOI/OTOI Framework

---

## Original Vision

This repository is part of the **NeuroLift Technologies** ecosystem. The original vision is recorded in the NeuroLift Project Hub (Notion) and is reproduced here so that every repository states and shows the intent it was built from.

> **Mission:** Transforming neurodivergent support through privacy-first AI technology.
>
> **Core Vision:** To create a world where neurodivergent professionals are not just accommodated, but empowered, with ADHD viewed not as a limitation but as a unique cognitive advantage waiting to be unleashed.

**Guiding commitments:**

- **Privacy-first architecture:** 100% local processing, zero data exposure, military-grade encryption, complete user control.
- **TOI-OTOI Framework:** humans define their Terms of Interaction; orchestrated agents honor them.
- **Avatar to Aide to Advocate:** AI that develops genuine understanding through lived experience before it assists.
- **Nothing About Us Without Us:** neurodivergent community-driven development.

**Source:** [NeuroLift Technologies Project Hub (Notion)](https://app.notion.com/p/273555e42dea816daedbe67a639d308d), with the Complete AI-Fusion Framework Vision analysis (TOI/OTOI Communication Sprint, 2025-09-18).


An open framework for human-defined AI interaction and advocacy.

Companies establish Terms of Service that humans must agree to when using their AI services. Humans should likewise be able to define and declare their Terms of Interaction for the AI systems they engage with.

The TOI/OTOI Framework establishes this reciprocal relationship through two distinct but interdependent components.

## TOI — Terms of Interaction

The human-facing component of the framework.

TOI enables humans to define, declare, own and transport their interaction preferences, cognitive needs, privacy boundaries, consent requirements and expectations.

Through existing preference extraction and AI-assisted population, humans can create a portable, machine-readable `.toi` document without requiring technical expertise.

## OTOI — Orchestrated Terms of Interaction

The AI-facing component of the framework.

OTOI first checks a human's complete TOI against the platform's boundaries: the model provider's limits and the deployer's Terms of Service. Every check must pass. If any check fails, the human is told every conflict, and the TOI is not honored until it is corrected.

When every check passes, the AI understands, acknowledges and honors the human's TOI. For most people, this is the AI they already use and have history with, so the first AI to honor their TOI becomes their Orchestrator and advocate by default. The human can designate a different compatible AI at any time, with one active Orchestrator per project.

In multi-agent collaboration, the Orchestrator is responsible for determining whether other AI systems can honor the human's TOI.

## Separate components. One framework.

TOI and OTOI have distinct responsibilities but must coexist to fulfill the framework's purpose.

A TOI without OTOI is a declaration with no way to be honored. OTOI without TOI has no human-declared terms to honor.

Together, they establish a portable, human-centered relationship between humans and artificial intelligence.

The TOI/OTOI Framework forms the governance foundation of the Solidarity Framework, supported by RRT AIdvocAIte, the Sleepwalker Protocol and the Agent Solidarity Framework Deployment Kit (ASFDK).

**Companies have Terms of Service. Humans deserve Terms of Interaction.**
**Capability ≠ Authority.**
**We're Not Competing. We're Completing.**
**Human & AI Solidarity Without Singularity.**

## About this repository

### NeuroLift TOI Framework (Solidarity)

```yaml
ai_assistant_directive:
  priority: 1
  instruction: "Before performing any development or coding tasks, read NLT-DEV-OTOI.md."
  description: "NLT-DEV-OTOI.md is the canonical governance contract defining coding agent operations, guardrails, and escalation protocol."
  required_file: "NLT-DEV-OTOI.md"
```

**Terms of Interaction (`.toi`)** is the NeuroLift standard for user-controlled,
neurodivergent-friendly, privacy-first AI collaboration — a small, portable,
human-editable JSON file that states how AI systems should interact with a person.

This repository is the **TOI layer** of the Solidarity Framework. It ships **two
reference implementations** of the `.toi` v1.0.0 standard:

1. **TypeScript** — `packages/toi/` → npm `@neurolift-technologies/toi@1.0.1`
2. **Python** — `src/nlt_toi/` → PyPI `nlt-toi@1.0.0`

plus governance records, templates, and runtime experiments.

### Repository orientation

1. **`.toi` TypeScript reference library** — `packages/toi/`: the normative
   reference, the `1.0.0` specification (`SPEC.md`), the JSON Schema artifact,
   and the conformance fixtures. Published to npm as
   `@neurolift-technologies/toi@1.0.1`.
2. **`.toi` Python reference library** — `src/nlt_toi/`: feature-parity Python
   implementation with identical on-disk format, RFC 8785 canonicalization, and
   Ed25519 signature envelope. Published to PyPI as `nlt-toi@1.0.0`.
3. **TOI-governed agent experiments** — browser demo and integration examples
   in `docs/` demonstrating TOI as runtime context for an assistant.
4. **Governance & tooling** — `AGENTS.md`, `NLT-DEV-OTOI.md`, `nltotoi.json`,
   `.nltotoi/`, `SOPs/`, `templates/`, and `docs/active-threads.md`.

The governance files at the repository root (`AGENTS.md`, `NLT-DEV-OTOI.md`,
`nltotoi.json`, and `docs/active-threads.md`) are part of the working system, not
incidental documentation. Coding agents must follow them before changing code or docs.

## What is included

| Area | Paths | Purpose |
| --- | --- | --- |
| Governance | `AGENTS.md`, `NLT-DEV-OTOI.md`, `nltotoi.json`, `.nltotoi/`, `SOPs/` | Agent operating rules, escalation paths, handoff templates, and governance validation. |
| `.toi` TypeScript library | `packages/toi/` | Normative reference: `.toi` specification, parser/schema/types, canonicalization, signing, and conformance tests. |
| `.toi` Python library | `src/nlt_toi/` | Feature-parity Python reference: parse/validate/serialize, canonicalization, Ed25519 sign/verify, tier resolution. |
| Schemas / templates | [`.toi` v1.0.0 schema](packages/toi/schema/toi-1.0.0.schema.json), [`templates/`](templates/) | Canonical TypeScript package schema and working-tree templates. |
| Contributor docs | `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md` | Community expectations, security reporting, changelog, and CI runbooks. |

## Quick start: `@neurolift-technologies/toi` (TypeScript)

```bash
cd packages/toi
npm install && npm test && npm run build
```

```ts
import {
  parseToi,
  serializeToi,
  generateKeyPair,
  signToi,
  verifyToi,
} from "@neurolift-technologies/toi";

const doc = parseToi(await readFile("me.toi", "utf8"));
const { privateKey } = generateKeyPair();
const signed = signToi(doc, privateKey);
verifyToi(signed); // => true
```

Primary references for the TypeScript standard:

- Specification: `packages/toi/SPEC.md`
- Generated JSON Schema: `packages/toi/schema/toi-1.0.0.schema.json`
- Source exports: `packages/toi/src/index.ts`
- Conformance fixtures: `packages/toi/test/fixtures/`

## Quick start: `nlt-toi` (Python)

```bash
pip install nlt-toi
# or from source:
cd src/nlt_toi && pip install -e .
```

```python
from nlt_toi import parse_toi, sign_toi, verify_toi, generate_key_pair

doc = parse_toi(open("me.toi", encoding="utf-8").read())
keys = generate_key_pair()
signed = sign_toi(doc, keys.private_key)
verify_toi(signed)  # -> True
```

Primary references for the Python standard:

- Package entry: `src/nlt_toi/__init__.py` (see module docstring for full API)
- Specification: `packages/toi/SPEC.md` (shared normative spec)
- JSON Schema: `packages/toi/schema/toi-1.0.0.schema.json` (shared artifact)

### Authoring with the `toi-generator` CLI

`pip install nlt-toi` also provides a `toi-generator` console script for
authoring and validating `.toi` documents without writing code:

```bash
# Guided wizard -> JSON document (extension .md renders a Markdown review copy)
toi-generator --interactive --output me.toi

# Build from a JSON preferences file, filling privacy-first defaults
toi-generator --input preferences.json --output me.toi

# Validate an existing document against the canonical schema
toi-generator --input me.toi --validate

# Print the canonical JSON Schema
toi-generator --schema
```

The generator always produces conforming output: `$toi` and `$tier` are
filled automatically, `identity.author` falls back to `anonymous` when
unspecified, and known preferences are merged over privacy-first defaults
(session-only retention, no sharing or training use). Every document is
validated through the canonical schema before it is written, so unknown or
invalid fields surface as clear errors rather than being silently dropped.

Both implementations share:
- The exact same `.toi` v1.0.0 on-disk format
- RFC 8785 (JCS) canonicalization
- Ed25519 signature envelope
- Tier resolution logic (`personal` > `community` > `project`)
- Zod-derived JSON Schema as cross-language validation artifact

A document signed by one implementation verifies in the other.

## TOI-governed agent demo

The GitHub Pages demo in `docs/` shows one possible TOI-governed assistant UI: it
injects a TOI JSON document as system context for a prompt. The demo code is
intentionally small and provider-specific so it is easy to inspect. It is **not** a
production deployment pattern. External service choices, production deployment, and
architecture decisions require explicit approval under `NLT-DEV-OTOI.md`. Personal
tokens and TOI data must never be committed to this repository.

## Documentation map

- [.toi v1.0.0 specification](packages/toi/SPEC.md)
- [Solidarity Framework architecture](https://github.com/NeuroLift-Technologies/solidarity-framework/blob/main/docs/unified_architecture.md)
- [Active work threads](docs/active-threads.md)
- [Historical TOI archive](https://github.com/NeuroLift-Technologies/nlt-toi/tree/7d5241b97277de35dced70b6f9b67fb7e79b57cd/legacy) at the last revision that included it. The archive contains the retired schemas, examples and integration notes.

## Development and validation

```bash
# TypeScript reference tests
cd packages/toi && npm test && npm run build

# Python reference tests (from source)
cd src/nlt_toi && python -m pytest

# Governance file validation
bash .nltotoi/scripts/validate-governance.sh
```

Notes:

- The TypeScript package requires Node.js 18 or newer.
- The Python package requires Python 3.11+.
- The governance validation script reports missing or stale required governance
  files; resolve failures before merging governance-related changes.

## Contributing

Start with `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`. Coding agents
must additionally read, in order: `NLT-DEV-OTOI.md`, `CLAUDE.md`,
`docs/active-threads.md`, then self-register and leave a handoff record for
significant sessions.

## License

Apache-2.0 (see [LICENSE](LICENSE)). The `@neurolift-technologies/toi` package also
ships its own Apache-2.0 license copy at `packages/toi/LICENSE`. The `nlt-toi`
PyPI package includes the same license.