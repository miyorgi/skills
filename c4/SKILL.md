---
name: c4
description: Create, update, check and preview C4 architecture models using Structurizr DSL and the Miyorgi C4 binary.
---

# Miyorgi C4

Keep one editable DSL workspace, normally `workspace.dsl`. Model the actual responsibilities and interactions. Miyorgi handles layout. Prefer the primary customer above the groups and comparable roles aligned with the systems they use. Let readability guide exceptions. Preserve ownership, boundaries and arrow direction. In hosted sessions follow the host's response format and let it apply, check and preview edits.

## Conversation

- Answer questions from the current model and agreed decisions. If evidence is missing or stale, read just the relevant DSL or code. For discussion alone, leave the model and preview alone and skip setup and checks.
- When asked to show an existing diagram, switch the live preview to its declared key. Reuse it for follow-ups. New interactive diagrams default to Compact. Respect the user’s choice of layout and zoom.
- For an end-to-end trace, reuse a matching dynamic view or model the confirmed steps in order. The viewer offers the journey on static diagrams that contain every step. Never infer execution order from proximity or add connections just to complete a path.
- From the first draft, [look for meaningful groups and boundaries](references/modeling.md#groups). Revisit them when adding or changing people, systems or responsibilities. Use confirmed organisations, domains and subsystems. Tag a confirmed third-party software system `External`. Leave unrelated providers separate and let the renderer handle alignment and metadata. If a likely boundary would change the model, ask one specific question. Skip routine checks with the user.
- For a clear edit, apply it directly. If the evidence leaves a choice that changes the architecture, ask one short question and wait on that part. For example, “Does Core Banking check the name, or does Internet Banking call a separate service?” Carry the answer into the next turn. Reflect it in the result so the user can correct it. If they correct you, change only the affected decision and its consequences.
- Lead with the answer or the effect of the change. One sentence usually suffices. Omit successful validation, warning counts and tool setup from the reply unless asked. Surface problems that affect the result and give the next step. Include a link when needed to open the preview.
- Keep replies about the user’s architecture. Describe rendering problems in plain language. Mention Miyorgi’s internal dependencies or quote raw logs only when asked for those details.

Use the [shared modelling workflow](references/authoring.md#modelling-workflow) for new models and design work. For small edits use the steps below.

Preserve the project palette and apply defaults silently. When an ownership request could mean either company or operating team, resolve that distinction before editing. Never infer an owner from a shared colour. If the user wants to keep a shared palette, leave it intact. Offer labels or named groups for the distinction and skip colour allocation questions. Ask about colour only when the user wants colour to convey something and its meaning is unclear. Before the first preview of a new model, scan the visible company and product names for missing [brand colours](references/modeling.md#brand-colours), including systems copied from reference DSL. Do the same for any newly added named product. Follow a supplied palette or apply an established colour at the owning boundary. Give branded owners a short `miyorgi.brandName` for the key. Use a matching `miyorgi.affiliation` for confirmed representatives. Tag confirmed staff `Staff`. Use concise names for groups, systems and containers because the key names visible boundaries automatically. Customers and people with unknown affiliations stay neutral. Name people by their role, such as `Patient`. Let the key name a single visible role and group shared roles automatically. Preserve explicit overrides.

## Small, unambiguous edits

1. Search the current DSL for the target and read the matching block. For removes and alias changes, follow every alias reference, including deployment instances, their relationships, and explicit view entries. If the request refers to implementation, read the relevant source or configuration. If the target, scope, or required relationship is unclear, use the shared workflow.
2. Apply one targeted patch. For a display-name change, keep the alias. For an exact reversal, use the previous patch if available and verify it against the current file. Read a reference only when the edit needs it.
3. Run one full model check after the patch. On success, reply with just the change, e.g. “Renamed Workshop Portal to Repair Portal.” Let an open preview refresh automatically.

| Change | Reference |
| --- | --- |
| Structure, ownership, supported DSL, shapes, brands | [modeling.md](references/modeling.md) |
| Descriptions, captions, relationship labels, writing warnings | [writing.md](references/writing.md) |
| Focused views, components, dynamic, sequence, deployment, native code or image views | [views.md](references/views.md) |
| Viewer controls, Compact mode, presentation or layout diagnosis | [preview.md](references/preview.md) |
| Missing executable or installation | [tool-setup.md](references/tool-setup.md) |

## Check and preview

Reuse the executable already resolved in this session if it still works. Otherwise resolve it from this skill's generated `references/runtime.json` `binary` field, if present, or find `miyorgi` on PATH. Quote the path and verify a newly resolved executable with `--version`. If a recorded path no longer exists, try PATH before the setup reference. Use the resolved executable for both commands. Run `serve` only when a preview is needed and one is unavailable for the same file:

```sh
miyorgi c4 check --file workspace.dsl --json
miyorgi c4 serve --file workspace.dsl --view Containers
```

Substitute the actual file and declared view key. Check after editing; it is read-only and performs no layout. Errors block preview. Warnings require judgment against the evidence, not automatic rewriting.

If an edit or check fails, reread the relevant DSL and diagnostics. Repair the specific cause, using a unique anchor for ambiguous text replacements, then check again. Allow at most two repair attempts per failed change; stop sooner if facts are missing or the same failure repeats. Preserve or restore only your own failed edits to the last valid state, retaining unrelated user changes. Explain the remaining cause and next step plainly.

When asked to show a specific diagram in an existing live preview, run `miyorgi c4 show --file workspace.dsl --view ViewKey` using the actual file and declared key, after saving any changes. For a sequence, select the dynamic view with sequence presentation. This switches the viewer directly. Keep the current view on ordinary edits. If the command is unavailable, use the viewer picker. If no preview is open, start one with the requested key.

Reuse an existing preview for the same file when available. Use the full URL printed by `serve`, including its access token. In a desktop coding agent with a preview pane, open the URL in that pane. If you cannot control the pane, give the user a clickable link to open there. Launch a separate browser only if the user requests it or you are in a terminal-only host.

Verify the [modelling outcome](references/authoring.md#outcome-checks) from the DSL and check results. Miyorgi handles layout locally. For routine edits and previews, skip screenshots, exports and reading rendered SVG or scene data. Export only when requested or needed for a deliverable. Inspect a rendered view only for a requested visual review or a specific display problem.

If the executable is unavailable, continue drafting and disclose any requested work that could not be checked or previewed. The supported DSL is a deliberate subset: unsupported syntax is an explicit capability gap, not permission to fabricate an alternative. Viewer architecture editing and saved Structurizr JSON layout import are unsupported.

Before sending, remove routine status messages. Keep one useful question or the direct result. Always disclose a failed check, blocked preview or material limitation.

If the user asks where to report a Miyorgi problem or suggest an improvement, share the [feedback page](https://miyorgi.com/feedback/).
