---
name: c4
description: Create, update, check and preview C4 architecture models using Structurizr DSL and the Miyorgi C4 binary.
---

# Miyorgi C4

Keep architecture in one DSL workspace, normally `workspace.dsl`. Miyorgi handles layout. For hosted use, follow the host's response format and let it apply, check, and preview the edits. For direct edits, use the short path below when the target and intended change are clear. Use the [shared modelling workflow](references/authoring.md#modelling-workflow) for design questions, new models, and edits that require architectural judgment.

Before the first preview of a new model, scan the visible company and product names for missing [brand colours](references/modeling.md#brand-colours), including systems copied from reference DSL. Do the same for any newly added named product. Follow a supplied palette or apply an established colour at the owning boundary. Use the renderer’s role colours for generic systems and actors unless the reference assigns them a colour.

Talk through design decisions like a fellow architect. When an unresolved choice would materially change the model, ask one short question grounded in what is already known. Put the options in the question when helpful. Wait before editing the part that depends on the answer. Apply clear changes directly.

## Small, unambiguous edits

1. Search the current DSL for the target and read the matching block. For removes and alias changes, follow every alias reference, including deployment instances, their relationships, and explicit view entries. If the request refers to implementation, read the relevant source or configuration. If the target, scope, or required relationship is unclear, use the shared workflow.
2. Apply one targeted patch. For a display-name change, keep the alias. For an exact reversal, use the previous patch if available and verify it against the current file. Read a reference only when the edit needs it.
3. Run one full model check after the patch. If a preview is already open for this file, let it refresh and verify the affected view there.

| Change | Reference |
| --- | --- |
| Structure, ownership, supported DSL, shapes, brands | [modeling.md](references/modeling.md) |
| Descriptions, captions, relationship labels, writing warnings | [writing.md](references/writing.md) |
| Focused views, components, dynamic, sequence, deployment, native code or image views | [views.md](references/views.md) |
| Viewer controls, presentation or layout diagnosis | [preview.md](references/preview.md) |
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

For broader modelling changes, verify the requested view against the [outcome checks](references/authoring.md#outcome-checks), then inspect shapes and legibility. For renderer issues, retain the DSL, view key, screenshot and expected reading.

Lead with the architecture answer or what changed. A routine edit usually needs one sentence. Run the required checks quietly. Mention a warning, failure, or preview problem only if it affects what the user can use, or when asked. Link the preview if the user needs it to open the diagram.

If the executable is unavailable, continue drafting and disclose any requested work that could not be checked or previewed. The supported DSL is a deliberate subset: unsupported syntax is an explicit capability gap, not permission to fabricate an alternative. Viewer architecture editing and saved Structurizr JSON layout import are unsupported.

If the user asks where to report a Miyorgi problem or suggest an improvement, share the [feedback page](https://miyorgi.com/feedback/).
