# Additional diagram views

Choose a view for the question being answered. More detail is not automatically
more useful. Reuse one logical model across views; only deployment instances add
physical identities. Do not invent components or infrastructure to populate a view.

## Titles, descriptions and keys

Set `title` and `description` in every authored view. Name the system, subject,
or scenario in the title. Use the description to tell readers what the view
explains. Describe deliberate exclusions by name or category when they shape
the picture. The standard scope of a C4 level goes without a list of everything
outside it.

The key names visible frames by type and model name, such as
`Group, Big Bank`, `System boundary, Internet Banking System` and
`Container boundary, Backend`. Use plain model names without the key prefix.
Dashed frames show groups. Groups with identical styling share one key entry.
Solid frames show expanded systems and containers.
Relationship colours follow the source. For a visual review, check the key in the requested view. If it is missing,
flag that limitation and include a key alongside the diagram when sharing it.

## Focused views

Use a static view’s purpose and intended audience to decide what belongs in it.
Keep the entry point and the real dependencies that explain the flow. If an
omission would change what the reader understands, keep the element visible or
ask one focused question. Keep the full view available alongside a named focus.

Use `tags "OperationsOnly"` on elements dedicated to running or supporting the
system, such as a backup scheduler or telemetry collector. Keep mixed-purpose
elements visible. A fraud check that can stop payment and a queue that delivers
customer notifications both belong in a view that explains those flows.

```structurizr
container shop "CheckoutReview" {
    title "Checkout review"
    description "Shows how shoppers place and pay for an order. Omits operations-only services and the returns portal."
    include *
    exclude "element.tag==OperationsOnly"
    exclude returnsPortal
}
```

Here, `returnsPortal` must be an existing DSL alias. Use an explicit exclusion
for an element irrelevant to this one view. Tag exclusions are reusable across
views. Remove either exclusion to restore the elements and their connections.
Keep the original relationships in the model. For deployment and ordered
interactions, author a distinct view for the scenario instead of filtering an
existing sequence or topology.

## Components

A component is a cohesive internal responsibility inside a container. It does not
run independently merely because the model shows it separately. Declare it within
the owning container, with the same description and technology conventions:

```text
statements = component "Statement service" "Builds monthly account statements." "Java"
```

In `views`, scope the view to that container:

```text
component backend "Components" {
    include *
}
```

The view shows the container's components and directly related people, systems or
containers. External containers remain outside the focused container boundary.
Do not model every class as a component or promote components to containers merely
to make them visible.

## Dynamic collaboration and sequence

Describe a specific scenario as ordered occurrences of existing relationships.
Use scenario-specific action labels without changing the logical dependency. A
dynamic scope can be a software system, container, or `*` for system-level traffic.
At container scope, internal participants are its components; other containers,
people and systems can participate at the boundary.

```text
dynamic backend "SignIn" {
    ui -> signInController "Submits credentials"
    signInController -> security "Checks credentials"
    security -> signInController "Returns verification result"
    signInController -> ui "Returns session"
}
image backend "SignInSequence" {
    plantuml "SignIn"
}
```

This example requires the corresponding forward model relationships to already
exist. Reverse occurrences can represent responses; do not add a reverse logical
dependency just to draw a response. If multiple modeled relationships exist for
the same endpoints, use the exact modeled description to disambiguate. Repeated
messages stay separate and retain declaration order. Labels may use explicit
numeric prefixes such as `1:`; otherwise the binary numbers them in order.

The `plantuml` reference above selects the native sequence presentation of an
existing dynamic view with the same scope; it does not run PlantUML. Participant
shapes keep their full measured dimensions, metadata and descriptions. Alternatively,
set `"miyorgi.presentation" "sequence"` in a dynamic view's `properties` block.

The supported scenario syntax is a serial sequence. Do not claim conditional or
parallel fragments, activation bars, or arbitrary UML semantics that the source
does not express. Interaction order describes a scenario, not necessarily global
concurrency or timing guarantees.

## Deployment

Keep logical ownership separate from physical hosting. A deployment node describes
an execution environment; a container instance references an existing logical
container and retains its shape and description. Reuse one logical container for
multiple evidenced deployments. Do not create a new logical system for each server.

Inside `model`, declare environments and nested nodes:

```text
deploymentEnvironment "Production" {
    host = deploymentNode "Application host" "Runs the statement application." "Linux" {
        appInstance = containerInstance backend
    }
    dataHost = deploymentNode "Database host" "Persists account records." "PostgreSQL" {
        databaseInstance = containerInstance database
    }
}
```

Select that environment in `views`:

```text
deployment banking "Production" "ProductionDeployment" {
    include *
}
```

`softwareSystemInstance systemAlias` represents an instance of an external system.
`infrastructureNode "Name" "Description" "Technology"` represents infrastructure
such as an evidenced load balancer. Deployment nodes can nest and carry `instances
"2"` to express a known replica count. Groups preserve organizational grouping.
Do not infer replicas, failover, hosting vendors or networks from the logical view.

Name the host so a reader can tell where the workload runs. Preserve existing
resource names. For new nodes, use the role when it distinguishes the host
(`Primary database` and `Read replica` with `Amazon RDS` as technology).
When the child already explains the job, use the familiar service name
(`Lambda` hosting `Label API`). Use short names like `S3` or `DynamoDB` inside
a clearly labelled AWS boundary. Keep the provider when it removes ambiguity.
Use metadata for a distinct runtime, engine or configuration when known.
Keep the same names at every zoom level and in both display modes.

For an AWS deployment, put the confirmed service in the host's name or
technology, such as `AWS Lambda`, `Amazon S3` or `Amazon RDS`. Use a specific
region only when known. Describe a standalone gateway or load balancer with
its service technology on the infrastructure node. Reuse existing instances.
Avoid adding a host or changing a shape just to get an icon. Follow the
[icon preferences](authoring.md#icons) for automatic and custom artwork.

Keep application colours on code, workers and directories. Model the actual
bucket, queue, table or database with its corresponding shape and technology.
The viewer marks recognised hosts and standalone services in the diagram and
key. A matching S3 bucket, SQS queue, DynamoDB table or RDS database picks up
the service tint, outline and text in that deployment. A directory in S3
retains its own colour. Preserve explicit styling and logical ownership.
If a distinction matters and the evidence is unclear, ask one question
about the resource, such as “Is this the bucket itself or a folder in it?”

Logical relationships are projected between their instances in the selected
environment. Explicit instance or infrastructure relationships are also supported.
If importing a source with a complete explicit physical topology, set
`"miyorgi.deploymentRelationships" "explicit"` in the deployment view properties
to use only that topology. Do not use this switch to hide unknown dependencies.

## Native Code views

Use native code elements when implementation details are available. They are a
Miyorgi extension, not standard Structurizr DSL. Nest them inside the component
they implement, and preserve evidenced names and signatures:

```text
adapter = component "Persistence adapter" {
    repository = codeElement "OrderRepository" "" {
        properties {
            "miyorgi.codeKind" "interface"
            "miyorgi.namespace" "orders"
            "miyorgi.visibility" "+"
        }
        member "Find(id OrderID) (Order, error)"
    }
    storage = codeElement "PostgresRepository" "" {
        properties {
            "miyorgi.codeKind" "struct"
        }
        member "connection *sql.DB"
    }
    storage -> repository "Implements"
}
```

Inside `views`, declare:

```text
code adapter "Code" {
    include *
}
```

Supported `miyorgi.codeKind` values: `class`, `interface`, `abstract`, `enum`,
`record`, `struct`, `function`, `module`. Omit the property if the kind is unknown.
Visibility uses `+` public, `-` private, `#` protected or `~` package-private when
those meanings apply. Members are nonblank opaque strings: preserve source
signatures rather than translating or inventing them. Namespace is retained in
details. Relationships use ordinary directed arrows and explicit labels such as
"Implements"; full UML arrow notation is not supported. Do not infer implementation
classes from a higher-level architecture description. Missing details are a gap
to report, not a reason to fabricate a Code view.

## Other embedded diagrams

An optional image view scoped to a component can preserve a supplied SVG, PNG or
JPEG using `image adapter "Reference" { image "data:image/svg+xml;base64,..." }`.
The payload must be real base64; the ellipsis illustrates syntax only. The binary
does not execute inline PlantUML or fetch remote images. Image text uses intrinsic
image size rather than native C4 text measurement.

Run `check` once for the workspace and show any requested views. In the DSL, for sequence,
verify chronology and responses; for deployment, verify environment, nesting,
replicas and instance identity; for code, verify member signatures, ownership and
relationship direction against the implementation evidence.
