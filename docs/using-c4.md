# Use Miyorgi C4 with your coding agent

Open the project you want to model. The skill helps your agent discuss the architecture and edit the model. The local Miyorgi CLI checks it and serves the interactive diagrams.

## Clean install on macOS

In Terminal, install the CLI and confirm you can run it:

```sh
brew install --cask miyorgi/tap/c4
miyorgi --version
```

In your project folder, run `miyorgi c4 setup --agent codex` for Codex, OpenCode or Pi, or `miyorgi c4 setup --agent claude` for Claude Code. Open a new chat in that folder. Codex, OpenCode and Pi share the same project skill.

## Upgrade an existing installation

Update the CLI once on your Mac:

```sh
brew update
brew upgrade --cask miyorgi/tap/c4
miyorgi --version
```

Then run the same setup command in each project whose skill you want to refresh. If setup finds a different copy, review any local edits first. To replace that copy with the bundled version, add `--force` to the setup command. Start a new chat to load the updated skill.

## Open the desktop preview

1. In **Codex desktop**, open your local project. In **Claude Desktop**, choose **Code**, start a local session and select the project folder.
2. Ask: **“Use the C4 skill to show the context diagram in the preview pane beside this chat.”**
3. If the agent replies with a link, paste the entire local URL into the app’s browser pane. Include everything after `#`, which lets the viewer access the model. Leave the viewer running as you request edits.

For OpenCode desktop, open the local viewer link from the chat. You can also start the viewer yourself with `miyorgi c4 serve --file workspace.dsl` from the model’s folder.

## Setup by agent

| Where you work | Run in the project folder | Start a session and use the skill |
| --- | --- | --- |
| Codex desktop | `miyorgi c4 setup --agent codex` | Open that folder as a local project. In a new chat, type `$c4` followed by your question. Ask to open the diagram in the preview pane. |
| Codex CLI | `miyorgi c4 setup --agent codex` | Run `codex` in that folder. Type `$c4` followed by your question. Open the local viewer link from the response. |
| Claude Code CLI | `miyorgi c4 setup --agent claude` | Run `claude` in that folder. Type `/c4` followed by your question. Claude reads the project skill from `.claude/skills/c4`. |
| Claude Desktop, Code tab | `miyorgi c4 setup --agent claude` | Choose **Code**, start a **local** session and select that folder. Type `/c4` followed by your question. If your session uses a separate worktree, run setup in that worktree so it contains the skill. |
| OpenCode desktop | `miyorgi c4 setup --agent codex` | Open the same folder in the local desktop app. Start a session and ask “Use the c4 skill to model this project.” Open the viewer URL returned by Miyorgi. |
| OpenCode CLI | `miyorgi c4 setup --agent codex` | Run `opencode` in the project. Ask “Use the c4 skill to show who uses this system.” Open the viewer URL. |
| Pi coding agent | `miyorgi c4 setup --agent codex` | Run `pi` in the project. Type `/skill:c4 Show who uses this system.` Allow project skill loading if prompted for a project you trust. |

Host references: [Codex skills](https://developers.openai.com/codex/skills/), [Claude Code skills](https://code.claude.com/docs/en/skills), [Claude Code on desktop](https://code.claude.com/docs/en/desktop), [OpenCode skill discovery](https://opencode.ai/docs/skills), [Pi skill commands](https://docs.pi.dev/latest/skills).

## Try one conversation

> Model a parcel tracking service. Customers track parcels and couriers upload scans. Show me the context diagram.

Then try an edit:

> Add SMS delivery alerts through Twilio. Show me what changed.

Keep the viewer open while you edit. If your agent gives you a link, use the complete local URL it prints. To start the viewer yourself for a model saved as `workspace.dsl`, run `miyorgi c4 serve --file workspace.dsl` in the project.

## Claude Desktop, Chat tab

For a project chat with a **live local viewer**, use the **Code** row above. For **Chat** alone, you can upload the public skill for modelling guidance:

1. In a temporary folder, run `git clone --depth 1 https://github.com/miyorgi/skills.git`.
2. Run `git -C skills archive --format=zip -o ../miyorgi-c4-skill.zip HEAD c4`. This creates a ZIP containing the public skill and its references.
3. In Claude, open **Customize → Skills**, choose the upload option, and select the ZIP. Enable the skill and start a new chat.
4. Ask Claude to use the C4 skill and return the DSL. Save the result in your project, then check and preview it locally. An uploaded chat skill alone does not give Claude access to your Mac’s Homebrew executable.

See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for availability and organisation settings.
