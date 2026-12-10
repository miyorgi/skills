# Use Miyorgi C4 with your coding agent

Open the project you want to model. The skill helps your agent discuss the architecture and edit the model. The local Miyorgi CLI checks it and serves the interactive diagrams.

## Install once on your Mac

In Terminal, install the CLI and confirm you can run it:

```sh
brew install --cask miyorgi/tap/c4
miyorgi --version
```

Then `cd` into your project folder and follow the row for your agent. Setup installs the skill in that project. Codex, OpenCode and Pi can all read the same `.agents/skills/c4` folder, so running the Codex setup command once covers all three.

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
