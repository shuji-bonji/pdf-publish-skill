# pdf-publish-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skill](https://img.shields.io/badge/Claude-Skill-D97757?logo=anthropic&logoColor=white)](https://github.com/shuji-bonji/pdf-publish-skill)

🌐 [日本語版 (README.ja.md)](./README.ja.md)

A **Claude Skill** that orchestrates the [PDF family](https://github.com/shuji-bonji#-pdf-family) MCP servers to take a PDF **from generation to delivery through a quality gate**: write it with pdf-writer-mcp, read it back with pdf-reader-mcp, and machine-grade it with pdf-verify-mcp (veraPDF) — the **write → read-back → verify loop** — then deliver with an evidence-backed **Publish Report**.

The counterpart of [pdf-trust-skill](https://github.com/shuji-bonji/pdf-trust-skill) (which audits PDFs you *receive*); this one guarantees the PDFs you *send*.

> **Scope**: this skill guarantees **structure, conformance and extractability** — not the correctness of the prose. Pass/fail always comes from pdf-verify-mcp (delegating to veraPDF); the skill never judges on its own.

## What this provides

This repository is a **Skill, not an MCP server**: a Markdown playbook telling Claude how to combine the PDF family MCPs when a user asks for "an accessible PDF/UA document" or "a quality-assured PDF".

```mermaid
graph LR
  subgraph skill["pdf-publish Skill (this repo)"]
    S1["Quality-gate levels<br/>none / readback / conformance(flavour)"]
    S2["Fix loop<br/>violation clause → writer operation"]
    S3["Publish Report<br/>+ run log (JSONL)"]
  end
  subgraph loop["write → read-back → verify"]
    W["pdf-writer-mcp<br/>(required)"] --> R["pdf-reader-mcp<br/>(recommended, observes)"]
    R --> V["pdf-verify-mcp<br/>(required for the gate, judges)"]
    V -->|"violations → fix (max 3 loops)"| W
  end
  skill -->|orchestrate| loop
```

### Why a Skill, not an MCP

The family's design rule: **deterministic computation goes in MCP servers; procedure, judgement and knowledge go in Skills.** The output pipeline is pure orchestration — ordering, gate levels, error branching, reporting — while the real work is done by writer / reader / verify.

### As a training-data factory

The loop doubles as the data factory for the family's north star (a PDF-specialist LLM): verify's verdict is the label. An opt-in JSONL run log captures each execution; failed runs are the most valuable (negative example + fix sequence).

## Pipeline

Six stages — **requirements → write → read back → quality gate → fix loop (max 3) → deliver** — each with defined decision criteria.

Four rules run through all of them:

- **Only verify pronounces pass or fail.** The writer's `warnings` report facts and the reader's output is observation; neither is a verdict.
- **A clean exit from the writer is not evidence that the output contains what you asked for.** Read the result back, diff it against the input, and confirm that requested features (attachments, bookmarks) actually exist in the output.
- **Pair the self-declaration with the third-party score.** The gap between `identify_conformance` (the XMP claim) and `validate_conformance` (the veraPDF score) *is* the finding. When editing an existing PDF, score the input too, so "already broken" and "we broke it" stay distinguishable.
- **Never confuse a claim with conformance.** `ensure_pdfa` and `ensure_tagged` write `pdfaid` / `pdfuaid` into the XMP — they make a file *say* it follows a standard; they do not make it conform. Write a claim and you must measure the matching flavour with verify. If you cannot measure it, do not write the claim. (Corollary: `identify_conformance` is no evidence of a pass once you wrote the claim yourself.)

> **[`skills/pdf-publish/SKILL.md`](./skills/pdf-publish/SKILL.md) is authoritative for the per-stage procedure, tool names, and branch conditions.** They are deliberately not repeated here, so the two cannot drift apart. See also [`references/conformance-notes.md`](./skills/pdf-publish/references/conformance-notes.md) (violation → writer operation mapping), [`references/error-codes.md`](./skills/pdf-publish/references/error-codes.md), and [`references/report-and-log.md`](./skills/pdf-publish/references/report-and-log.md).

## Prerequisite MCPs

| MCP | Required? | Role |
|---|---|---|
| [@shuji-bonji/pdf-writer-mcp](https://github.com/shuji-bonji/pdf-writer-mcp) (v0.35.0+, **v0.36.0+ recommended**) | **Required** | create / edit / PDF/UA repair. **PDF/A-3b scaffolding (`ensure_pdfa`) landed in v0.15.0; PDF/A-4 / PDF/A-4f and PDF 2.0 output in v0.16.0; `declarationRisks` (a claim already known to fail) in v0.17.0; from v0.21.1 `ensure_tagged` also returns the "claims, not checked" warning on success; `drawTitle` (whether the create tools draw the title in the body) in v0.23.0; from v0.24.0 `ensure_pdfa` refuses `pdfa-4` / `pdfa-4f` for an input that declares PDF/UA, and returns `previousDeclaration` in place of `wasDeclared`; from v0.26.0 the standard font accepts every WinAnsiEncoding character (`“` `—` `€` …) and `FONT_REQUIRED` / `MISSING_GLYPH` return the offending characters in `detail.characters`; v0.27.0 writes PDF/UA-2 with `tagged: true` and `pdfVersion: "2.0"` and lets a PDF/UA-2 input take `pdfa-4`; v0.28.0 adds `output` (the version and declarations of the written file) to every result and `pdfVersion` to `merge_pdfs`, and refuses `pdfa-3b` on any PDF 2.0 input; v0.28.1 aligns the `/Contents` of annotations and widgets added to a PDF/UA-2 document with ISO 14289-2; v0.35.0 requires the read and write folders to be configured and takes the output as `outputFile` (a name relative to the output folder); v0.36.0 lets `PDF_WRITER_MAX_FILE_SIZE_MB` change the `FILE_TOO_LARGE` limit and returns `INVALID_ARGUMENT` for wrong `fill_form` / `tag_form_fields` arguments** |
| [@shuji-bonji/pdf-verify-mcp](https://github.com/shuji-bonji/pdf-verify-mcp) (**v0.37.0+ recommended**) | **Required** for the gate | declared conformance + verdicts via veraPDF. v0.20.0 puts `scope` (the scope of the verdict) at the head of each report. From v0.26.1 PDF/A validation of an encrypted document returns `ENCRYPTED_PDF`. From v0.29.0 `violations[]` is capped at 200 (`violationsTruncated`); count violations with `failedRules`. From v0.35.0 PDF/A validation of an encrypted document whose key cannot be derived returns `ENCRYPTED_PDF` whatever the engine. From v0.36.0 the read folders must be configured. From v0.37.0 `PDF_VERIFY_MAX_FILE_SIZE_MB` changes the `FILE_TOO_LARGE` limit, and the error is `retryable: true` |
| [@shuji-bonji/pdf-reader-mcp](https://github.com/shuji-bonji/pdf-reader-mcp) (**v0.35.0+ recommended**) | Recommended | read-back (text, logical order, fonts, tags, metadata). v0.14.0 adds `scope` to the read-back tools and makes a field whose reading did not happen `null` — that is what decides whether the read-back happened at all. v0.20.0 reads the title and dates of PDF 2.0 output from XMP (`get_metadata`). From v0.35.0 the read folders must be configured |
| [@shuji-bonji/pdf-spec-mcp](https://github.com/shuji-bonji/pdf-spec-mcp) | Optional | ISO clause citations on violations. **ISO 19005 (PDF/A) is outside its corpus**, so PDF/A clauses cannot be quoted |

`pdf-writer-mcp` is declared in this plugin's `dependencies`, so installing the Skill installs it
too (Claude Code v2.1.110 or later).

## Installation

- **Claude Code**: `/plugin marketplace add shuji-bonji/claude-plugins` → `/plugin install pdf-publish@shuji-bonji`
- **Cowork**: add the `.plugin` from Releases via Settings → Capabilities → Skills
- **Manual clone**: `git clone https://github.com/shuji-bonji/pdf-publish-skill ~/.claude/skills/pdf-publish-skill`

## Layout

```
skills/pdf-publish/
├── SKILL.md                        # main playbook (phases 0–5, verdict table, non-goals)
└── references/
    ├── error-codes.md              # branching on writer / reader / verify structured errors (code / retryable / next_actions)
    ├── conformance-notes.md        # veraPDF-measured pitfalls + violation→fix mapping
    └── report-and-log.md           # Publish Report template + JSONL run-log spec
```

## Related

- Upstream spec: [PDFfamily specs/07-pdf-publish-skill.md](https://github.com/shuji-bonji/Document-Note/blob/main/mcps/PDFfamily/specs/07-pdf-publish-skill.md)
- Counterpart skill: [pdf-trust-skill](https://github.com/shuji-bonji/pdf-trust-skill) (inbound audit)

## License

MIT © shuji-bonji
