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

**In a project** // Upload `_BOOTSTRAP.md`, `_INDEX.md`, the architecture decisions, your voice file and the topic files you want the project to use. Paste the **Project Instructions** block from `chat-tool-settings.md` into the project’s instructions.

**In a single chat** // If your tool has no projects, supply the same files and paste the Project Instructions block at the start of each chat where you want this context.

**With a cloud connector** // If your project can read your private Dropbox or Drive folder, you can keep just `_BOOTSTRAP.md` in the project. Put the exact location of `_INDEX.md` in the bootstrap, list the other file locations in the index and include the connector line in Project Instructions. If access fails, ask which file the tool couldn’t read and supply a current copy. Resume live reads and remove the temporary copy when access returns.

**On disk** // A tool with access to your private folder can read `_BOOTSTRAP.md` there and follow the index to the relevant files.

**Account settings are optional.** The Claude and ChatGPT account blocks cover behavior only. Keep personal facts in your files. You paste each chosen block into its named field and check that the text matches. Keep `chat-tool-settings.md` for reference and leave it out of project sources.

When something changes, say **“Update my context.”** Review the proposed edit, save it to your own folder and refresh any uploaded copies.

## Inside the repository

- [`SETUP-PROMPT.md`](SETUP-PROMPT.md) contains the interview, templates and installation guide. [`SHARE-KIT.md`](SHARE-KIT.md) gives you a short way to send the setup prompt to someone else.
- [`templates/`](templates/) holds the same seven templates as separate files for maintainers and tools with file access. The generated filenames drop `.template`.
- The [architecture decisions](templates/context-architecture-decisions.template.md) explain how the files work together and record their origin. [*Crossing the Wall*](https://atomicspacekitten.substack.com/p/crossing-the-wall) tells the story behind the public and private folders. Separate folders make the boundary visible. A tool can still reach any file its permissions allow.

## Release + upgrades

**Current release** // [`v0.8.1`](https://github.com/apexSolarKiss/personal-context-system/tree/v0.8.1). This patch clarifies the template check, the optional clone, file delivery and how to use your context in a new chat. Use the setup file at that tag to reproduce this version. The download above follows `stable`.

Earlier systems still work. No migration is required. Since v0.8.0 the system distinguishes context, instructions and historical records. One folder remains the default. You can separate those roles later and reverse that choice. Keep generated files outside the public checkout, even if you use a clone for setup.

<details>
<summary>Optional settings upgrade for systems built with v0.6.0 or earlier</summary>

Ask your tool to follow the migration in Step 5 of the setup prompt.

1. Create `chat-tool-settings.md` in your private folder. Keep your existing bootstrap text as the Project Instructions block. Generate the two behavior-only account blocks from confirmed preferences in `identity-and-voice.md`. Review and confirm all three strings separately.
2. If the bootstrap is in an account field, move it to project instructions or use it per chat, then remove it from the account field. Keep it global only if you explicitly choose and document a single-field exception.
3. List the settings file under deployment in `_INDEX.md`, update the owner’s manual where applicable and keep any old `project-instructions.md` as history. Install only your chosen blocks and verify each field.

</details>

The scaffold is feature-complete. Maintenance covers bug fixes, compatibility and required updates to shared repository instructions.

## Provenance + license

Published by [apex solar kiss](https://github.com/apexSolarKiss/personal-context-system). Your system’s architecture record identifies the source repository, template version, commit and generation date. Setup flags any version or commit it can’t verify.

Copyright 2026 Andrew S Klug // ASK

Licensed under the Apache License 2.0 // see [`LICENSE`](LICENSE)
