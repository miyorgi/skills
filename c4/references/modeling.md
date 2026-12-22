# Supported model and stable edits

## Translate architecture into C4

Interpret the architecture rather than transcribing every noun as a box. Identify the scope and viewpoint requested, then map the evidenced roles and responsibilities to C4 kinds:

| Kind | Meaning | Distinction to preserve |
| --- | --- | --- |
| Person | A human role interacting with the architecture | A job title or user role, not an application or a named individual by default |
| Software system | A cohesive set of capabilities providing value to people or other systems | A meaningful system boundary, not automatically every process, vendor or code repository |
| Container | An independently running application or data store within a software system | A C4 container is not specifically a Docker container; a library, class or module is not automatically a container |
| Component | A cohesive responsibility or interface inside a container | An internal unit, not an independently deployed service merely because it is called a component |

Use described responsibilities and operational boundaries to make this classification. If a term such as “service” could mean a system, running application or internal module, resolve it from the evidence; ask when the distinction materially changes the model and remains unknown. Do not manufacture a boundary to avoid the question.

A managed database can belong inside the modeled system even when a cloud vendor operates its infrastructure. A vendor name alone does not make a resource an external software system. Conversely, a separately owned system does not become an internal container merely because it integrates closely. Distinguish modeled system responsibility from hosting location and vendor ownership.

Do not impose a UI/API/store arrangement, microservices, an event bus or any other solution pattern. A valid architecture may have one application, several applications, stores, external services or a different evidenced structure. Model what was described. Recommend changes only when the user asks for architecture advice, and identify them as proposals rather than current facts.

## Evidence and ownership

Use user statements, existing model facts and inspected source/configuration to establish elements, ownership and interactions. Keep assumptions and proposed architecture changes separate from confirmed facts; ask only when a missing fact blocks a correct model change. Do not encode an assumption as an established relationship just to complete a diagram.

A container belongs inside its owning software system. An external software system stays outside that boundary even when tightly integrated. A group expresses an evidenced organizational grouping; it is not a substitute for a system's container boundary and does not change C4 kind or ownership. Never infer ownership or stronger relatedness from drawn proximity. Layout and alignment belong to the binary.

### Groups

At any size, check which elements belong together and why. Read the relevant DSL, user statements and nearby domain or ownership docs. Look for established boundaries even if the model has no groups yet. On later edits, check the affected peers for a missing group, an outdated membership or a separate owner. Reuse confirmed names. Preserve unrelated groups.

- Group peer systems by a documented business domain or organisation when it helps the reader. Group containers by a real subsystem. Use one consistent basis at a given level. Evidence can justify leaving some peers ungrouped.
- Group related services under a known provider when it clarifies ownership. Leave unrelated providers separate unless the user asks for an external grouping. Preserve existing groups. Let the renderer align nearby edges without adding filler elements or changing memberships.
- If the applications and stores form one software system, show that system once on the landscape and its internals in a container view. Confirm before restructuring an existing model.
- With a plausible but uncertain split, ask one question whose answer changes the diagram. “Do we run the repair network, or does a partner?” Or “Are Claims Portal and Triage separate systems or parts of one Claims system?” Reuse the answer. Skip questions for known boundaries, incidental edits or requests to keep the structure.
- A team name, shared technology, similar spelling, layout pressure or colour alone cannot establish a system boundary. Keep independent peers flat. If a view gets crowded, preserve the overview and offer a focused view of the relevant flow. Check that each group helps explain the selected view.

Let the question guide the reading order. For a clear hand-off, name what passes between the parties. A prescribing system sends a token to a patient, who presents it to a pharmacist. The dispensing system retrieves the prescription from the prescribing system. Keep that last arrow pointing back to its provider.

Place people inside a group or boundary only when membership is known. A patient dealing with a clinic and a pharmacy stays outside both. People with similar interactions in different groups can share a visual row. Keep their distinct roles. Group membership alone does not establish employment or brand affiliation. Never add groups, tags or relationships just to align shapes. Avoid inventing a sequence from dependencies or asking the user where to put a shape. When order matters and is unclear, use the evidence or ask one question about the interaction.

The [Structurizr cookbook](https://docs.structurizr.com/dsl/cookbook/groups/) demonstrates organisational boundaries on a landscape. The [notation guide](https://docs.structurizr.com/ui/diagrams/notation#boundaries-and-groups) distinguishes peer groups from the software system and container boundaries that indicate C4 scope. Use one grouping level for Miyorgi compatibility.

Relationships express the intended interaction or dependency. Preserve the actor or caller initiating it even when data returns in the opposite direction. Do not infer physical data flow, protocol or a reverse interaction from an arrow alone. Missing facts warrant a question when they materially affect kind, ownership, scope or interaction; otherwise retain the known facts and state the uncertainty without inventing detail.

## Human and software actors

For new models and workflow views, trace how the interaction starts. Include the primary initiator and the other evidenced roles needed to understand the flow: a requester, approver or notification recipient, for example. On system context views, show those people and systems and their interactions with the system in scope. Narrower views show only the participants that matter to their purpose. An upstream system can initiate work, and an internal timer can start a flow with no external actor. Do not invent a human or standalone scheduler. Ask one focused question if who or what initiates the interaction is unknown and changes the meaning of the view.

An external AI assistant that acts on an author's behalf can remain a software system while taking an actor position in the diagram. When the described architecture establishes this role, add `"miyorgi.layoutRole" "actor"` to that software system's properties. People already receive actor layout. The property changes placement, not kind, ownership or shape; an AI service used as an ordinary dependency should not receive it merely because it uses AI. A `Robot` shape alone does not establish the role.

Preserve who initiates the workflow. For human → assistant → tools, the human leads and the assistant follows. For an autonomous assistant initiating work, the assistant can lead. Retain actual relationship directions and dynamic response markers so return messages do not reverse this order. Do not add relationships or turn software into a Person to force prominence. The layout engine chooses positions from these facts.

## Represent known dependencies at the requested level

Write each evidenced relationship at the most specific level you know. For example, model the application sending invoices to the accounting provider. When implied relationships are enabled, Miyorgi also shows the owning system sending invoices in Context and Landscape views. An explicit relationship takes precedence for the same directed pair. Add a broader explicit relationship only when its purpose needs a distinct summary or the workspace disables inference with `!impliedRelationships false`.

A system-level dependency does not establish which container or component implements it. Use the evidence to identify the entry point or caller. If the installed binary predates inference, check the broader view before adding a grounded summary or suggest an upgrade.

For updates, retain aliases, view keys and declaration/relationship order; the binary derives relationship IDs from their order. Preserve untouched names, descriptions, tags, technologies, groups, styles and unknown properties. Add or amend only what the request and evidence justify. Avoid wholesale regeneration of an existing model.

## DSL subset

Use one declaration per line and braces on their own closing lines. The compact forms below describe syntax; expand their blocks across lines in a workspace. They do not prescribe which elements or views a project needs. Supported constructs are:

- `workspace "Name" { model { ... } views { ... } }`.
- `alias = person "Name" "Description"` and `alias = softwareSystem "Name" "Description"`.
- `alias = container "Name" "Description" "Technology"` nested inside its software system; technology may be omitted when unknown.
- `alias = component "Name" "Description" "Technology"` nested inside its container. Component, dynamic, sequence, deployment, native code and image view syntax is in [views.md](views.md).
- `group "Name" { ... }` for a single grouping level; nested groups are unsupported.
- Element blocks with `tags "Tag1,Tag2"` and `properties { "key" "value" }`, with each property on its own line. Unknown element properties are preserved; duplicate keys fail.
- `source -> target "Action label" "Technology"`; declare both endpoints first. Technology is optional. Relationship property/style blocks are unsupported.
- `systemLandscape "Landscape"`, `systemContext systemAlias "Context"`, `container systemAlias "Containers"` and `component containerAlias "Components"`, each with an `include *` block. Use distinct stable view keys. See [focused views](views.md#focused-views) for supported exclusions. Leave layout direction to Miyorgi by default. Preserve an existing `autoLayout` direction or add one if the user explicitly asks for it. Coordinates are unsupported.
- `views { styles { element "Tag" { shape ShapeName } } }`, expanded across lines.

Do not silently translate unsupported constructs into misleading alternatives. A component-shaped container remains a container; declare an actual component inside a container when the evidence establishes that abstraction. State a capability gap if the task needs an unsupported statement.

## Shape mapping

Proactively pick shapes for new elements based on their known roles. Apply them through tags and element shape styles. Preserve explicit choices and keep the default for an unclear role. Use architecture facts or explicit source notation, such as `ContainerDb`; a name alone is not evidence. Check the rendered view to confirm the chosen shapes appear.

| Evidence | Shape |
| --- | --- |
| Person | `Person` |
| Database or explicitly modeled database notation | `Cylinder` |
| Object-storage bucket | `Bucket` |
| Filesystem directory | `Folder` |
| Application running in a browser | `WebBrowser` |
| Known queue or event stream | `Pipe` |
| AI assistant represented as a software actor | `Robot` when appropriate to the user's notation |
| No specific presentation evidence | Default rounded box; preserve any explicit shape |

Supported names: `Box`, `RoundedBox`, `Circle`, `Ellipse`, `Hexagon`, `Diamond`, `Person`, `Robot`, `Cylinder`, `Bucket`, `Pipe`, `Folder`, `Component`, `WebBrowser`, `Window`, `Terminal`, `Shell`, `MobileDevicePortrait`, `MobileDeviceLandscape`. Honor explicit user choices among these shapes. Shapes change presentation, not C4 kinds or inferred responsibilities. Arbitrary colors, themes and other Structurizr style properties are not supported.

## Model files and saved layout

Use the DSL workspace as the normal editable model file. Do not generate a workspace.json companion merely for checking, rendering or brand settings. Scene data produced in memory is an implementation detail, not an extra model for the user to maintain.

A user migrating from Structurizr may explicitly want to retain manually adjusted positions or routes stored in a JSON workspace. Preserve that original file. The current Miyorgi CLI does not import saved manual layouts; state the limitation instead of claiming an automatic render preserves those adjustments.

## Brand colours

The source is `workspace.dsl`. Use a `properties` block on the workspace for a
company default, or on a software system, container, component or person for an
override:

```structurizr
properties {
    "miyorgi.brandColor" "#2463EB"
}
```

Use a six-digit hex value. An explicit user preference, including a supplied
palette or neutral styling, takes priority. Use the palette's designated primary
colour when one is given. Preserve colours already set in the DSL unless the
user asks to update them. When adapting a reference diagram, carry over its evidenced
colour groupings even for fictional systems. Preserve any explicit actor colours.

In [AWS deployments](views.md#deployment), let the renderer identify the
hosting service from deployment metadata. Leave service icons and tints out
of logical container styles.

When creating or updating a view, check the brand of any visible named company
or product with no colour set, including existing third-party systems. Confirm
the product identity from the model and conversation. Use its official primary
colour, or sample a representative hue from its official logo or product icon
when the asset uses multiple colours. Use a confidently known colour if lookup
is unavailable. Otherwise leave the colour unset and continue. A generic provider,
fictional name, ambiguous brand or technology choice alone does not establish
a brand. For example, hosting a bank's API on AWS leaves the API in the bank's
palette.

Skip palette questions during ordinary modelling. A domain name alone gives
no reason to assign its members a brand colour. Keep named groups legible
without colour. For a request like “Make these groups easier to follow”,
preserve existing colours and improve the view first. If the user asks to
colour by ownership and the project has two plausible meanings, ask once,
“Do you mean the team that runs each system or the company that owns it?”
Reuse the answer across views. If the requested styling is unsupported,
say so briefly and offer a supported alternative. Never change ownership,
tags or group membership just to obtain a colour.

Apply the colour at the narrowest owning boundary it represents. Use a workspace
default for a workspace dedicated to that brand. Set a separately branded system
or product's colour on its own element, letting its descendants inherit it.
Keep enterprise-wide defaults neutral when several organisations share the model.

The nearest owning element's brand overrides the workspace default. Mark a
separately owned third-party software system with `tags "External"`. Use this tag
for ownership. A bank-owned system still belongs to the bank when shown outside
another system's diagram boundary.

For example, Core Banking is outside Internet Banking but still belongs to the
bank. Only the third-party email service gets `External`. When ownership matters
and is unclear, ask once, “Does the bank run this service or buy it from a provider?”

Unbranded external systems use medium neutral grey. A system outside the
current scope can still be internal. Keep the `External` tag
when adding a provider colour. The type remains `softwareSystem`. Miyorgi shows
`[External software system]` automatically, including in a mixed group. A
visible group containing only external systems already supplies context, so
its members keep `[Software system]`. Keep these labels out of element names
and descriptions. Instances retain the logical
element’s colour. People and systems marked as actors do not inherit the
workspace brand automatically.

For a short key, pair `"miyorgi.brandName" "Big Bank"` with the existing
`miyorgi.brandColor` in the workspace or owning system's properties. Use the
organisation's short name consistently. Give a separate partner its own name
and colour on its system. Avoid repeating the brand on each child.

On a person who represents that organisation, set
`"miyorgi.affiliation" "Big Bank"` in the person's properties. Use the
partner's name for partner staff. Derive this from confirmed responsibilities.
Group membership, interaction, or exclusive use of one product alone does
not establish affiliation. For example, an employee using personal banking
acts as a customer. Leave that role neutral. Use `tags "Customer"` when
the model identifies a customer.

Name people by their role in the system. Tag confirmed employees `Staff`,
preserving existing tags. A role tag such as `Bank Staff` already qualifies.
An affiliation alone does not establish employment.

Let the renderer build the key from the visible roles sharing each colour.

- One distinct role, even if repeated, keeps its name. Examples include
  `Patient`, `Personal Banking Customer` and `Pharmacist, Elm Pharmacy`.
- Several staff roles at one organisation share `Staff, Big Bank`.
- Several neutral roles share `Customers` if all are tagged as customers,
  or `People` otherwise.

Check that the label fits everyone it covers. Keep role names and affiliation
separate in the model. Avoid adding colours, groups or tags for the sake of
a key entry. A view change can change the label without changing the colour.

An unknown or conflicting affiliation colour leaves a person grey. An
explicit personal colour wins. Do not guess, add a colour prompt, or use
an affiliation to move a person into a group. Keep generic software actors
separate from people.

A small set of systems inheriting one named workspace colour can receive
distinct tints. Each keeps its tint across views, including its containers,
components and instances. When the palette runs out, the shared brand colour
applies. Set an explicit system colour to preserve a specific shared palette.
Keep the organisation colour on the organisation. Never split groups or
invent owners for visual variety.

The renderer maps brand colours to a bright palette for display. Keep
the original hex values in the model. Similar hues can share a swatch.
Unbranded views can use colours by role, such as people and storage.
Frames have lighter fills than their shapes. Groups with mixed ownership
use a neutral frame. External images keep their original artwork.

Names are bold. Supporting text and labels use medium weight. Each line,
arrowhead and label uses the source’s colour family, including on return
messages. For white interiors, set `"miyorgi.brandStyle" "outline"`.

For an explicitly requested exact-brand comparison, set
`"miyorgi.brandContrast" "none"` in workspace or element properties. Outlines
and text then use the exact colour with no adjustment; source relationships
inherit it too. `"auto"` is the default contrast-aware mode. Do not disable
contrast adjustment unless the user asks.

For a size-aware brand treatment, use `"miyorgi.brandContrast" "readable"`.
Outlines retain the exact brand. Larger bold titles retain it where possible,
darkening only to reach 3:1 on white. Smaller text keeps the brand hue but is
darkened to reach 4.5:1. Relationships use source-coloured strokes with a 3:1
minimum and labels in the source's smaller-text colour. There is no C4-level
shading. Geometry and typography are unchanged.
