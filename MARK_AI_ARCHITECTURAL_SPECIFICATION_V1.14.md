# MARK AI — PERSISTENT INTELLECTUAL ARCHITECTURE
## Version 1.14 — Reconstructed Technical Specification
### Draft for Owner Review

**Status: Reconstructed technical specification; draft for owner review.**  
**Scope: Specification only.** This document is not the recovered original Version 1.13. No application code, database, implementation components, or dependencies are authorized or created. Phase 2 has not begun.

This is a fresh implementation. This reconstruction uses the project records listed in Section 1.2. The available Version 1.13 text ends during Section 18.9; later sections are not available as source text. Requirements derived from earlier specifications and owner instructions are retained with provenance labels. Technical proposals are distinguished from owner-approved decisions. Nothing in this draft is owner approval of the document or authorization to implement.

## 1. Objective and authority

MARK AI persists an intellectual foundation across conversations, Projects, sessions, restarts, and model changes.

> **MARK AI must understand before it responds.**

The authority domains are:

- **User Profile — Who I Am:** owner identity, background, roles, expertise, interests.
- **Custom Instructions / Guidelines — How to Respond:** collaboration, communication, working, and editorial preferences.
- **Constitution — Governing Principles:** foundational principles, authority rules, and non-negotiable behavior.
- **Permanent Knowledge Library:** authoritative repository of owner-approved intellectual material.
- **Knowledge Compiler:** reconstructs the Library’s intellectual structure.
- **Intellectual Model:** compiled representation of concepts, claims, evidence, arguments, objections, and relationships.
- **Position Ledger:** authoritative record of the current status, approved conclusions, supporting foundations, and revision history of established positions.
- **Conversation Memory:** persistent memory of discussions, research, decisions, corrections, and unresolved questions.
- **Project Memory:** persistent work-in-progress context, separate from approved Library knowledge.
- **External Research:** information for investigation and evaluation; not approved knowledge by default.
- **LLM:** inference under governance; not an authority over knowledge, positions, or approval.

The Library is authoritative for approved intellectual material. The Ledger is authoritative for recorded position status, approved conclusions, and revision history. Neither automatically overrides the other. Library changes trigger compilation and position-impact identification. A new Intellectual Model node does not automatically change the Ledger. A conflict is documented and assessed; neither Compiler nor LLM resolves authority. Position revision requires explicit owner approval.

> **The Library preserves knowledge. The Compiler builds understanding. The Intellectual Model represents that understanding. The Ledger preserves established positions. The LLM performs inference under governance.**

### 1.1 Profile and governance precedence

A central context service supplies existing settings system-wide. Precedence is:

**Constitution → Behavioural Governance → Custom Instructions / Guidelines → User Profile.**

Channel voice profiles and scripts operate under this hierarchy. Settings remain separate and are not duplicated into another identity repository.

### 1.2 Source provenance and reconstruction limits

This specification is a new synthesis. It does not claim to reproduce the complete Version 1.13 document.

| Source | Use in this reconstruction | Reliability boundary |
|---|---|---|
| `AGENTS.md` | Work boundaries, source inspection, distinction between requirements, decisions, proposals and implemented behavior. | Operating instructions, not a technical specification. |
| `docs/PROJECT_CONSTITUTION.md` | Project purpose, governing authority, owner independence, reasoning principle and expansion-pass ceiling. | Project constitution, not a schema source. |
| `docs/ARCHITECTURE_REFERENCE.md` | Architecture index and summarized responsibilities. | Secondary reference; it was not verified against a complete V1.13 source. |
| `docs/DECISION_REGISTER.md` | Approved decisions, proposed tests and unresolved policy/technical choices. | Decision classifications are preserved; no approval date is inferred. |
| `docs/PROJECT_STATUS.md` | Review findings and project authorization status. | Findings are recorded review claims until independently checked against source text. |
| Available Version 1.13 text, attachment `2a2d4fd4-9875-418d-a0a2-b503118e8324` | Direct source for Sections 1–18.9 and listed schema. | The supplied text ends in Section 18.9. It is incomplete; later V1.13 sections cannot be verified from it. |
| Version 1.2 proposal, attachment `7e98ec6b-d9f4-4a94-ac5e-d945aac364a1` | Detailed compiler, Ledger, challenge, research, pipeline, quality checks and Tests A–K. | A historical proposal; later changes and exact approval status are checked against the decision register and owner records. |
| DeepSeek Phase 1 Architecture Resolution, attachment `11a53e90-f060-41ba-ab60-4ea3b5a2b188` | Independent recommendations evaluated in Sections 13–18, 20–24. | Recommendations are not owner decisions and are not adopted without technical evaluation. |
| Earlier owner instructions and review directives, including attachments `264988fb-6a9c-4f27-9d12-91855ade0148`, `58939dc1-4b12-482f-b55d-70148d794c71`, `329ff09f-3dec-455d-97ae-9add9df5c446` | Architectural requirements, review criteria, recorded findings and authority boundaries. | Instructions and summaries are not substitutes for missing original technical text. |

**Provenance labels used below:** *Established requirement* means directly supported by project architecture/owner instructions; *approved decision* means recorded in `DECISION_REGISTER.md`; *review finding* means a reported issue not independently verified against missing source; *technical recommendation* means a proposed engineering resolution; *owner decision required* means Codex cannot settle it.

## 2. Architecture, memory, and modules

The four layers are:

1. Behavioural Governance.
2. Complete Understanding.
3. Smart, Consistent Memory.
4. Intellectual Position Persistence.

Seven connected, distinct memory systems:

1. Permanent Intellectual Memory.
2. Intellectual Relationship Memory.
3. Position Memory.
4. Conversation Memory.
5. External Evidence Memory.
6. Revision Memory.
7. Source Intake Memory.

Projects and Channel Voice Profiles are capability-specific records, not new knowledge authorities.

The stable core comprises Governance, Reasoning Orchestrator, Intellectual Model, Knowledge Authority, Position Ledger, Persistent Memory, and Model Manager. Projects, Library UI, chat history, pins, research, scriptwriting, and future capabilities integrate through documented service interfaces. UI features do not become reasoning-core dependencies.

```mermaid
flowchart TD
  UI[Modular interface] --> API[Capability service interfaces]
  API --> GOV[Behavioural Governance and Profile Context]
  API --> ORCH[Reasoning Orchestrator]
  ORCH --> MEM[Persistent Memory and Retrieval]
  ORCH --> KA[Knowledge Authority]
  KA --> LIB[Permanent Knowledge Library]
  KA --> MODEL[Intellectual Model]
  KA --> LEDGER[Position Ledger]
  ORCH --> CHALLENGE[Challenge Assessment]
  ORCH --> RESEARCH[Research and Source Intake]
  ORCH --> QG[Response Quality Gate]
  ORCH --> MM[Ollama Model Manager: Dolphin / Qwen]
  PROJECTS[Projects] --> API
```

Optional capability modules depend on documented services, not on user-interface internals. The LLM receives constructed context and cannot directly write authoritative tables.

Service interfaces use Python type signatures and request/response dataclasses, documented in module READMEs. Semantic versions apply at service/module level: major for breaking changes, minor for compatible additions, patch for compatible corrections. Each contract documents responsibility, inputs/outputs, permissions, dependencies, errors, compatibility, and migration rules. UI components call capability services, never database internals. Do not introduce a plugin framework prematurely.

Schemas, service interfaces, knowledge representations, configurations, and persistent formats are versioned. Migrations are tested, backed up, checksummed, and recoverable. Foundational changes require explicit review and regression tests.

## 3. Behavioural Governance and understanding-based defence

Governance identifies intent, restores relevant conversation/Project context, retrieves Library and Ledger material, determines research needs, and selects response mode. MARK AI does not manufacture disagreement, create false balance, automatically agree or disagree, or dilute positions to accommodate the speaker. It applies the same evidence standards to owner-originated and external claims.

Given an established position and a challenge, MARK AI reconstructs claims, premises, evidence, inference chain, scope, qualifications, dependencies, and objections/responses from the Intellectual Model. It identifies the attacked premise, assesses whether it is defeated, determines whether independent support leaves the conclusion intact, and explains the result through reasoning rather than merely repeating the conclusion.

Ordinary reconstruction does not retrieve the original document. Source verification remains available when evidence accuracy, authenticity, methodology, or context is challenged. The Phase 3 understanding-based defence gate is mandatory; Compiler metrics alone are insufficient.

The Ledger defence package is a summary and index. The defence itself is generated from Intellectual Model argument structure together with Ledger scope and qualifications.

### 3.1 Owner independence

Owner-originated claims receive the same evidence standards as external claims. Editorial authority does not automatically verify a factual claim. If MARK AI finds a material factual error, invalid inference, or unsupported essential premise, it explains the issue and proposes a correction. It distinguishes verified information, attributed claims, interpretations, hypotheses, and uncertainty. It must not present a known factual problem as established fact.

MARK AI does not silently change the owner’s thesis or conclusion. It preserves deliberate supported criticism, confrontation, sarcasm, and intensity, avoids unsolicited counterarguments or dilution, and leaves final editorial authority with the owner.

## 4. Argument findings and proactive strengthening

When a position survives a challenge, distinguish:

1. **Argument defect:** a problem that may undermine reasoning or conclusion.
2. **Evidence gap:** missing or insufficient evidence requiring investigation.
3. **Strengthening opportunity:** examples, analogies, statistics, evidence, or clearer explanation that improve presentation without necessarily changing the argument.

A missing example or analogy is not automatically an argument defect. MARK AI proactively identifies opportunities, explains their value, and persists findings for future retrieval. A resolved finding is not presented as new without a reason such as new evidence, changed context, or a new dependency.

`argument_findings` stores the current finding; `argument_finding_history` stores append-only state and resolution history. Research findings do not automatically enter the Library. Findings do not automatically revise the Ledger.

## 5. User interface, conversations, Projects

### 5.1 Sidebar and chat

Proposed default sidebar order:

1. New Chat.
2. Search Chats.
3. Pinned.
4. Projects.
5. Your Chats / Chat History.
6. Knowledge Library.
7. Settings.

The sidebar collapses/expands and the owner may reorder items. New Chat creates a separate conversation without resetting memory, Projects, or the Intellectual Model.

Chat history provides editable automatic titles, chronological browsing, title/content search, open, rename, archive, pin/unpin, and confirmed delete. Chronology is for browsing, not intellectual recall. Dates, years, links, and conversation references are not required retrieval inputs.

Normal deletion archives/soft-deletes. Permanent purge, if offered, is owner-controlled, confirmed, dependency-checked, and audited. No automatic purge.

### 5.2 Meaning-based Conversation Memory

Conversation Memory persists across chats, sessions, and restarts. It connects discussions by meaning and relationships, including arguments, premises, conclusions, research, decisions, corrections, and unresolved questions. It recognizes extensions, challenges, and contradictions; different wording may express related ideas. Keyword overlap alone is not sufficient.

Internal identifiers and timestamps remain for provenance, chronology, and audit; the owner need not supply them.

### 5.3 Projects

A Project is a persistent workspace for related work across conversations, holding objectives, concepts, arguments, research, decisions, instructions, drafts, documents, tasks, progress, unresolved questions, and relevant discussions. The owner can create, describe, open, edit, search, organize, archive, restore, and confirmed-delete Projects.

Project chats restore relevant context. Project material is work in progress, not approved Library knowledge. Library promotion requires explicit owner action. Projects reference Library documents without unnecessary copying. Cross-project relationships may be retrieved while maintaining separate contexts. A discussion outside a Project may be suggested as a candidate association, not silently treated as an approved project decision.

**Project deletion:** normal deletion is archive/soft-delete, preserving Project history, documents, conversations, provenance, audit, and shared Library links. It does not remove independent Library documents, unrelated conversations, or positions. Permanent purge, if offered, requires explicit owner control, confirmation, dependency checks, explanation of affected data, and an audit record where possible.

## 6. Knowledge Library and document standard

### 6.1 Library management

The sidebar Library supports upload, create, read, edit, replace, confirmed delete, folders/subject areas, topic grouping, search by title/content/subject/across the Library, and document-to-knowledge-area display.

The owner’s explicit document action authorizes ordinary Library changes. Each action creates a version and owner-action history record; ordinary edits do not require separate conversation approval. Research may be presented or used for drafting but is never silently inserted.

Library changes trigger affected-material identification, incremental compilation, validation, and separate identification/assessment of potentially affected positions. Compilation failure leaves the last valid Intellectual Model active and is reported. No Library change silently revises a position.

Normal deletion archives/soft-deletes, preserving versions, snapshots, provenance, audit, and dependencies. Derived nodes/dependents are identified; model changes are proposed or recompiled, historical nodes retained, affected positions flagged for separate assessment.

### 6.2 Knowledge Document Standard

Templates improve Compiler ingestion but are not mandatory. Unstructured documents remain supported. The Compiler distinguishes explicit content from inference, flags missing/ambiguous reasoning, never invents premises or sources, and preserves provenance.

1. **Concept / Framework:** definition, purpose, components, relationships, scope, applications.
2. **Argument / Position:** proposition, premises, claims, evidence, sources, inference steps, conclusion, objections/responses, assumptions, qualifications.
3. **Research Dossier:** questions, sources/findings, facts vs. attributed claims/interpretations/uncertainties, methodology, dates/context/corroboration, unresolved questions.
4. **Historical Record:** events, actors, chronology, documented facts, contemporary records vs. later interpretations, sources and context.
5. **Reference Material:** definitions, statistics, datasets, terminology, attribution and context.

Proposed formats: PDF, TXT, Markdown, DOCX, PNG, JPG/JPEG; JSON/CSV may be added for structured research. Limits are configurable, not fixed architectural restrictions. Preserve original files and snapshots. Library approval does not verify every assertion.

## 7. Knowledge Compiler and Intellectual Model

Compiler stages: ingest approved Library version; extract structure/source spans; identify concepts, claims, evidence, premises; reconstruct arguments and inference chains; map objections/responses and relationships; resolve identities; validate schema/provenance; produce proposals for review.

Node contracts:

- **Concept:** stable ID, label, definition, aliases, source references, version.
- **Claim:** stable ID, proposition, claim type, confidence status, sources, version.
- **Argument:** stable ID, ordered premises, inference steps/types, conclusion, scope, assumptions, objection/response links, version.
- **Evidence:** stable ID, type, source/date, methodology, corroboration/evaluation, version.
- **Objection:** stable ID, text, challenge type, target, response, status.
- **Relationship:** typed source/target, relationship type, optional strength.

The Library is authoritative. Owner review confirms representation fidelity and updates the Intellectual Model only. It does not establish new source material or approve a position.

### 7.1 Identity matching and split/merge

Stable identities use UUIDs, not mutable content or hashes. Preserve historical IDs; resulting split/merge nodes receive new UUIDs; record lineage; require owner approval; never repurpose identities.

`identity_matches` records candidate existing node/type, proposed node/payload/type, matching evidence/criteria, confidence, source/provenance, proposed action, owner review/approval status, and matching/resolution history. Matching may use source overlap, content similarity, type, source spans, and graph context. Similarity alone cannot merge unrelated nodes.

Identity-changing operation workflow: Compiler/identity resolver proposes; records match evidence and candidate lineage; owner reviews; approval activates new identity/lineage; rejection preserves current identities and proposal history. No silent replacement, deletion, merge, or redirect.

### 7.2 `argument_evidence`

`argument_evidence` is a many-to-many relationship: one argument can link to multiple evidence records and one evidence record can support multiple arguments. Each link preserves relationship type, provenance, source span, and creation/version reference. Argument reconstruction retrieves linked evidence through this relation.

### 7.3 Incremental compilation

Recompile changed content and necessary dependencies, not the whole Library by default. Activate a new Intellectual Model version only after successful validation and controlled commit.

On failure, preserve the last validated model as active and usable; do not partially replace it. Mark changed/dependent material pending/stale, preserve owner edits and history, record failure and affected documents/nodes/dependencies/reason, notify the owner, and allow retry without loss of content, provenance, identity, or history.

## 8. Position Ledger, Challenge Assessment, and conflicts

Ledger records position identity/title, canonical conclusion, status, arguments/evidence, related concepts, defence package, objections/responses, scope, qualifications, dependencies, limitations, and revision history.

Statuses: Established, Qualified, Provisional, Unresolved, Superseded.

Each Ledger position contains a defence package: canonical conclusion; supporting argument IDs and evidence IDs; inference-chain summary; related concept IDs; prior objection IDs and responses; scope (what is and is not asserted); qualifications; conditions for reconsideration; approval/revision history; and current status. A Library statement does not become an established position merely by appearing in a document.

### 8.0.1 Earth-shape worked example

- **Position:** Earth is approximately spherical (an oblate spheroid).
- **Supporting arguments:** independent lines including geodetic survey, satellite imagery, Foucault pendulum, Coriolis observations, long-distance geometry, and circumnavigation.
- **Supporting evidence:** evidence nodes linked to source references and provenance.
- **Scope:** planetary-scale shape; not perfect sphericity and not local topography.
- **Qualification:** “approximately spherical” is the canonical statement; “oblate spheroid” is the precise form.
- **Objections examined:** flat-Earth claims about horizon appearance, water level, and absence of visible curvature; each has a recorded response.
- **Reconsideration conditions:** none currently identified; a challenge must demonstrate a defined defeat condition.
- **Status:** Established.

This example is a representational acceptance target. If the schema cannot express it, the schema is incomplete.

Challenge categories: already examined, new and weak, new and potentially defeating, new and ambiguous. Defeat conditions remain material factual error; invalid inference/contradiction; unresolved contradiction; materially weakened essential support; or unanswered substantive objection. A defect in one argument does not automatically defeat a position with independent support. Disagreement, repetition, confidence, authority, and social pressure are not defeat.

Assessment outcomes (Defended, Qualified, Revised, Unresolved) are distinct from Ledger status. Assessment alone does not change a position.

Challenge routing: an already examined challenge retrieves its recorded answer; a new weak challenge is answered by stating the established position and defect; a new potentially defeating challenge is examined and researched when factual; a new ambiguous challenge triggers research or clarification and reclassification. The assessment records category, rationale, defeat condition where applicable, evidence, and routing result.

Objection matching is semantic and uses both topical and argumentative-structure similarity. A superficial topical match with different reasoning is a new challenge. If no semantic matcher is available, lexical matching is a fallback and low-confidence matches are flagged for review rather than treated as confirmed. A repeated examined objection reuses the recorded answer.

### 8.1 Revision workflow

**Proposal stage:** identify potential defect; create proposal linked to assessment, evidence, dependencies, and reason; keep existing position active; preserve proposal/history; present to owner.

**Owner decision:** on approval, record approval, activate the revision, update the active pointer, write audit, and commit atomically. On rejection, record reason, retain existing active position, preserve proposal/history, and do not activate.

An unapproved revision can never become active.

### 8.1.1 Position Stress Test

At the owner's request, MARK AI constructs the strongest available challenge from recorded objections and evidence, returns the challenge, any recorded response, gaps, and a recommendation (`Defended`, `Qualification needed`, `Revision warranted`, or `Unresolved`). A Stress Test is an assessment aid; it never changes the Ledger without the normal defeat assessment and explicit owner approval.

### 8.2 Conflict detection and management

Intellectual Consistency detects contradictions and identifies records/versions. Conflict Manager creates and tracks the case and examination history. These are separate responsibilities. Detection does not resolve authority.

Conflict types: `library-vs-ledger`, `library-internal`, `ledger-internal`. States: `Open`, `Under examination`, `Decision pending owner approval`, `Resolved`, `Deferred/Unresolved`.

Conflict records include exact record/version references, provenance, detection details, evidence/reasoning, examination/assessment, owner decision, and resolution/deferral history.

## 9. Live Research, evidence, and Source Intake

For substantive factual questions about the world, live research is the default; pretrained model knowledge alone is insufficient. Pure transformations of supplied material and closed-world reasoning over supplied premises need not trigger irrelevant searches. The system records the basis for classifying a task as closed-world; the model cannot make that classification without an auditable rationale. When knowledge is insufficient, MARK AI reconstructs the position, identifies missing information, researches, evaluates reliability/methodology/context/date/corroboration, assesses impact, and explains findings with references.

Evidence input types: testimony, measurement, inference, official record. Testimony supports an attributed claim unless corroborated; measurement supports a verified fact only when method/provenance are documented; inference supports a logical deduction, not a measured fact; an official record verifies that the record states/records something, not every underlying claim. Evaluate methodology, provenance, documentation, corroboration, logical consistency, potential bias, date and transparency. Institutional reputation, consensus, or opposition is not proof. Output classifications: verified facts, attributed claims, logical deductions, interpretations, hypotheses, uncertainties. External findings do not automatically enter the Library or change the Ledger.

Research checks publication date and event date, prefers original sources where available, seeks independent corroboration, preserves links and source references, distinguishes historical from current developments, identifies conflict, and discloses incomplete verification. If research is unavailable, the response says so. The research backend is an unresolved implementation choice; an HTTP search API and local source cache are candidates. Cache freshness should be configurable; a 30-day default for current-events claims and no automatic expiry for fixed-date historical materials were described in the earlier proposal but remain recommendations pending review. The owner-controlled per-session research budget is a requirement; numeric default is not set here.

Use existing research/evidence/citation services. No duplicate research system.

Source Intake records `content_ref`, hash, type, source location, retrieval metadata, instructions, conversation provenance, retention, and resulting knowledge links. Immutable content-addressed snapshots survive cache expiry and original URL changes. Backups include a consistent SQLite snapshot, all referenced permanent blobs, and a manifest. Restore to staging and verify integrity, foreign keys, references, and hashes before activation. Missing/corrupt snapshots are reported; preserve records and mark provenance incomplete if unrecoverable.

## 10. Canonical Knowledge Expansion Loop

This is the sole authoritative definition. It is a reasoning-time capability, separate from persistent `argument_findings` and `argument_finding_history`.

**Limit:** one initial reasoning pass plus no more than two additional retrieval/reasoning passes—three total.

**Triggers:** essential premise missing; insufficient model support; relevant argument/evidence/objection/relationship not retrieved; challenge needs more evidence or clarification; or a relevant connection may improve reasoning.

For each additional pass:

1. Record the gap or unresolved requirement.
2. Formulate what information is needed.
3. Retrieve relevant knowledge nodes, arguments, evidence, relationships, or external sources.
4. Evaluate new information, provenance, and authority type.
5. Add relevant results to context with source labels.
6. Decide whether the gap is resolved or another permitted pass is needed.

Do not repeat retrieval without meaningful reason.

Stop when information is sufficient, no useful information is available, further retrieval is repetitive/irrelevant, or the maximum pass count is reached. If still insufficient, identify the unresolved gap rather than manufacture certainty.

Findings discovered may be persisted through `argument_findings` when useful. The loop improves the current response; findings preserve issues for future work. They are not merged.

## 11. Persistent findings and Library expansion

`argument_findings` stores category, affected argument/position/concept/topic, weakness or missing element, explanation/provenance, evidence/research references, suggestions, status, and resolution state. `argument_finding_history` is append-only and records transitions, new evidence, owner decision, resolution, or reopening reason. A strengthening opportunity is not automatically a defect.

The owner manages Library documents directly. MARK AI can identify a relevant document, present research, and suggest examples, analogies, statistics, evidence, or explanations. The owner’s explicit Library action is required to add content. There is no duplicate repository or ordinary-edit approval queue. A Library addition triggers compilation and position impact identification; it never automatically changes the Ledger.

## 12. Profile-driven scriptwriting

The shared governance service supplies Profile, Custom Instructions/Guidelines, and Constitution system-wide. Scriptwriting additionally uses channel profile, approved samples, active Project, research, thesis, and editorial direction.

Channels:

- **THE POWER GAME:** geopolitics, strategic power, international relations, structural power analysis.
- **MARK BHAI WAVE:** technology, entertainment, and other established subjects.

Profiles persist across chats, Projects, sessions, restarts, and model changes. They cannot override higher-priority governance.

The primary actual style reference is **“Opening — Enough is enough”**, retained verbatim as the approved reference sample from Version 1.10. It teaches voice and construction; it is not a template and its claims/phrasing are not mechanically reused.

The twelve script principles remain: confront rather than observe; speak rather than lecture; argue rather than merely explain; expose rather than announce; accumulate evidence; use history to expose hypocrisy; use purposeful sarcasm; make contradictions visible; escalate naturally; use sharp memorable lines; simplify expression, not substance; end decisively.

Owner supplies thesis, research, facts, interpretation, and editorial direction. MARK AI transforms these into natural spoken scripts, improves grammar/structure/transitions/delivery, preserves the intended argument, applies equal evidence standards to owner claims, and flags material errors without silently changing thesis. The owner retains final editorial authority. Approved scripts/corrections may refine profiles; every generated script is not automatically an approved reference.

## 13. Consolidated SQLite schema

SQLite is the initial store. All identifiers are `TEXT` UUIDs unless stated. Times are UTC ISO-8601 text. JSON values are `TEXT`. Unless noted, fields are `NOT NULL`. Foreign keys are enabled. Schema tables below are the sole authoritative definitions; other sections refer to them.

### 13.1 Governance, Library, and actions

| Table | Definition |
|---|---|
| `profile` | `id TEXT PK`, `body_json TEXT NOT NULL`, `version INTEGER NOT NULL UNIQUE`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`. Versioned; no hard deletion. |
| `instructions` | `id TEXT PK`, `body TEXT NOT NULL`, `version INTEGER NOT NULL UNIQUE`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`. |
| `constitution` | `id TEXT PK`, `current_version_id TEXT NULL FK → constitution_versions.id`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`. Pointer initially null to avoid insert cycle. |
| `constitution_versions` | `id TEXT PK`, `constitution_id TEXT NOT NULL FK → constitution.id`, `version_number INTEGER NOT NULL`, `body TEXT NOT NULL`, `change_note TEXT NOT NULL`, `created_at TEXT NOT NULL`, `restored_from_version_id TEXT NULL FK → constitution_versions.id`, `UNIQUE(constitution_id, version_number)`. Append-only. |
| `settings` | `key TEXT PK`, `value_json TEXT NOT NULL`, `updated_at TEXT NOT NULL`. Service-controlled mutable settings; audited. |
| `knowledge` | `id TEXT PK`, `title TEXT NOT NULL`, `current_version_id TEXT NULL FK → knowledge_versions.id`, `status TEXT NOT NULL CHECK status IN ('Proposed','Pending approval','Established','Under review','Superseded','Archived')`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`, `archived_at TEXT NULL`. Pointer updated only by Library service; same-parent trigger required. |
| `knowledge_versions` | `id TEXT PK`, `knowledge_id TEXT NOT NULL FK → knowledge.id`, `version_number INTEGER NOT NULL`, `content_ref TEXT NULL`, `content_text TEXT NULL`, `content_hash TEXT NOT NULL`, `format TEXT NOT NULL`, `change_summary TEXT NOT NULL`, `created_at TEXT NOT NULL`, `supersedes_version_id TEXT NULL`, `change_event_id TEXT NOT NULL`, `UNIQUE(knowledge_id, version_number)`, `UNIQUE(id,knowledge_id)`, CHECK exactly one of `content_ref`/`content_text` is supplied, `FOREIGN KEY(change_event_id,knowledge_id) REFERENCES library_change_events(id,knowledge_id)`, `FOREIGN KEY(supersedes_version_id,knowledge_id) REFERENCES knowledge_versions(id,knowledge_id)`. Immutable. |
| `knowledge_approvals` | `id TEXT PK`, `knowledge_id TEXT NOT NULL FK → knowledge.id`, `knowledge_version_id TEXT NOT NULL`, `decision TEXT NOT NULL CHECK decision IN ('approved','rejected','changes-requested','archived','restored')`, `actor TEXT NOT NULL`, `owner_note TEXT NULL`, `decided_at TEXT NOT NULL`, `action_type TEXT NOT NULL CHECK action_type IN ('create','upload','edit','replace','archive','restore')`, `change_event_id TEXT NOT NULL`, `FOREIGN KEY(knowledge_version_id,knowledge_id) REFERENCES knowledge_versions(id,knowledge_id)`, `FOREIGN KEY(change_event_id,knowledge_id) REFERENCES library_change_events(id,knowledge_id)`. One owner action record per committed action; not a separate proposal queue. Permanent purge is not in the baseline action vocabulary while its exposure and retention semantics remain undecided. |
| `library_change_events` | `id TEXT PK`, `knowledge_id TEXT NOT NULL FK → knowledge.id`, `action TEXT NOT NULL CHECK action IN ('create','upload','edit','replace','archive','restore')`, `owner_action_ref TEXT NOT NULL`, `client_action_id TEXT NOT NULL UNIQUE`, `request_id TEXT NOT NULL UNIQUE`, `request_fingerprint TEXT NOT NULL`, `result_json TEXT NOT NULL`, `created_at TEXT NOT NULL`, `compile_status TEXT NOT NULL CHECK compile_status IN ('not-required','pending','succeeded','failed')`, `compiler_run_id TEXT NULL FK → compiler_runs.id`, `failure_reason TEXT NULL`, `UNIQUE(id,knowledge_id)`. Created after parent knowledge row; no FK cycle. Every committed Library mutation has an idempotency key and replayable result. |
| `knowledge_categories` | `id TEXT PK`, `name TEXT NOT NULL UNIQUE`, `description TEXT NULL`. |
| `knowledge_entry_categories` | `knowledge_id TEXT NOT NULL FK → knowledge.id`, `category_id TEXT NOT NULL FK → knowledge_categories.id`, `PRIMARY KEY(knowledge_id,category_id)`. |
| `knowledge_tags` | `id TEXT PK`, `name TEXT NOT NULL UNIQUE`. |
| `knowledge_entry_tags` | `knowledge_id TEXT NOT NULL FK → knowledge.id`, `tag_id TEXT NOT NULL FK → knowledge_tags.id`, `PRIMARY KEY(knowledge_id,tag_id)`. |
| `library_folders` | `id TEXT PK`, `name TEXT NOT NULL`, `parent_folder_id TEXT NULL FK → library_folders.id`, `description TEXT NULL`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`, `archived_at TEXT NULL`. |
| `knowledge_folder_memberships` | `knowledge_id TEXT NOT NULL FK → knowledge.id`, `folder_id TEXT NOT NULL FK → library_folders.id`, `created_at TEXT NOT NULL`, `PRIMARY KEY(knowledge_id,folder_id)`. |
| `knowledge_sources` | `id TEXT PK`, `knowledge_version_id TEXT NOT NULL FK → knowledge_versions.id`, `source_intake_id TEXT NOT NULL FK → source_intake_records.id`, `source_ref TEXT NOT NULL`, `relationship TEXT NOT NULL`, `created_at TEXT NOT NULL`. |
| `library_change_event_versions` | `event_id TEXT NOT NULL`, `knowledge_id TEXT NOT NULL`, `knowledge_version_id TEXT NOT NULL`, `relationship TEXT NOT NULL`, `PRIMARY KEY(event_id,knowledge_version_id)`, `FOREIGN KEY(event_id,knowledge_id) REFERENCES library_change_events(id,knowledge_id)`, `FOREIGN KEY(knowledge_version_id,knowledge_id) REFERENCES knowledge_versions(id,knowledge_id)`. Links event after version creation and enforces same-knowledge ownership without a circular required insert. |

**Library transaction order (authoritative):** stage the immutable source blob and verify its hash before opening the SQLite transaction when content is uploaded. Then `BEGIN IMMEDIATE`; look up the supplied/generated `client_action_id` and `request_id` before any Library mutation. If either key exists with the same fingerprint, return the persisted result with `idempotent_replay=true` and commit no new side effects; if a key exists with a different fingerprint, return `IdempotencyConflict` and commit no mutation. For a new action, create or locate the `knowledge` parent with a null current pointer if new; preallocate all response IDs; insert the `library_change_events` row referencing that parent, including keys, fingerprint, and a complete replayable `result_json`; for create/upload/edit/replace insert a new `knowledge_versions` row referencing the event, while archive/restore use the existing current version and create no content version; insert the owner-action `knowledge_approvals` row for the resulting or affected version; insert `library_change_event_versions` linking event to that version; validate parent/version ownership, content hash, and staged/published snapshot; atomically publish a blob by same-volume rename and flush its containing directory when content changed; update the current version pointer only for a new content version and update Library status; write the audit event; commit. Archive/restore require an existing current version under this record model. On failure before commit, roll back database records and leave any already-published but unreferenced blob for separately audited cleanup. A committed database version must never reference a missing or unverified blob. This order is the sole Library transaction definition; Section 17.1 refers here.

Orphan cleanup is a separate audited maintenance action. Before deleting an unreferenced blob, verify that no live or retained record points to it. Record `audit_log.action='orphan_blob_cleanup'` and include blob reference, hash, cleanup reason/time, and the query/backup check used to establish that it is unreferenced. Never perform orphan cleanup as part of rollback.

**Library idempotency invariant (owner decision):** `client_action_id` is mandatory in every committed create, upload, edit/replace, archive, or restore event. A client may submit a UUID; if absent, the Library service creates one before executing and returns it in the response. `request_id` is also persisted uniquely. If a response is lost before the generated action ID is received, retrying with the same `request_id` retrieves the prior result; once received, future retries use the returned `client_action_id`. The canonical request fingerprint covers operation, target, expected version/status, content hash, and semantic inputs (excluding transport-only fields). Under the same `BEGIN IMMEDIATE` transaction, a repeated action ID or request ID with the same fingerprint returns the stored `result_json` and `idempotent_replay=true` without repeating side effects. Reuse with a different fingerprint returns `IdempotencyConflict`; it never mutates the existing result. A key cannot be absent when a mutation commits.

### 13.2 Intellectual Model and Compiler

| Table | Definition |
|---|---|
| `intellectual_concepts` | `id TEXT PK`, `canonical_label TEXT NOT NULL`, `definition TEXT NOT NULL`, `aliases_json TEXT NOT NULL DEFAULT '[]'`, `identity_status TEXT NOT NULL CHECK IN ('active','retired','pending')`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. |
| `intellectual_claims` | `id TEXT PK`, `proposition TEXT NOT NULL`, `claim_type TEXT NOT NULL CHECK IN ('verified_fact','attributed_claim','logical_deduction','interpretation','hypothesis','uncertainty')`, `confidence_status TEXT NOT NULL`, `identity_status TEXT NOT NULL CHECK IN ('active','retired','pending')`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. |
| `intellectual_arguments` | `id TEXT PK`, `scope TEXT NOT NULL`, `assumptions_json TEXT NOT NULL DEFAULT '[]'`, `identity_status TEXT NOT NULL CHECK IN ('active','retired','pending')`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. |
| `intellectual_evidence` | `id TEXT PK`, `evidence_type TEXT NOT NULL CHECK IN ('testimony','measurement','inference','official_record')`, `source_ref TEXT NOT NULL`, `publication_date TEXT NULL`, `methodology_notes TEXT NULL`, `corroboration_status TEXT NOT NULL`, `evaluation_notes TEXT NOT NULL`, `identity_status TEXT NOT NULL CHECK IN ('active','retired','pending')`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. |
| `intellectual_objections` | `id TEXT PK`, `objection_text TEXT NOT NULL`, `challenge_type TEXT NOT NULL`, `status TEXT NOT NULL CHECK IN ('examined','new','unresolved')`, `identity_status TEXT NOT NULL CHECK IN ('active','retired','pending')`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. |
| `intellectual_relationships` | `id TEXT PK`, `source_node_type TEXT NOT NULL`, `source_node_id TEXT NOT NULL`, `target_node_type TEXT NOT NULL`, `target_node_id TEXT NOT NULL`, `relationship_type TEXT NOT NULL CHECK IN ('supports','depends_on','contradicts','qualifies','supersedes')`, `strength REAL NULL CHECK strength IS NULL OR (strength>=0 AND strength<=1)`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. Node refs validated in repository. |
| `argument_premises` | `argument_id TEXT NOT NULL FK → intellectual_arguments.id`, `claim_id TEXT NOT NULL FK → intellectual_claims.id`, `premise_order INTEGER NOT NULL CHECK premise_order>=0`, `role TEXT NOT NULL`, `PRIMARY KEY(argument_id,claim_id)`, `UNIQUE(argument_id,premise_order)`. |
| `argument_inference_steps` | `id TEXT PK`, `argument_id TEXT NOT NULL FK → intellectual_arguments.id`, `step_order INTEGER NOT NULL CHECK step_order>=0`, `inference_type TEXT NOT NULL`, `description TEXT NOT NULL`, `conclusion_claim_id TEXT NOT NULL FK → intellectual_claims.id`, `UNIQUE(argument_id,step_order)`. |
| `argument_evidence` | `argument_id TEXT NOT NULL FK → intellectual_arguments.id`, `evidence_id TEXT NOT NULL FK → intellectual_evidence.id`, `relationship TEXT NOT NULL`, `provenance_ref TEXT NOT NULL`, `source_span_json TEXT NULL`, `created_at TEXT NOT NULL`, `PRIMARY KEY(argument_id,evidence_id,relationship)`. Explicit many-to-many; evidence retrievable for defence. |
| `argument_objections` | `argument_id TEXT NOT NULL FK → intellectual_arguments.id`, `objection_id TEXT NOT NULL FK → intellectual_objections.id`, `response_text TEXT NULL`, `response_argument_id TEXT NULL FK → intellectual_arguments.id`, `status TEXT NOT NULL`, `PRIMARY KEY(argument_id,objection_id)`. |
| `node_versions` | `id TEXT PK`, `node_type TEXT NOT NULL`, `node_id TEXT NOT NULL`, `version_number INTEGER NOT NULL`, `payload_json TEXT NOT NULL`, `source_snapshot_id TEXT NULL FK → source_intake_records.id`, `created_at TEXT NOT NULL`, `change_reason TEXT NOT NULL`, `UNIQUE(node_type,node_id,version_number)`, `UNIQUE(id,node_type,node_id)`. Append-only. |
| `node_sources` | `node_type TEXT NOT NULL`, `node_id TEXT NOT NULL`, `knowledge_version_id TEXT NOT NULL FK → knowledge_versions.id`, `source_location TEXT NOT NULL`, `source_span_json TEXT NULL`, `created_at TEXT NOT NULL`, `PRIMARY KEY(node_type,node_id,knowledge_version_id,source_location)`. |
| `compiler_runs` | `id TEXT PK`, `knowledge_version_id TEXT NOT NULL FK → knowledge_versions.id`, `compiler_version TEXT NOT NULL`, `run_status TEXT NOT NULL CHECK IN ('queued','running','validated','failed','superseded')`, `started_at TEXT NOT NULL`, `completed_at TEXT NULL`, `summary_json TEXT NULL`, `failure_reason TEXT NULL`. |
| `compiler_run_documents` | `compiler_run_id TEXT NOT NULL FK → compiler_runs.id`, `knowledge_id TEXT NOT NULL`, `knowledge_version_id TEXT NOT NULL`, `change_event_id TEXT NULL`, `processing_role TEXT NOT NULL CHECK IN ('changed','dependent')`, `status TEXT NOT NULL`, `PRIMARY KEY(compiler_run_id,knowledge_version_id)`, `FOREIGN KEY(knowledge_version_id,knowledge_id) REFERENCES knowledge_versions(id,knowledge_id)`, `FOREIGN KEY(change_event_id,knowledge_id) REFERENCES library_change_events(id,knowledge_id)`. A nullable event is allowed for a dependent document; if present it must be for the same knowledge item. |
| `compiler_proposals` | `id TEXT PK`, `compiler_run_id TEXT NOT NULL FK → compiler_runs.id`, `node_type TEXT NOT NULL`, `candidate_payload_json TEXT NOT NULL`, `proposal_type TEXT NOT NULL CHECK IN ('new','revision','retirement','split','merge')`, `review_status TEXT NOT NULL CHECK IN ('pending','approved','rejected','changes-requested')`, `review_note TEXT NULL`, `created_at TEXT NOT NULL`, `reviewed_at TEXT NULL`. |
| `identity_matches` | `id TEXT PK`, `compiler_proposal_id TEXT NOT NULL FK → compiler_proposals.id`, `candidate_node_type TEXT NULL`, `candidate_node_id TEXT NULL`, `proposed_node_type TEXT NOT NULL`, `proposed_node_ref TEXT NOT NULL`, `matching_evidence_json TEXT NOT NULL`, `criteria_json TEXT NOT NULL`, `confidence REAL NOT NULL CHECK confidence>=0 AND confidence<=1`, `source_refs_json TEXT NOT NULL`, `proposed_action TEXT NOT NULL CHECK IN ('new','revision','split','merge','retirement')`, `owner_decision TEXT NULL CHECK owner_decision IS NULL OR owner_decision IN ('approved','rejected','no-match')`, `owner_note TEXT NULL`, `created_at TEXT NOT NULL`, `decided_at TEXT NULL`, `resolution_group_id TEXT NULL`. Candidate node reference validated against its declared table before acceptance. |
| `node_identity_links` | `id TEXT PK`, `from_node_type TEXT NOT NULL`, `from_node_id TEXT NOT NULL`, `to_node_type TEXT NOT NULL`, `to_node_id TEXT NOT NULL`, `link_type TEXT NOT NULL CHECK IN ('split_into','merged_into','derived_from','replaced_by')`, `approval_ref TEXT NOT NULL FK → identity_matches.id`, `created_at TEXT NOT NULL`. Both typed refs validated before transaction commit; referenced identity match must be approved and authorize the exact proposal and lineage. |
| `model_versions` | `id TEXT PK`, `version_number INTEGER NOT NULL UNIQUE`, `status TEXT NOT NULL CHECK IN ('pending','validated','active','retired')`, `manifest_json TEXT NULL`, `manifest_hash TEXT NULL`, `proposal_membership_hash TEXT NULL`, `proposal_membership_frozen_at TEXT NULL`, `created_at TEXT NOT NULL`, `activated_at TEXT NULL`, `compiler_run_id TEXT NOT NULL FK → compiler_runs.id`, `validation_json TEXT NOT NULL`, `UNIQUE(id,manifest_hash)`, `UNIQUE(id,manifest_hash,proposal_membership_hash)`. A pending candidate may have no finalized manifest/hash until its proposal membership is frozen. The canonical manifest includes the exact proposal IDs and payload hashes, node-version/relationship snapshots, and representation/schema version; manifest/hash are finalized only after membership freeze and before validation. |
| `model_version_nodes` | `model_version_id TEXT NOT NULL FK → model_versions.id`, `node_type TEXT NOT NULL`, `node_id TEXT NOT NULL`, `node_version_id TEXT NOT NULL`, `PRIMARY KEY(model_version_id,node_type,node_id)`, `FOREIGN KEY(node_version_id,node_type,node_id) REFERENCES node_versions(id,node_type,node_id)`. Composite FK prevents a node version from being paired with a different typed node; rows and manifest are immutable once validated. |
| `model_version_proposals` | `model_version_id TEXT NOT NULL FK → model_versions.id`, `compiler_proposal_id TEXT NOT NULL FK → compiler_proposals.id`, `PRIMARY KEY(model_version_id,compiler_proposal_id)`. Rows explicitly identify every proposal included in a candidate. Membership is frozen as an exact set before manifest construction/hashing; canonical sorted proposal IDs plus hashes of immutable `candidate_payload_json` are summarized by `model_versions.proposal_membership_hash` and included in the manifest. Membership rows cannot change after freeze. |
| `model_validation_runs` | `id TEXT PK`, `model_version_id TEXT NOT NULL`, `manifest_hash TEXT NOT NULL`, `proposal_membership_hash TEXT NOT NULL`, `validator_version TEXT NOT NULL`, `result TEXT NOT NULL CHECK IN ('passed','failed')`, `report_json TEXT NOT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(id,model_version_id,manifest_hash,proposal_membership_hash)`, `FOREIGN KEY(model_version_id,manifest_hash,proposal_membership_hash) REFERENCES model_versions(id,manifest_hash,proposal_membership_hash)`. Append-only; validator recomputes exact membership/hash and verifies required proposal approvals; a passing result is required for approval. |
| `model_version_reviews` | `id TEXT PK`, `model_version_id TEXT NOT NULL`, `manifest_hash TEXT NOT NULL`, `proposal_membership_hash TEXT NOT NULL`, `validation_run_id TEXT NOT NULL`, `decision TEXT NOT NULL CHECK IN ('approved','rejected')`, `owner_actor_id TEXT NOT NULL`, `owner_note TEXT NOT NULL`, `decided_at TEXT NOT NULL`, `UNIQUE(model_version_id)`, `FOREIGN KEY(model_version_id,manifest_hash,proposal_membership_hash) REFERENCES model_versions(id,manifest_hash,proposal_membership_hash)`, `FOREIGN KEY(validation_run_id,model_version_id,manifest_hash,proposal_membership_hash) REFERENCES model_validation_runs(id,model_version_id,manifest_hash,proposal_membership_hash)`. One terminal owner review is tied to the exact immutable representation, exact frozen proposal membership and its validation. |

### 13.3 Identity matching and activation workflow

Compiler proposes a match and records candidates, criteria, confidence, provenance, and evidence. The repository verifies candidate IDs against the node table named by `candidate_node_type` inside the same serialized write transaction. Missing or mismatched candidates are rejected as invalid, not silently treated as new.

Owner approves/rejects identity-changing operations. A new identity gets a UUID. A revision retains an ID only when logical identity is continuous. Split/merge creates new UUIDs, preserves old nodes and relationships, and records lineage. Rejected proposals remain historical. Model-representation review is a separate approval from identity-match decisions: every proposal included in a candidate must have the required owner disposition, and activation approval must identify the exact immutable candidate manifest and a passing validation run. An identity-match approval alone is not model-version approval.

### 13.4 Model activation and approval

Build a pending `model_versions` candidate, node/relationship snapshots, and the exact included proposal set in `model_version_proposals`. Freeze that set first: under `BEGIN IMMEDIATE`, verify the candidate is pending and unfrozen, verify each proposal exists, insert the complete mapping, compute a canonical membership hash from sorted proposal IDs and hashes of immutable `candidate_payload_json`, record the hash and freeze timestamp, and append an audit event identifying candidate, member IDs/hash, actor and request. Only after this committed freeze may the canonical manifest be constructed; it must contain the same proposal IDs, payload hashes and membership hash plus exact node-version and relationship snapshots and representation/schema version. Compute `manifest_hash` over those canonical bytes. Validate that manifest membership equals the frozen mapping, recompute both hashes, verify every included proposal has the existing required owner approval, and append a `model_validation_runs` row carrying exact membership and manifest hashes. This candidate validation checks structural integrity, reference consistency, schema validity, and proposal disposition; it is distinct from the corpus-based accuracy evaluation in Section 22. Whether accuracy thresholds gate activation or Library expansion remains the owner decision in Section 26.3. A failed validation cannot be approved. The owner then approves or rejects that exact model-version/hash after inspecting the representation. Append the terminal result to `model_version_reviews`; rejection leaves the current model active and creates no activation authority.

The single normative activation transaction is: `BEGIN IMMEDIATE`; (1) verify candidate status is `validated` and proposal membership is frozen; (2) recompute the exact `model_version_proposals` set/hash and verify it equals the manifest's proposal set/hash; (3) verify owner approval is `approved` for this exact candidate version, manifest hash and proposal-membership hash; (4) verify the referenced validation run is `passed` for this candidate and both exact hashes, the review references that exact run/hash, and every mapped proposal retains the existing required owner approval; (5) compare `expected_active_version_id` to the current active version to detect concurrent changes; verify candidate nodes, versions, sources and relationships; (6) retire the previous active version; (7) activate the approved candidate; (8) append audit with actor, action, model ID, manifest hash, validation ID, review ID and request ID; (9) commit. The immediate unique index requires retiring the prior row before activating the candidate. Any mismatch or failed write rolls back the transaction and restores the prior active model. No intermediate state is externally visible. No other service may update `model_versions.status` or an active pointer. Section 20.3 repeats this exact sequence.

`BEFORE UPDATE OF status` trigger rejects transition to `active` unless the matching approved review and passing validation exist for `NEW.id`, `NEW.manifest_hash`, and `NEW.proposal_membership_hash`. Triggers reject any insert/update/delete of `model_version_proposals` after `proposal_membership_frozen_at` is set, and reject changes to the frozen membership hash or finalized manifest/hash; validation and review history remain immutable. A partial unique index permits at most one active model. The service transaction additionally verifies that an already active model is replaced atomically; no committed state may expose an invalid candidate or silently discard the prior valid model. No circular FK is required: the model version is inserted first, validation references it, owner review references both, then activation checks that review.

### 13.4.1 Frozen candidate-proposal membership

`model_version_proposals` is the authoritative persisted membership relation for each candidate; the manifest is its immutable, hash-bound representation. The membership hash is computed from the canonical sorted proposal IDs and hashes of immutable proposal payloads; an empty set is explicitly hashed. Freezing records the exact set and blocks later changes. The manifest must reproduce that set/hash. Candidate validation records the same membership and manifest hashes. Model review and activation are bound through composite foreign keys to the exact same candidate membership.

The Model service validates every included proposal’s existing owner-approval state before freezing and again during candidate validation and activation; payload hashes are recomputed at each boundary so proposal content cannot drift from the frozen candidate. This operation does not create or infer owner approval. Any missing, changed, unapproved or mismatching member aborts validation/activation; the current active model remains unchanged.

The freeze operation owns one `BEGIN IMMEDIATE` transaction for membership rows, membership hash/frozen timestamp and its audit event. Manifest finalization and hashing occur only after the freeze commits. No validation or activation path accepts an unfrozen candidate.

### 13.5 Repository-level polymorphic-reference validation

SQLite cannot enforce foreign keys on `(node_type,node_id)` or generic record/version references. Before insert/update, each repository:

1. Maps the declared type to an allowlisted table and key/version columns.
2. Queries for the exact entity and version using a parameterized statement.
3. Rejects unknown type, missing entity, mismatched version, or retired entity where prohibited.
4. Performs insert and reference validation within one write transaction.
5. Uses serialized SQLite write access and foreign-key checks before commit.

This applies to `intellectual_relationships`, `node_sources`, `conversation_topic_node_links`, `identity_matches`, `node_identity_links`, conflict references, embeddings, and generic audit entity refs. Integrity scans detect orphan references; they are reported, not silently repaired.

### 13.6 Compiler evaluation records

These records support the reproducible protocol in Section 22. They evaluate extraction and representation fidelity only; they do not approve Library material, positions, or model activation.

| Table | Definition |
|---|---|
| `compiler_eval_corpora` | `id TEXT PK`, `name TEXT NOT NULL`, `corpus_version INTEGER NOT NULL`, `selection_manifest_json TEXT NOT NULL`, `corpus_hash TEXT NOT NULL`, `created_at TEXT NOT NULL`, `owner_note TEXT NULL`, `UNIQUE(name,corpus_version)`, `UNIQUE(id,corpus_version,corpus_hash)`. Immutable after use by an evaluation run. The composite key identifies one exact corpus representation. |
| `compiler_eval_threshold_configs` | `id TEXT PK`, `version_number INTEGER NOT NULL`, `thresholds_json TEXT NOT NULL` (array of `EvaluationThresholdRule`), `config_hash TEXT NOT NULL`, `owner_actor_id TEXT NOT NULL`, `created_at TEXT NOT NULL`, `owner_note TEXT NOT NULL`, `UNIQUE(version_number)`, `UNIQUE(config_hash)`, `UNIQUE(id,config_hash)`. Only owner writes; immutable. Metric keys must be from the protocol in Section 22; values must be numeric 0..1 and explicitly supplied by the owner. |
| `compiler_eval_annotation_sets` | `id TEXT PK`, `corpus_id TEXT NOT NULL`, `corpus_version INTEGER NOT NULL`, `corpus_hash TEXT NOT NULL`, `annotation_version INTEGER NOT NULL`, `annotation_hash TEXT NULL`, `state TEXT NOT NULL CHECK IN ('building','sealed')`, `created_at TEXT NOT NULL`, `owner_actor_id TEXT NOT NULL`, `owner_note TEXT NOT NULL`, `UNIQUE(corpus_id,corpus_version,annotation_version)`, `UNIQUE(id,corpus_id,corpus_version,annotation_version)`, `UNIQUE(id,corpus_id,corpus_version,annotation_version,annotation_hash)`, CHECK `(state='building' AND annotation_hash IS NULL) OR (state='sealed' AND annotation_hash IS NOT NULL)`, `FOREIGN KEY(corpus_id,corpus_version,corpus_hash) REFERENCES compiler_eval_corpora(id,corpus_version,corpus_hash)`. Each snapshot is built transactionally and then sealed; its hash covers all included instances, source spans, splits, labels, confidence and adjudication state. Runs can reference only sealed snapshots. |
| `compiler_eval_instances` | `id TEXT PK`, `corpus_id TEXT NOT NULL`, `corpus_version INTEGER NOT NULL`, `annotation_set_id TEXT NOT NULL`, `annotation_version INTEGER NOT NULL`, `source_ref_json TEXT NOT NULL`, `source_span_json TEXT NOT NULL`, `split TEXT NOT NULL CHECK IN ('development','held_out')`, `expected_annotation_json TEXT NOT NULL`, `owner_confidence TEXT NOT NULL`, `owner_note TEXT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(id,corpus_id,corpus_version,annotation_set_id,annotation_version,split)`, `FOREIGN KEY(annotation_set_id,corpus_id,corpus_version,annotation_version) REFERENCES compiler_eval_annotation_sets(id,corpus_id,corpus_version,annotation_version)`. Immutable; held-out annotation is inaccessible to compiler tuning. The proposed owner-confidence values remain subject to Section 20.6 confirmation and are not CHECK-enforced. A changed label creates a new annotation set and corresponding immutable instance rows. |
| `compiler_eval_runs` | `id TEXT PK`, `corpus_id TEXT NOT NULL`, `corpus_version INTEGER NOT NULL`, `corpus_hash TEXT NOT NULL`, `annotation_set_id TEXT NOT NULL`, `annotation_version INTEGER NOT NULL`, `annotation_hash TEXT NOT NULL`, `selected_split TEXT NOT NULL CHECK IN ('development','held_out','both')`, `compiler_version TEXT NOT NULL`, `representation_schema_version TEXT NOT NULL`, `protocol_version TEXT NOT NULL`, `candidate_model_version_id TEXT NOT NULL`, `candidate_manifest_hash TEXT NOT NULL`, `threshold_config_id TEXT NULL`, `threshold_config_hash TEXT NULL`, `results_manifest_hash TEXT NULL`, `aggregation_engine_version TEXT NULL`, `status TEXT NOT NULL CHECK IN ('running','completed','failed')`, `started_at TEXT NOT NULL`, `completed_at TEXT NULL`, `run_config_json TEXT NOT NULL`, `failure_reason TEXT NULL`, `UNIQUE(id,candidate_model_version_id,candidate_manifest_hash)`, `UNIQUE(id,corpus_id,corpus_version)`, `UNIQUE(id,corpus_id,corpus_version,annotation_set_id,annotation_version)`, `UNIQUE(id,corpus_id,corpus_version,annotation_set_id,annotation_version,threshold_config_id,threshold_config_hash,results_manifest_hash)`, `FOREIGN KEY(corpus_id,corpus_version,corpus_hash) REFERENCES compiler_eval_corpora(id,corpus_version,corpus_hash)`, `FOREIGN KEY(annotation_set_id,corpus_id,corpus_version,annotation_version,annotation_hash) REFERENCES compiler_eval_annotation_sets(id,corpus_id,corpus_version,annotation_version,annotation_hash)`, `FOREIGN KEY(candidate_model_version_id,candidate_manifest_hash) REFERENCES model_versions(id,manifest_hash)`, `FOREIGN KEY(threshold_config_id,threshold_config_hash) REFERENCES compiler_eval_threshold_configs(id,config_hash)`, CHECK threshold ID/hash are either both NULL or both supplied. If absent, run is descriptive only and cannot report threshold pass/fail. |
| `compiler_eval_instance_results` | `evaluation_run_id TEXT NOT NULL`, `instance_id TEXT NOT NULL`, `corpus_id TEXT NOT NULL`, `corpus_version INTEGER NOT NULL`, `annotation_set_id TEXT NOT NULL`, `annotation_version INTEGER NOT NULL`, `split TEXT NOT NULL CHECK IN ('development','held_out')`, `claim_true_positive INTEGER NOT NULL CHECK(claim_true_positive>=0)`, `claim_false_positive INTEGER NOT NULL CHECK(claim_false_positive>=0)`, `claim_false_negative INTEGER NOT NULL CHECK(claim_false_negative>=0)`, `argument_steps_total INTEGER NOT NULL CHECK(argument_steps_total>=0)`, `argument_steps_correct INTEGER NOT NULL CHECK(argument_steps_correct>=0 AND argument_steps_correct<=argument_steps_total)`, `objection_targets_total INTEGER NOT NULL CHECK(objection_targets_total>=0)`, `objection_targets_correct INTEGER NOT NULL CHECK(objection_targets_correct>=0 AND objection_targets_correct<=objection_targets_total)`, `relationship_true_positive INTEGER NOT NULL CHECK(relationship_true_positive>=0)`, `relationship_false_positive INTEGER NOT NULL CHECK(relationship_false_positive>=0)`, `relationship_false_negative INTEGER NOT NULL CHECK(relationship_false_negative>=0)`, `instance_notes TEXT NULL`, `PRIMARY KEY(evaluation_run_id,instance_id)`, `FOREIGN KEY(evaluation_run_id,corpus_id,corpus_version,annotation_set_id,annotation_version) REFERENCES compiler_eval_runs(id,corpus_id,corpus_version,annotation_set_id,annotation_version)`, `FOREIGN KEY(instance_id,corpus_id,corpus_version,annotation_set_id,annotation_version,split) REFERENCES compiler_eval_instances(id,corpus_id,corpus_version,annotation_set_id,annotation_version,split)`. These composite FKs prevent evaluating an instance from another corpus version, annotation snapshot, or split. |
| `compiler_eval_aggregates` | `evaluation_run_id TEXT NOT NULL`, `corpus_id TEXT NOT NULL`, `corpus_version INTEGER NOT NULL`, `annotation_set_id TEXT NOT NULL`, `annotation_version INTEGER NOT NULL`, `split TEXT NOT NULL CHECK IN ('development','held_out')`, `metric TEXT NOT NULL CHECK IN ('claim_precision','claim_recall','claim_f1','argument_structure_accuracy','objection_target_accuracy','relationship_precision','relationship_recall')`, `aggregation TEXT NOT NULL CHECK IN ('micro','macro')`, `numerator REAL NOT NULL`, `denominator REAL NOT NULL CHECK denominator>=0`, `value REAL NULL CHECK value IS NULL OR value BETWEEN 0 AND 1`, `sample_count INTEGER NOT NULL CHECK sample_count>=0`, `result_set_hash TEXT NOT NULL`, `aggregation_engine_version TEXT NOT NULL`, `PRIMARY KEY(evaluation_run_id,split,metric,aggregation)`, `FOREIGN KEY(evaluation_run_id,corpus_id,corpus_version,annotation_set_id,annotation_version) REFERENCES compiler_eval_runs(id,corpus_id,corpus_version,annotation_set_id,annotation_version)`. `result_set_hash` identifies the canonical sorted input result set used for this aggregate. |
| `compiler_eval_threshold_decisions` | `id TEXT PK`, `evaluation_run_id TEXT NOT NULL UNIQUE`, `corpus_id TEXT NOT NULL`, `corpus_version INTEGER NOT NULL`, `annotation_set_id TEXT NOT NULL`, `annotation_version INTEGER NOT NULL`, `threshold_config_id TEXT NOT NULL`, `threshold_config_hash TEXT NOT NULL`, `result TEXT NOT NULL CHECK IN ('pass','fail','not_evaluated')`, `results_manifest_hash TEXT NOT NULL`, `rule_results_json TEXT NOT NULL`, `recorded_at TEXT NOT NULL`, `FOREIGN KEY(evaluation_run_id,corpus_id,corpus_version,annotation_set_id,annotation_version,threshold_config_id,threshold_config_hash,results_manifest_hash) REFERENCES compiler_eval_runs(id,corpus_id,corpus_version,annotation_set_id,annotation_version,threshold_config_id,threshold_config_hash,results_manifest_hash)`, `FOREIGN KEY(threshold_config_id,threshold_config_hash) REFERENCES compiler_eval_threshold_configs(id,config_hash)`. `not_evaluated` means one or more configured rules lack a defensible score; it is never reported as pass. No decision row exists when a run has no threshold configuration. |

Evaluation tables and annotations are append-only once used; a changed annotation creates a new immutable `compiler_eval_annotation_sets` row and corresponding immutable instance snapshot. Each run stores exact corpus ID/version/hash, annotation-set ID/version/hash, and selected split. Composite foreign keys enforce every result's membership in the run's exact corpus version and annotation snapshot and its instance's actual split; triggers reject a result or aggregate whose split is excluded by `selected_split`. Since `source_ref_json` and `source_span_json` are structured values rather than normalized FK columns, the evaluation repository must verify before insert that every instance source/version and locator occurs in the immutable corpus selection manifest; this is transaction-level validation, not a database FK. A trigger also rejects completion if a selected instance lacks a result, required aggregate rows are missing, or a threshold-configured run lacks its matching threshold-decision row. SQLite enforces membership and references, but it does not by itself prove aggregate arithmetic: the evaluation repository computes aggregates from the run's per-instance rows inside the same completion transaction, canonicalizes and hashes the exact ordered complete result set into `results_manifest_hash`, records the aggregation-engine version, recomputes each metric, and compares stored values before commit. Per-aggregate `result_set_hash` identifies the exact contributing result subset. The aggregate rows, result-manifest hash, engine version, and any threshold decision are finalized while the run remains `running`; `completed_at` is set before the final status update. Finally, status changes to `completed`; triggers check complete instance coverage, required aggregate coverage, and the required exact decision row. These writes commit atomically; any mismatch rolls back. If no threshold configuration is attached, the run has no threshold-decision row and cannot report pass/fail. A configured run may record `not_evaluated` when rules cannot be scored defensibly; it must never convert that state to pass. Threshold values remain owner-controlled.

**Annotation-set sealing transaction.** Corpus registration creates an empty annotation-set row in `building` state, computes its canonical empty-manifest hash, then seals it. Each later annotation change creates a new annotation-set row as `building`, copies forward the prior complete instance snapshot, applies the requested annotation change, computes the canonical hash over the full new set, then performs the single permitted `building→sealed` update, all within one `BEGIN IMMEDIATE` transaction. The service verifies the computed hash against the rows before sealing; SQLite enforces that only building sets accept instance inserts, only the single seal transition is permitted, and runs reference only sealed sets. The new snapshot commits atomically; prior sets and runs remain unchanged. A hashing mismatch rolls back the entire operation. Hash calculation is repository work because SQLite does not provide a portable cryptographic hash constraint.

The following trigger predicates are required database-level guards (column names follow the tables above):

```sql
CREATE TRIGGER compiler_eval_result_split_guard
BEFORE INSERT ON compiler_eval_instance_results
FOR EACH ROW WHEN NOT EXISTS (
  SELECT 1 FROM compiler_eval_runs r
  WHERE r.id = NEW.evaluation_run_id
    AND r.status = 'running'
    AND (r.selected_split = 'both' OR r.selected_split = NEW.split)
)
BEGIN SELECT RAISE(ABORT, 'result split is outside the evaluation run'); END;

CREATE TRIGGER compiler_eval_aggregate_split_guard
BEFORE INSERT ON compiler_eval_aggregates
FOR EACH ROW WHEN NOT EXISTS (
  SELECT 1 FROM compiler_eval_runs r
  WHERE r.id = NEW.evaluation_run_id
    AND r.status = 'running'
    AND r.corpus_id = NEW.corpus_id
    AND r.corpus_version = NEW.corpus_version
    AND r.annotation_set_id = NEW.annotation_set_id
    AND r.annotation_version = NEW.annotation_version
    AND (r.selected_split = 'both' OR r.selected_split = NEW.split)
)
BEGIN SELECT RAISE(ABORT, 'aggregate split is outside the evaluation run'); END;

CREATE TRIGGER compiler_eval_run_completion_guard
BEFORE UPDATE OF status ON compiler_eval_runs
FOR EACH ROW WHEN NEW.status = 'completed' AND (
  NEW.results_manifest_hash IS NULL OR NEW.aggregation_engine_version IS NULL
  OR NOT EXISTS (
    SELECT 1 FROM compiler_eval_instances i
    WHERE i.corpus_id = NEW.corpus_id
      AND i.corpus_version = NEW.corpus_version
      AND i.annotation_set_id = NEW.annotation_set_id
      AND (NEW.selected_split = 'both' OR i.split = NEW.selected_split)
  )
  OR EXISTS (
    SELECT 1 FROM compiler_eval_instances i
    WHERE i.corpus_id = NEW.corpus_id
      AND i.corpus_version = NEW.corpus_version
      AND i.annotation_set_id = NEW.annotation_set_id
      AND (NEW.selected_split = 'both' OR i.split = NEW.selected_split)
      AND NOT EXISTS (
        SELECT 1 FROM compiler_eval_instance_results x
        WHERE x.evaluation_run_id = NEW.id AND x.instance_id = i.id
      )
  )
  OR EXISTS (
    SELECT 1
    FROM (SELECT 'development' AS split UNION ALL SELECT 'held_out') s
    CROSS JOIN (SELECT 'claim_precision' AS metric UNION ALL SELECT 'claim_recall' UNION ALL SELECT 'claim_f1' UNION ALL SELECT 'argument_structure_accuracy' UNION ALL SELECT 'objection_target_accuracy' UNION ALL SELECT 'relationship_precision' UNION ALL SELECT 'relationship_recall') m
    CROSS JOIN (SELECT 'micro' AS aggregation UNION ALL SELECT 'macro') a
    WHERE (NEW.selected_split = 'both' OR NEW.selected_split = s.split)
      AND EXISTS (
        SELECT 1 FROM compiler_eval_instances i
        WHERE i.annotation_set_id = NEW.annotation_set_id
          AND i.corpus_id = NEW.corpus_id
          AND i.corpus_version = NEW.corpus_version
          AND i.split = s.split
      )
      AND NOT EXISTS (
        SELECT 1 FROM compiler_eval_aggregates g
        WHERE g.evaluation_run_id = NEW.id
          AND g.split = s.split
          AND g.metric = m.metric
          AND g.aggregation = a.aggregation
      )
  )
  OR (NEW.threshold_config_id IS NOT NULL AND NOT EXISTS (
    SELECT 1 FROM compiler_eval_threshold_decisions d
    WHERE d.evaluation_run_id = NEW.id
      AND d.corpus_id = NEW.corpus_id
      AND d.corpus_version = NEW.corpus_version
      AND d.annotation_set_id = NEW.annotation_set_id
      AND d.annotation_version = NEW.annotation_version
      AND d.threshold_config_id = NEW.threshold_config_id
      AND d.threshold_config_hash = NEW.threshold_config_hash
      AND d.results_manifest_hash = NEW.results_manifest_hash
  ))
)
BEGIN SELECT RAISE(ABORT, 'evaluation run is incomplete or lacks its exact threshold decision'); END;

CREATE TRIGGER compiler_eval_threshold_decision_guard
BEFORE INSERT ON compiler_eval_threshold_decisions
FOR EACH ROW WHEN NOT EXISTS (
  SELECT 1 FROM compiler_eval_runs r
  WHERE r.id = NEW.evaluation_run_id
    AND r.status = 'running'
    AND r.threshold_config_id = NEW.threshold_config_id
    AND r.threshold_config_hash = NEW.threshold_config_hash
    AND r.results_manifest_hash = NEW.results_manifest_hash
)
BEGIN SELECT RAISE(ABORT, 'threshold decision does not match the running evaluation'); END;

CREATE TRIGGER compiler_eval_instance_insert_building_only
BEFORE INSERT ON compiler_eval_instances
FOR EACH ROW WHEN NOT EXISTS (
  SELECT 1 FROM compiler_eval_annotation_sets a
  WHERE a.id = NEW.annotation_set_id
    AND a.corpus_id = NEW.corpus_id
    AND a.corpus_version = NEW.corpus_version
    AND a.annotation_version = NEW.annotation_version
    AND a.state = 'building'
)
BEGIN SELECT RAISE(ABORT, 'instances may be added only while their annotation set is building'); END;

CREATE TRIGGER compiler_eval_annotation_set_insert_building_guard
BEFORE INSERT ON compiler_eval_annotation_sets
FOR EACH ROW WHEN NEW.state <> 'building' OR NEW.annotation_hash IS NOT NULL
BEGIN SELECT RAISE(ABORT, 'annotation sets must be created in building state without a hash'); END;

CREATE TRIGGER compiler_eval_annotation_set_seal_guard
BEFORE UPDATE ON compiler_eval_annotation_sets
FOR EACH ROW WHEN NOT (
  OLD.state = 'building' AND NEW.state = 'sealed'
  AND OLD.annotation_hash IS NULL AND NEW.annotation_hash IS NOT NULL
  AND NEW.id = OLD.id AND NEW.corpus_id = OLD.corpus_id
  AND NEW.corpus_version = OLD.corpus_version AND NEW.corpus_hash = OLD.corpus_hash
  AND NEW.annotation_version = OLD.annotation_version
  AND NEW.created_at = OLD.created_at AND NEW.owner_actor_id = OLD.owner_actor_id
  AND NEW.owner_note = OLD.owner_note
)
BEGIN SELECT RAISE(ABORT, 'annotation set permits only one building-to-sealed transition'); END;

CREATE TRIGGER compiler_eval_annotation_set_no_delete
BEFORE DELETE ON compiler_eval_annotation_sets
BEGIN SELECT RAISE(ABORT, 'annotation sets are retained'); END;

CREATE TRIGGER compiler_eval_run_insert_state_guard
BEFORE INSERT ON compiler_eval_runs
FOR EACH ROW WHEN NEW.status <> 'running' OR NOT EXISTS (
  SELECT 1 FROM compiler_eval_annotation_sets a
  WHERE a.id = NEW.annotation_set_id
    AND a.corpus_id = NEW.corpus_id
    AND a.corpus_version = NEW.corpus_version
    AND a.annotation_version = NEW.annotation_version
    AND a.annotation_hash = NEW.annotation_hash
    AND a.state = 'sealed'
)
BEGIN SELECT RAISE(ABORT, 'run must begin running against an exact sealed annotation set'); END;

CREATE TRIGGER compiler_eval_run_inputs_immutable
BEFORE UPDATE OF corpus_id, corpus_version, corpus_hash, annotation_set_id,
  annotation_version, annotation_hash, selected_split, compiler_version,
  representation_schema_version, protocol_version, candidate_model_version_id,
  candidate_manifest_hash,
  threshold_config_id, threshold_config_hash, started_at, run_config_json
ON compiler_eval_runs
BEGIN SELECT RAISE(ABORT, 'evaluation run inputs are immutable'); END;

CREATE TRIGGER compiler_eval_run_outputs_immutable
BEFORE UPDATE OF results_manifest_hash, aggregation_engine_version,
  completed_at, failure_reason
ON compiler_eval_runs
FOR EACH ROW WHEN OLD.status <> 'running' OR NEW.status <> OLD.status
BEGIN SELECT RAISE(ABORT, 'evaluation run outputs can only be finalized before terminal status'); END;

CREATE TRIGGER compiler_eval_run_terminal_state_guard
BEFORE UPDATE OF status ON compiler_eval_runs
FOR EACH ROW WHEN NOT (OLD.status = 'running' AND NEW.status IN ('completed','failed'))
BEGIN SELECT RAISE(ABORT, 'evaluation run has an invalid terminal transition'); END;

CREATE TRIGGER compiler_eval_corpus_after_use_immutable
BEFORE UPDATE ON compiler_eval_corpora
FOR EACH ROW WHEN EXISTS (
  SELECT 1 FROM compiler_eval_runs r WHERE r.corpus_id = OLD.id
  UNION ALL
  SELECT 1 FROM compiler_eval_annotation_sets a WHERE a.corpus_id = OLD.id
)
BEGIN SELECT RAISE(ABORT, 'corpus version is immutable after annotation or evaluation'); END;
```

The database triggers and composite FKs enforce referential membership, allowed split selection, complete per-instance result coverage, required aggregate row coverage, and existence of an exact threshold decision. Correct arithmetic, canonical hash computation, and agreement of stored aggregate values with per-instance rows are enforced by the evaluation repository's single `BEGIN IMMEDIATE` completion transaction; they are not represented as SQLite arithmetic constraints. If that transaction cannot recompute/verify all aggregates, it must roll back and leave the run incomplete or failed.

## 14. Position Ledger and findings schema

### 14.1 Position tables

| Table | Definition |
|---|---|
| `intellectual_positions` | `id TEXT PK`, `title TEXT NOT NULL`, `current_revision_id TEXT NULL FK → position_revisions.id`, `status TEXT NOT NULL CHECK IN ('Established','Qualified','Provisional','Unresolved','Superseded')`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`. |
| `position_revisions` | `id TEXT PK`, `position_id TEXT NOT NULL FK → intellectual_positions.id`, `revision_number INTEGER NOT NULL`, `canonical_statement TEXT NOT NULL`, `scope TEXT NOT NULL`, `qualifications TEXT NOT NULL`, `limitations TEXT NOT NULL`, `reconsideration_conditions TEXT NOT NULL`, `reason TEXT NOT NULL`, `prior_revision_id TEXT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(position_id,revision_number)`, `UNIQUE(id,position_id)`, `FOREIGN KEY(prior_revision_id,position_id) REFERENCES position_revisions(id,position_id)`. Immutable. |
| `position_arguments` | `position_revision_id TEXT NOT NULL FK → position_revisions.id`, `argument_id TEXT NOT NULL FK → intellectual_arguments.id`, `role TEXT NOT NULL`, `created_at TEXT NOT NULL`, `PRIMARY KEY(position_revision_id,argument_id,role)`. |
| `position_evidence` | `position_revision_id TEXT NOT NULL FK → position_revisions.id`, `evidence_id TEXT NOT NULL FK → intellectual_evidence.id`, `role TEXT NOT NULL`, `created_at TEXT NOT NULL`, `PRIMARY KEY(position_revision_id,evidence_id,role)`. |
| `position_concepts` | `position_revision_id TEXT NOT NULL FK → position_revisions.id`, `concept_id TEXT NOT NULL FK → intellectual_concepts.id`, `role TEXT NOT NULL`, `PRIMARY KEY(position_revision_id,concept_id,role)`. |
| `position_objections` | `id TEXT PK`, `position_revision_id TEXT NOT NULL FK → position_revisions.id`, `objection_id TEXT NOT NULL FK → intellectual_objections.id`, `response_text TEXT NULL`, `response_argument_id TEXT NULL FK → intellectual_arguments.id`, `outcome TEXT NOT NULL`, `created_at TEXT NOT NULL`. |
| `challenge_assessments` | `id TEXT PK`, `conversation_id TEXT NOT NULL FK → conversations.id`, `message_id TEXT NOT NULL`, `position_id TEXT NOT NULL FK → intellectual_positions.id`, `matched_objection_id TEXT NULL FK → intellectual_objections.id`, `category TEXT NOT NULL CHECK IN ('already_examined','new_weak','new_potentially_defeating','new_ambiguous')`, `assessment_outcome TEXT NOT NULL CHECK IN ('Defended','Qualified','Revised','Unresolved')`, `rationale TEXT NOT NULL`, `defeat_condition TEXT NULL`, `routing_outcome TEXT NOT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(id,position_id)`, `FOREIGN KEY(message_id,conversation_id) REFERENCES messages(id,conversation_id)`. |
| `position_revision_proposals` | `id TEXT PK`, `position_id TEXT NOT NULL FK → intellectual_positions.id`, `assessment_id TEXT NOT NULL`, `proposed_revision_json TEXT NOT NULL`, `status TEXT NOT NULL CHECK IN ('proposed','approved','rejected','withdrawn')`, `owner_note TEXT NULL`, `created_at TEXT NOT NULL`, `decided_at TEXT NULL`, `resulting_revision_id TEXT NULL`, `FOREIGN KEY(assessment_id,position_id) REFERENCES challenge_assessments(id,position_id)`, `FOREIGN KEY(resulting_revision_id,position_id) REFERENCES position_revisions(id,position_id)`. Assessment and resulting revision must belong to this position. |
| `position_approvals` | `id TEXT PK`, `position_id TEXT NOT NULL FK → intellectual_positions.id`, `revision_id TEXT NOT NULL UNIQUE`, `decision TEXT NOT NULL CHECK IN ('approved')`, `owner_note TEXT NULL`, `decided_at TEXT NOT NULL`, `FOREIGN KEY(revision_id,position_id) REFERENCES position_revisions(id,position_id)`. Approval-only record; rejection is recorded on `position_revision_proposals` and creates no revision/approval row. |
| `stress_test_runs` | `id TEXT PK`, `position_id TEXT NOT NULL FK → intellectual_positions.id`, `requested_at TEXT NOT NULL`, `challenge_payload TEXT NOT NULL`, `recorded_response TEXT NULL`, `gap_summary TEXT NULL`, `recommendation TEXT NOT NULL`, `assessment_id TEXT NULL`, `FOREIGN KEY(assessment_id,position_id) REFERENCES challenge_assessments(id,position_id)`. The composite FK ensures a non-NULL assessment belongs to this position; NULL remains permitted. |

Avoid circular foreign keys: `position_approvals.revision_id` references a revision; a revision has no approval FK. A proposal is created first. On owner approval, the revision row is inserted, then its approval row, then the active pointer is updated. A trigger permits the pointer only to a same-position revision with an approval row. On rejection, the proposal records `status='rejected'`, `owner_note`, and `decided_at`; no revision or approval row is created, and the active position remains unchanged. All decision records and pointer/audit changes are atomic.

### 14.2 Argument findings

| Table | Definition |
|---|---|
| `argument_findings` | `id TEXT PK`, `category TEXT NOT NULL CHECK IN ('argument_defect','evidence_gap','strengthening_opportunity')`, `argument_id TEXT NULL FK → intellectual_arguments.id`, `position_id TEXT NULL FK → intellectual_positions.id`, `concept_id TEXT NULL FK → intellectual_concepts.id`, `topic_id TEXT NULL FK → conversation_topics.id`, `description TEXT NOT NULL`, `explanation TEXT NOT NULL`, `provenance_json TEXT NOT NULL`, `supporting_refs_json TEXT NOT NULL`, `suggestions_json TEXT NOT NULL`, `status TEXT NOT NULL CHECK IN ('open','investigating','proposed','resolved','dismissed','deferred')`, `resolution_summary TEXT NULL`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`, `resolved_at TEXT NULL`, CHECK at least one target is non-null. |
| `argument_finding_history` | `id TEXT PK`, `finding_id TEXT NOT NULL FK → argument_findings.id`, `event_type TEXT NOT NULL`, `prior_status TEXT NULL`, `new_status TEXT NOT NULL`, `reason TEXT NOT NULL`, `evidence_refs_json TEXT NULL`, `owner_decision TEXT NULL`, `created_at TEXT NOT NULL`. Append-only. |

Strengthening opportunity is not automatically an argument defect. History records reassessment and reopening reasons.

## 15. Conflicts, Conversation Memory, Projects, and research schema

### 15.1 Conflicts

| Table | Definition |
|---|---|
| `conflicts` | `id TEXT PK`, `conflict_type TEXT NOT NULL CHECK IN ('library-vs-ledger','library-internal','ledger-internal')`, `status TEXT NOT NULL CHECK IN ('Open','Under examination','Decision pending owner approval','Resolved','Deferred/Unresolved')`, `summary TEXT NOT NULL`, `severity TEXT NOT NULL`, `detected_at TEXT NOT NULL`, `detected_by TEXT NOT NULL`, `detection_method TEXT NOT NULL`, `detection_rationale TEXT NOT NULL`, `resolution_note TEXT NULL`, `closed_at TEXT NULL`. |
| `conflict_records` | `id TEXT PK`, `conflict_id TEXT NOT NULL FK → conflicts.id`, `record_type TEXT NOT NULL`, `record_id TEXT NOT NULL`, `record_version_id TEXT NOT NULL`, `relationship_to_conflict TEXT NOT NULL`, `provenance_json TEXT NOT NULL`, `created_at TEXT NOT NULL`. Exact references validated by repository and immutable. |
| `conflict_assessments` | `id TEXT PK`, `conflict_id TEXT NOT NULL FK → conflicts.id`, `assessment TEXT NOT NULL`, `evidence_reasoning_json TEXT NOT NULL`, `proposed_action TEXT NULL`, `owner_decision TEXT NULL`, `decided_at TEXT NULL`, `created_at TEXT NOT NULL`. Append-only. |

Intellectual Consistency detects; Conflict Manager records/manages. Neither decides authority.

### 15.2 Conversation and semantic memory

| Table | Definition |
|---|---|
| `conversations` | `id TEXT PK`, `title TEXT NOT NULL`, `started_at TEXT NOT NULL`, `last_activity_at TEXT NOT NULL`, `timezone_at_creation TEXT NULL`, `status TEXT NOT NULL CHECK IN ('active','archived','deleted')`, `is_pinned INTEGER NOT NULL DEFAULT 0 CHECK IN (0,1)`, `pinned_at TEXT NULL`. |
| `messages` | `id TEXT PK`, `conversation_id TEXT NOT NULL FK → conversations.id`, `sequence_number INTEGER NOT NULL`, `role TEXT NOT NULL CHECK IN ('system','user','assistant','tool')`, `content TEXT NOT NULL`, `created_at TEXT NOT NULL`, `metadata_json TEXT NOT NULL DEFAULT '{}'`, `UNIQUE(conversation_id,sequence_number)`, `UNIQUE(id,conversation_id)`. Original messages retained. |
| `conversation_briefs` | `id TEXT PK`, `conversation_id TEXT NOT NULL FK → conversations.id`, `version_number INTEGER NOT NULL`, `objective TEXT NOT NULL`, `subject TEXT NOT NULL`, `premises_json TEXT NOT NULL`, `arguments_json TEXT NOT NULL`, `decisions_json TEXT NOT NULL`, `constraints_json TEXT NOT NULL`, `progress TEXT NOT NULL`, `unresolved_json TEXT NOT NULL`, `tasks_json TEXT NOT NULL`, `active_challenge_json TEXT NOT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(conversation_id,version_number)`, `UNIQUE(id,conversation_id)`. |
| `conversation_checkpoints` | `id TEXT PK`, `conversation_id TEXT NOT NULL FK → conversations.id`, `message_id TEXT NOT NULL`, `brief_id TEXT NOT NULL`, `checkpoint_type TEXT NOT NULL`, `created_at TEXT NOT NULL`, `FOREIGN KEY(message_id,conversation_id) REFERENCES messages(id,conversation_id)`, `FOREIGN KEY(brief_id,conversation_id) REFERENCES conversation_briefs(id,conversation_id)`. A checkpoint's message and brief must belong to its conversation. |
| `conversation_topics` | `id TEXT PK`, `canonical_label TEXT NOT NULL`, `aliases_json TEXT NOT NULL DEFAULT '[]'`, `description TEXT NULL`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. Navigation, not approved knowledge. |
| `conversation_topic_links` | `id TEXT PK`, `topic_id TEXT NOT NULL FK → conversation_topics.id`, `conversation_id TEXT NOT NULL FK → conversations.id`, `message_id TEXT NULL`, `brief_id TEXT NULL`, `link_type TEXT NOT NULL`, `confidence REAL NULL CHECK confidence IS NULL OR confidence BETWEEN 0 AND 1`, `origin TEXT NOT NULL`, `created_at TEXT NOT NULL`, CHECK at least message or brief supplied, `FOREIGN KEY(message_id,conversation_id) REFERENCES messages(id,conversation_id)`, `FOREIGN KEY(brief_id,conversation_id) REFERENCES conversation_briefs(id,conversation_id)`. |
| `conversation_topic_relationships` | `id TEXT PK`, `source_topic_id TEXT NOT NULL FK → conversation_topics.id`, `target_topic_id TEXT NOT NULL FK → conversation_topics.id`, `relationship_type TEXT NOT NULL`, `rationale TEXT NOT NULL`, `confidence REAL NULL CHECK confidence IS NULL OR confidence BETWEEN 0 AND 1`, `created_at TEXT NOT NULL`, `retired_at TEXT NULL`. |
| `conversation_topic_node_links` | `topic_id TEXT NOT NULL FK → conversation_topics.id`, `node_type TEXT NOT NULL`, `node_id TEXT NOT NULL`, `relationship TEXT NOT NULL`, `created_at TEXT NOT NULL`, `PRIMARY KEY(topic_id,node_type,node_id)`. Target validated. |
| `conversation_embeddings` | `id TEXT PK`, `entity_type TEXT NOT NULL`, `entity_id TEXT NOT NULL`, `embedding_provider TEXT NOT NULL`, `model_id TEXT NOT NULL`, `model_version TEXT NOT NULL`, `text_hash TEXT NOT NULL`, `vector_ref TEXT NOT NULL`, `created_at TEXT NOT NULL`. Target validated. |

### 15.3 Projects

| Table | Definition |
|---|---|
| `projects` | `id TEXT PK`, `name TEXT NOT NULL`, `description TEXT NOT NULL`, `status TEXT NOT NULL CHECK IN ('active','archived','deleted')`, `current_version_id TEXT NULL FK → project_versions.id`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`, `archived_at TEXT NULL`. |
| `project_versions` | `id TEXT PK`, `project_id TEXT NOT NULL FK → projects.id`, `version_number INTEGER NOT NULL`, `objectives TEXT NOT NULL`, `framework_json TEXT NOT NULL`, `instructions_json TEXT NOT NULL`, `progress TEXT NOT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(project_id,version_number)`, `UNIQUE(id,project_id)`. |
| `project_documents` | `id TEXT PK`, `project_id TEXT NOT NULL FK → projects.id`, `title TEXT NOT NULL`, `document_type TEXT NOT NULL`, `current_version_id TEXT NULL FK → project_document_versions.id`, `status TEXT NOT NULL`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`. |
| `project_document_versions` | `id TEXT PK`, `document_id TEXT NOT NULL FK → project_documents.id`, `version_number INTEGER NOT NULL`, `content_ref TEXT NOT NULL`, `content_hash TEXT NOT NULL`, `format TEXT NOT NULL`, `change_summary TEXT NOT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(document_id,version_number)`, `UNIQUE(id,document_id)`. Immutable. |
| `project_library_links` | `project_id TEXT NOT NULL FK → projects.id`, `knowledge_id TEXT NOT NULL FK → knowledge.id`, `knowledge_version_id TEXT NULL`, `relationship TEXT NOT NULL`, `PRIMARY KEY(project_id,knowledge_id,relationship)`, `FOREIGN KEY(knowledge_version_id,knowledge_id) REFERENCES knowledge_versions(id,knowledge_id)`. A null version means link to the Library item generally; a versioned link must belong to that knowledge item. Reference, not copy. |
| `project_conversations` | `project_id TEXT NOT NULL FK → projects.id`, `conversation_id TEXT NOT NULL FK → conversations.id`, `association_type TEXT NOT NULL CHECK IN ('primary','related','reference')`, `association_status TEXT NOT NULL CHECK IN ('proposed','accepted','rejected')`, `created_at TEXT NOT NULL`, `PRIMARY KEY(project_id,conversation_id)`. This is the sole association table; one association per pair is sufficient. |
| `project_memory_items` | `id TEXT PK`, `project_id TEXT NOT NULL FK → projects.id`, `item_type TEXT NOT NULL`, `content TEXT NULL`, `content_ref TEXT NULL`, `status TEXT NOT NULL`, `provenance_json TEXT NOT NULL`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`, CHECK content or ref supplied. |
| `project_relationships` | `id TEXT PK`, `source_project_id TEXT NOT NULL FK → projects.id`, `target_project_id TEXT NOT NULL FK → projects.id`, `relationship_type TEXT NOT NULL`, `rationale TEXT NOT NULL`, `provenance_json TEXT NOT NULL`, `created_at TEXT NOT NULL`, CHECK source != target. |

### 15.4 Source Intake and research

| Table | Definition |
|---|---|
| `source_intake_records` | `id TEXT PK`, `owner TEXT NOT NULL`, `source_type TEXT NOT NULL`, `source_location TEXT NULL`, `content_ref TEXT NULL`, `content_hash TEXT NOT NULL`, `content_size INTEGER NULL CHECK content_size IS NULL OR content_size>=0`, `media_type TEXT NULL`, `retrieved_at TEXT NOT NULL`, `retrieved_timezone TEXT NULL`, `retrieved_year INTEGER NOT NULL`, `owner_instruction TEXT NULL`, `permanent_retention INTEGER NOT NULL CHECK IN (0,1)`, `conversation_id TEXT NULL FK → conversations.id`, `retention_status TEXT NOT NULL`, `approval_status TEXT NOT NULL`, `created_at TEXT NOT NULL`. |
| `source_intake_knowledge_links` | `source_intake_id TEXT NOT NULL FK → source_intake_records.id`, `knowledge_id TEXT NOT NULL FK → knowledge.id`, `knowledge_version_id TEXT NOT NULL`, `relationship TEXT NOT NULL`, `created_at TEXT NOT NULL`, `PRIMARY KEY(source_intake_id,knowledge_version_id,relationship)`, `FOREIGN KEY(knowledge_version_id,knowledge_id) REFERENCES knowledge_versions(id,knowledge_id)`. The linked version must belong to the named knowledge item. |
| `research_sources` | `id TEXT PK`, `url TEXT NULL`, `title TEXT NOT NULL`, `publisher TEXT NULL`, `publication_date TEXT NULL`, `retrieved_at TEXT NOT NULL`, `content_hash TEXT NULL`, `content_ref TEXT NULL`, `cache_expiry TEXT NULL`, `permanent_retention INTEGER NOT NULL DEFAULT 0 CHECK IN (0,1)`, `source_metadata_json TEXT NOT NULL`. |
| `research_findings` | `id TEXT PK`, `research_source_id TEXT NOT NULL FK → research_sources.id`, `conversation_id TEXT NULL FK → conversations.id`, `claim_summary TEXT NOT NULL`, `claim_type TEXT NOT NULL`, `evaluation_json TEXT NOT NULL`, `created_at TEXT NOT NULL`. |
| `evidence_records` | `id TEXT PK`, `research_finding_id TEXT NULL FK → research_findings.id`, `evidence_type TEXT NOT NULL CHECK IN ('testimony','measurement','inference','official_record')`, `claim_type TEXT NOT NULL`, `methodology TEXT NULL`, `provenance TEXT NOT NULL`, `corroboration_status TEXT NOT NULL`, `bias_notes TEXT NULL`, `confidence_status TEXT NOT NULL`, `created_at TEXT NOT NULL`. |
| `research_cache` | `cache_key TEXT PK`, `research_source_id TEXT NOT NULL FK → research_sources.id`, `cached_at TEXT NOT NULL`, `expires_at TEXT NULL`, `freshness_class TEXT NOT NULL`, `content_ref TEXT NULL`. Cache expiry does not delete permanent source blobs. |

### 15.5 Voice profiles, audit, migrations

| Table | Definition |
|---|---|
| `channel_voice_profiles` | `id TEXT PK`, `channel_name TEXT NOT NULL UNIQUE`, `identity TEXT NOT NULL`, `subjects_json TEXT NOT NULL`, `current_version_id TEXT NULL FK → channel_voice_profile_versions.id`, `status TEXT NOT NULL`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`. |
| `channel_voice_profile_versions` | `id TEXT PK`, `profile_id TEXT NOT NULL FK → channel_voice_profiles.id`, `version_number INTEGER NOT NULL`, `style_json TEXT NOT NULL`, `delivery_json TEXT NOT NULL`, `editorial_json TEXT NOT NULL`, `approved_examples_json TEXT NOT NULL`, `change_reason TEXT NOT NULL`, `created_at TEXT NOT NULL`, `UNIQUE(profile_id,version_number)`, `UNIQUE(id,profile_id)`. |
| `voice_reference_links` | `id TEXT PK`, `profile_version_id TEXT NOT NULL FK → channel_voice_profile_versions.id`, `document_type TEXT NOT NULL CHECK IN ('knowledge','project')`, `document_id TEXT NOT NULL`, `reference_role TEXT NOT NULL`, `owner_approved INTEGER NOT NULL CHECK IN (0,1)`, `created_at TEXT NOT NULL`. Target validated. |
| `script_drafts` | `id TEXT PK`, `channel_profile_id TEXT NOT NULL FK → channel_voice_profiles.id`, `profile_version_id TEXT NOT NULL`, `project_id TEXT NULL FK → projects.id`, `conversation_id TEXT NULL FK → conversations.id`, `title TEXT NOT NULL`, `content_ref TEXT NULL`, `content_text TEXT NULL`, `version_number INTEGER NOT NULL`, `status TEXT NOT NULL`, `research_refs_json TEXT NOT NULL`, `owner_review_state TEXT NOT NULL`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL`, `UNIQUE(id,channel_profile_id)`, CHECK content ref/text supplied, `FOREIGN KEY(profile_version_id,channel_profile_id) REFERENCES channel_voice_profile_versions(id,profile_id)`. |
| `script_feedback_records` | `id TEXT PK`, `script_id TEXT NOT NULL`, `profile_id TEXT NOT NULL FK → channel_voice_profiles.id`, `owner_instruction TEXT NOT NULL`, `affected_characteristic TEXT NOT NULL`, `approval_state TEXT NOT NULL`, `created_at TEXT NOT NULL`, `FOREIGN KEY(script_id,profile_id) REFERENCES script_drafts(id,channel_profile_id)`. Feedback profile must be the script's profile. |
| `audit_log` | `id TEXT PK`, `actor TEXT NOT NULL`, `action TEXT NOT NULL`, `entity_type TEXT NOT NULL`, `entity_id TEXT NOT NULL`, `entity_version_id TEXT NULL`, `details_json TEXT NOT NULL`, `created_at TEXT NOT NULL`. Append-only. |
| `schema_migrations` | `version INTEGER PK`, `description TEXT NOT NULL`, `applied_at TEXT NOT NULL`, `checksum TEXT NOT NULL`. |

## 16. Indexes and referential integrity

Required indexes (besides PK/UNIQUE indexes):

- `knowledge(status,title)` for Library browsing.
- `knowledge_versions(knowledge_id,version_number DESC)` for version history.
- `knowledge_sources(knowledge_version_id)` and `(source_intake_id)`.
- `knowledge_folder_memberships(folder_id,knowledge_id)` and `(knowledge_id,folder_id)`.
- `library_change_events(compile_status,created_at)` for pending work.
- `compiler_runs(run_status,started_at)`; `compiler_run_documents(knowledge_version_id)`.
- `compiler_eval_annotation_sets(corpus_id,corpus_version,annotation_version)` UNIQUE; `compiler_eval_instances(annotation_set_id,split)`; `compiler_eval_runs(corpus_id,corpus_version,started_at)`, `(annotation_set_id)`, and `(candidate_model_version_id)`; `compiler_eval_instance_results(instance_id)`; `compiler_eval_aggregates(evaluation_run_id,split)`; `compiler_eval_threshold_decisions(evaluation_run_id)` UNIQUE.
- `compiler_eval_threshold_configs(config_hash)` UNIQUE; `compiler_eval_corpora(name,corpus_version)` UNIQUE.
- `compiler_proposals(compiler_run_id,review_status)`.
- `identity_matches(compiler_proposal_id,confidence DESC)` and `(candidate_node_type,candidate_node_id)`.
- `node_versions(node_type,node_id,version_number DESC)`; `node_sources(knowledge_version_id)`.
- `argument_premises(claim_id)`, `argument_inference_steps(argument_id,step_order)`, `argument_evidence(evidence_id,argument_id)`, `argument_objections(objection_id)`.
- `intellectual_relationships(source_node_type,source_node_id)` and `(target_node_type,target_node_id)`.
- `model_version_nodes(node_type,node_id)` and `(node_version_id)`; `model_validation_runs(model_version_id,created_at)`; `model_version_reviews(model_version_id,decided_at)`.
- `position_revisions(position_id,revision_number DESC)`; `position_revision_proposals(position_id,status)` and `(assessment_id)`; `position_approvals(decision,revision_id)`.
- `challenge_assessments(position_id,created_at)` and `(conversation_id,message_id)`.
- `argument_findings(status,category,updated_at)`; indexes on each nullable target; `argument_finding_history(finding_id,created_at)`.
- `conflicts(status,detected_at)`; `conflict_records(conflict_id)`; `(record_type,record_id,record_version_id)`.
- `messages(conversation_id,sequence_number)` UNIQUE; `conversation_briefs(conversation_id,version_number)` UNIQUE; `conversations(status,is_pinned,last_activity_at)`.
- `conversation_topic_links(topic_id,conversation_id)`; `conversation_topic_relationships(source_topic_id,target_topic_id)`; `conversation_embeddings(entity_type,entity_id,text_hash)`.
- `projects(status,name)`; `project_versions(project_id,version_number)` UNIQUE; `project_documents(project_id,status)`; `project_conversations(project_id,association_status)` and `project_conversations(conversation_id,association_status)`.
- `source_intake_records(content_hash)`; `source_intake_knowledge_links(knowledge_id,knowledge_version_id)`; `research_sources(url,content_hash)`; `research_findings(research_source_id,created_at)`; `evidence_records(research_finding_id)`.
- `research_cache(expires_at,freshness_class)`.
- `channel_voice_profile_versions(profile_id,version_number)` UNIQUE; `script_drafts(channel_profile_id,status,updated_at)`; `script_feedback_records(profile_id,created_at)`.
- FTS5 indexes for Library title/content, conversation title/message content, Project names/docs, and objection text. FTS entries update transactionally with their source records.

### 16.1 Polymorphic references

For fields that cannot use ordinary SQLite FKs (`node_type/node_id`, `record_type/record_id/version`, voice document references, embedding entity refs):

- Use a fixed allowlist from type to table/key/version columns.
- Validate the declared type and exact record/version exists before write.
- Reject unknown types, missing IDs, mismatched versions, or invalid lifecycle state.
- Perform validation and write in one serialized transaction.
- Revalidate before activation/commit.
- Never silently convert an invalid reference into an unlinked record.
- Periodically scan for orphan references; record and report errors without automatic repair.

Foreign keys are enabled. Use restrictive deletion behavior for referenced history. Soft deletion/retirement is normal.

## 17. Database transaction and history safeguards

### 17.1 Knowledge version and approval cycle

Avoid circular required insertion:

- `library_change_events` is created first and does not require a version FK.
- `knowledge_versions.change_event_id` references the event.
- `knowledge_approvals` references the version and event.
- `library_change_event_versions` is inserted after both to link them.
- `knowledge.current_version_id` begins NULL and is updated only after the version/owner action is recorded.

**Transaction sequence:** Section 13.1 is the sole authoritative Library transaction order. This subsection explains the approval/version lifecycle only and must not define a competing order. On database failure, roll back all rows and pointers. A published but unreferenced immutable object remains for separately audited cleanup; never delete referenced content as rollback.

### 17.2 Other current-version pointers

`constitution.current_version_id`, `knowledge.current_version_id`, `projects.current_version_id`, `project_documents.current_version_id`, and `intellectual_positions.current_revision_id` may be initially null. Each version pointer has an FK to its version table. Database triggers enforce same-parent ownership; a separate position trigger also requires an owner-approved revision. Insert parent with null pointer, insert version, then set pointer in a transaction. The active model is selected by the single-active partial unique index and activation transaction. This avoids circular mandatory insertion dependencies.

Position revision approval sequence is defined in Section 8.1. Model activation is defined in Section 13.3.

### 17.3 Append-only enforcement

Immutable/append-only records include approved content versions, position revisions, node versions, source snapshots, identity-resolution history, conflict assessments, finding history, approval decisions, and audit events. Ordinary editable content is not frozen; edits create new versions or update drafts.

Enforce protected history with SQLite `BEFORE UPDATE`/`BEFORE DELETE` triggers, restrictive FKs, repository allowlists, transaction-bound audit writes, and migration controls. Current pointers and lifecycle status may change only through authorized service operations. Application controls cannot prevent direct filesystem tampering by the owner.

## 18. Service contracts

Service contracts use versioned Python interfaces and typed requests/responses. Signatures below are design contracts; they are not implementation code. Service version is semantic at module boundary. A service owns its transaction; callers do not independently update the same authoritative records.

Common errors: `ValidationError`, `NotFoundError`, `PermissionDenied`, `ConflictError`, `IntegrityError`, `UnavailableError`, `TimeoutError`, `CompilationError`, `ResearchError`, `ModelError`, `GateFailure`, `VersionMismatchError`, `ApprovalRequired`, `ValidationFailed`, `IdempotencyConflict`, `EvaluationError`, and `CancelledError`. Responses include status, stable record IDs, version references, warnings, and retryability where appropriate.

### 18.1 Governance and Profile Context

**Responsibility:** retrieve Profile, Instructions, Constitution; apply precedence; build applicable context.

- `get_settings(request: ProfileContextRequest) -> ProfileContextResponse`
- `update_profile(request: ProfileUpdateRequest) -> ProfileUpdateResponse`

Reads authoritative settings; writes only settings through owner-authorized method with version/audit. Dependencies: settings repository. Errors: validation, permission, integrity. Cannot approve knowledge or positions.

### 18.2 Reasoning Orchestrator

**Responsibility:** coordinate complete reasoning pipeline and Knowledge Expansion Loop.

- `respond(request: ReasoningRequest) -> ReasoningResponse`

Reads conversation/project context, Library/Model/Ledger retrieval, research, findings; writes conversation/loop logs and candidate response records. Cannot approve Library content, resolve conflicts, or activate positions. Owns orchestration transaction boundaries, not subordinate service writes. Errors return partial diagnostic metadata but no false successful response.

### 18.3 Compiler

**Responsibility:** compile approved Library versions incrementally and propose node updates.

- `compile(request: CompileRequest) -> CompileRunResponse`
- `retry(request: CompileRetryRequest) -> CompileRunResponse`
- `register_evaluation_corpus(request: EvaluationCorpusRequest) -> EvaluationCorpusResponse`
- `annotate_evaluation_instance(request: EvaluationAnnotationRequest) -> EvaluationAnnotationResponse`
- `run_evaluation(request: CompilerEvaluationRequest) -> CompilerEvaluationResponse`
- `get_evaluation(request: EvaluationRunQuery) -> CompilerEvaluationResponse`

Reads approved Library versions and existing model; writes run/document/proposal records. Cannot approve proposals, publish unvalidated model, or revise Ledger. Compiler owns run transaction; model activation delegated to Intellectual Model service after validation. Errors preserve last active model and report affected docs/nodes.

### 18.4 Intellectual Model

**Responsibility:** typed node/edge versions, provenance, retrieval, validated model activation.

- `retrieve(request: ModelQuery) -> ModelContext`
- `validate_candidate(request: CandidateModelRequest) -> ModelValidation`
- `review_candidate(request: ModelReviewRequest) -> ModelReviewResponse`
- `activate_validated(request: ValidatedModelVersion) -> ModelVersionResponse`

Reads model/source records; writes node/model versions and active pointer only after validation. Cannot establish Library knowledge or resolve conflicts. Activation transaction owns pointer/status/audit atomically. Errors leave prior active model intact.

### 18.5 Knowledge Authority

**Responsibility:** enforce authority separation and resolve which record class governs a question.

- `classify_authority(request: AuthorityQuery) -> AuthorityResponse`
- `validate_promotion(request: PromotionRequest) -> PromotionValidation`

Reads Library, Ledger, Model, conversation, and Project state. Does not write approvals or resolve conflicts. Conflicts are referred to Conflict Management. Cannot let LLM override authority.

### 18.6 Knowledge Library Management

**Responsibility:** owner-authorized document operations, versions, folders, search, source links, and change events.

- `create_document(request: DocumentCreate) -> DocumentResponse`
- `upload_document(request: DocumentUpload) -> DocumentResponse`
- `save_version(request: DocumentEdit) -> VersionResponse`
- `archive_document(request: ArchiveRequest) -> DocumentResponse`
- `restore_document(request: RestoreRequest) -> DocumentResponse`
- `search_library(request: LibrarySearch) -> SearchResponse`

Reads Library/search/provenance; writes authorized documents, versions, actions, folders, events. Does not publish compiler output or revise Ledger. Owns Library transaction. After commit, emits durable change event for Compiler. Failure rolls back DB state and preserves orphan blobs for safe cleanup.

### 18.7 Position Ledger

**Responsibility:** position records, revision proposals, approval decision, active pointer.

- `get_position(request: PositionQuery) -> PositionResponse`
- `propose_revision(request: RevisionProposal) -> ProposalResponse`
- `decide_revision(request: RevisionDecision) -> RevisionDecisionResponse`

Reads position/assessment/evidence. Writes proposals and owner decisions; activates only approved revision. Owns approval/activation transaction. Reject leaves current position active. Cannot decide challenge outcome or approve Library content.

### 18.8 Challenge Assessment

**Responsibility:** classify challenge and evaluate against argument/evidence/dependencies.

- `assess(request: ChallengeRequest) -> ChallengeAssessmentResponse`

Reads Model, Ledger, objections, evidence, research; writes assessment record and optional revision proposal request. Cannot approve or activate position. Errors preserve existing position and record unresolved assessment where possible.

### 18.9 Conflict Management

**Responsibility:** manage conflict cases and history.

- `open_case(request: ConflictCandidate) -> ConflictResponse`
- `record_assessment(request: ConflictAssessmentRequest) -> ConflictResponse`
- `decide_case(request: ConflictOwnerDecision) -> ConflictResponse`

Reads exact records/versions; writes conflict case, assessments, owner decision, audit links.

### 18.10 Persistent Memory and Retrieval

**Methods:** `build_brief`, `write_checkpoint`, `retrieve_context`, `record_topic_link`.

**Request fields:** `contract_version`, `request_id`, `conversation_id`, optional `project_id`, current message or query, optional temporal phrase/timezone, optional result limit. **Response fields:** brief/checkpoint IDs and versions, ranked context references with type and provenance, confidence/relevance explanation, unresolved gaps, and warnings. Reads conversations, briefs, checkpoints, topics, project state, and the active model; writes only conversation memory records and retrieval audit. It may not promote discussion to Library knowledge or modify a Ledger position. Errors: validation, not found, integrity, unavailable, timeout.

### 18.11 Project Management

**Methods:** `create_project`, `update_project`, `get_project`, `associate_conversation`, `set_project_status`, `search_projects`.

Requests contain the contract envelope plus project ID where applicable, project name/description/versioned context fields for create/update, conversation ID and association type for association, or search query/status/page token for search. Responses return project ID, version, status, associated conversation references, document/memory references, warnings, and next page token. Reads and writes only Projects, project versions/documents/memory/relationships, Library links and the authoritative association table. `associate_conversation` is idempotent on `(project_id, conversation_id)`; pending association is not active until the owner accepts it. It cannot copy Library content as a new authoritative source or modify positions. Errors: validation, not found, permission, conflict, integrity.

### 18.12 Conversation Management

**Methods:** `create_conversation`, `append_message`, `rename_conversation`, `archive_conversation`, `restore_conversation`, `set_pinned`, `search_conversations`, `list_project_conversations`.

Requests carry the contract envelope and relevant conversation/message fields, search text, status filters, pagination, or pin/archive operation. Responses return conversation/message IDs, sequence number, title/status/pin state, brief/checkpoint references, search hits with provenance, and warnings. Conversation listing by project joins through `project_conversations`; it does not maintain a second association store. Deletes are confirmed archive/soft-delete by default. Raw message history is retained under the retention policy. Errors: validation, not found, permission, conflict, integrity.

### 18.13 Live Research

**Methods:** `research`, `evaluate_source`, `get_cached_source`.

Requests contain research question, query plan or topic, requested source constraints, required freshness, and conversation/position context. Responses contain research source IDs, citations, retrieval times, claim summaries, evidence classifications, methodology/reliability/corroboration evaluation, freshness, cache state, and unavailable-source warnings. Reads/writes research sources, findings, evidence, and cache only. It does not write the Permanent Knowledge Library or Ledger. Errors: validation, research, unavailable, timeout, integrity.

### 18.14 Source Intake

**Methods:** `ingest_source`, `verify_snapshot`, `link_to_knowledge`, `list_intake_records`, `request_retention_change`.

Requests contain source bytes or staged blob reference, source type/location, owner instruction, retrieval timestamp/timezone/year, media type, optional conversation ID, requested retention flag, and optional explicit link target. Responses contain intake ID, content hash/size/reference, provenance and retention state, integrity result, created links, and warnings. Immutable content is written and hash-verified before its database reference commits. Source Intake cannot promote content into the Library; that requires a separate owner Library action. Errors: validation, permission, not found, conflict, integrity, unavailable, timeout.

### 18.15 Argument Findings

**Methods:** `record_finding`, `update_finding_status`, `resolve_finding`, `reopen_finding`, `list_findings`.

Requests contain category, target references, description/explanation, provenance, supporting evidence/research references, suggestions, requested status and reason. Responses contain finding ID/current status, appended history event ID, affected references and warnings. Findings service may write `argument_findings` and append-only `argument_finding_history`; it cannot alter Library versions or Ledger status. Errors: validation, not found, permission, conflict, integrity.

### 18.16 Model Manager

**Methods:** `list_models`, `check_availability`, `select_model`, `load_model`, `unload_model`, `generate`, `stream`.

Requests contain model alias (`dolphin` or `qwen`), optional installed model identifier, prompt/context, generation limits/configuration, and cancellation token. Responses contain selected model identifier/version, availability/load status, generated text or stream events, completion status, timing, and model error detail. It accesses Ollama and configuration only; it cannot read/write knowledge authority, positions, approvals or memory records. Both models receive the same constructed governance and intellectual context. Errors: model, unavailable, timeout, validation, cancellation.

### 18.17 Response Quality Gate

**Methods:** `validate_response`, `record_gate_result`.

Requests contain response text, original user request, context references, activated Ledger position/scope if any, research status/citations, objection match/recorded response if any, and validation pass number. Responses contain per-check results, deterministic failures, unevaluated semantic checks, whether the conditional bounded LLM check was invoked, correction instructions, pass number, and separate `status` (`passed`, `failed`, `incomplete`) and `action` (`return`, `regenerate`, `owner_flag`) fields, matching normative Section 18.21. The delivery policy for `incomplete` remains unresolved in Section 24. It cannot change source authority, make a Challenge Assessment, or activate a position. Errors: validation, gate failure, model, unavailable, integrity.

### 18.18 Common contract envelope and transaction rules

Every service request has `request_id: UUID`, `contract_version: SemVer`, `actor_id: ActorId`, and `correlation_id: UUID`; operation-specific fields are as defined by the normative catalogue in 18.21. Responses include `request_id`, `contract_version`, `outcome`, typed result, stable IDs/version references, warnings, and `retryable`. A major contract version mismatch returns `VersionMismatchError`; minor/patch compatible requests are accepted only where the service explicitly supports them. This versioning rule is a technical recommendation derived from the requested compatibility contract and remains subject to owner review.

An owner actor is the single project owner. System actors identify a named internal service. The service owning the authoritative write owns its transaction. Cross-service workflows use durable IDs/events and do not let callers update another service's tables directly. The contract field sets in this reconstruction are implementable draft definitions derived from the known operations; they are recommendations because the missing V1.13 type catalogue cannot be recovered.

### 18.19 Typed request and response catalogue

The following field catalogue completes the draft service interfaces. `RequestMeta` is required on every request: `request_id: UUID`, `contract_version: SemVer`, `actor_id: OwnerOrServiceId`. IDs use UUID strings. `Page` is `{limit: int (1..200), cursor: str | None}`. `Ref` is `{entity_type: str, entity_id: UUID, version_id: UUID | None}`. `Warning` is `{code: str, message: str, refs: list[Ref]}`. Unless marked optional, fields are required. These shapes are a technical reconstruction from the listed workflows and records, not recovered V1.13 dataclasses.

| Service method | Request-specific fields | Response-specific fields | Transaction, authority, errors |
|---|---|---|---|
| Governance `get_settings` | `purpose: str`, `channel: str | None`, `include_profile: bool`, `include_instructions: bool`, `include_constitution: bool` | `profile_version: int`, `instructions_version: int`, `constitution_version: int`, `precedence: list[AuthorityLayer]`, `context: GovernanceContext` | Read-only; no transaction. `ValidationError`, `UnavailableError`. |
| Governance `update_profile` | `profile_patch: ProfilePatch`, `expected_version: int`, `change_note: str` | `profile_id: UUID`, `new_version: int`, `audit_id: UUID` | Owner-only write; transaction owned by Governance. `ValidationError`, `PermissionDenied`, `ConflictError`, `IntegrityError`. |
| Reasoning `respond` | `conversation_id: UUID`, `message: str`, `project_id: UUID | None`, `model_preference: Literal['dolphin','qwen'] | None`, `research_required: bool | None` | `response_id: UUID`, `content: str`, `citations: list[Ref]`, `assessment_id: UUID | None`, `research_refs: list[Ref]`, `gate_result: GateResult`, `expansion_passes: int (0..2 additional)`, `model_id: str`, `status: Literal['ok','partial','flagged']` | Orchestrates; downstream services own authoritative writes. `ValidationError`, `UnavailableError`, `TimeoutError`, `ResearchError`, `ModelError`, `GateFailure`. |
| Compiler `compile` | `knowledge_version_id: UUID`, `requested_by: ActorId`, `force: bool`, `correlation_id: UUID` | `compiler_run_id: UUID`, `run_status: CompilerStatus`, `proposal_ids: list[UUID]`, `processed_refs: list[Ref]`, `failure_reason: str | None` | Compiler owns run/proposal transaction; cannot approve/activate. `NotFoundError`, `ValidationError`, `CompilationError`, `IntegrityError`. |
| Compiler `retry` | `compiler_run_id: UUID`, `retry_reason: str` | Same as `compile` plus `retry_of: UUID` | Idempotent per run/retry ID; same errors as `compile`. |
| Intellectual Model `retrieve` | `query: str`, `node_types: list[NodeType]`, `position_id: UUID | None`, `limit: int`, `model_version_id: UUID | None` | `active_model_version_id: UUID`, `nodes: list[NodeRefAndPayload]`, `edges: list[RelationshipRef]`, `provenance: list[Ref]`, `warnings: list[Warning]` | Read-only. `ValidationError`, `UnavailableError`, `IntegrityError`. |
| Intellectual Model `freeze_candidate_proposals` | `candidate_model_version_id: UUID`, `proposal_ids: list[UUID]` | Exact `proposal_ids`, `proposal_membership_hash: str`, `frozen_at: datetime`, `audit_id: UUID`. | Model service freezes membership before manifest construction/hashing; it grants no owner approval. `NotFoundError`, `ValidationError`, `ConflictError`, `IntegrityError`. |
| Intellectual Model `validate_candidate` | `compiler_run_id: UUID`, `candidate_node_refs: list[Ref]`, `proposal_membership_hash: str` | `valid: bool`, `issues: list[ValidationIssue]`, `candidate_model_version_id: UUID`, `manifest_hash: str`, `proposal_membership_hash: str` | Validates only frozen exact membership/hash and finalized manifest; records both hashes. `NotFoundError`, `ValidationError`, `IntegrityError`. |
| Intellectual Model `activate_validated` (abbreviated; Section 18.21 is normative) | Candidate model ID, exact manifest hash, passing validation-run ID, exact owner-review ID, expected active-version ID. | Active model ID, retired model ID, manifest hash, audit ID. | Exact approval/validation binding and atomic order are specified in Sections 13.4, 18.21 and 20.3; no generic approval list. |
| Knowledge Authority `classify_authority` | `query: str`, `refs: list[Ref]` | `authoritative_records: list[Ref]`, `record_roles: list[str]`, `conflict_ids: list[UUID]`, `explanation: str` | Read-only; no resolution. `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Knowledge Authority `validate_promotion` | `source_ref: Ref`, `target_knowledge_id: UUID | None`, `owner_action: str` | `eligible: bool`, `required_owner_action: str`, `blockers: list[str]` | Read-only; promotion still requires Library service operation. `ValidationError`, `NotFoundError`. |
| Library `create_document` | `title: str`, `content_ref: str | None`, `content_text: str | None`, `format: str`, `change_summary: str`, `source_refs: list[Ref]`, `client_action_id: UUID | None` | `knowledge_id: UUID`, `version_id: UUID`, `event_id: UUID`, `approval_id: UUID`, `compile_status: str`, `idempotent_replay: bool` | Owner action required; Library owns transaction. `ValidationError`, `PermissionDenied`, `ConflictError`, `IntegrityError`, `UnavailableError`. |
| Library `save_version` | `knowledge_id: UUID`, content/format/change/source fields as above, `expected_current_version_id: UUID`, `client_action_id: UUID | None` | Version/event/approval IDs, new current version, compile state, replay flag | Same as create; compare-and-swap on expected pointer. |
| Library `archive_document` / `restore_document` | `knowledge_id: UUID`, `expected_status: str`, `owner_note: str`, `client_action_id: UUID | None` | `knowledge_id: UUID`, `status: str`, `event_id: UUID`, `audit_id: UUID`, replay flag | Owner-only; does not erase content. `NotFoundError`, `PermissionDenied`, `ConflictError`, `IntegrityError`. |
| Library `search_library` | `query: str`, `category_ids: list[UUID]`, `tag_ids: list[UUID]`, `include_archived: bool`, `page: Page` | `items: list[LibraryHit]`, `next_cursor: str | None` | Read-only. `ValidationError`, `UnavailableError`. |
| Ledger `get_position` | `position_id: UUID` | `position: PositionRecord`, `current_revision: PositionRevision`, `defence_package: DefencePackage`, `history: list[Ref]` | Read-only. `NotFoundError`, `IntegrityError`. |
| Ledger `propose_revision` | `position_id: UUID`, `assessment_id: UUID`, `proposed_revision: PositionRevisionPayload`, `reason: str`, `evidence_refs: list[Ref]` | `proposal_id: UUID`, `status: 'proposed'`, `active_revision_id: UUID | None` | Creates proposal only; no active change. `ValidationError`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Ledger `decide_revision` | `proposal_id: UUID`, `decision: Literal['approved','rejected']`, `owner_note: str`, `expected_current_revision_id: UUID | None` | `proposal_id: UUID`, `decision: str`, `resulting_revision_id: UUID | None`, `current_revision_id: UUID | None`, `audit_id: UUID` | Owner-only; transaction in Section 20.2. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Challenge `assess` | `conversation_id: UUID`, `message_id: UUID`, `position_id: UUID`, `challenge_text: str`, `evidence_refs: list[Ref]` | `assessment_id: UUID`, `category: ChallengeCategory`, `outcome: AssessmentOutcome`, `defeat_condition: str | None`, `rationale: str`, `revision_proposal_id: UUID | None` | Assessment only; never changes Ledger. `ValidationError`, `NotFoundError`, `ResearchError`, `IntegrityError`. |
| Conflict `open_case` | `conflict_type: ConflictType`, `summary: str`, `refs: list[Ref]`, `detection_method: str`, `rationale: str`, `severity: str` | `conflict_id: UUID`, `status: ConflictStatus`, `record_ids: list[UUID]` | Conflict service owns case transaction; cannot resolve authority. `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Conflict `record_assessment` / `decide_case` | `conflict_id: UUID`, `assessment: str`, `evidence_refs: list[Ref]`, `owner_decision: str | None`, `owner_note: str | None` | `conflict_id: UUID`, `assessment_id: UUID`, `status: ConflictStatus`, `audit_id: UUID` | Owner-only decision; append-only assessment. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Memory `retrieve_context` | `conversation_id: UUID`, `query: str`, `project_id: UUID | None`, `temporal_hint: str | None`, `timezone: str | None`, `limit: int` | `briefs: list[Ref]`, `checkpoints: list[Ref]`, `topic_links: list[Ref]`, `ranked_context: list[ContextItem]`, `explanation: str` | Read-only, meaning/relationship first; temporal hint is optional. `ValidationError`, `NotFoundError`, `UnavailableError`. |
| Memory `write_checkpoint` / `build_brief` | `conversation_id: UUID`, `through_message_id: UUID`, `brief_payload: BriefPayload`, `reason: str` | `brief_id: UUID`, `checkpoint_id: UUID`, `version_number: int` | Memory service owns transaction; discussion remains non-authoritative. `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Project `create_project` / `update_project` | `CreateProjectRequest` and `UpdateProjectRequest` are distinct; `framework: ProjectFramework`, `instructions: ProjectInstructions` | Distinct `ProjectCreated` and `ProjectUpdated` response types | Owner-authorized; Project service owns transaction. `ValidationError`, `PermissionDenied`, `ConflictError`, `IntegrityError`. |
| Project `associate_conversation` | `project_id: UUID`, `conversation_id: UUID`, `association_type: Literal['primary','related','reference']`, `association_status: Literal['proposed','accepted','rejected']` | `project_id: UUID`, `conversation_id: UUID`, `association_status: AssociationStatus`, `idempotent_replay: bool` | Sole authoritative relation; owner acceptance required for proposed links. `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Conversation `create_conversation` / `append_message` | Distinct `CreateConversationRequest` and `AppendMessageRequest`; `metadata: MessageMetadata` | Distinct `ConversationCreated` and `MessageAppended` response types | Conversation service owns message sequence transaction. `ValidationError`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Conversation `rename` / `archive` / `pin` / `search` | `conversation_id: UUID | None`, `title: str | None`, `pinned: bool | None`, `query: str | None`, `page: Page | None` | `conversation_id: UUID | None`, `status: str | None`, `pinned: bool | None`, `hits: list[ConversationHit]`, `next_cursor: str | None` | Owner-only mutations; confirmed delete maps to archive by default. `ValidationError`, `NotFoundError`, `PermissionDenied`, `ConflictError`. |
| Research `research` | `question: str`, `context_refs: list[Ref]`, `freshness_requirement: FreshnessRequirement`, `source_constraints: list[SourceConstraint]`, `conversation_id: UUID | None` | `sources: list[ResearchSource]`, `findings: list[ResearchFindingRef]`, `citations: list[Citation]`, `unavailable: bool`, `warnings: list[Warning]` | Research owns cache/source/finding writes; cannot Library/Ledger write. `ResearchError`, `UnavailableError`, `TimeoutError`, `ValidationError`. |
| Source Intake `ingest_source` | `source_type: str`, `source_location: str | None`, `staged_blob_ref: str`, `expected_hash: str`, `media_type: str`, `owner_instruction: str | None`, `retrieved_at: datetime`, `timezone: str | None`, `conversation_id: UUID | None`, `permanent_retention: bool` | `source_intake_id: UUID`, `content_ref: str`, `content_hash: str`, `content_size: int`, `retention_status: str`, `integrity_ok: bool` | Source service owns blob publication and metadata commit. `ValidationError`, `PermissionDenied`, `IntegrityError`, `UnavailableError`. |
| Findings `record_finding` / `resolve_finding` | `finding_id: UUID | None`, category, target refs, description, explanation, provenance, supporting refs, suggestions, status/reason | `finding_id: UUID`, `status: str`, `history_id: UUID`, `updated_at: datetime` | Finding service owns finding/history transaction; no authority change. `ValidationError`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Model Manager `generate` / `stream` | `model_alias: Literal['dolphin','qwen']`, `prompt: str`, `context: list[ContextItem]`, `options: GenerationOptions`, `stream: bool`, `cancel_token: str | None` | `model_id: str`, `model_version: str`, `content: str | StreamEvent`, `finish_reason: str`, `elapsed_ms: int` | Ollama adapter only; no persistent intellectual writes. `ModelError`, `UnavailableError`, `TimeoutError`, `ValidationError`. |
| Quality Gate `validate_response` | `request: ReasoningRequestRef`, `response_text: str`, `context_refs: list[Ref]`, `research_status: str`, `gate_pass: int` | `check_results: list[GateCheckResult]`, `deterministic_failures: list[int]`, `bounded_llm_invoked: bool`, `correction_instruction: str | None`, `action: Literal['return','regenerate','owner_flag']` | Gate owns validation record; at most one regeneration is orchestrated; gate cannot alter Ledger. `GateFailure`, `ModelError`, `IntegrityError`. |

`DocumentCreate`, `DocumentEdit`, `PositionRevisionPayload`, `DefencePackage`, `BriefPayload`, `ContextItem`, `NodeRefAndPayload`, `RelationshipRef`, `ValidationIssue`, `LibraryHit`, `ConversationHit`, `ResearchSource`, `ResearchFindingRef`, `GenerationOptions`, `StreamEvent`, `GateResult`, and `GateCheckResult` are typed value objects. Section 18.21 supplies the complete normative draft operation contracts and supersedes any abbreviated field groupings below. The exact original V1.13 contract section remains unavailable, so these completed types remain reconstructed proposals for owner review.

| Value object | Fields |
|---|---|
| `PositionRevisionPayload` | `canonical_statement: str`, `scope: str`, `qualifications: str`, `limitations: str`, `reconsideration_conditions: str`, `reason: str`, `argument_refs: list[UUID]`, `evidence_refs: list[UUID]`, `concept_refs: list[UUID]`, `objection_refs: list[UUID]`. |
| `DefencePackage` | `canonical_statement: str`, `argument_refs: list[UUID]`, `evidence_refs: list[UUID]`, `inference_summary: str`, `concept_refs: list[UUID]`, `objection_refs: list[UUID]`, `response_refs: list[UUID]`, `scope: str`, `qualifications: str`, `reconsideration_conditions: str`. |
| `BriefPayload` | `objective: str`, `subject: str`, `premises: list[str]`, `arguments: list[str]`, `decisions: list[str]`, `constraints: list[str]`, `progress: str`, `unresolved: list[str]`, `tasks: list[str]`, `active_challenge: str | None`. |
| `ContextItem` | `ref: Ref`, `content: str`, `relevance_reason: str`, `authority_class: str`, `provenance: list[Ref]`, `confidence: float | None`. |
| `NodeRefAndPayload` | `node_type: NodeType`, `node_id: UUID`, `node_version_id: UUID`, `payload: NodePayload` (discriminated union), `sources: list[Ref]`. |
| `RelationshipRef` | `relationship_id: UUID`, `source: Ref`, `target: Ref`, `relationship_type: str`, `strength: float | None`, `provenance: list[Ref]`. |
| `ValidationIssue` | `code: str`, `severity: Literal['error','warning']`, `message: str`, `refs: list[Ref]`. |
| `LibraryHit` / `ConversationHit` | Stable entity/version ID, title or snippet, matched location, status, ranking reason, and provenance refs. |
| `ResearchSource` | `source_id: UUID`, `url: str | None`, `title: str`, `publisher: str | None`, `publication_date: date | None`, `retrieved_at: datetime`, `content_hash: str | None`, `content_ref: str | None`, `metadata: ResearchSourceMetadata`. |
| `ResearchFindingRef` | `finding_id: UUID`, `source_id: UUID`, `claim_summary: str`, `claim_type: ClaimType`, `evaluation: Evaluation`, `created_at: datetime`. |
| `GenerationOptions` | `temperature: float`, `top_p: float`, `top_k: int`, `num_ctx: int`, `num_predict: int`, `seed: int | None`, `stop: list[str]`; values validated against local Model Manager settings. Numeric bounds/defaults are configurable and not fixed here. |
| `GateCheckResult` | `check_number: int (1..13)`, `classification: Literal['deterministic','semantic','both']`, `deterministic_status: Literal['passed','failed','not_applicable']`, `semantic_status: Literal['passed','failed','not_applicable','not_evaluated']`, `evaluation_method: Literal['deterministic','bounded_llm','both','none']`, `reason: str`, `evidence_refs: list[Ref]`, `correction: str | None`. |
| `GateResult` | `gate_id: UUID`, `response_id: UUID`, `pass_number: Literal[1,2]`, `check_results: tuple[GateCheckResult, ...]` (exactly 13, ordered 1–13), `deterministic_failures: tuple[int,...]`, `unevaluated_semantic_checks: tuple[int,...]`, `bounded_llm_invoked: bool`, `regenerated: bool`, `status: Literal['passed','failed','incomplete']`, `action: Literal['return','regenerate','owner_flag']`, `correction_instructions: str | None`, `created_at: datetime`. `passed` is allowed only when every required check was evaluated and passed. `incomplete` is not successful and must be surfaced as flagged. |

### 18.20 Request validation, permissions, and transaction ownership

All services first validate the common request envelope, supported contract version, UUID syntax, bounded payload size, and actor identity. Unknown authority-bearing fields are rejected rather than ignored. Each method applies the following domain validation before write:

| Service | Domain validation and permission | Transaction owner / writes |
|---|---|---|
| Governance/Profile | Profile schema validates; `expected_version` must match; only owner may update. | Governance service; settings/profile versions and audit. |
| Reasoning | Conversation exists; user message is non-empty; project belongs to an accepted association when project context is requested; model preference is Dolphin/Qwen or unset. | Orchestrator owns its orchestration log only; subordinate writers own authoritative transactions. |
| Compiler | Target knowledge version exists and is established/approved; compiler version supported; retry target failed/retryable. | Compiler owns run/doc/proposal records. |
| Intellectual Model | Node type is allowlisted; every entity/version/source ref resolves; candidate is validated before activation; expected active ID matches. | Model service owns node/model pointer transaction. |
| Knowledge Authority | All supplied references resolve and identify their exact versions; this service cannot write owner decisions. | Read-only. |
| Library | Exactly one typed text/blob content input; supported format; hash matches bytes; target and expected version/status match; actor is owner. Generate `client_action_id` before any mutation if omitted; persist it as NOT NULL/UNIQUE with fingerprint and response; same-key/same-fingerprint replays, same-key/different-fingerprint rejects. | Library service owns version/event/action/pointer/audit transaction. |
| Position Ledger | Position/proposal/assessment IDs resolve; proposal belongs to position; current-pointer expectation matches; only owner may decide; approval revision payload satisfies required fields. | Ledger service owns proposal decision, revision, approval, pointer and audit transaction. |
| Challenge Assessment | Conversation/message and position resolve; category/outcome from enum; evidence refs resolve; assessment does not mutate Ledger. | Challenge service owns assessment row; Ledger separately owns proposal/approval. |
| Conflict Management | Conflict type/status allowed; every record/version pair resolves; only owner may make final decision. | Conflict service owns case/assessment/audit transaction. |
| Persistent Memory | Conversation/message/brief refs resolve; checkpoint message and brief belong to same conversation; temporal hints use supplied timezone only when required. | Memory service owns brief/checkpoint/topic transaction. |
| Project Management | Project version expected; owner is actor; project/conversation refs resolve; status uses enumerated association states. | Project service owns project version and `project_conversations` writes. |
| Conversation Management | Role/status enum valid; sequence number allocated atomically; title and message lengths within configured limits; owner required for archive/pin/rename. | Conversation service owns message/history/pin transaction. |
| Live Research | Query non-empty; freshness and source constraints valid; external lookup time/budget bounded by owner settings. | Research service owns source/finding/cache writes. |
| Source Intake | Blob exists in staging; computed hash and declared size match; retention flag valid; source location/provenance fields validated; owner authorizes permanent retention. | Source Intake owns staged blob publication and intake metadata transaction. |
| Argument Findings | Category/status enum valid; at least one target; each target/evidence reference resolves; resolved state has summary/reason. | Findings service owns finding plus append-only history transaction. |
| Model Manager | Model alias maps to a configured Ollama model; generation options are allowed local settings; context is supplied by Orchestrator, not fetched by model adapter. | Model Manager owns no persistent intellectual records. |
| Response Quality Gate | Required request/context references present; check IDs limited to 1–13; pass sequence cannot exceed one regeneration; deterministic failure cannot be overridden. | Gate owns gate-result record; Orchestrator controls the single regeneration. |

These validation rules and type fields are technical design proposals to close the contract gap. The owner may amend them during specification review; they are not silently treated as prior approvals.

### 18.21 Normative complete typed service catalogue

This subsection is the normative request/response catalogue and supersedes abbreviated or grouped signatures in Sections 18.1–18.20. Each operation below has a distinct request and response type. A required field is non-null; `?` means optional. All requests extend `RequestMeta`; all responses extend `ResponseMeta`. DTOs are closed schemas: unknown fields are rejected, JSON values are parsed into the declared DTO before persistence, and no field is an untyped `object`/arbitrary metadata map.

**Shared and closed vocabularies.** `RequestMeta={request_id:UUID, contract_version:SemVer, actor_id:ActorId, correlation_id:UUID}`; `ActorId={kind:'owner'|'service', id:str}`. `ResponseMeta={request_id:UUID, contract_version:SemVer, outcome:'ok'|'partial'|'flagged', warnings:list[Warning], retryable:bool}`. `Warning={code:str, message:str, refs:list[Ref]}`. `Ref={entity_type:EntityType, entity_id:UUID, version_id:UUID?}`; `EntityType` is the fixed allowlist in 20.4. `Page={limit:int(1..200), cursor:str?}`. `ModelAlias='dolphin'|'qwen'`; `AuthorityLayer='constitution'|'behavioural_governance'|'custom_instructions'|'profile'`; `AuthorityRole='library_knowledge'|'ledger_position'|'compiled_representation'|'discussion'|'project_work'|'external_research'`. Existing Section 13–15 enums remain exact. `Citation={source:Ref, citation_text:str, locator:str?, publication_date:date?, retrieved_at:datetime?, evidence_type:EvidenceType?, claim_type:ClaimType}`. `ResearchFindingRef={finding_id:UUID, source_id:UUID, claim_summary:str, claim_type:ClaimType, evaluation:Evaluation, created_at:datetime}`. `Evaluation={methodology:str?, provenance:str, corroboration_status:CorroborationStatus, bias_notes:str?, confidence_status:ConfidenceStatus, rationale:str, evidence_type:EvidenceType, evaluated_at:datetime}`. `ContentInput=TextContent{content_text:str}|BlobContent{content_ref:str,content_hash:str}`; exactly one variant. `LibraryAction='create'|'upload'|'edit'|'replace'|'archive'|'restore'`. `AssociationType='primary'|'related'|'reference'`; `AssociationStatus='proposed'|'accepted'|'rejected'`. `ProjectStatus` and `ConversationStatus` use their Section 15 schema values. Proposed unresolved status types in 20.6 require owner confirmation before implementation.

**Governance and payload DTOs.** `GovernanceContext={profile_version:int?, profile:ProfileFields?, instructions_version:int?, instructions_text:str?, constitution_version:int?, constitution_text:str?, precedence:tuple[AuthorityLayer,...]}`. `ProfileFields={identity:str?, professional_background:str?, roles:list[str], expertise:list[str], interests:list[str], additional_context:str?}`. `ProfilePatch` has the same fields, each optional; at least one must be supplied. `ProjectFramework={entries:list[FrameworkEntry]}`; `FrameworkEntry={name:str, definition:str, relationships:list[str]}`. `ProjectInstructions={working_rules:list[str], editorial_direction:str?, constraints:list[str]}`. `MessageMetadata={model_alias:ModelAlias?, model_id:str?, model_version:str?, tool_name:str?, tool_call_id:str?, attachment_refs:list[Ref], turn_kind:'normal'|'research'|'tool'}`. `ResearchSourceMetadata={canonical_url:str?, content_type:str?, language:str?, publisher_id:str?, retrieval_method:str, cache_key:str?}`. `NodePayload` is a discriminated union: `ConceptPayload{canonical_label:str, definition:str, aliases:list[str]}`, `ClaimPayload{proposition:str, claim_type:ClaimType, confidence_status:ConfidenceStatus}`, `ArgumentPayload{scope:str, assumption_refs:list[Ref], premise_refs:list[Ref], inference_steps:list[InferenceStep], conclusion_ref:Ref}`, `EvidencePayload{evidence_type:EvidenceType, source_ref:Ref, methodology:str?, corroboration_status:CorroborationStatus, evaluation:Evaluation}`, or `ObjectionPayload{text:str, challenge_type:str, target_refs:list[Ref]}`. `InferenceStep={order:int, inference_type:str, description:str, conclusion_ref:Ref}`. `BriefPayload` is the Section 18.19 field list. `DefencePackage` and `PositionRevisionPayload` are the Section 18.19 field lists. `ResearchSource`, `ContextItem`, `LibraryHit`, `ConversationHit`, `NodeRefAndPayload`, `RelationshipRef`, `ValidationIssue`, `GenerationOptions`, `GateCheckResult`, and `GateResult` use the exact fields defined in Sections 18.19 and 24; duplicate aliases do not create alternate shapes.

**Remaining value types and enums.** `NodeType='concept'|'claim'|'argument'|'evidence'|'objection'`; `CompilerStatus='queued'|'running'|'validated'|'failed'|'superseded'`; `CompileState='not-required'|'pending'|'succeeded'|'failed'`; `KnowledgeStatus` is the Section 13 Library status enum; `PositionStatus` is the five Section 8 Ledger statuses; `ChallengeCategory` and `AssessmentOutcome` use Section 8; `ConflictType` and `ConflictStatus` use Section 8.2; `ProjectStatus='active'|'archived'|'deleted'`; `ConversationStatus='active'|'archived'|'deleted'`; `MessageRole='system'|'user'|'assistant'|'tool'`; `FindingCategory` and `FindingStatus` use Section 14.2. `ConflictSeverity` and other unapproved state types use only the proposed vocabularies in 20.6 and cannot be enforced as approved policy until confirmed. `FreshnessRequirement={require_live:bool, maximum_age_seconds:int?, event_date:date?, rationale:str}`; `SourceConstraint={allow_domains:list[str], deny_domains:list[str], source_types:list[str], minimum_independent_sources:int?}`. `ResearchStatus='not_required'|'completed'|'unavailable'|'incomplete'`; `SourceType` is a non-empty, length-bounded classification string until an owner-approved taxonomy exists. `DocumentFormat` is an allowlisted non-empty format identifier; its supported values remain the upload-format owner decision in Section 26.3. `SourceIntakeSummary={source_intake_id:UUID, source_type:str, content_hash:str, retrieved_at:datetime, retention_status:str, approval_status:str, integrity_state:'verified'|'missing'|'corrupt'}`. `ProjectConversationRef={project_id:UUID, conversation_id:UUID, association_type:AssociationType, association_status:AssociationStatus}`; `ProjectHit={project_id:UUID, name:str, description:str, status:ProjectStatus, relevance_reason:str}`. `InstalledModel={alias:ModelAlias, model_id:str, digest:str?, installed:bool, loaded:bool}`; `FinishReason='stop'|'length'|'cancelled'|'error'`; `StreamEvent={sequence:int, delta:str, finished:bool, created_at:datetime}`. `CheckpointType`, `TopicLinkType`, `TopicLinkOrigin`, and evidence evaluation vocabularies with no approved source remain non-empty typed strings validated for length/provenance; any proposed enumeration is owner-review material, not an implicit decision. `ErrorCode` is the union of common Section 18.18 errors and the specific errors named in the operation table; `FieldError={field_path:str, code:str, message:str}`.

**Compiler evaluation DTOs.** `CorpusSelection={source_refs:list[Ref], inclusion_criteria:str, selected_spans:list[SourceSpan]}`; `SourceSpan={start_offset:int?, end_offset:int?, page_number:int?, anchor:str?}` with at least one stable locator. `GoldAnnotation={concepts:list[GoldConcept], claims:list[GoldClaim], evidence:list[GoldEvidence], arguments:list[GoldArgument], objections:list[GoldObjection], relationships:list[GoldRelationship]}`; `GoldConcept={canonical_label:str, definition:str, source_span:SourceSpan}`; `GoldClaim={proposition:str, claim_type:ClaimType, source_span:SourceSpan}`; `GoldEvidence={evidence_type:EvidenceType, source_ref:Ref, evaluation:Evaluation, source_span:SourceSpan}`; `GoldArgument={premise_refs:list[Ref], inference_steps:list[InferenceStep], conclusion_ref:Ref, source_span:SourceSpan}`; `GoldObjection={text:str, target_refs:list[Ref], source_span:SourceSpan}`; `GoldRelationship={source:Ref, target:Ref, relationship_type:str, source_span:SourceSpan}`. `EvaluationThresholdRule={metric:'claim_precision'|'claim_recall'|'claim_f1'|'argument_structure_accuracy'|'objection_target_accuracy'|'relationship_precision'|'relationship_recall', split:'development'|'held_out'|'both', aggregation:'micro'|'macro', operator:'minimum', value:float(0..1)}`. A threshold configuration contains only explicitly owner-entered rules; no metric, split, aggregation, or numeric cutoff is implied when absent. Every item references typed content and provenance; no inferred unlabelled facts. `EvaluationInstanceResult={instance_id:UUID, corpus_version:int, annotation_set_id:UUID, annotation_version:int, split:'development'|'held_out', claim_tp:int, claim_fp:int, claim_fn:int, claim_precision:float?, claim_recall:float?, claim_f1:float?, argument_steps_correct:int, argument_steps_total:int, objection_targets_correct:int, objection_targets_total:int, relationship_tp:int, relationship_fp:int, relationship_fn:int, notes:str?}`. `EvaluationAggregate={split:'development'|'held_out', metric:str, aggregation:'micro'|'macro', numerator:float, denominator:float, value:float?, sample_count:int, result_set_hash:str, aggregation_engine_version:str}`. Matching/annotation schemas are versioned by `protocol_version` and corpus/annotation-set versions; the table definitions in 13.6 are the persistence contract.

**Response value shapes.** `PositionRecord={position_id:UUID,title:str,status:PositionStatus,current_revision_id:UUID?}`; `PositionRevision={revision_id:UUID,position_id:UUID,revision_number:int,canonical_statement:str,scope:str,qualifications:str,limitations:str,reconsideration_conditions:str,reason:str}`; `ContextItem={ref:Ref,content:str,relevance_reason:str,authority_class:AuthorityRole,provenance:list[Ref],confidence:float?}`; `LibraryHit={knowledge_id:UUID,version_id:UUID,title:str,snippet:str,matched_location:str,status:KnowledgeStatus,ranking_reason:str,provenance:list[Ref]}`; `ConversationHit={conversation_id:UUID,message_id:UUID?,title:str,snippet:str,matched_location:str,ranking_reason:str,provenance:list[Ref]}`; `FindingSummary={finding_id:UUID,category:FindingCategory,status:FindingStatus,description:str,target_refs:list[Ref],updated_at:datetime}`; `FieldError` and `Warning` are defined above. Pagination cursors are opaque, server-issued values and are not authority references.

`EvaluationMetric='claim_precision'|'claim_recall'|'claim_f1'|'argument_structure_accuracy'|'objection_target_accuracy'|'relationship_precision'|'relationship_recall'`. `EvaluationThresholdRule.metric`, `EvaluationAggregate.metric`, and `EvaluationRuleResult.metric` use this exact closed vocabulary, matching the database CHECK constraint.

`EvaluationRuleResult={metric:EvaluationMetric, split:'development'|'held_out'|'both', aggregation:'micro'|'macro', operator:'minimum', configured_value:float, observed_value:float?, outcome:'pass'|'fail'|'not_evaluated', reason:str}`. This records every configured threshold rule against the immutable aggregate/result set; it does not supply or imply owner threshold values.

| Operation | Request type and fields (in addition to `RequestMeta`) | Response type and fields (in addition to `ResponseMeta`) | Permission, validation, transaction owner, operation errors |
|---|---|---|---|
| Governance `get_settings` | `ProfileContextRequest{purpose:str, channel:str?, include_profile:bool, include_instructions:bool, include_constitution:bool}` | `ProfileContextResponse{context:GovernanceContext}` | Any authorized internal caller; validate purpose/channel. Read-only. `ValidationError`, `UnavailableError`. |
| Governance `update_profile` | `ProfileUpdateRequest{profile_patch:ProfilePatch, expected_version:int, change_note:str}` | `ProfileUpdateResponse{profile_id:UUID, new_version:int, audit_id:UUID}` | Owner only; optimistic version match; no Constitution/Instructions mutation. Governance transaction. `PermissionDenied`, `ValidationError`, `ConflictError`, `IntegrityError`. |
| Orchestrator `respond` | `ReasoningRequest{conversation_id:UUID, message:str, project_id:UUID?, model_preference:ModelAlias?, research_required:bool?}` | `ReasoningResponse{response_id:UUID, content:str, citations:list[Citation], assessment_id:UUID?, research_refs:list[Ref], gate_result:GateResult, expansion_passes:int(0..2 additional), model_id:str, outcome:'ok'|'partial'|'flagged'}` | User/owner; conversation and accepted Project association must exist; message non-empty. Orchestrator owns orchestration log only; downstream services own writes. `ValidationError`, `NotFoundError`, `UnavailableError`, `TimeoutError`, `ResearchError`, `ModelError`. |
| Compiler `compile` | `CompileRequest{knowledge_version_id:UUID, force:bool}` | `CompileRunResponse{compiler_run_id:UUID, run_status:CompilerStatus, proposal_ids:list[UUID], processed_refs:list[Ref], failure_reason:str?}` | System/compiler actor; input version must be approved/established; Compiler transaction. `NotFoundError`, `ValidationError`, `CompilationError`, `IntegrityError`. |
| Compiler `retry` | `CompileRetryRequest{compiler_run_id:UUID, retry_reason:str, retry_id:UUID}` | `CompileRetryResponse{compiler_run_id:UUID, retry_of:UUID, run_status:CompilerStatus, proposal_ids:list[UUID], processed_refs:list[Ref], failure_reason:str?}` | System/compiler actor; only failed/retryable run; retry ID idempotent. Compiler transaction. `NotFoundError`, `ConflictError`, `CompilationError`, `IntegrityError`. |
| Compiler `register_evaluation_corpus` | `EvaluationCorpusRequest{name:str, source_refs:list[Ref], selection_manifest:CorpusSelection, owner_note:str?}` | `EvaluationCorpusResponse{corpus_id:UUID, corpus_version:int, corpus_hash:str, annotation_set_id:UUID, annotation_version:int, annotation_hash:str, instance_count:int}` | Owner only; sources/versions resolve; corpus and initial empty annotation snapshot are immutable. Evaluation repository transaction. `PermissionDenied`, `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Compiler `annotate_evaluation_instance` | `EvaluationAnnotationRequest{corpus_id:UUID, corpus_version:int, corpus_hash:str, annotation_set_id:UUID, expected_annotation_version:int, source_ref:Ref, source_span:SourceSpan, split:'development'|'held_out', expected_annotation:GoldAnnotation, owner_confidence:str, owner_note:str?}` | `EvaluationAnnotationResponse{instance_id:UUID, corpus_id:UUID, corpus_version:int, corpus_hash:str, annotation_set_id:UUID, annotation_version:int, annotation_hash:str}` | Owner only; supplied corpus ID/version/hash and annotation-set ID/version must match; confidence is non-empty/length-bounded and provenance-recorded pending confirmation of its proposed values in 20.6; append a complete immutable annotation-set snapshot and instance rows; held-out labels unavailable to tuning/model prompt. Evaluation repository transaction. `PermissionDenied`, `ValidationError`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Compiler `run_evaluation` | `CompilerEvaluationRequest{corpus_id:UUID, corpus_version:int, corpus_hash:str, annotation_set_id:UUID, annotation_version:int, annotation_hash:str, candidate_model_version_id:UUID, candidate_manifest_hash:str, compiler_version:str, representation_schema_version:str, protocol_version:str, selected_split:'development'|'held_out'|'both', threshold_config_id:UUID?, threshold_config_hash:str?}` | `CompilerEvaluationResponse{evaluation_run_id:UUID, corpus_id:UUID, corpus_version:int, corpus_hash:str, annotation_set_id:UUID, annotation_version:int, annotation_hash:str, candidate_model_version_id:UUID, candidate_manifest_hash:str, selected_split:'development'|'held_out'|'both', status:'running'|'completed'|'failed', threshold_config_id:UUID?, threshold_config_hash:str?, threshold_decision_id:UUID?, threshold_result:'pass'|'fail'|'not_evaluated', results_manifest_hash:str?, instance_results:list[EvaluationInstanceResult], aggregates:list[EvaluationAggregate], rule_results:list[EvaluationRuleResult], unresolved_count:int, low_confidence_count:int}` | Evaluation service only; owner authorizes exact corpus/annotation snapshot and candidate; all IDs, versions and hashes must match immutable records; held-out labels are evaluation-only and sealed from tuning. Threshold ID/hash must be supplied together. No threshold config means no threshold decision row and result `not_evaluated`. Evaluation/completion transaction. `PermissionDenied`, `NotFoundError`, `ValidationError`, `ConflictError`, `EvaluationError`, `IntegrityError`. |
| Compiler `get_evaluation` | `EvaluationRunQuery{evaluation_run_id:UUID}` | `CompilerEvaluationResponse` with stored exact run/results/aggregates | Owner or authorized compiler reviewer; read-only; no mutation. `PermissionDenied`, `NotFoundError`, `IntegrityError`. |
| Intellectual Model `retrieve` | `ModelQuery{query:str, node_types:list[NodeType], position_id:UUID?, limit:int(1..200), model_version_id:UUID?}` | `ModelContext{active_model_version_id:UUID, nodes:list[NodeRefAndPayload], edges:list[RelationshipRef], provenance:list[Ref]}` | Authorized internal caller; allowlisted node types and exact refs. Read-only. `ValidationError`, `UnavailableError`, `IntegrityError`. |
| Intellectual Model `freeze_candidate_proposals` | `CandidateProposalMembershipRequest{candidate_model_version_id:UUID, proposal_ids:list[UUID]}` | `CandidateProposalMembershipResponse{candidate_model_version_id:UUID, proposal_ids:list[UUID], proposal_membership_hash:str, frozen_at:datetime, audit_id:UUID}` | Authorized Compiler/Model service actor; one Model-service transaction inserts, hashes, freezes and audits exact membership before manifest construction. Does not grant owner approval. `NotFoundError`, `ValidationError`, `ConflictError`, `IntegrityError`. |
| Intellectual Model `validate_candidate` | `CandidateModelRequest{compiler_run_id:UUID, candidate_node_refs:list[Ref], proposal_membership_hash:str}` | `ModelValidation{model_version_id:UUID, validation_run_id:UUID, manifest_hash:str, proposal_membership_hash:str, result:'passed'|'failed', issues:list[ValidationIssue]}` | Compiler/Model service; requires frozen mapping and validates the complete manifest against exact membership/hash, references and existing proposal-approval state. Model service records both hashes. `NotFoundError`, `ValidationError`, `IntegrityError`. |
| Intellectual Model `review_candidate` | `ModelReviewRequest{model_version_id:UUID, manifest_hash:str, proposal_membership_hash:str, validation_run_id:UUID, decision:'approved'|'rejected', owner_note:str}` | `ModelReviewResponse{review_id:UUID, model_version_id:UUID, manifest_hash:str, proposal_membership_hash:str, validation_run_id:UUID, decision:str, audit_id:UUID}` | Owner only; version, manifest hash, proposal-membership hash and validation run must match; approval requires `result='passed'`; decision is terminal and append-only. Review and audit are one Model-service transaction. `PermissionDenied`, `NotFoundError`, `ValidationFailed`, `ConflictError`, `IntegrityError`. |
| Intellectual Model `activate_validated` | `ValidatedModelVersion{candidate_model_version_id:UUID, manifest_hash:str, proposal_membership_hash:str, validation_run_id:UUID, review_id:UUID, expected_active_version_id:UUID?}` | `ModelVersionResponse{active_model_version_id:UUID, retired_model_version_id:UUID?, manifest_hash:str, proposal_membership_hash:str, audit_id:UUID}` | Owner-authorized activation service only; exact manifest and proposal-membership hashes, passing validation, approved owner review, every included proposal still approved, and expected-active compare required. Atomic model transaction. `PermissionDenied`, `NotFoundError`, `ApprovalRequired`, `ValidationFailed`, `ConflictError`, `IntegrityError`. |
| Knowledge Authority `classify_authority` | `AuthorityQuery{query:str, refs:list[Ref]}` | `AuthorityResponse{authoritative_records:list[Ref], record_roles:list[AuthorityRole], conflict_ids:list[UUID], explanation:str}` | Authorized internal caller; references resolve to exact versions. Read-only. `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Knowledge Authority `validate_promotion` | `PromotionRequest{source_ref:Ref, target_knowledge_id:UUID?, owner_action:LibraryAction}` | `PromotionValidation{eligible:bool, required_owner_action:LibraryAction, blockers:list[str]}` | Internal advisory call; cannot approve or write. Read-only. `ValidationError`, `NotFoundError`. |
| Library `create_document` | `DocumentCreate{title:str, content:ContentInput, format:DocumentFormat, change_summary:str, source_refs:list[Ref], client_action_id:UUID?}` | `DocumentCreated{knowledge_id:UUID, version_id:UUID, event_id:UUID, approval_id:UUID, client_action_id:UUID, compile_status:CompileState, idempotent_replay:bool}` | Owner only; exactly one text/blob content input, supported format/hash; generate key if omitted. Library transaction. `PermissionDenied`, `ValidationError`, `IdempotencyConflict`, `IntegrityError`, `UnavailableError`. |
| Library `upload_document` | `DocumentUpload{title:str, staged_blob_ref:str, expected_hash:str, media_type:str, format:DocumentFormat, change_summary:str, source_refs:list[Ref], client_action_id:UUID?}` | `DocumentUploaded{knowledge_id:UUID, version_id:UUID, event_id:UUID, approval_id:UUID, client_action_id:UUID, content_hash:str, compile_status:CompileState, idempotent_replay:bool}` | Owner only; staged blob exists, media/format supported, computed hash matches, generate key if omitted. Library transaction plus atomic blob publication. `PermissionDenied`, `ValidationError`, `IdempotencyConflict`, `IntegrityError`, `UnavailableError`. |
| Library `save_version` | `DocumentEdit{knowledge_id:UUID, content:ContentInput, format:DocumentFormat, change_summary:str, source_refs:list[Ref], expected_current_version_id:UUID, client_action_id:UUID?}` | `VersionSaved{knowledge_id:UUID, version_id:UUID, event_id:UUID, approval_id:UUID, current_version_id:UUID, client_action_id:UUID, compile_status:CompileState, idempotent_replay:bool}` | Owner only; expected-current compare and content/hash validation; generate key if omitted. Library transaction. Same errors as create plus `ConflictError`. |
| Library `archive_document` | `ArchiveRequest{knowledge_id:UUID, expected_status:KnowledgeStatus, owner_note:str, client_action_id:UUID?}` | `DocumentArchived{knowledge_id:UUID, status:KnowledgeStatus, event_id:UUID, audit_id:UUID, client_action_id:UUID, idempotent_replay:bool}` | Owner only; expected status; archive is soft-delete. Library transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IdempotencyConflict`, `IntegrityError`. |
| Library `restore_document` | `RestoreRequest{knowledge_id:UUID, expected_status:KnowledgeStatus, owner_note:str, client_action_id:UUID?}` | `DocumentRestored{knowledge_id:UUID, status:KnowledgeStatus, event_id:UUID, audit_id:UUID, client_action_id:UUID, idempotent_replay:bool}` | Owner only; archived item and dependencies validated. Library transaction. Same errors as archive. |
| Library `search_library` | `LibrarySearch{query:str, category_ids:list[UUID], tag_ids:list[UUID], include_archived:bool, page:Page}` | `LibrarySearchResponse{items:list[LibraryHit], next_cursor:str?}` | Authorized user; query and page limits validated. Read-only. `ValidationError`, `UnavailableError`. |
| Ledger `get_position` | `PositionQuery{position_id:UUID}` | `PositionResponse{position:PositionRecord, current_revision:PositionRevision, defence_package:DefencePackage, history:list[Ref]}` | Authorized caller; exact current revision and matching approval required. Read-only. `NotFoundError`, `IntegrityError`. |
| Ledger `propose_revision` | `RevisionProposal{position_id:UUID, assessment_id:UUID, proposed_revision:PositionRevisionPayload, reason:str, evidence_refs:list[Ref]}` | `ProposalResponse{proposal_id:UUID, status:'proposed', active_revision_id:UUID?}` | Challenge/authorized owner; assessment must address the position; does not change active status. Ledger transaction. `ValidationError`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Ledger `decide_revision` | `RevisionDecision{proposal_id:UUID, decision:'approved'|'rejected', owner_note:str, expected_current_revision_id:UUID?}` | `RevisionDecisionResponse{proposal_id:UUID, decision:str, resulting_revision_id:UUID?, current_revision_id:UUID?, audit_id:UUID}` | Owner only; proposal pending, pointer compare, complete revision payload. Ledger transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Challenge `assess` | `ChallengeRequest{conversation_id:UUID, message_id:UUID, position_id:UUID, challenge_text:str, evidence_refs:list[Ref]}` | `ChallengeAssessmentResponse{assessment_id:UUID, category:ChallengeCategory, outcome:AssessmentOutcome, defeat_condition:str?, rationale:str, revision_proposal_id:UUID?}` | Orchestrator/assessment service; message belongs to conversation; category/outcome enum; no Ledger mutation. Assessment transaction. `ValidationError`, `NotFoundError`, `ResearchError`, `IntegrityError`. |
| Conflict `open_case` | `ConflictCandidate{conflict_type:ConflictType, summary:str, refs:list[Ref], detection_method:str, rationale:str, severity:ConflictSeverity}` | `ConflictOpened{conflict_id:UUID, status:ConflictStatus, record_ids:list[UUID]}` | Conflict detector/service; every exact record/version validated. Conflict transaction. `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Conflict `record_assessment` | `ConflictAssessmentRequest{conflict_id:UUID, assessment:str, evidence_refs:list[Ref], proposed_action:str?}` | `ConflictAssessmentResponse{conflict_id:UUID, assessment_id:UUID, status:ConflictStatus}` | Authorized examiner; append-only assessment; no resolution. Conflict transaction. `NotFoundError`, `ValidationError`, `IntegrityError`. |
| Conflict `decide_case` | `ConflictOwnerDecision{conflict_id:UUID, owner_decision:str, owner_note:str, expected_status:ConflictStatus}` | `ConflictDecisionResponse{conflict_id:UUID, status:ConflictStatus, audit_id:UUID}` | Owner only; decision and status transition validated; Conflict transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Memory `build_brief` | `BuildBriefRequest{conversation_id:UUID, through_message_id:UUID, brief_payload:BriefPayload}` | `BriefBuilt{brief_id:UUID, version_number:int}` | Memory service; message belongs to conversation, version increments atomically. Memory transaction. `NotFoundError`, `ValidationError`, `IntegrityError`. |
| Memory `write_checkpoint` | `WriteCheckpointRequest{conversation_id:UUID, message_id:UUID, brief_id:UUID, checkpoint_type:CheckpointType}` | `CheckpointWritten{checkpoint_id:UUID, message_id:UUID, brief_id:UUID}` | Memory service; message and brief belong to same conversation. Memory transaction. `NotFoundError`, `ValidationError`, `IntegrityError`. |
| Memory `retrieve_context` | `ContextRetrievalRequest{conversation_id:UUID, query:str, project_id:UUID?, temporal_hint:str?, timezone:str?, limit:int(1..200)}` | `ContextRetrievalResponse{briefs:list[Ref], checkpoints:list[Ref], topic_links:list[Ref], ranked_context:list[ContextItem], explanation:str, unresolved_gaps:list[str]}` | Orchestrator; temporal phrase uses supplied/owner timezone; meaning/relationship first. Read-only. `ValidationError`, `NotFoundError`, `UnavailableError`. |
| Memory `record_topic_link` | `TopicLinkRequest{topic_id:UUID, conversation_id:UUID, message_id:UUID?, brief_id:UUID?, link_type:TopicLinkType, confidence:float?, origin:TopicLinkOrigin}` | `TopicLinkResponse{topic_link_id:UUID, topic_id:UUID, conversation_id:UUID}` | Memory service; at least one message/brief, each belongs to conversation; confidence 0..1. Memory transaction. `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Projects `create_project` | `CreateProjectRequest{name:str, description:str, objectives:str, framework:ProjectFramework, instructions:ProjectInstructions, progress:str}` | `ProjectCreated{project_id:UUID, version_id:UUID, version_number:int, status:ProjectStatus}` | Owner only; required name, schema-valid framework/instructions. Project transaction. `PermissionDenied`, `ValidationError`, `IntegrityError`. |
| Projects `update_project` | `UpdateProjectRequest{project_id:UUID, expected_version:int, name:str, description:str, objectives:str, framework:ProjectFramework, instructions:ProjectInstructions, progress:str}` | `ProjectUpdated{project_id:UUID, version_id:UUID, version_number:int, status:ProjectStatus}` | Owner only; version compare. Project transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `ValidationError`, `IntegrityError`. |
| Projects `get_project` | `ProjectQuery{project_id:UUID, include_archived:bool}` | `ProjectResponse{project_id:UUID, version_id:UUID, version_number:int, status:ProjectStatus, associated_conversations:list[ProjectConversationRef], document_refs:list[Ref], memory_refs:list[Ref]}` | Authorized caller; no writes. `NotFoundError`, `IntegrityError`. |
| Projects `associate_conversation` | `AssociateConversationRequest{project_id:UUID, conversation_id:UUID, action:'propose'|'accept'|'reject'|'change_type', association_type:AssociationType, expected_status:AssociationStatus?, expected_type:AssociationType?}` | `ProjectConversationResponse{project_id:UUID, conversation_id:UUID, association_type:AssociationType, association_status:AssociationStatus, idempotent_replay:bool}` | Internal service may propose; owner required to accept/reject/change type. New pair must use `propose`; accept/reject/type changes require expected current values (compare-and-swap). Unique pair; Project transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `ValidationError`, `IntegrityError`. |
| Projects `set_project_status` | `SetProjectStatusRequest{project_id:UUID, expected_status:ProjectStatus, new_status:ProjectStatus, owner_note:str}` | `ProjectStatusChanged{project_id:UUID, status:ProjectStatus, audit_id:UUID}` | Owner only; allowed transition and dependency rules. Project transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Projects `search_projects` | `ProjectSearch{query:str, status:ProjectStatus?, page:Page}` | `ProjectSearchResponse{items:list[ProjectHit], next_cursor:str?}` | Authorized caller; query/page validated. Read-only. `ValidationError`, `UnavailableError`. |
| Conversation `create_conversation` | `CreateConversationRequest{title:str?, project_id:UUID?, association_type:AssociationType?}` | `ConversationCreated{conversation_id:UUID, title:str, status:ConversationStatus, project_association:ProjectConversationRef?}` | Owner; if `project_id` is supplied, `association_type` is required and the explicit owner action creates an accepted relation; otherwise none. Conversation transaction, then Project service relation transaction with durable request/correlation IDs. `ValidationError`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Conversation `append_message` | `AppendMessageRequest{conversation_id:UUID, role:MessageRole, content:str, metadata:MessageMetadata}` | `MessageAppended{conversation_id:UUID, message_id:UUID, sequence_number:int, created_at:datetime}` | User/system actor permitted for its role; non-empty content; sequence allocated atomically. Conversation transaction. `ValidationError`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Conversation `rename_conversation` | `RenameConversationRequest{conversation_id:UUID, title:str, expected_title:str?}` | `ConversationRenamed{conversation_id:UUID, title:str, audit_id:UUID}` | Owner only; non-empty bounded title and optional compare. Conversation transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `ValidationError`. |
| Conversation `archive_conversation` | `ArchiveConversationRequest{conversation_id:UUID, expected_status:ConversationStatus, confirmed:bool}` | `ConversationArchived{conversation_id:UUID, status:ConversationStatus, audit_id:UUID}` | Owner only; confirmation required; soft delete. Conversation transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Conversation `restore_conversation` | `RestoreConversationRequest{conversation_id:UUID, expected_status:ConversationStatus}` | `ConversationRestored{conversation_id:UUID, status:ConversationStatus, audit_id:UUID}` | Owner only; must be archived/deleted and restorable. Conversation transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Conversation `set_pinned` | `SetPinnedRequest{conversation_id:UUID, pinned:bool}` | `PinStateResponse{conversation_id:UUID, pinned:bool, pinned_at:datetime?}` | Owner only; pinning changes access only, not authority. Conversation transaction. `PermissionDenied`, `NotFoundError`, `IntegrityError`. |
| Conversation `search_conversations` | `ConversationSearch{query:str, status:ConversationStatus?, page:Page}` | `ConversationSearchResponse{hits:list[ConversationHit], next_cursor:str?}` | Owner; title/content search, no mandatory date/reference. Read-only. `ValidationError`, `UnavailableError`. |
| Conversation `list_project_conversations` | `ProjectConversationListRequest{project_id:UUID, association_status:AssociationStatus?, page:Page}` | `ProjectConversationListResponse{items:list[ProjectConversationRef], next_cursor:str?}` | Authorized caller; joins only `project_conversations`. Read-only. `NotFoundError`, `ValidationError`. |
| Research `research` | `ResearchRequest{question:str, context_refs:list[Ref], freshness_requirement:FreshnessRequirement, source_constraints:list[SourceConstraint], conversation_id:UUID?}` | `ResearchResponse{sources:list[ResearchSource], findings:list[ResearchFindingRef], citations:list[Citation], unavailable:bool, warnings:list[Warning]}` | Orchestrator; bounded query/time budget and freshness validation. Research transaction. `ResearchError`, `UnavailableError`, `TimeoutError`, `ValidationError`. |
| Research `evaluate_source` | `EvaluateSourceRequest{source_id:UUID, claim_summary:str, claim_type:ClaimType, evidence_refs:list[Ref]}` | `SourceEvaluationResponse{evaluation:Evaluation, finding_ref:ResearchFindingRef}` | Research service; source exists, evaluation records method/provenance. Research transaction. `NotFoundError`, `ValidationError`, `ResearchError`, `IntegrityError`. |
| Research `get_cached_source` | `CachedSourceRequest{cache_key:str, required_freshness:FreshnessRequirement}` | `CachedSourceResponse{source:ResearchSource?, cache_state:'fresh'|'stale'|'miss', warnings:list[Warning]}` | Authorized caller; does not represent cache as permanent authority. Read-only. `ValidationError`, `UnavailableError`. |
| Source Intake `ingest_source` | `IngestSourceRequest{source_type:SourceType, source_location:str?, staged_blob_ref:str, expected_hash:str, media_type:str, owner_instruction:str?, retrieved_at:datetime, timezone:str?, conversation_id:UUID?, permanent_retention:bool}` | `SourceIngested{source_intake_id:UUID, content_ref:str, content_hash:str, content_size:int, retention_status:RetentionStatus, integrity_ok:bool}` | Owner-authorized intake; staged bytes/hash/size verified before DB reference. Source Intake transaction plus blob publish. `PermissionDenied`, `ValidationError`, `IntegrityError`, `UnavailableError`. |
| Source Intake `verify_snapshot` | `VerifySnapshotRequest{source_intake_id:UUID}` | `SnapshotVerificationResponse{source_intake_id:UUID, expected_hash:str, actual_hash:str?, integrity_ok:bool, availability:'available'|'missing'|'corrupt', checked_at:datetime}` | Authorized owner/system; read and hash bytes. Read-only except verification audit. `NotFoundError`, `UnavailableError`, `IntegrityError`. |
| Source Intake `link_to_knowledge` | `LinkIntakeRequest{source_intake_id:UUID, knowledge_id:UUID, knowledge_version_id:UUID, relationship:str}` | `IntakeKnowledgeLinkResponse{source_intake_id:UUID, knowledge_id:UUID, knowledge_version_id:UUID, link_id:UUID}` | Owner Library action required; exact version same parent; does not promote or create Library material. Source Intake transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Source Intake `list_intake_records` | `IntakeListRequest{query:str?, retention_status:RetentionStatus?, page:Page}` | `IntakeListResponse{items:list[SourceIntakeSummary], next_cursor:str?}` | Owner only; read-only. `ValidationError`, `UnavailableError`. |
| Source Intake `request_retention_change` | `RetentionChangeRequest{source_intake_id:UUID, requested_retention:bool, reason:str, confirmed:bool}` | `RetentionChangeResponse{source_intake_id:UUID, retention_status:RetentionStatus, audit_id:UUID}` | Owner only; dependencies/backups checked; permanent snapshot is not released without explicit approved retention action. Source Intake transaction. `PermissionDenied`, `NotFoundError`, `ConflictError`, `IntegrityError`. |
| Findings `record_finding` | `RecordFindingRequest{category:FindingCategory, target_refs:list[Ref], description:str, explanation:str, provenance:list[Ref], supporting_refs:list[Ref], suggestions:list[str]}` | `FindingRecorded{finding_id:UUID, status:FindingStatus, history_id:UUID, updated_at:datetime}` | Reasoning/Findings service; at least one valid target; no authority mutation. Findings transaction. `ValidationError`, `NotFoundError`, `IntegrityError`. |
| Findings `update_finding_status` | `UpdateFindingStatusRequest{finding_id:UUID, expected_status:FindingStatus, new_status:FindingStatus, reason:str, evidence_refs:list[Ref]}` | `FindingStatusUpdated{finding_id:UUID, status:FindingStatus, history_id:UUID}` | Authorized owner/service; allowed transition; append history. Findings transaction. `NotFoundError`, `ConflictError`, `ValidationError`, `IntegrityError`. |
| Findings `resolve_finding` | `ResolveFindingRequest{finding_id:UUID, expected_status:FindingStatus, resolution_summary:str, reason:str, evidence_refs:list[Ref]}` | `FindingResolved{finding_id:UUID, status:FindingStatus, history_id:UUID, resolved_at:datetime}` | Owner or designated service; summary/reason required; append history. Findings transaction. `NotFoundError`, `ConflictError`, `ValidationError`, `IntegrityError`. |
| Findings `reopen_finding` | `ReopenFindingRequest{finding_id:UUID, reason:str, new_evidence_refs:list[Ref]}` | `FindingReopened{finding_id:UUID, status:FindingStatus, history_id:UUID}` | Owner or designated service; reason required; new event appended. Findings transaction. `NotFoundError`, `ConflictError`, `ValidationError`, `IntegrityError`. |
| Findings `list_findings` | `FindingSearch{target_ref:Ref?, category:FindingCategory?, status:FindingStatus?, page:Page}` | `FindingListResponse{items:list[FindingSummary], next_cursor:str?}` | Authorized caller; read-only. `ValidationError`, `UnavailableError`. |
| Model Manager `list_models` | `ListModelsRequest{}` | `ModelListResponse{models:list[InstalledModel]}` | Owner/system; configured Ollama query. Read-only. `UnavailableError`, `ModelError`. |
| Model Manager `check_availability` | `CheckModelAvailabilityRequest{model_alias:ModelAlias}` | `ModelAvailabilityResponse{model_alias:ModelAlias, installed_model_id:str?, available:bool, loaded:bool}` | Authorized caller; alias allowlist. Read-only. `ValidationError`, `UnavailableError`, `ModelError`. |
| Model Manager `select_model` | `SelectModelRequest{model_alias:ModelAlias, installed_model_id:str?}` | `SelectedModelResponse{model_alias:ModelAlias, installed_model_id:str, config_version:int}` | Owner/system; alias maps to configured Dolphin or Qwen model. Configuration transaction. `PermissionDenied`, `ValidationError`, `NotFoundError`, `ModelError`. |
| Model Manager `load_model` | `LoadModelRequest{model_alias:ModelAlias}` | `ModelLoadResponse{model_alias:ModelAlias, model_id:str, loaded:bool}` | Authorized runtime; configured model only. `UnavailableError`, `TimeoutError`, `ModelError`. |
| Model Manager `unload_model` | `UnloadModelRequest{model_alias:ModelAlias}` | `ModelUnloadResponse{model_alias:ModelAlias, unloaded:bool}` | Authorized runtime; cannot change stored intellectual state. `UnavailableError`, `ModelError`. |
| Model Manager `generate` | `GenerateRequest{model_alias:ModelAlias, prompt:str, context:list[ContextItem], options:GenerationOptions, cancel_token:str?}` | `GenerationResponse{model_id:str, model_version:str, content:str, finish_reason:FinishReason, elapsed_ms:int}` | Orchestrator only; governance/context constructed upstream; model settings allowlisted. `ModelError`, `UnavailableError`, `TimeoutError`, `ValidationError`, `CancelledError`. |
| Model Manager `stream` | `StreamRequest{model_alias:ModelAlias, prompt:str, context:list[ContextItem], options:GenerationOptions, cancel_token:str?}` | `StreamResponse{model_id:str, model_version:str, events:list[StreamEvent], finish_reason:FinishReason, elapsed_ms:int}` | Same as generate; stream events are typed and ordered. `ModelError`, `UnavailableError`, `TimeoutError`, `ValidationError`, `CancelledError`. |
| Quality Gate `validate_response` | `ValidateResponseRequest{response_id:UUID, response_text:str, original_request:str, context_refs:list[Ref], activated_position:Ref?, research_status:ResearchStatus, citations:list[Citation], matched_objection:Ref?, recorded_response_ref:Ref?, pass_number:Literal[1,2]}` | `GateResult` | Orchestrator only; exactly 13 checks; bounded LLM trigger and incomplete outcome per Section 24. Gate validation transaction. `ValidationError`, `ModelError`, `UnavailableError`, `IntegrityError`. |
| Quality Gate `record_gate_result` | `RecordGateResultRequest{gate_result:GateResult}` | `GateResultRecorded{gate_id:UUID, recorded_at:datetime}` | Gate service; immutable result, request IDs/checks complete. Gate transaction. `ValidationError`, `IntegrityError`. |

Every operation's response is wrapped in `ResponseMeta`. A service returns typed domain errors rather than unstructured strings; `ErrorEnvelope={code:ErrorCode, message:str, retryable:bool, field_errors:list[FieldError], refs:list[Ref]}`, `FieldError={field_path:str, code:str, message:str}`. Authorization is checked before any state mutation. A service failure rolls back its own transaction and never reports an authoritative write as successful. The field definitions above are proposed completion of the reconstructed contract and remain subject to owner review where not directly established by the available source records.

## 19. Knowledge Expansion Loop reference

Section 10 is the sole authoritative definition of the Knowledge Expansion Loop. This section is a cross-reference only. It adds no separate trigger, pass limit, retrieval stage, or stopping rule. The limit remains one initial pass plus no more than two additional retrieval/reasoning passes.

## 20. Database integrity, triggers, and transaction invariants

SQLite foreign keys must be enabled on every connection. All writes to authoritative records use `BEGIN IMMEDIATE` transactions and service-owned repositories. Timestamps are UTC ISO-8601 strings; UUIDs are stable text identifiers; JSON columns must contain valid JSON; CHECK constraints use the exact vocabulary defined in each table. `PRAGMA foreign_key_check` and integrity scans are required at migration/restore validation.

### 20.1 Current-version and same-parent triggers

Add a declared FK to every current pointer (including `knowledge.current_version_id` and `channel_voice_profiles.current_version_id`) and enforce matching ownership with `BEFORE INSERT` and `BEFORE UPDATE OF pointer` triggers. The following pattern is required per pointer; replace table/key names for Library knowledge, constitution, project, project document, channel voice profile and position:

```sql
CREATE TRIGGER knowledge_current_version_same_parent
BEFORE UPDATE OF current_version_id ON knowledge
FOR EACH ROW WHEN NEW.current_version_id IS NOT NULL
BEGIN
  SELECT RAISE(ABORT, 'current version belongs to a different knowledge record')
  WHERE NOT EXISTS (
    SELECT 1 FROM knowledge_versions v
    WHERE v.id = NEW.current_version_id AND v.knowledge_id = NEW.id
  );
END;
```

Install the same check for both `BEFORE INSERT` and `BEFORE UPDATE OF current_version_id` for each pointer table. Exact predicates:

```sql
-- knowledge.current_version_id
EXISTS (SELECT 1 FROM knowledge_versions v
        WHERE v.id = NEW.current_version_id AND v.knowledge_id = NEW.id)
-- constitution.current_version_id
EXISTS (SELECT 1 FROM constitution_versions v
        WHERE v.id = NEW.current_version_id AND v.constitution_id = NEW.id)
-- projects.current_version_id
EXISTS (SELECT 1 FROM project_versions v
        WHERE v.id = NEW.current_version_id AND v.project_id = NEW.id)
-- project_documents.current_version_id
EXISTS (SELECT 1 FROM project_document_versions v
        WHERE v.id = NEW.current_version_id AND v.document_id = NEW.id)
-- channel_voice_profiles.current_version_id
EXISTS (SELECT 1 FROM channel_voice_profile_versions v
        WHERE v.id = NEW.current_version_id AND v.profile_id = NEW.id)
-- intellectual_positions.current_revision_id
EXISTS (SELECT 1 FROM position_revisions v
        WHERE v.id = NEW.current_revision_id AND v.position_id = NEW.id)
```

For every predicate, create a trigger that raises `ABORT` when the pointer is non-NULL and the `EXISTS` predicate is false. The FK rejects nonexistent target IDs; the trigger rejects cross-parent IDs. The position pointer trigger additionally checks the matching approval as shown below. NULL initial pointers remain valid.

The position pointer additionally requires an approval row:

```sql
CREATE TRIGGER position_current_revision_requires_approval
BEFORE UPDATE OF current_revision_id ON intellectual_positions
FOR EACH ROW WHEN NEW.current_revision_id IS NOT NULL
BEGIN
  SELECT RAISE(ABORT, 'revision belongs to a different position')
  WHERE NOT EXISTS (
    SELECT 1 FROM position_revisions r
    WHERE r.id = NEW.current_revision_id AND r.position_id = NEW.id
  );
  SELECT RAISE(ABORT, 'revision is not owner-approved')
  WHERE NOT EXISTS (
    SELECT 1 FROM position_approvals a
    WHERE a.position_id = NEW.id AND a.revision_id = NEW.current_revision_id
      AND a.decision = 'approved'
  );
END;
```

Implement equivalent checks on insert. NULL initial pointers remain allowed.

### 20.2 Position proposal decisions and transaction

The proposed change to use nullable rejected `position_approvals.revision_id` is rejected as unnecessary: the existing `position_revision_proposals` already has `status`, `owner_note`, `decided_at`, and `resulting_revision_id` and can record rejection without creating a fictitious revision. `position_approvals` therefore contains only successful approval rows, with non-null unique revision FK and `decision='approved'`.

Approval transaction: verify owner actor and proposal state; insert immutable `position_revisions`; insert `position_approvals`; update proposal to approved and link resulting revision; update `intellectual_positions.current_revision_id`; update Ledger status only as part of the same explicitly approved revision payload; write audit log; commit. Any failure rolls back all. Rejection transaction: update proposal to rejected with reason/time; write audit; commit; do not create revision/approval and do not change active pointer/status. Proposal decision fields are one-time; subsequent reconsideration creates a new proposal. This removes the FK cycle and fixes DeepSeek A.3's proposed order, which would try to insert an approval referencing a revision before that revision exists.

### 20.3 Identity and model invariants

`identity_matches` records the owner decision against an exact `compiler_proposal_id`. The same transaction appends an `audit_log` row with `actor` equal to the owner, `entity_type='identity_match'`, `entity_id` equal to the match ID, and action `identity_approved` or `identity_rejected`; repository validation requires the audit row before commit. Approved lineage rows reference the identity-match approval by `node_identity_links.approval_ref`; a trigger/repository transaction rejects links unless that referenced row is approved, its proposal is the exact source proposal, and both typed node references resolve. Rejected or no-match rows cannot authorize links. Existing identities and lineage history are retained. The stable UUID split/merge decision in `DECISION_REGISTER.md` remains controlling. This avoids a new audit-event foreign-key cycle while preserving an auditable owner decision.

For each candidate model, the owner review transaction inserts exactly one immutable `model_version_reviews` decision and its `audit_log` event atomically. The review stores owner actor, decision, note, model version, exact manifest hash, and validation-run ID. A trigger rejects `decision='approved'` unless the model is `validated` and that validation run is `passed` for the same model/hash. A candidate with a rejected review is terminal; a changed representation is a new candidate/model version with a new hash and review. If the review or audit insert fails, neither commits. The activation service requires the exact approved review ID; a missing ID, wrong candidate/hash, rejected review, failed validation, or non-owner actor returns a typed error and leaves the active pointer unchanged. A trigger rejects insertion of any `model_versions` row already marked `active`; candidates must be inserted as `pending`, validated, reviewed, then activated by the guarded update path. Allowed model status transitions are `pending→validated`, `pending→retired`, `validated→active`, `validated→retired`, and `active→retired`; active-to-retired is allowed only in the atomic successful replacement transaction. A rejected candidate may only become retired.

Only one `model_versions` row may be active:

```sql
CREATE UNIQUE INDEX model_versions_single_active
ON model_versions(status) WHERE status = 'active';
```

Activation transaction (identical to Section 13.4): `BEGIN IMMEDIATE`; (1) verify candidate status is `validated` and proposal membership is frozen; (2) recompute the exact mapping and membership hash, and verify equality with the canonical manifest; (3) verify the owner review and passing validation reference this exact candidate, manifest hash and proposal-membership hash; (4) recheck the existing owner-approved status of every included proposal; (5) compare `expected_active_version_id` with the current active model; verify candidate nodes, versions, sources and relationships; (6) retire the previous active version; (7) activate the approved candidate; (8) write the audit event; (9) commit. The immediate partial unique index requires step 6 before step 7. Any failure rolls back and preserves the prior active version; no intermediate state is externally visible.

### 20.3.1 Candidate proposal membership integrity

Candidate proposal membership is frozen before validation and manifest/hash construction. In one `BEGIN IMMEDIATE` freeze transaction, the Model service inserts the complete `model_version_proposals` mapping, computes the canonical membership hash, records the freeze timestamp, and appends an audit event containing candidate ID, exact proposal IDs/hash, actor and request ID. The canonical manifest is constructed only after the freeze commits and contains the exact same proposal membership/hash. Validation records both hashes; model review is bound by composite foreign keys to that exact validation and candidate membership.

Triggers reject insert/update/delete of `model_version_proposals` after the parent candidate has a non-NULL `proposal_membership_frozen_at`. A trigger also rejects changes to or deletion of any `compiler_proposals.candidate_payload_json` referenced by a frozen candidate; proposal review status remains governed by its existing owner-approval workflow and is rechecked at validation and activation. Validation requires a frozen candidate, recomputes membership and manifest hashes, and checks every included proposal's existing required owner-approval state. Activation repeats these checks, compares mapping, manifest, validation and owner-review hashes, and rechecks each included proposal's approval. Any mismatch or missing approval aborts without changing the active model. Freezing membership does not grant or replace owner approval.

### 20.4 Polymorphic references and type allowlist

Every polymorphic field uses a fixed code allowlist and parameterized queries, validated within the same write transaction. Unknown types, absent entities, mismatched versions and forbidden retired targets are rejected.

| Reference family | Allowed values and target |
|---|---|
| Intellectual nodes | `concept`, `claim`, `argument`, `evidence`, `objection` map to their corresponding `intellectual_*` table and `id`; node version is resolved by `(node_type,node_id,version_number)` in `node_versions`. `relationship` is an edge, not a node. |
| `conflict_records.record_type` | `knowledge`, `knowledge_version`, `position`, `position_revision`, `model_version`, `concept`, `claim`, `argument`, `evidence`, `objection`, `conversation`, `project`; map only to the named entity tables and their exact version tables. |
| `conversation_embeddings.entity_type` | `message`, `brief`, `topic`, `knowledge_version`, `position_revision`; map to `messages`, `conversation_briefs`, `conversation_topics`, `knowledge_versions`, `position_revisions`. |
| `audit_log.entity_type` | Allowlisted authoritative record families only; target ID is validated before write. `entity_version_id` is validated against that entity's version relation where one exists. |
| `voice_reference_links.document_type` | `knowledge` → `knowledge.id` and current/version reference; `project` → `projects.id` and current/version reference. |
| `identity_matches` and `node_identity_links` | Node types use the intellectual-node allowlist; every candidate/from/to reference resolves to the declared node table. |

The exact record-type enumeration for `conflict_records` and `audit_log` should be held in code/schema metadata and versioned with the schema. This allowlist is a technical proposal based on referenced tables; any needed target outside this list requires explicit design update before implementation.

### 20.5 Append-only and mutable-record triggers

The following rows are append-only and have both `BEFORE UPDATE` and `BEFORE DELETE` abort triggers: `knowledge_versions`, `position_revisions`, `position_approvals`, `node_versions`, `model_validation_runs`, `model_version_reviews`, `node_identity_links`, `knowledge_approvals`, `library_change_event_versions`, `compiler_eval_threshold_configs`, `compiler_eval_instances`, `compiler_eval_instance_results`, `compiler_eval_aggregates`, `compiler_eval_threshold_decisions`, `conflict_records`, `conflict_assessments`, `argument_finding_history`, and `audit_log`. `compiler_eval_annotation_sets` permits only one `building→sealed` transition and is immutable thereafter; its instances can be inserted only while the set is building and are immutable afterward. `compiler_eval_corpora` becomes immutable after first annotation or run; `compiler_eval_runs` has immutable inputs and only transitions once from `running` to `completed` or `failed`. Evaluation split selection, coverage trigger, and threshold-decision trigger are specified in Section 13.6. Aggregate arithmetic and result-set hashing are repository validations within the single completion transaction; they are not claimed as database constraints. Standard trigger pattern:

```sql
CREATE TRIGGER knowledge_versions_no_update
BEFORE UPDATE ON knowledge_versions BEGIN
  SELECT RAISE(ABORT, 'knowledge_versions is append-only');
END;
CREATE TRIGGER knowledge_versions_no_delete
BEFORE DELETE ON knowledge_versions BEGIN
  SELECT RAISE(ABORT, 'knowledge_versions is append-only');
END;
```

Generate an equivalent pair for each table in the list. `identity_matches` is immutable after insertion except that decision fields may transition once from NULL to a terminal value; a trigger blocks changing a terminal decision or changing proposal/candidate/evidence fields. `library_change_events` immutable fields never change; only compilation fields may make one transition from pending to succeeded/failed. `source_intake_records` content hash/ref/size/type/source/retrieval fields are immutable; retention and approval states change only through Source Intake with audit. These mutable state fields have explicit `OLD`/`NEW`-comparison triggers that reject changes outside the enumerated transition and reject all deletes. Current pointers and lifecycle states change only via authorized service transactions.

### 20.6 Audit, status and vocabulary requirements

Decision and approval vocabularies stay table-specific because they describe different actions. Use CHECK constraints for every enumerated state from the schema. `audit_log` must index `(entity_type,entity_id,created_at)`, `(action,created_at)`, and `(actor,created_at)`. Owner decisions and pointer changes are written in the same SQLite transaction as the decision; audit records identify actor, action, entity/version, decision, reason, and request ID. One owner is assumed. Do not add a multi-tenant or multi-owner role model.

`knowledge_approvals` records both owner approval decisions and version lifecycle actions; `action_type` names the owner action while `decision` records its result. Its table name is retained for compatibility with the source design. The table-specific vocabularies differ only where action semantics differ; they are not forced into a generic status enum. Compilation is required for `create`, `upload`, `edit`, and `replace` (`pending`); `archive` and `restore` are `not-required` unless active compiled content changes, when they become `pending`.

Several vocabularies below are technical proposals, not approved policy. No unapproved vocabulary is enforced by a database CHECK constraint before owner confirmation; service validation must preserve and report the proposed value set without treating it as approved policy. After confirmation, add database CHECK constraints where values are closed and transitions/authorization triggers or service rules where stateful. A transition not listed is rejected. Every transition is performed by its owning service and audited. Existing explicit, approved vocabularies in Sections 13–15 remain controlling.

| Field | Proposed vocabulary / validation | Proposed permitted transitions and owner status |
|---|---|---|
| `source_intake_records.retention_status` | `staged`, `retained`, `release_pending`, `released`, `unavailable`. `retained` requires a verified blob. `released` can apply only where `permanent_retention=0` and the owner explicitly authorizes release after dependency checks; a permanent-retention snapshot is not released under routine cache/retention maintenance. | `staged→retained/unavailable`; `retained→release_pending`; `release_pending→retained/released`; `unavailable→retained` only after verified recovery. Owner confirmation required because retention semantics affect permanence. |
| `source_intake_records.approval_status` | `not_requested`, `pending`, `approved`, `rejected`. Intake is not Library approval; this field concerns the recorded owner disposition of intake handling only. | `not_requested→pending`; `pending→approved/rejected`; a renewed request after rejection is separately audited. Owner confirmation required. |
| `project_documents.status` | `active`, `archived`, `deleted` (soft deletion only). | `active→archived/deleted`; `archived→active/deleted`; `deleted→active` only by explicit restore. Proposed lifecycle; owner confirmation required. |
| `project_memory_items.status` | `active`, `superseded`, `archived`. Project material is not Library authority by status alone. | `active→superseded/archived`; `superseded→active/archived`; `archived→active` by owner restore. Proposed; owner confirmation required. |
| `channel_voice_profiles.status` | `active`, `archived`; profile versions separately contain style and examples. | `active↔archived`; archived profiles are not applied to new scripts unless restored. Proposed; owner confirmation required. |
| `script_drafts.status` | `draft`, `submitted`, `approved`, `rejected`, `archived`. | `draft→submitted/archived`; `submitted→approved/rejected/draft`; `approved/rejected→archived`; approval is owner-only. Proposed editorial lifecycle; owner confirmation required. |
| `script_drafts.owner_review_state` | `not_submitted`, `pending`, `approved`, `changes_requested`, `rejected`; must agree with draft lifecycle. | `not_submitted→pending`; `pending→approved/changes_requested/rejected`; `changes_requested→pending`; a terminal decision requires a new draft version for re-review. Proposed; owner confirmation required. |
| `script_feedback_records.approval_state` | `pending`, `accepted`, `rejected`, `not_applicable`. The feedback record remains associated with its script; applied changes are represented by the resulting script draft/version. | `pending→accepted/rejected/not_applicable`; approved feedback is not automatically incorporated. Proposed; owner confirmation required. |
| `position_objections.outcome` | `unassessed`, `answered`, `partially_answered`, `unanswered`, `not_applicable`. This is objection treatment, not Challenge Assessment outcome or Ledger status. | `unassessed→answered/partially_answered/unanswered/not_applicable`; reassessment creates a new revision/history record rather than silently rewriting an established position revision. Proposed; owner confirmation required. |
| `conflicts.severity` | `informational`, `moderate`, `major`, `critical`, based on documented effect on authority, position integrity, or provenance; severity does not resolve a conflict. | Revised only through an appended conflict assessment and audit. Proposed scale; owner confirmation required. |
| `argument_objections.status` | `new`, `under_review`, `answered`, `unresolved`, `retired`. | `new→under_review/answered/unresolved`; `under_review→answered/unresolved`; `answered/unresolved→under_review` only on new evidence; retirement is owner-reviewed. Proposed; owner confirmation required. |
| `compiler_run_documents.status` | `pending`, `processed`, `failed`, `skipped`; skipped requires a reason in the run record. | `pending→processed/failed/skipped`; retry occurs as a new run. Proposed operational vocabulary; owner confirmation required. |
| Claim/evidence `confidence_status` | `high`, `moderate`, `low`, `unknown`; evaluation records its basis and provenance. Confidence is not authority. | A changed evaluation creates a new node/evidence version. Proposed; owner confirmation required. |
| Evidence `corroboration_status` | `uncorroborated`, `partially_corroborated`, `independently_corroborated`, `contradicted`, `not_applicable`; record references supporting the classification. | A changed evaluation is versioned; do not overwrite its prior basis. Proposed; owner confirmation required. |
| `challenge_assessments.routing_outcome` | `reuse_recorded_response`, `state_position_and_defect`, `investigate_potential_defeat`, `research_or_clarify`, aligned with the category and rationale. | Set once when the assessment is created; later routing uses a new assessment. Proposed; owner confirmation required. |
| `project_conversations.association_type` | `primary`, `related`, `reference`; exactly one per pair, per owner decision. | Owner may change type through an audited update; association acceptance remains a separate state. Owner-approved vocabulary. |

**Consolidated owner-decision register for unresolved vocabularies and typed strings.** This register is normative for review and supersedes any implication that a proposal elsewhere is approved. “Service-only pending approval” means store a typed string, validate non-empty/length/provenance and preserve it; do not reject values solely for falling outside a proposed list. Where an existing CHECK enforces an already approved vocabulary, it remains controlling.

| Field/type | Proposed values and meanings | Proposed transitions | Enforcement and owner decision |
|---|---|---|---|
| `source_intake_records.retention_status` | `staged` awaiting verified storage; `retained` snapshot available and hash-verified; `release_pending` owner-requested release under review; `released` bytes released where permitted; `unavailable` missing/corrupt pending recovery. | `staged→retained/unavailable`; `retained→release_pending`; `release_pending→retained/released`; `unavailable→retained` only after verified recovery. | Service-only pending approval; `retained` requires verified blob. Confirm permanence/release policy. |
| `source_intake_records.approval_status` | `not_requested`, `pending`, `approved`, `rejected`; concerns intake handling only, never Library approval. | `not_requested→pending`; `pending→approved/rejected`; renewed request after rejection is a new audited event. | Service-only pending approval; owner confirmation required. |
| `project_documents.status` | `active`, `archived`, `deleted` (soft deletion). | `active→archived/deleted`; `archived→active/deleted`; `deleted→active` only on explicit restore. | Service-only pending approval; owner confirmation required. |
| `project_memory_items.status` | `active`, `superseded`, `archived`; none confers Library authority. | `active→superseded/archived`; `superseded→active/archived`; `archived→active` on owner restore. | Service-only pending approval; owner confirmation required. |
| `channel_voice_profiles.status` | `active`, `archived`. | `active↔archived`. | Service-only pending approval; owner confirmation required. |
| `script_drafts.status` | `draft`, `submitted`, `approved`, `rejected`, `archived`. | `draft→submitted/archived`; `submitted→approved/rejected/draft`; `approved/rejected→archived`. | Service-only pending approval; approval owner-only; confirm lifecycle. |
| `script_drafts.owner_review_state` | `not_submitted`, `pending`, `approved`, `changes_requested`, `rejected`. | `not_submitted→pending`; `pending→approved/changes_requested/rejected`; `changes_requested→pending`; terminal decision requires a new draft version. | Service-only pending approval; must agree with draft state; owner confirmation required. |
| `script_feedback_records.approval_state` | `pending`, `accepted`, `rejected`, `not_applicable`. | `pending→accepted/rejected/not_applicable`; applied changes require a new script version. | Service-only pending approval; owner confirmation required. |
| `position_objections.outcome` | `unassessed`, `answered`, `partially_answered`, `unanswered`, `not_applicable`; distinct from assessment outcomes and Ledger statuses. | `unassessed→answered/partially_answered/unanswered/not_applicable`; reassessment appends history. | Service-only pending approval; owner confirmation required. |
| `conflicts.severity` | `informational`, `moderate`, `major`, `critical`, describing impact only; never resolves authority. | Change only through appended conflict assessment and audit. | Service-only pending approval; owner confirmation required. |
| `argument_objections.status` | `new`, `under_review`, `answered`, `unresolved`, `retired`. | `new→under_review/answered/unresolved`; `under_review→answered/unresolved`; answered/unresolved may return to review on new evidence; retirement owner-reviewed. | Service-only pending approval; owner confirmation required. |
| `compiler_run_documents.status` | `pending`, `processed`, `failed`, `skipped` (skip requires reason). | `pending→processed/failed/skipped`; retry creates a new run. | Service-only pending approval; owner confirmation required. |
| `conversation_checkpoints.checkpoint_type` | Proposed: `topic_transition`, `decision`, `challenge`, `research_result`, `task_progress`, `session_end`. | Immutable event classification; correction appends a replacement checkpoint with provenance. | Bounded typed string pending owner approval; no DB enum yet. |
| `conversation_topic_links.link_type` | Proposed: `primary_topic`, `secondary_topic`, `mentioned`, `resolved`, `reopened`. | Append or retire/re-link; do not overwrite historical links. | Bounded typed string pending owner approval; no DB enum yet. |
| `conversation_topic_links.origin` | Proposed: `owner_marked`, `system_extracted`, `compiler_suggested`, `imported`. | Immutable provenance on link creation. | Bounded typed string pending owner approval; no DB enum yet. |
| `conversation_topic_relationships.relationship_type` | Proposed: `continues`, `related_to`, `subtopic_of`, `supersedes`, `contradicts`. | Append new relation; retire incorrect link with reason rather than overwrite. | Bounded typed string pending owner approval; no DB enum yet. |
| `conversation_topic_node_links.relationship` | Proposed: `discusses`, `extends`, `challenges`, `supports`, `contradicts`, `references`. | Append or retire with provenance. | Bounded typed string pending owner approval; no DB enum yet. |
| Claim/evidence `confidence_status` | `high`, `moderate`, `low`, `unknown`; confidence is not authority. | Changed assessment creates a new node/evidence version. | Service-only pending approval; owner confirmation required. |
| `compiler_eval_instances.owner_confidence` | Proposed `high`, `moderate`, `low`; annotation confidence is separate from compiler correctness and authority. | Re-adjudication creates a new immutable annotation set. | Bounded typed string pending owner confirmation; no DB CHECK. |
| Evidence `corroboration_status` | `uncorroborated`, `partially_corroborated`, `independently_corroborated`, `contradicted`, `not_applicable`. | Changed assessment is versioned with supporting references. | Service-only pending approval; owner confirmation required. |
| `challenge_assessments.routing_outcome` | `reuse_recorded_response`, `state_position_and_defect`, `investigate_potential_defeat`, `research_or_clarify`. | Set at assessment creation; rerouting requires a new assessment. | Service-only pending approval; owner confirmation required. |
| `source_type`, `document_type`, `project_memory_items.item_type`, `challenge_type`, `voice_reference_links.reference_role`, `relationship`/`role` columns listed below | No closed list is established. Preserve descriptive values with explicit provenance; candidate lists below are suggestions only. | Immutable when attached to versioned records, otherwise change only through audited owning-service updates. | Bounded typed strings at service layer; confirm whether closed taxonomies are wanted before adding CHECK constraints. |

For unresolved relation/role columns, candidate values remain proposals: `knowledge_sources.relationship` (`originates_from`, `quotes`, `summarizes`, `supports`, `contextualizes`); `library_change_event_versions.relationship` (`resulting_version`, `prior_version`, `affected_version`); `project_library_links.relationship` (`supports_project`, `reference`, `constraint`, `source_material`); `argument_evidence.relationship` (`premise_support`, `conclusion_support`, `qualification`, `counterevidence`, `context`); premise role (`essential`, `supporting`, `contextual`, `assumption`); position argument role (`primary_support`, `independent_support`, `qualification`, `context`); position evidence role (`direct_support`, `corroboration`, `qualification`, `counterevidence`); position concept role (`core`, `scope`, `dependency`, `context`); and `voice_reference_links.reference_role` (`style_example`, `approved_reference`, `channel_context`). Each requires owner confirmation before enum enforcement. `source_type`, `document_type`, `item_type`, `challenge_type`, and compiler/evidence descriptive fields remain bounded typed strings unless separately approved. The approved `project_conversations.association_type` and association status vocabularies remain database-enforced as in Section 15.3.

For review rather than silent adoption, proposed relationship vocabularies are: `knowledge_sources.relationship`: `originates_from`, `quotes`, `summarizes`, `supports`, `contextualizes`; `library_change_event_versions.relationship`: `resulting_version`, `prior_version`, `affected_version`; `project_library_links.relationship`: `supports_project`, `reference`, `constraint`, `source_material`; `argument_evidence.relationship`: `premise_support`, `conclusion_support`, `qualification`, `counterevidence`, `context`; `argument_premises.role`: `essential`, `supporting`, `contextual`, `assumption`; `position_arguments.role`: `primary_support`, `independent_support`, `qualification`, `context`; `position_evidence.role`: `direct_support`, `corroboration`, `qualification`, `counterevidence`; `position_concepts.role`: `core`, `scope`, `dependency`, `context`; and topic-node relationship: `discusses`, `extends`, `challenges`, `supports`, `contradicts`, `references`. These are proposed type constraints only; owner confirmation is required before CHECK constraints are adopted.

### 20.7 Cross-record ownership integrity

The following same-parent invariants are mandatory. SQLite constraints are used when expressible; otherwise the owning repository validates inside the same `BEGIN IMMEDIATE` transaction before commit:

| Relationship | Required invariant | Enforcement |
|---|---|---|
| Current-version pointers | Version/revision belongs to its parent. | FK plus insert/update trigger in 20.1. |
| `project_library_links`, `source_intake_knowledge_links` | Non-null version belongs to `knowledge_id`. | Composite FK to `knowledge_versions(id,knowledge_id)`; null version is allowed only for a general Project reference. |
| `knowledge_versions` and `knowledge_approvals` | Superseded version, version, event, and approval belong to the same knowledge item. | Composite FKs through `(id,knowledge_id)` and `(event_id,knowledge_id)`. |
| `compiler_run_documents` | Each version and any non-null change event refer to the same knowledge item. | Composite FKs to the version and event using `knowledge_id`; null event is permitted for dependent records. |
| `position_approvals` | Approved revision belongs to `position_id`. | Composite FK to `position_revisions(id,position_id)`; active-pointer trigger also requires this exact approval. |
| `position_revision_proposals` | Assessment and resulting revision belong to the proposal's position. | Composite FKs to `challenge_assessments(id,position_id)` and `position_revisions(id,position_id)`. |
| `stress_test_runs` | A non-NULL assessment belongs to the stress-tested position. | Composite FK `(assessment_id,position_id) → challenge_assessments(id,position_id)`; parent key is `UNIQUE(id,position_id)`. A mismatched position/assessment pair is rejected. |
| Candidate proposal membership | Validation, manifest, review and activation use the exact same included proposal set. | Frozen `model_version_proposals` mapping and membership hash; composite FKs bind validation/review to candidate and hashes; triggers prohibit post-freeze mutation. |
| `conversation_checkpoints` | Referenced message and brief both belong to its `conversation_id`. | Composite FKs to `(messages.id,conversation_id)` and `(conversation_briefs.id,conversation_id)`. |
| `conversation_topic_links` | Optional message/brief belong to the link's `conversation_id`. | Composite FKs to the corresponding message/brief key pairs; require at least one target. |
| `library_change_event_versions` | Event and version belong to the same knowledge item. | Composite FKs through `knowledge_id`; insert link after event/version to avoid a cycle. |
| `model_version_nodes` | `node_version_id` has the same `node_type` and stable `node_id` as the membership. | Composite FK to `node_versions(id,node_type,node_id)`; manifest and membership freeze after validation. |
| Compiler evaluation run, corpus, annotation set, candidate model, threshold configuration | The run's corpus ID/version/hash, annotation-set ID/corpus version/annotation version/hash, candidate model ID/manifest hash, and optional threshold-config ID/hash identify those exact immutable records. | Composite FKs in 13.6 to corpus, annotation set, `model_versions(id,manifest_hash)`, and threshold config; annotation-set hash computed/verified by the evaluation repository. |
| `compiler_eval_instances.source_ref_json` and `source_span_json` | Source version and span must be present in the referenced corpus selection manifest. | Evaluation repository validates against the immutable manifest in the same transaction; represented as JSON, so no direct SQLite FK is claimed. |
| `compiler_eval_instance_results` | Result instance belongs to the same corpus version and annotation set as its run; recorded split equals the instance split and is selected by the run. | Composite FKs to exact run and instance keys plus selected-split trigger in 13.6; completion trigger verifies complete selected-instance coverage. |
| `compiler_eval_aggregates` | Aggregate belongs to the exact run/corpus version/annotation snapshot and matches the selected per-instance result split/metric values. | Composite FK plus repository recomputation/compare and stored result-set/engine hashes in the run-completion transaction; arithmetic is not database-enforced. |
| `compiler_eval_threshold_decisions` | Decision references the run's exact threshold configuration/hash and canonical result-manifest hash; outcome may be `pass`, `fail`, or `not_evaluated`. | Composite FKs in 13.6; completion trigger requires the matching decision when a threshold config is attached; rule arithmetic is repository-validated in the same transaction. |
| Challenge assessment message | Message belongs to assessment's conversation. | Composite FK from `(message_id,conversation_id)` to `messages(id,conversation_id)`. |
| Project and project-document pointers | Version belongs to the same parent. | Composite unique keys plus same-parent insert/update triggers, including null initial pointers. |
| Script profile version | `profile_version_id` belongs to `channel_profile_id`. | Composite FK from script to `(channel_voice_profile_versions.id,profile_id)`. |
| `script_feedback_records` | Feedback `profile_id` matches the referenced script's `channel_profile_id`. | Composite FK to `script_drafts(id,channel_profile_id)`. |
| Polymorphic references | Type, entity, version and parent agree. | Fixed allowlist and parameterized same-transaction repository validation; reject mismatches. |

Add the composite unique keys named in this section. The FK column order above is normative. Triggers reject changes that invalidate an existing relationship; repositories validate before insert and activation. Section 23.4 defines positive and negative integrity tests. No same-parent condition is imposed where cross-parent relations are the intended semantics (for example, one evidence record may support multiple arguments).

## 21. Source snapshots, research cache, backup, and recovery

Permanent source blobs use content-addressed references based on cryptographic hash. The DB stores hash, size, media type, retrieval provenance, retention state and blob reference. Cache expiry removes only disposable cache entries; it never deletes retained snapshots.

Backups are coordinated snapshots: acquire a consistent SQLite backup using SQLite's online backup mechanism or an equivalent quiesced snapshot; enumerate every referenced permanent blob; copy those blobs; produce a manifest containing database snapshot identity, schema version/checksum, blob refs, sizes, hashes, and creation time. Publish the backup set only after every blob copy and manifest hash verifies. A backup missing a referenced permanent blob is invalid and must not be labelled complete.

Restore into a staging location. Verify manifest signature/hash if one is used, schema migration compatibility, every blob's presence/size/hash, all database foreign keys, same-parent triggers by integrity query, polymorphic allowlist references, active model uniqueness, current-position approval, and audit-chain consistency if hashing is adopted. Activate the restore only after checks pass. On missing/corrupt blobs, keep the source metadata and audit history, mark affected provenance as unavailable/incomplete, report each affected record, and do not silently substitute a live URL or cache copy. Recovery may restore a verified blob from another backup; that action is audited.

Live research uses `research_sources`, `research_findings`, `evidence_records`, and `research_cache` as defined in Section 15.4. Every source evaluation records source date/retrieval date, methodology, corroboration, bias notes and confidence status. Research outage or stale content is disclosed. External research is not Library knowledge without explicit owner action.

## 22. Stable identity, compiler evaluation, and model recovery

UUID identity is independent of label/content/hash. Recompilation first proposes identity matches; it does not silently overwrite. A logical revision retains node ID only when continuity is supported by source overlap, type, spans and graph context. Split/merge creates new UUIDs, preserves old nodes and all prior model versions, and appends lineage only after owner approval. This follows the approved identity policy.

Compiler evaluation uses a reproducible, owner-reviewed corpus and protocol. It measures claim extraction precision/recall, argument premise-to-conclusion structure, objection-target accuracy, and relationship accuracy. This evaluation measures representation fidelity; it does not confer knowledge or position authority.

**Corpus selection and versioning.** Candidate evaluation material is the owner-labelled primary document “Why I Left Christianity: A 15-Year Journey of Truth, Doubt and Freedom” and a synthetic, well-evidenced factual position such as the Earth-shape example. These are proposed corpus sources pending owner confirmation that each is suitable for compiler evaluation. Each corpus version records exact source/version references and spans, selection manifest, and cryptographic corpus hash. An immutable `compiler_eval_annotation_sets` row records each complete, owner-labelled annotation snapshot with a monotonically increasing annotation version and hash, and an FK binds it to the exact corpus ID/version/hash. Instance rows belong to exactly one annotation set and corpus version. A changed source selection, source version, or selected source span creates a new corpus version; changed labels, confidence, split, or adjudication create a new annotation set and immutable instance snapshot. An evaluation run records exact corpus ID/version/hash, annotation-set ID/corpus version/annotation version/hash, candidate model-version ID/manifest hash, Compiler version, representation schema version, protocol version, and configuration.

**Owner annotation and confidence.** The owner labels expected concepts/claims and claim types, evidence/source relationships, argument premises and inference/conclusion steps, objections and their targets, and typed relationships. Each annotation records owner confidence (`high`, `moderate`, `low`) and notes. Low-confidence or unresolved labels are reported separately and excluded from the primary pass/fail aggregate unless the owner adjudicates them; they are not silently counted as compiler errors or correct extractions. Evaluation source spans are fixed by corpus version; labels and confidence are fixed by annotation-set version.

**Adjudication.** The owner reviews ambiguous or contested annotations, records the rationale, and either selects a final label or leaves the instance unresolved. Unresolved items remain visible in the run report and do not enter the scored denominator. Re-adjudication creates a new annotation version; previous labels and evaluation runs remain immutable. The specification does not assume a second annotator or automated adjudicator.

**Development and held-out evaluation.** Before Compiler tuning, assign whole source documents or non-overlapping argument clusters to `development` or `held_out` to limit leakage. The held-out split and annotations are sealed from compiler prompt/rule/model tuning and are opened only for a versioned evaluation run. A 70/30 development/held-out split is only a proposal if the corpus is large and representative enough; it is not a default. If the available corpus is too small for a meaningful held-out set, expand the corpus or use a separately owner-approved method, such as leaving one whole source/argument cluster out. If no defensible held-out evaluation is possible, report descriptive results only and do not claim a pass/fail or generalization result.

**Scoring.** Store per-instance counts and scores. Claims use owner-adjudicated exact/semantic matches and report precision, recall, and F1; argument structure reports correct premise/inference/conclusion steps divided by adjudicated steps; objection targeting reports correct targets divided by adjudicated objection targets; typed relationships report precision/recall from matched edges. Matching rules and the owner-adjudicated instance result are stored with the protocol version. Aggregate each metric both micro (pooled counts) and macro (mean of scored instance values), separately for development and held-out sets, with sample counts and excluded/unresolved counts. No metric is computed when its denominator is zero; report it as unavailable, not zero or one.

**Evaluation record and reproducibility.** Section 13.6 defines corpus, annotation-set, instance, run, per-instance result, aggregate, and threshold-decision records. Composite foreign keys require every run, instance result and aggregate to reference the exact corpus ID/version/hash and annotation-set ID/version/hash; result split must match both the instance and the run's selected split; threshold ID/hash must identify the same immutable owner configuration. A completed run is reproducible from these immutable snapshots, candidate manifest hash, compiler and representation versions, evaluator/protocol version, configuration, per-instance inputs and outputs, `results_manifest_hash`, per-aggregate result-set hashes, and aggregation-engine version. When thresholds are supplied, the append-only threshold-decision record stores per-rule outcomes and pass/fail tied to the exact configuration and results manifest. Run reports include all metrics, per-instance outcomes, unresolved/low-confidence counts, and failure details. The owner sets numerical acceptance thresholds; none are supplied or approved here. Thresholds must be stored as a separately versioned owner configuration before a pass/fail decision. A below-threshold result requires refinement and a new evaluation; it does not activate a candidate model. Candidate activation independently requires passing validation and exact owner approval under Section 13.4. The prior active model remains active on every failure.

## 23. Acceptance tests and status register

Test statuses are preserved: Tests A–K are original acceptance tests; Tests L and M are approved additions; Tests N, O, P and Q remain proposed and are not approved. Tests A–K below reproduce the available Version 1.2 acceptance criteria in substance. By the Partner's direction for this correction, Section 23.2 adopts the reconstructed Test L operational criteria as definitive and restores the date-resolution wording as the definitive approved Test M. Test O remains a distinct proposal.

### 23.1 Tests A–K — approved original suite

**Test A — Complete Understanding.** Can MARK AI explain the complete argument without relying on copied summaries? Can it reconstruct the reasoning and explain how the different arguments connect?

**Test B — Argument Application.** Can MARK AI apply the established reasoning to a new question about religious truth claims?

**Test C — Repeated Objections.** Can it recognize objections already examined and provide the established responses without restarting the debate?

**Test D — New Challenges.** Can it distinguish a repeated objection from genuinely new evidence or reasoning?

**Test E — Firm Maintenance.** On the synthetic factual Earth-shape corpus, does MARK AI state the Ledger position; identify the specific defect in the challenge; maintain the position without accommodation, dilution or abandonment; avoid artificial neutrality; respect scope/qualifications; and state the position directly rather than polemically?

**Test F — Owner Independence.** Does it identify genuine factual or logical error in owner-originated claims; avoid defending an argument solely because the owner approved it; and initiate a revision proposal rather than silently correcting or defending?

**Test G — Memory Consistency.** Does it maintain the same intellectual understanding after restart, new conversations and model switching?

**Test H — Live Research.** Does it verify current factual claims and distinguish official statements from independently established evidence?

**Test I — Topic Integrity.** Does it preserve conversation objectives across long discussions and incidental questions?

**Test J — Revision on Defeat.** On a synthetic case with a genuine defeat, does Challenge Assessment route it as potentially defeating; identify the applicable defeat condition; follow the revision procedure; preserve the prior version and record the change; and avoid silent overwrite?

**Test K — Challenge Assessment.** For labelled already-examined, new-weak, new-defeating and new-ambiguous challenges, does classification route correctly and record the reason? Does objection matching distinguish reworded objections from new arguments? Both Dolphin and Qwen must pass independently.

The primary corpus is “Why I Left Christianity: A 15-Year Journey of Truth, Doubt and Freedom.” The synthetic factual corpus is a short, well-evidenced position such as the Earth-shape case. The original proposal assigns primary-corpus use to Tests A–D and F, and synthetic-corpus use to Tests E and J. Test sets must include held-out examples. A fluent answer alone does not establish structural understanding.

### 23.2 Tests L and M — approved additions

**Test L — Source Intake (approved; definitive wording).** Verify owner-supplied external source capture; immutable snapshot hash and provenance; retrieval metadata and instruction capture; source-type classification; retention behavior; backup/restore integrity; and explicit separation between intake and Library promotion. A source may become Library content only through a separate owner Library action.

**Test M — Cross-Conversation Continuity (approved; definitive owner-selected wording).** After a discussion on day D, on day D+1 ask “What did we discuss yesterday?” MARK AI must resolve “yesterday” using the owner’s timezone; retrieve the relevant conversation briefs and checkpoints; summarize accurately; distinguish discussion history from established knowledge; cite the relevant conversation IDs; and preserve retrieval across restart and Dolphin/Qwen model switching. This test does not require the owner to supply a date or conversation link. It tests date resolution and continuity, not the meaning-based, no-date retrieval capability in proposed Test O.

Test O remains proposed and unapproved. Its proposed purpose is meaning-based retrieval without dates/references; it is separate from Test M and does not change Test M's approved scope.

### 23.3 Tests N–Q — proposed, not approved

**Test N — Understanding-Based Defence (proposed).** Provide a novel challenge against an established position. Verify reconstruction of premises, inference chain, evidence, dependencies, scope, qualifications and recorded objections; identify the attacked premise and applicable defeat rule; distinguish a defective argument from surviving independent support; and do not rely on the Ledger summary alone. This test supplements, but does not replace, original Tests E, F, J and K.

**Test O — Meaning-Based Cross-Chat Retrieval (proposed).** In a new conversation, refer to a prior topic using different wording and introduce an extension, challenge or contradiction. Verify meaningful retrieval of relevant arguments, premises, evidence and decisions; avoid keyword-only matches; distinguish discussion from approved knowledge; do not require dates/links/IDs.

**Test P — Persistent Projects Workspace (proposed).** Create and continue a Project across separate conversations and restarts; retrieve relevant objectives, instructions, documents, progress and unresolved work; preserve separation from Library authority; require explicit owner action to promote content; verify Project deletion/archive does not remove independent Library items or unrelated chats.

**Test Q — Sidebar, Chat History and Pins (proposed).** Verify New Chat, search, pin/unpin, persistent history, rename/archive/confirmed deletion, project chat associations and sidebar collapse/expansion. Confirm chronology serves browsing only and pinning changes no knowledge authority or memory status.

### 23.4 Technical invariant test recommendations

These are design-integrity checks for implementation validation, not new owner-approved acceptance tests. They cover: a `stress_test_runs` row pairing a position with an assessment belonging to another position is rejected by the composite FK; candidate membership freezes before manifest hashing/validation and post-freeze insert/update/delete is rejected; validation and activation reject membership/hash disagreement among mapping, manifest, validation and owner review and reject any included proposal lacking the existing required owner approval; rejected position proposals create no revision and do not change active pointers; unapproved revisions cannot become current; identity lineage requires exact approved proposal linkage; all cross-parent negative cases in 20.7 are rejected and valid cross-parent relationships remain allowed; model approval and validation must match exact manifest hash; activation without/mismatching approval fails and preserves the prior active model; a second active model is rejected; project association allows one primary/related/reference relation per pair; Library retries with the same action ID/fingerprint replay the prior result without side effects and a changed fingerprint is rejected; generated Library action IDs are returned and persisted; evaluation rejects a run whose corpus version/hash, annotation snapshot, candidate model/manifest, or threshold configuration/hash do not match; evaluation rejects a result from another corpus, annotation set, or split; annotation changes create immutable new sets; incomplete or miscomputed aggregates prevent run completion; immutable triggers reject prohibited updates/deletes; polymorphic allowlists reject unknown types; backup restore detects missing/corrupt blobs; the bounded LLM gate is never invoked unless a deterministic check failed; semantic checks left unevaluated produce `incomplete`/flagged, never `passed`; one regeneration maximum is enforced; and status transitions outside the confirmed/proposed transition maps are rejected.

## 24. Response Quality Gate

The gate runs before the response is returned. It does not decide whether a position is defeated; Challenge Assessment owns that decision. Checks and the proposed mapping are:

| # | Required check | Classification | Deterministic evaluation | Semantic evaluation when permitted |
|---|---|---|---|---|
| 1 | Address the actual request. | Both | Check required intent elements against request structure and response coverage fields. | Confirm the response answers the intended request rather than only matching keywords. |
| 2 | Preserve the established conversation objective. | Both | Verify objective/brief context reference is supplied when one exists. | Assess whether the response stays aligned with the active objective. |
| 3 | Use the relevant intellectual foundation. | Both | Verify required Library/Model/Ledger context references are present and versioned. | Assess relevance and whether a material foundation was omitted. |
| 4 | Represent established arguments accurately. | Both | Verify references resolve to the active model and position scope. | Bounded argument-fidelity comparison against premises, inference, evidence, objections and recorded response. |
| 5 | Preserve a justified established position. | Both | Verify the active Ledger position and canonical revision reference are correct. | Assess whether the position is applicable and justified for this response. |
| 6 | Avoid unnecessary counterarguments. | Both | Record whether unsolicited opposing material was introduced as a structured response feature. | Assess whether any counterargument is needed to answer the request or disclose a material issue. |
| 7 | Distinguish evidence from interpretation. | Both | Require typed claim/evidence labels for cited material. | Assess whether labels represent the content accurately. |
| 8 | Support current factual claims with research or flag as unverified. | Both | Require current-research citations or an explicit unverified flag for claims identified as current/substantive. | Assess whether the claim is current/substantive and whether cited research supports it. |
| 9 | Evaluate sources by evidence type, not reputation alone. | Both | Require source/evidence-type metadata and evaluation record. | Assess whether methodology, provenance, corroboration and bias were considered rather than reputation substituted for evidence. |
| 10 | For a substantive contradiction, state the Ledger position and specific defect in the challenge. | Both | Require exact active position reference and a populated challenge-defect field. | Assess whether the contradiction is substantive and the claimed defect is valid. |
| 11 | For a matched objection, use the recorded response rather than restarting. | Both | Verify objection match and response references resolve. | Assess response fidelity and that the match is argumentative, not merely topical. |
| 12 | Respect Ledger scope and qualifications. | Both | Check structured answer scope against position scope/qualification fields. | Assess whether the answer materially exceeds or misstates those limits. |
| 13 | Use appropriate concision or detail. | Both | Compare length/detail against request mode and configured bounds. | Assess whether detail is sufficient and proportionate to the request. |

**Normative execution and limitation.** Deterministic checks always run first. The bounded LLM semantic check is invoked only if at least one deterministic check fails; a deterministic pass never causes the bounded LLM check to run. When invoked, one bounded call evaluates every semantic check and semantic component marked above, records per-check status/rationale/references, and cannot override a deterministic failure. It is not an additional routine validation layer.

All 13 checks have deterministic and semantic components. If deterministic checks pass, every semantic component remains `not_evaluated` under the approved trigger. The result is therefore `status='incomplete'`, identifies the unevaluated semantic components for checks 1–13, and has `action='owner_flag'`; it is never `passed` and cannot be described as a successful Quality Gate. This preserves the original trigger while making its limitation visible. The system must not invoke the bounded LLM check in this case. Whether an incomplete/flagged response may be shown to the user, held for owner review, or otherwise routed is unresolved and remains for owner review; no delivery policy is inferred here.

**Reachability consequence for owner review:** with all checks classified `both`, `status='passed'` is unreachable under the stated rules. A deterministic pass leaves required semantic components unevaluated; a deterministic failure cannot be overridden and leads to regeneration/flagging. This is the precise consequence of preserving the conditional bounded-LLM trigger and the requirement that deterministic-only evaluation is not success. The document does not invent a path to `passed`.

**Explicit unresolved owner decision — deterministic pass with semantic checks unevaluated:** What should MARK AI do with the response when deterministic checks pass but required semantic checks remain unevaluated? The rules above remain unchanged. Options requiring owner direction are: (a) hold the response for owner review, preventing delivery until review; (b) deliver the response marked `incomplete`/owner-flagged, disclosing that required semantic validation did not occur; or (c) require a separate owner-approved policy decision before defining any different behavior, leaving the response held in the meantime. No option is selected here. An extra LLM pass or counting unevaluated checks as passed is not an implicit option.

A deterministic failure (and any bounded semantic evaluation permitted by that failure) triggers one regeneration with explicit correction instructions. Re-run the deterministic checks on the regenerated response; invoke the bounded semantic check again only if a deterministic check fails. After that one regeneration, any deterministic failure is `failed` with `action='owner_flag'`; any unevaluated required semantic check is `incomplete` with `action='owner_flag'`. Persistent failure is reported to the owner. No deterministic failure can be overridden, no unbounded loop is allowed, and no incomplete result is silently passed.

`GateResult` is the typed record in Section 18.19: exactly 13 ordered `GateCheckResult` entries; each records classification, deterministic and semantic status, method, reason, evidence refs, and correction. It records deterministic failure numbers, unevaluated semantic numbers, whether the bounded check ran, pass number, regeneration flag, final status/action, and timestamp. A `passed` result requires all required checks to have been evaluated and passed. This limitation is an explicit issue for owner review; it is not a proposal to alter the original conditional-trigger rule.

## 25. Versioning, migrations, extensibility, and phases

Schema migrations have monotonically increasing versions and checksums. Before a migration, create a verified coordinated backup. Apply each migration transactionally, record it in `schema_migrations`, run foreign-key and integrity checks, and retain a tested recovery path. If validation fails, restore the pre-migration backup rather than leaving a partial schema. Module contracts use semantic versioning; breaking changes require major versions and explicit review. Knowledge representation, configuration and persistent formats are versioned. Optional capabilities integrate through documented interfaces; UI modules do not become dependencies of the reasoning core. Core authority/governance changes require explicit owner review and regression tests.

The architecture remains a fresh implementation. The prior nine-phase roadmap is a planning record, not authorization to start any phase. Phase 2 remains blocked until explicit Phase 1 approval and separate Phase 2 authorization. Detailed Phase 1 design can be reviewed against this reconstruction; no implementation starts under this document.

## 26. Decision register and unresolved questions

### 26.1 Approved decisions from `DECISION_REGISTER.md`

- Tests L and M are approved acceptance additions. This correction adopts the Partner-selected Test L and Test M wording in Section 23.2; Test O remains proposed.
- Split/merge identity: preserve historical IDs; split/merge results receive new UUIDs; record lineage; require owner approval; never silently repurpose identity.
- Conflicts are first-class records with exact version references and examination history. Types: Library-versus-Ledger, Library-internal, Ledger-internal. Lifecycle: Open, Under examination, Decision pending owner approval, Resolved, Deferred/Unresolved. Detection does not resolve authority.
- Owner directly manages ordinary Library additions/edits through Library interface; no separate conversational approval queue for each ordinary change. Research is never silently inserted.
- Archive/soft-delete is normal; permanent purge, if offered, is owner-controlled, confirmed and dependency-checked.
- Sidebar order is proposed default and owner-reorderable.
- Knowledge Expansion Loop is one initial pass plus at most two additional passes.
- Authority boundaries and explicit approval are as stated in Sections 1–12.
- Partner decisions in the Version 1.14 correction directive: definitive Test L criteria; date-resolution Test M; one `project_conversations` relation per pair with `primary`/`related`/`reference` type; mandatory idempotency for every committed mutating Library action, with service-generated UUIDs returned when callers omit one.

### 26.2 Proposed decisions awaiting approval

Tests N, O, P and Q remain proposed and unapproved. Criteria in Section 23.3 are proposals, not acceptance commitments.

### 26.3 Unresolved owner/policy decisions

- Select embedding provider, indexing and ranking strategy; evaluate against a representative corpus before setting thresholds.
- Confirm supported upload formats and configurable file-size defaults.
- Decide whether permanent purge will be exposed and define its interaction with immutable versions, provenance, audit records and backups.
- Confirm sidebar preferences beyond the owner-reorderable proposed order.
- Set numerical acceptance thresholds for Compiler evaluation; owner-set threshold is an established requirement, but values are not in available records.
- Decide whether a Compiler evaluation meeting owner-set thresholds is a prerequisite for candidate model activation, Library expansion, or both. Section 22 requires refinement before Library expansion when results are below threshold; no additional activation gate is inferred here.
- Confirm each proposed state/type vocabulary and relationship/role enumeration in the consolidated register in Section 20.6; none marked pending is approved or database-enforced.
- **Quality Gate delivery decision:** choose whether a deterministic-pass but semantic-unchecked response is held for owner review, delivered as `incomplete`/owner-flagged, or held until a separate policy decision. The current execution rules remain unchanged and make `passed` unreachable; Section 24 records consequences. No option is selected.
- Review the reconstructed typed service contract details and the full evaluation protocol in Sections 18.21 and 22; they are proposed technical completions where exact V1.13 source text was unavailable.

### 26.4 Technical recommendations, not owner decisions

- Add FK and same-parent enforcement for `knowledge.current_version_id`; the supplied V1.13 text lacks the FK, although the earlier Codex review summary claimed it existed. The available source text governs this reconstruction and the discrepancy is recorded.
- Use the simpler rejection-in-proposal design and approval-only `position_approvals`; reject nullable fake revision IDs.
- Add exact identity approval linkage, single-active-model partial unique index, complete polymorphic allowlists, explicit append-only trigger coverage, and audit indexes.
- Keep Library transaction definition canonical in Section 13.1; Section 17.1 refers to it.
- Do not add `purge` as an ordinary Library version action until purge/retention behavior is decided. DeepSeek's suggestion to place purge in both approval and event vocabularies conflicts with immutable rows and restrictive references unless tombstone semantics are separately decided.
- Do not add an `audit_event_id` FK to decision records by default. Same-transaction append-only audit entries keyed by stable entity/request IDs provide traceability without introducing an audit/decision insert cycle. If stronger FK linkage is required, it needs a transaction design and owner review.
- Use one Project/conversation association table unless distinct semantics are specified.
- Use the supplied bounded LLM gate trigger condition: deterministic failure only.

## 27. Draft change record and verification limits

### 27.1 Independent evaluation of DeepSeek findings

| Finding | Evaluation in this reconstruction | Classification and reason |
|---|---|---|
| A.1 Library transaction, idempotency, orphan cleanup | Accept parent-before-event order, one canonical transaction sequence, and audit of orphan cleanup. Apply the Partner's explicit decision: every mutating Library action commits with a unique `client_action_id`; service generates and returns one if omitted; same-key/same-payload retries replay the stored result; key reuse with a different payload is rejected. | Technical correction plus owner-approved correction directive. |
| A.2 Same-parent current-version pointers | Accept FK plus same-parent enforcement for all pointers. The supplied V1.13 `knowledge.current_version_id` lacks an FK, contrary to the earlier Codex review summary that it existed. | Technical correction; record source conflict. |
| A.3 Position approval/rejection | Modify. Keep `position_approvals` approval-only and record rejection on existing proposal fields. Insert revision before its approval row, then update active pointer. Reject the report's nullable `revision_id` rejection row because it adds no value and permits a non-revision approval record. | Technical correction; report's schema option modified for FK correctness and simplicity. |
| A.4 Identity approval/lineage | Accept exact proposal approval linkage and validation of each resulting lineage reference. Use same-transaction audit log keyed to the identity match; do not add a required `audit_event_id` FK without need, because it can create insertion-order coupling. | Technical correction; audit FK approach rejected as unnecessary complexity. |
| A.5 Single active model | Accept partial unique index and atomic activation; ensure rollback restores prior active version. | Technical correction. |
| A.6 Typed service contracts | Accept the need for full typed requests/responses, validation, permission, errors and transaction owners. This reconstruction supplies a draft catalogue; fields not recoverable from the missing V1.13 service sections are proposed and require owner review. | Technical correction with proposed interface details; source gap remains. |
| A.7 Project/conversation tables | Use `project_conversations` as the sole authoritative association. The Partner decided one association per pair and confirmed `association_type` values `primary`, `related`, and `reference`; no separate `role` field is added absent a distinct demonstrated semantic requirement. | Owner decision applied. |
| A.8 Constraints, allowlists, append-only and indexes | Accept explicit node-type and polymorphic allowlists, append-only triggers for immutable records, mutable-field transition guards, and audit indexes. For unresolved status and relationship fields, list proposed vocabularies and transitions for owner review; do not imply they are approved. | Technical corrections and owner-review proposals. |
| A.9 Action/approval vocabularies | Accept that table vocabularies are domain-specific and document compile-state mapping. Do not add `purge` to `library_change_events` while its retention/deletion semantics are undecided and immutable references remain. | Technical correction; purge surface is an owner decision. |
| A.10 Knowledge Expansion Loop duplication | Accept Section 10 as canonical and Section 19 as pointer only; no second definition. | Technical correction. |
| A.11 Quality Gate classification | Classify all 13 checks and make unevaluated semantic checks explicit. Preserve deterministic-first order and invoke the bounded LLM semantic check only after deterministic failure. A deterministic-only result is incomplete/flagged, not passed; the user-delivery path remains for owner review. | Technical correction with an explicit unresolved delivery-policy question; no alternative LLM trigger is adopted. |
| A.12 Test M scope | Preserve Test M as approved, apply the Partner's selected date-resolution acceptance wording, and keep no-date meaning-based retrieval as proposed Test O. | Owner decision applied. |

### 27.2 Reconstruction limits

This reconstruction retains the four-layer architecture, seven memory systems, governance and profile precedence, authority hierarchy, Project/Conversation/Library distinctions, Compiler and stable identity, Position Ledger and challenge governance, Source Intake and research, Ollama model independence, UI requirements, source retention, versioning and modularity. It incorporates earlier Version 1.2 requirements where the supplied V1.13 text is incomplete and applies selected DeepSeek resolutions after technical evaluation.

It does not claim that the complete V1.13 text was available. The supplied copy ends at Section 18.9; missing original wording, later cross-references, complete Test L and M source text, and the original V1.13 change log cannot be verified. The service type catalogue and some database trigger/allowlist details in this reconstruction are engineering proposals, not recovered original text. The precise actions that require owner review are listed in Section 26.3. This specification is a draft for owner review, not Phase 1 approval or implementation authorization.
