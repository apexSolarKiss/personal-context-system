*Last updated: {{DATE}}*

# Project Index // {{SYSTEM_NAME}}

Read this after `_BOOTSTRAP.md` directs you here. Listing a file tells you where to find it. Read only files this task needs and the owner has approved for this project or chat. If unsure, ask first.

---

## File convention (short)

- **Naming:** canonical + mounted copies use clean names; copies in transit carry a `YYYY-MM-DD_` prefix, stripped on landing. Full rule in `context-architecture-decisions.md`.
- **Headers:** every file carries a date stamp. Reference files use `*Last updated: YYYY-MM-DD*`; workstream/archival files use the metadata block.
- **Source of truth:** if a fact in the tool's built-in memory/preferences conflicts with a fact in a file, **the file wins.**
- **Artifact roles:** most domain and reference files named here are **context artifacts** — durable files describing what is true. Structural entrypoints such as `_BOOTSTRAP.md`, `_INDEX.md`, and any layout file retain their **structural** role; deployed prompts or settings retain their **carrier** role. Systems that also receive routed **artifacts of intent** or preserve **provenance artifacts** may optionally separate those roles into folders — see `context-architecture-decisions.md`. Flat remains valid.

---

## Canonical storage mode

Where your canonical files actually live — one of these is true for you:

- **Local-folder canonical** — the files live in a folder you own on disk; a filesystem-capable tool reads them there directly.
- **Cloud-connector canonical** — the files live in Dropbox, Google Drive, or another service your AI tool can connect to. The locators in the file list below are the **canonical locators** (a path, file URL, or file ID, depending on the connector), and the tool reads the live files through the connector. The AI project then standing-mounts only `_BOOTSTRAP.md` (which carries the `_INDEX.md` locator); `_INDEX.md` itself and the canonicals are fetched live, not held as permanent mounts.
- **Project-file mirror** — the files uploaded into the AI project are **copies**. If a local or cloud canonical also exists, the canonical wins and the upload is a fallback that can go stale.

This is optional. With no connector and no separate canonical folder, the uploaded project files simply *are* your working copy — the universal floor. Connector mode is an upgrade, not a requirement.

## Connector read protocol

**Three states.** In healthy connector mode, mount only `_BOOTSTRAP.md` and fetch the approved index live at its exact locator. During temporary failure follow the recovery steps below. Without a connector use the approved project files, including the index.

1. Use only the exact connector locators for approved files. Never search the whole drive to fill a gap.
2. Before substantive work fetch only relevant, approved context files. Skip deployment settings.
3. If an approved file is unavailable, identify the failed locator and ask for a current temporary copy approved for this project. Never reconstruct it from memory.
4. On recovery, use the live canonical again. Preserve unsynced differences for the owner to reconcile before they remove temporary copies. A newer upload cannot override the designated source.
5. **A connector read is verification, not write authority.** Propose edits back through the maintenance loop; only write through a connector if the tool explicitly supports it *and* the user asks.

---

## Files

<!--
This is a STARTER set. Keep only the files that apply to you; the setup interview can
delete the rest. Add new files (and categories) as your context grows. One line each:
  **`<name>.md`** // <type> // <one-line description + when to pull it>
In cloud-connector mode, add the canonical locator so the AI fetches the right live file:
  **`<name>.md`** // <type> // canonical: `<connector path / file URL / file ID>` // <when to pull it>
-->

### Bootstrap (read-first)

- **`_BOOTSTRAP.md`** // AI-facing entry point. Directs the read order: `_BOOTSTRAP.md` → `_INDEX.md` → topic files.

### Identity + voice

- **`identity-and-voice.md`** // reference // who you are at a glance + how the AI should talk to you (tone, formatting, what to challenge, comms conventions). *Read in each conversation where approved.*

### Life domains (starter set — keep only what applies)

- **`life-admin.md`** // reference // housing, logistics, recurring practicalities. *Pull for day-to-day planning.*
- **`family.md`** // reference // the people close to you the AI should know about.
- **`work.md`** // reference // what you do, current focus, working context.
- **`projects.md`** // reference // active projects worth tracking across conversations.
- **`health.md`** // reference // health context you want considered — keep it high-level (see the safety note in `how-to-use-this-system.md`).

### Meta

- **`context-architecture-decisions.md`** // the ADR. Read to understand *why* the system is structured this way. Also carries the public/private boundary if external tools touch this context.

### Deployment (not a standing project source)

- **`chat-tool-settings.md`** // deployment canonical // the exact strings pasted into tools' settings fields, split across three surfaces (project instructions + two account-level behavior blocks). **Do not mount it as a context source** — it is not read during conversations. `_BOOTSTRAP.md` owns project invocation; `identity-and-voice.md` owns semantic behavior; this settings canonical owns the exact UI strings. See the ADR's *Chat-tool settings: deployment-string authority*.

---

## Retrieval protocol

1. Read only the relevant, approved context files before substantive work.
2. For multi-domain requests keep the same sharing limits across topics.
3. Propose changes to the designated source, including its `Last updated` date. Write only when the owner requests it and the tool supports it.
4. Always-on (account-level) preferences hold **behavior/tone only** — no index pointer. Project invocation (read `_BOOTSTRAP.md` → `_INDEX.md`) is owned by the Project Instructions block; `_BOOTSTRAP.md` owns the exact `_INDEX.md` locator. New substantive content goes into files.

---

## Cross-tool deployment

Before changing a live file or this index, check which projects can already read it. Even a name, description or locator can disclose a new topic. Pause if the change would exceed anyone’s approved subset. Update the designated source once and refresh only approved uploaded copies. A new file has no default recipients.
