# Preview and presentation

Use the actual URL printed by `miyorgi c4 serve`; its fragment contains the access token. Select the requested view by its declared key. Showing it requires no screenshot or export. The viewer reads the DSL; architecture editing happens in that file.

New interactive diagrams open in Compact when available. The live viewer starts at Readable zoom. Interactive HTML starts at Fit. Keep the current detail choice when switching views. On older viewers, choose Compact in the detail menu if needed.

Use Fit for the whole diagram. Readable keeps names, relationship labels and metadata legible, zooming out further in Compact when space allows. Dense views may still need scrolling. Hover or focus for descriptions and full types. Choose Standard for more room inside shapes. Keep the DSL unchanged for display changes. PNG and SVG exports use Standard.

When reviewing an automatic landscape, preserve ownership, arrow direction and explicit layout choices. Check for obscured labels, missing arrowheads and crossings first. Keep people outside the groups at the top, clear of unrelated lines.

Prefer matching rows for comparable roles in peer groups. For example, a doctor and a pharmacist can each sit above their own system, with the patient above both groups. Let Miyorgi choose where lines meet shapes. Allow different positions if alignment crowds a label, adds crossings or makes text harder to read. When several placements work, favour straight links, clear gaps and a compact view.

No extra screenshot or review pass is needed for routine edits.

If the user reports crowding, check which labels, shapes or arrows are affected. Preserve meaningful connections. If the view mixes unrelated questions, offer a focused view alongside the original.

Select an element to inspect its full description. Static rendering shows display descriptions. In Standard, hover or focus a shape to read its description. Drill-down follows declared model views, never inferred element names or fabricated C4 levels. Sequence participants retain their full shapes.

Customers stay grey by default. Confirmed staff use a lighter organisation tint. The key names visible groups and boundaries. Check that group edges clear labels and adjacent frames. Automatic landscape alignment may leave unequal group sizes to preserve readable connections. Confirm external metadata against the model’s ownership tags, even when a provider uses its own colour. Lines and arrows follow the source colour. See [modeling.md](modeling.md#brand-colours) for ownership and contrast settings.

Classify a visible issue before editing: incorrect elements, ownership, directions, descriptions or scope require a model correction. Poor spacing, routing or text treatment in an otherwise truthful model requires a renderer fix. Capture the model, view key, screenshot, expected reading and actual problem. Do not introduce coordinates or alter architecture facts to disguise a renderer defect.

## Export

With a CLI that supports `export`, use `miyorgi c4 export --file workspace.dsl --view ViewKey --out diagram.svg` for a static SVG or `--out diagram.html` for an offline interactive diagram. The HTML contains a Download PNG button. Select the view key from the model. The command preserves existing output files and fails if the destination exists. If the installed CLI does not support `export`, explain that an update is needed.
