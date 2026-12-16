# personal-context-system

![personal-context-system banner](personal-context-system-banner.jpeg)

**Keep your context across AI tools.** The setup prompt asks how you work, how you like to communicate and what you want an AI tool to know about you. It turns your answers into plain Markdown files you can edit and take to another tool.

This public repository contains the setup prompt and generic templates. **Keep your answers and generated files in a private folder outside the repository. Never commit them here.** Share only what you want a tool to see. Leave out passwords, private keys, full account numbers and sensitive records.

## Start here

1. Open [`SETUP-PROMPT.md`](https://raw.githubusercontent.com/apexSolarKiss/personal-context-system/stable/SETUP-PROMPT.md) and save the file. That one plain-text file includes all seven templates.
2. Attach it to a new chat and send **“Follow this file.”** If the tool rejects `.md`, rename a copy to `SETUP-PROMPT.txt`. If you can’t attach files, paste the entire contents, including the Template Appendix.
3. The tool should confirm that it can see all seven templates and ask whether you want to continue. If any templates are missing, supply the complete file before answering the interview questions.

You don’t need a GitHub account, a terminal or a clone of this repository. If your tool can open links, you can also paste the full text of [`BOOTSTRAP-PROMPT.md`](BOOTSTRAP-PROMPT.md). If that fails, attach or paste the full setup file.

## What you get

Your private folder holds `identity-and-voice.md` and one file for each topic you choose. For example, a writing project could use your editing preferences and `work.md` while leaving your household notes out.

| Where you run setup | How you receive your files |
|---|---|
| Chat, such as ChatGPT or Claude | Save the downloads or zip. If the tool can’t create downloads, save each labeled Markdown block as plain text with its exact filename. |
| A tool with file access, such as Claude Code or Codex | Start in a safe parent folder. Confirm a separate private destination such as `~/Context/personal-JD`. The tool can write there directly. A clone is optional. |

The complete set also includes `_BOOTSTRAP.md`, `_INDEX.md`, `context-architecture-decisions.md`, `how-to-use-this-system.md` and `chat-tool-settings.md`. Review the exact settings text before you approve it. Check that you have every file before installing anything.

## Use your files

Choose what each project or chat may see. Check the bootstrap, index and voice file too. Even an index entry can reveal a private topic or its location. If a required file or the tool’s permissions would expose more than you intend, pause and narrow access before sharing.

**In a project using uploads** // Supply the approved `_BOOTSTRAP.md`, `_INDEX.md`, architecture decisions, voice file and chosen topic files. Paste the **Project Instructions** block from `chat-tool-settings.md` into the project’s instructions.

**In a single chat** // Choose the files for that chat and supply the approved set with the Project Instructions block each time.

**With a cloud connector** // Mount only `_BOOTSTRAP.md`. Put the exact location of the approved `_INDEX.md` there and include the connector line in Project Instructions. Use live reads only for the files this project needs and may see. If access fails, supply a current temporary copy only for an approved file. On recovery, resume live reads, preserve any unsynced changes for review and remove temporary copies.

**On disk** // Direct the tool to the approved bootstrap and index. Limit reads to the approved files needed for the task.

**Account settings are optional.** The Claude and ChatGPT account blocks cover behavior only. Keep personal facts in your files. You paste each chosen block into its named field and check that the text matches. Keep `chat-tool-settings.md` for reference and leave it out of project sources.

When something changes, say **“Update my context.”** Review the proposed edit. Before saving, check who can already read the file and index. Preserve conflicting edits for review, update the designated source once and refresh only approved uploads. Choose who, if anyone, should receive each new topic.

## Inside the repository

- [`SETUP-PROMPT.md`](SETUP-PROMPT.md) contains the interview, templates and installation guide. [`SHARE-KIT.md`](SHARE-KIT.md) gives you a short way to send the setup prompt to someone else.
- [`templates/`](templates/) holds the same seven templates as separate files for maintainers and tools with file access. The generated filenames drop `.template`.
- The [architecture decisions](templates/context-architecture-decisions.template.md) explain how the files work together and record their origin. [*Crossing the Wall*](https://atomicspacekitten.substack.com/p/crossing-the-wall) tells the story behind the public and private folders. Separate folders make the boundary visible. A tool can still reach any file its permissions allow.

## Release + upgrades

**Version v0.8.2** // The setup prompt in this checkout asks you to check what each project may see, including the index. It directs the tool to preserve those choices and flag conflicting edits for review. The download above follows [`stable`](https://github.com/apexSolarKiss/personal-context-system/tree/stable) and may differ from this checkout. For a specific release, open its [tag](https://github.com/apexSolarKiss/personal-context-system/tags) and use the setup file there.

Earlier systems still work. No migration is required. Since v0.8.0 the system distinguishes context, instructions and historical records. One folder remains the default. You can separate those roles later and reverse that choice. Keep generated files outside the public checkout, even if you use a clone for setup.

**Optional sharing check for existing systems** // Downloads leave your files and settings alone. For each project or chat, review the bootstrap, index, Project Instructions, connector line and, where present, `context-architecture-decisions.md` and `how-to-use-this-system.md`. Check what the index reveals and what permissions allow. Pause if either exposes too much.

- Limit reads, temporary copies and upload refreshes to approved files needed there. Reading gives no permission to write. The designated live source takes precedence even over a newer upload. Preserve unsynced edits for review.
- Keep the old text as private history. Approve exact changes before saving or installing them. Never regenerate settings automatically. Keep account preferences behavior-only, without an index pointer. If you use `chat-tool-settings.md`, record approved settings there and verify each field after pasting.

For a sharing check alone, stop here. No new interview or rebuild is needed.

<details>
<summary>Optional settings upgrade for systems built with v0.6.0 or earlier</summary>

Use Step 5 of [the setup prompt in this checkout](SETUP-PROMPT.md). Older copies may tell you to reuse instructions unchanged.

1. Complete the sharing check above, including your architecture decisions and manual if present. Keep any `project-instructions.md` as private history.
2. Use the approved wording for Project Instructions in `chat-tool-settings.md`. Generate the two behavior-only account blocks from confirmed preferences in `identity-and-voice.md`. Review and confirm all three strings separately.
3. If the bootstrap is in an account field, move the approved instructions to the project or supply them per chat, then remove the old text from the account field. Keep an account-wide instruction only if you explicitly choose and document a single-field exception that respects your sharing limits.
4. List the settings file under deployment in `_INDEX.md`. Apply the approved edits to your architecture decisions and manual where applicable. Install only your chosen blocks and verify each field. Stop here without a new interview or rebuild.

</details>

The scaffold is feature-complete. Maintenance covers bug fixes, compatibility and required updates to shared repository instructions.

## Provenance + license

Published by [apex solar kiss](https://github.com/apexSolarKiss/personal-context-system). Your system’s architecture record identifies the source repository, template version, commit and generation date. Setup flags any version or commit it can’t verify.

Copyright 2026 Andrew S Klug // ASK

Licensed under the Apache License 2.0 // see [`LICENSE`](LICENSE)
