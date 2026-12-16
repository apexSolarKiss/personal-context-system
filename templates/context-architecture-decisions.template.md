---
file: context-architecture-decisions.md
type: canonical-reference
generated-from: personal-context-system
source-repo: https://github.com/apexSolarKiss/personal-context-system
template-version: {{TEMPLATE_VERSION}}
template-commit: {{TEMPLATE_COMMIT}}
generated: {{DATE}}
local-system-name: {{SYSTEM_NAME}}
owner-chosen-name: {{OWNER_CHOSEN_NAME}}
---

*Last updated: {{DATE}}*

# Context Architecture // decisions + rationale

<!--
TEMPLATE — generic, tool-agnostic durable-context system.
Placeholders in {{DOUBLE_BRACES}} are filled during setup (by you or the setup interview):
  {{SYSTEM_NAME}}       = the name of YOUR system / folder. Default: personal-<YOUR-INITIALS>
                          (e.g. personal-JD). Override to anything: personal-context, my-context.
                          NOTE: this is YOUR private system. It is NOT "personal-context-system" — that is the
                          public upstream scaffold this was generated from. Don't name your private
                          system personal-context-system unless you deliberately choose to.
  {{NAME}}              = your name or handle
  {{DATE}}              = today's date, YYYY-MM-DD
  {{TEMPLATE_VERSION}}  = the upstream scaffold release tag this was generated from (e.g. v0.7.0)
  {{TEMPLATE_COMMIT}}   = the upstream scaffold commit SHA this was generated from
  {{OWNER_CHOSEN_NAME}} = whatever you decided to call your system
Lines in [square-bracket italics] are illustrative examples — replace or delete them.
This file is the ADR: it records WHY the system is shaped this way, so a future AI (or future you)
can read it instead of re-deriving the reasoning. Keep it; it is part of the payload.
-->

## Provenance

This context system was generated from the public **`personal-context-system`** scaffold by apex solar kiss:
<https://github.com/apexSolarKiss/personal-context-system>

The upstream repo provides the architecture, templates, and setup interview. **This folder is your private implementation** — its content is yours and lives only here. Keep your private context in your own folder (`{{SYSTEM_NAME}}`), separate from any clone of the public scaffold, and **never commit private content back to the upstream repo.**

Clean model: `personal-context-system` is the method artifact; `{{SYSTEM_NAME}}` is your private implementation; this provenance is the lineage bridge between them.

*Architecture Decision Record (ADR) for a durable personal-context system you own. It explains the storage tiers, the file conventions, the cross-tool bootstrap pattern, and the public/private boundary. Use this file where the owner has approved it.*

---

## The principle behind all of this

You are not building "memory" for an AI tool. You are building **durable context that you own** — and AI tools (Claude, ChatGPT, whatever comes next) are rendering environments that consume it.

Tools come and go; memory features change; your files persist. The system is designed so the substance is yours and any tool can be plugged in or unplugged without losing what's been built.

**Two-year test:** if a new tool emerges and you can't drop your files into it, paste a short instruction, and have it understand you immediately — the architecture has failed.

---

## Three-tier storage model

Durable context lives in three tiers with different reliability properties across tools:

| Tier | Mechanism | Role |
|---|---|---|
| **1. Always-on preferences** | The tool's built-in preferences / memory feature, where it has one. Tool-specific; not all tools have it. | A few **behavior-only** things that should apply in *every* conversation: tone, response style, formatting preferences. No life facts — your name and other identity details live in `identity-and-voice.md`, a context file. Small and lean. |
| **2. Context files** | Markdown files in the tool's project/sources + an offline copy you own. Portable across tools. | The substantive durable content, organized by domain. **This is the load-bearing tier.** |
| **3. Past-conversation search** | The tool's history-search, where available. Lossy, best-effort. | Backup recall only. Never a primary store. |

**Rule:** if something matters across conversations, put it in a **file** (tier 2). Only keep something as an always-on preference (tier 1) if it is about *how the AI should behave* and you'd want it applied in literally every conversation. Don't trust thread context to survive, and don't rely on a tool's built-in preferences when the same content is needed in another tool — bias toward files.

**Quick test:** *would I want the AI to apply this in every conversation, even one about cooking or code?* If no, it's a file, not an always-on preference.

*(Advanced: in tools with a dedicated memory API — e.g. Claude's `memory_user_edits` — tier 1 maps onto that feature.)*

**Installing tier 1 (optional).** Where a tool has an always-on custom-instructions/preferences field, you can install a short **behavior-only** block there so it treats you consistently *across the whole tool*, not only inside one project. Keep it **behavior-only — no life facts** (those stay in your files); it is generated from your confirmed `identity-and-voice.md` preferences. But it is **not** an ephemeral re-derivation with no owner: its exact deployed string is owned by `chat-tool-settings.md`, the deployment canonical (see *Chat-tool settings: deployment-string authority* below). Decide a string change on purpose, record it there, then paste — don't silently regenerate it and lose the record of what is actually deployed.

### Chat-tool settings: deployment-string authority

The strings you paste into a tool's settings fields are their own layer, with their own canonical — **`chat-tool-settings.md`**. It exists because three distinct surfaces are easy to silently collapse into one "instructions" field, and because a compressed deployed string drifts from the semantic preferences it came from unless something durably owns it.

**Three deployment surfaces — keep them distinct:**

| Surface | Scope | Canonical block in `chat-tool-settings.md` |
|---|---|---|
| ChatGPT Project / Claude Project instructions | project only | *Project Instructions // ChatGPT + Claude Projects* |
| Claude account instructions | account-wide | *Claude Chat Settings // Instructions* |
| ChatGPT Personalization | account-wide | *ChatGPT // Personalization // Custom Instructions* |

**Semantic behavior vs. exact deployment string are different authorities.** `identity-and-voice.md` owns *what your preferences are*; `chat-tool-settings.md` owns *the exact compressed strings deployed to each surface*. A change to the former does not silently rewrite the latter.

**The authority chain — do not skip a link:** semantic behavior decision → explicit deployment-string decision → update `chat-tool-settings.md` → preserve the prior version under your system's snapshot conventions → manually paste the block into its named UI field → verify UI-to-canonical parity.

- **Live UI fields are mirrors.** A UI edit is not canonical until it is recorded back into `chat-tool-settings.md`.
- **Historical settings artifacts are history.** A superseded settings artifact (e.g. an older `project-instructions.md`) is retained as lineage, not rewritten to look current.
- **Files-over-memory holds for substance.** Durable facts live in your context files; if a tool's memory conflicts with a file, the file wins. Account-level blocks carry **behavior only — no life facts**.
- **Bootstrap-only connector mode is unchanged.** This settings layer is orthogonal to the connector read path; the four operating modes below still govern how canonicals are read.
- **Deployment-only, not a standing source.** `chat-tool-settings.md` is generated into your bundle and owns the strings, but it is not mounted as a project context source — `_INDEX.md` lists it under deployment-only.

### Connector-backed canonicals (optional refinement of tier 2)

Tier 2 says the load-bearing files live "in the tool's project/sources + an offline copy you own." Those two copies can collapse into **one live copy** when your AI tool can connect to your storage.

A context file may live outside the AI project — in Dropbox, Google Drive, or another service the tool reaches through a connector. Then the **cloud file is the canonical file**; the AI project standing-mounts only `_BOOTSTRAP.md` (which carries the `_INDEX.md` locator), fetches the approved `_INDEX.md` and relevant approved files live, and any uploaded copy is a mirror or fallback, not the source of truth.

**The index gives locations.** Before connecting, check that the project may see the index itself, including its descriptions and locators. Pause if the index or the tool’s permissions would expose more. Use exact locators for relevant, approved context files only. Never fetch deployment settings for context or search the whole drive. A read gives no permission to write.

Update the cloud source once. Projects that use a connector read approved files there directly. Projects that use uploads need fresh copies of just their approved files.

**Four operating modes.**
1. *Healthy cloud connector* — mount only `_BOOTSTRAP.md`. Fetch the approved index live at its exact locator, then the approved files the task needs.
2. *Temporary connector failure* — name the failed locator. Request only a current copy of an approved file. Resume live reads on recovery, preserve any unsynced changes for review and have the owner remove temporary copies.
3. *No connector by design* — upload or supply the approved bootstrap, index and relevant files. The index remains required.
4. *Filesystem-capable* — read the approved bootstrap, index and relevant files directly from the private folder.

A non-Markdown standing mount may remain only where a demonstrated tool or connector limitation requires it — explicit, narrow, evidence-based — and it does not restore the index as a standing mount.

---

## File convention

### Naming

- **Canonical / mounted copies are clean** — no date, no decoration (e.g. `family.md`). Their *location* (your folder, or a tool's project) establishes what they are.
- **Copies in transit carry a date prefix** — `YYYY-MM-DD_<name>.md` — so a file that has lost its folder context (in Downloads, being passed between tools) carries its own provenance. Strip the date prefix on landing.

### Headers

Every file carries a date stamp at the top so staleness is visible.

- **Reference files** (low-churn, "what is true") — single line:
  ```
  *Last updated: YYYY-MM-DD*
  ```
- **Workstream / archival files** (versioned, "what's happening" / "what happened") — a small metadata block:
  ```
  ---
  file: <name>.md
  type: <reference | workstream | archival>
  version: <n or 'final'>
  updated: YYYY-MM-DD
  ---
  ```

The date tracks "I've recently confirmed this is current," not only "first written." Bump it when you re-confirm a file, even if little changed. **Stale content is worse than missing content** — it actively misleads.

---

## Bootstrap pattern (this is what makes it tool-agnostic)

Tools differ in how they load project files:
- Some auto-load every source into every conversation.
- Some use a *retrieval* model — files are available but only fetched on relevance or explicit direction, so your index may not get read automatically.

Writing one version per tool would destroy the single-source-of-truth property. The bootstrap pattern solves it instead with three thin components:

1. **The Project Instructions block**, pasted into the tool's **project** instructions field — or, where a tool has no projects, supplied as chat-local invocation at the start of a chat — is the mechanism that reliably runs the bootstrap every conversation. ~2 sentences: *"At the start of every conversation, read `_BOOTSTRAP.md` first and follow it."* This is **project invocation**, distinct from account-wide personalization (which is behavior-only); do not install project invocation into an account-wide field.
2. **`_BOOTSTRAP.md`** directs the read order from bootstrap to index to approved topic files.
3. **`_INDEX.md` + topic files** supply the context chosen for this project.

Some tools automatically load every uploaded file. Check what the whole set reveals before sharing it.

---

## Tool-agnostic writing rule

Files load into multiple tools, so they must read cleanly regardless of which AI is reading. The split:

- **Tool fact** (about a real product's UI / constraint): name the tool. *"Tool X's memory has a fixed slot cap."* These don't generalize, so accuracy needs the proper noun.
- **Reader instruction** (telling the AI what to do): generalize. Use the **imperative** (*"Read this first."*) or **"the AI"** (*"the header is what the AI reads"*). Avoid binding an instruction to one specific model name.

This keeps a file from reading as "Tool X does this" when Tool Y is the one loading it.

---

## Public / private boundary (only if external tools will touch your context)

If you let a capability-bearing tool (a coding agent, a builder, anything that can write files / push to a remote / call external services) work near your context, separate what it may inherit from what it must never reach.

- **Shareable layer** — "conform-to" material only: naming + file conventions, style preferences, project instructions, this ADR, and any identity/voice details *you have deliberately marked as safe to share*. Don't assume identity is automatically safe — share only what you've decided is. A builder tool reads this *by reference* (to conform; never copying it wholesale into its own artifacts).
- **Private layer** — everything personal: household, finances, family, health, plans, records, and any identity details you haven't cleared for sharing. Never read by or depended on by builder tooling.

**Make the boundary structural, not just a rule.** Put the inheritable layer in its own subfolder and grant a tool *only that subfolder*:

```text
{{SYSTEM_NAME}}/
  inheritable/   <- identity + voice + naming conventions + this ADR.
                    The ONLY subtree a capability-bearing tool is granted.
  ...private files... (root)   <- never granted
```

A grant scoped to `inheritable/` exposes zero private files because they live one level up, outside the grant. Folder separation defines that boundary and makes it auditable. It replaces a behavioral wall (a tool *choosing* not to read private files) with a structural one — the tool *cannot* reach them — only where the tool is actually confined to that grant. Where it is, the grant boundary equals the content boundary.

> Note: this also means **anything published more widely than that trusted tool** (e.g. a public repo) must be a *genericized template*, not your live files — even inheritable files can carry personal specifics in their examples. Sanitize before publishing.
>
> And keep your private system in **its own folder**, separate from any clone of a public scaffold you generated it from. A scaffold clone is disposable installer source; your private context lives elsewhere and is **never committed back** to it.

---

## Source-of-truth hierarchy

When memory, files, and conversation disagree:

1. **A file wins over always-on preferences.** Files are your maintained source of truth; built-in preferences/memory are lossy behavioral compression.
2. **Use the designated source.** Use the live canonical when available. An uploaded copy cannot overrule it, even with a later date.
3. **Compare dates only between copies of equal authority.** Use the date inside the file over a date in the filename.
4. **Preserve unsynced changes.** Show the owner any conflicts between approved copies and let them reconcile differences before either copy is replaced or removed.

---

## Retrieval protocol (default AI behavior)

1. Start with the approved `_BOOTSTRAP.md`, then `_INDEX.md`.
2. Read only context files needed for the task and approved here. If approval is unclear, ask before reading.
3. Keep those limits for multi-domain requests and exclude deployment settings.
4. Propose the change and date. Write only on the owner’s explicit request with a tool that supports it.
5. Always-on (account-level) preferences hold **behavior/tone only** — no life facts, no index pointer. Project invocation (read `_BOOTSTRAP.md` → `_INDEX.md`) is owned by the Project Instructions block, and `_BOOTSTRAP.md` owns the exact `_INDEX.md` locator. New substantive content goes into **files**.
6. **"Remember this" guard.** Any request to remember/save a *substantive* fact (about people, finances, plans, records — not a behavioral instruction) requires reading the relevant approved file *first*. If it’s outside this project’s scope, pause and direct the owner to an appropriate private setting. If the fact is already there, say so and stop. Saving substantive facts to a tool's built-in memory is the exception; the file is the destination.

---

## Maintenance discipline

When new information arrives, ask:

1. **Behavioral or substantive?** Behavioral (how to engage, write, decide) → always-on-preference candidate. Substantive (facts, decisions, plans, records) → file candidate.
2. **If substantive, does a file already exist?** Propose a dated edit or a new private file. Before adding an index entry, check what it would reveal to existing readers. New topics have no default recipients.
3. **If behavioral: would I want this in *every* conversation across all contexts?** Yes → an always-on preference (if your tool supports them). No → reconsider; it probably doesn't belong there.
4. **If unsure → default to a file.** Always-on preferences are the more limited resource.

**End-of-thread habit.** Ask for specific edits. Review what each affected project can see before saving. Update the designated source once, bump its date and refresh only approved uploads.

**Imported material starts as a draft.** Review and redact the material at its source before transferring anything. An extraction may be incomplete, stale or inferred. Confirm what to keep, resolve contradictions and omit anything you don’t want saved. Agreement across sources is evidence. Only your review establishes what belongs in your files.

---

## Persisting durable artifacts (routed export)

When an artifact is **finalized, locked, or approved**, persist it deliberately — don't leave it living only as chat text, and don't dump a reflex copy somewhere arbitrary.

- **Conversation is not storage.** A locked artifact that exists only in a chat is one closed tab from lost.
- **Finalization triggers the review — not every output.** The trigger is a *finalized, durable* artifact; ephemeral one-offs are not filed.
- **Persist = route to its canonical home**, not "dump to a scratch/outputs folder":
  - a **repo deliverable** lives in its repo;
  - a **context edit** belongs in the designated source, with a transit copy only for an approved upload.
  - a **loose durable artifact** with no repo home goes to the system's scratch / outputs location;
  - an **ephemeral one-off** is not filed.
- **Check the home before writing.** Inspect what's already there; decide update vs. no-op vs. new artifact — so you don't duplicate something already versioned.
- **Supersede means history, not erasure.** Where the acting tool has filesystem write access, check-before-write carries a snapshot obligation: if the system defines an archive/snapshot folder, write a dated snapshot there before (or alongside) any canonical overwrite — unless a current byte-identical snapshot already exists. If the artifact belongs to a Git repo, Git history *is* the snapshot. A chat-only tool proposes the edit; the user performs the file/snapshot step. Prior snapshots are not deleted as ordinary update work.

---

## Artifact roles (and the optional plane split)

Durable content artifacts in a context system commonly carry one or more of three roles. Structural entrypoints such as the bootstrap, index, and any layout file retain a separate structural role. Naming these roles makes the differences visible; it does not require you to reorganize anything.

| Role | What it is | Example |
|---|---|---|
| **Context artifact** | Durable. Describes something true about you or a domain. | `identity-and-voice.md`, `family.md` |
| **Artifact of intent** | Carries operative direction. It may be **standing and invocable**, or **routed into the system** for action or decision. | a settings carrier, a standing prompt, a handoff memo, a decision request |
| **Provenance artifact** | A record of what happened. | a saved transcript, a dated snapshot, a closure note |

The roles are always real. **Where you put them is a separate question — and for most systems the answer is "all in one folder," which is fine.**

### The optional plane split

A system that routes a lot of intent — many inbound requests, handoffs from other people or tools — eventually finds that one folder holding all three roles is hard to scan. Some systems then separate the planes, and the two forms of intent separate differently:

```text
routed artifacts of intent    ->  optional routed-item folder
standing invocable carriers   ->  optional carrier folder
```

**This is opt-in, instance-owned, and reversible.** It is not a conformance requirement, not a prerequisite for anything else here, and not a sign that a flat system is doing it wrong.

- **A flat system is conformant.** Most personal systems never route enough intent to earn a split. Staying flat is the default and needs no justification.
- **Split only when volume earns it** — when scanning one folder has actually become the problem. Adopt it for the folder that hurts; you do not have to adopt it everywhere.
- **Fixed structural entrypoints stay at root.** Your bootstrap, your index, and any layout file are how the system is *found*. They never move into a plane.
- **A carrier folder exists only where you actually have standing invocable material.** An empty folder created for symmetry is clutter, not structure.
- **A state file exists only where a real routed workflow exists.** If nothing routes, nothing needs one.
- **Lifecycle suffixes are one operator's vocabulary, not this system's default.** Systems running cross-surface handoffs at volume develop suffix grammars to track what has been fed, read, and dispositioned. If you never route anything, you need none of it. Borrow the roles; don't import a grammar you have no use for.

**Quick test:** *do I regularly receive things from outside this system that need acting on?* If no, stay flat.

### Carriers are a role, not a filename

A **carrier** is a file you *invoke* — a prompt, a settings block, a standing instruction — as opposed to one you read for facts. `chat-tool-settings.md` is the current PCS scaffold's worked carrier, and it **is part of the generated bundle** — newly generated systems contain it. The broader carrier *role* is not tied universally to that filename: another context-system architecture may use a different carrier name, or may have no standing carriers at all. What matters is that an invoked file and a read-for-facts file are different things.

---

## Safety — what not to store here

Assume **anything in these files can be surfaced by any AI tool you upload them to.** Don't store passwords, full account numbers, private keys, or anything you wouldn't want appearing in a generated answer. This system is a *context layer* for helping AI tools understand you — **not** a password manager, legal archive, medical-record vault, or financial ledger. Keep sensitive source records elsewhere and reference them here only at the level of detail actually needed (e.g. "lease renews each spring," not the document; "primary checking at [bank]," not the account number).

---

## Keep it simple to start

Start with the smallest structure that captures you: an identity/voice file, plus a handful of domain files for the parts of your life you actually want the AI to hold. Add files only when a conversation produces content that fits nowhere. A system you maintain beats an elaborate one you abandon.
