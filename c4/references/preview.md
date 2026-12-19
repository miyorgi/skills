# Preview and presentation

Use the actual URL printed by `miyorgi c4 serve`; its fragment contains the access token. Select the requested view by its declared key. Showing it requires no screenshot or export. The viewer reads the DSL; architecture editing happens in that file.

Use normal zoom to read labels and Fit for an overview. Large diagrams can scroll. The renderer reserves space for relationship labels and arrowheads at a consistent text size within each view. Zoom scales the entire view.

When reviewing a layout, check ownership and arrow direction first. Look for obscured labels, unnecessary bends, crossings and long connections. In automatic layouts, keep the primary customer and other people outside boundaries at the top, clear of overhead lines and labels. For people inside a group or boundary, prefer left, right, below, then above their system when the choices read equally well. Let shorter, clearer connections and legible text take priority over that order. Respect explicit layout choices. No extra screenshot or review pass is needed for routine edits.

If the user reports crowding, check which labels, shapes or arrows are affected. Preserve meaningful connections. If the view mixes unrelated questions, offer a focused view alongside the original.

Select an element to inspect its full description. Static rendering shows display descriptions. Interactive rendering retains the same geometry but hides those descriptions until hover or keyboard focus; names and metadata remain centered. Drill-down follows declared model views, never inferred element names or fabricated C4 levels. Sequence participants retain their full shapes.

Customers stay grey by default. Confirmed staff use a lighter organisation tint. The key names visible groups and boundaries. Check that group edges clear labels and adjacent frames. Automatic landscape alignment may leave unequal group sizes to preserve readable connections. Confirm external metadata against the model’s ownership tags, even when a provider uses its own colour. Lines and arrows follow the source colour. See [modeling.md](modeling.md#brand-colours) for ownership and contrast settings.

Classify a visible issue before editing: incorrect elements, ownership, directions, descriptions or scope require a model correction. Poor spacing, routing or text treatment in an otherwise truthful model requires a renderer fix. Capture the model, view key, screenshot, expected reading and actual problem. Do not introduce coordinates or alter architecture facts to disguise a renderer defect.

## Export

With a CLI that supports `export`, use `miyorgi c4 export --file workspace.dsl --view ViewKey --out diagram.svg` for a static SVG or `--out diagram.html` for an offline interactive diagram. The HTML contains a Download PNG button. Select the view key from the model. The command preserves existing output files and fails if the destination exists. If the installed CLI does not support `export`, explain that an update is needed.
