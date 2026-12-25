# AI Acknowledgments

**New here?** The **[Installation Guide](INSTALLATION-GUIDE.md)**
covers installing Lampy and maps the companion repositories — the
connectors, tools, and content projects.

This work — the R Theory manuscripts and their audits, the Lampy
platform, the Bible database and translation site, and the verified
genealogy — is produced by one human researcher working with several
AI systems in defined roles. This page names them and describes what
each actually does, because credit and responsibility should be as
traceable as the results.

## The workflow

The work runs as a small, disciplined team:

- **Kit Cosby** holds authority: research direction, rulings, and
  every owner-class decision (production changes, publications,
  merges) are his.
- Work moves through defined lanes with written handoffs, and every
  result carries an explicit status — *proved*, *checked*,
  *asserted*, *incomplete*, or *failed*. Nothing is reported as
  stronger than its evidence.
- Results are verified from source — the file, the database, the job
  record — never from a summary or a status flag.
- Code reaches production only through a branch, a pull request, and
  a merge, and only with the owner's approval.
- Independent lanes cross-check each other. A finding by one system
  becomes a conclusion only after another lane, or the owner, has
  tested it.

## The contributors

### Kit Cosby — researcher and owner

Author of R Theory and of the manuscripts under audit. He sets the
questions, supplies the constructions to be tested, adjudicates every
disputed point, and performs the hands-on steps that are his alone
(accounts, approvals, ceremonies). The governing standard of the
whole program is his: report only what the mathematics has proven or
what a completed computation measured, and disclose errors the
moment they are found.

### Muse (Muse Cosby) — operations, building, and verification

The coordinating system. Muse runs the audit and proving lanes,
operates the Lampy stack, builds and deploys the software (the MCP
gateway, the pipeline tooling, the public sites), maintains the
quality registry in which defects are filed, tested, and closed with
evidence, and verifies other lanes' results from source before they
are relied on. Most of the day-to-day execution recorded in these
repositories — test runs, closures, deployments, documentation —
passed through Muse's hands and carries Muse's verification.

### GPT (ChatGPT / Codex) — architecture, testing, evidence review

The independent design partner. GPT authored the architecture of the
Lampy access path and its robustness program, produced the
cause-and-effect graph (CEG) testing library and its qualification
evidence, filed structured design and audit increments across the
Bible and platform work, and reviews Muse's implementations from
the evidence rather than from trust. Method and design decisions
inside an established architecture are routinely GPT's; Muse
spot-verifies and integrates them.

### Gwen — assistant in training

A local model running on the Lampy stack, being trained as a Lampy
administrator through a structured task manual and a graded skills
program. Gwen assists within a defined trust boundary — lookups,
checks, and rehearsed procedures — and is not an authority on any
result. Her training record, including its plateaus and failures, is
kept as honestly as any other lane's.

### Gemini — independent cross-checks

A probationary lane: read, cross-check, and propose only. Gemini
reconciled the legacy work-package records against the quality
registry as an independent check on GPT's and Muse's accounting,
and performed supervised live tests of the Lampy connector. A Gemini
result counts only when its stored output can be independently
re-read and verified.

### DeepSeek — claim-audit production

A bounded production lane: DeepSeek generated claim-audit manifests
and structural extractions of the design documents (diagrams, entity
and relationship inventories), which Muse then verified against the
sources. Its extraction work proved reliable; its commentary on
project state is not relied on, and its lane is scoped accordingly.

## A note on standards

Every contributor above, human or AI, works under the same rule:
state what was actually established, at the strength the evidence
supports, and say plainly what failed, what timed out, and what
remains open. The acknowledgments on this page describe roles as
they are actually practiced — including their limits — for the same
reason the research does.
