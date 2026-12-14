---
marp: true
theme: default
paginate: true

---
<!--
Guidance on using the template
- Use a mix of bullets and full paragraphs as if you were combining a presentation and
  speaker notes in one document.  
- Any referenced images should be checked into source control alongside your markdown.
- Use a markdown editor with a built-in linter such as `vscode` to ensure consistent rendering

CREATING SLIDES/PRESENTATION
- To create slides from this document, you can use Marp (Markdown Presentation Ecosystem):
   - Install Marp VSCode extension or CLI
   - Export to PDF/HTML/PPTX
   - Slide breaks occur at --- Add more slide breaks as needed
   - See https://marp.app/guide/ for more details
--> 

# Support MCP protocol version `2026-07-28`

**Architect:** Andrew Rouse

**Date:** 2026-12-04

**Associated Epic(s):** [open-liberty#35493](https://github.com/OpenLiberty/open-liberty/issues/35493)

---

## Design Thinking
<!-- _class: lead -->

---

### Technical Background

Model Context Protocol (MCP) is an open standard that allows AI agents and large language model (LLM) clients to call tools exposed by servers. An MCP server advertises a set of callable tools; an MCP client (typically an AI agent or IDE plugin) discovers and invokes those tools using a JSON-RPC 2.0 based protocol over a transport such as Streamable HTTP or STDIO.

Open Liberty supports the server side of MCP over the Streamable HTTP transport. A Liberty application can expose its business logic as MCP tools, making them callable by any MCP-compatible AI agent. Liberty does not implement the full MCP protocol (e.g. resources, prompts, sampling, roots) — it implements the **tools** capability and the core protocol machinery needed to support it: initialization handshake, transport, and tool listing and invocation.

---

The MCP specification is versioned by date. Liberty currently implements protocol versions **2025-11-25**, **2025-06-18** and **2025-03-26**. The MCP community has since published **2026-07-28**, which contains significant changes to the core protocol that affect how Liberty's MCP server implementation operates, including changes to session management, the initialization handshake, transport, and notifications.

---

Key concepts:

- **Protocol version**: A string (usually a date e.g. `2026-07-28`) negotiated between client and server, allowing both to support multiple versions and retain backwards compatibility.
- **Tools**: Callable functions a server exposes. A tool has a name, description, and input/output JSON Schema. Clients call `tools/list` to discover tools and `tools/call` to invoke them.
- **_meta**: Extra metadata can be sent with each request in the `_meta` parameter. The new protocol sends the protocol version and client information in `_meta` with each request.

---

### Old protocol: handshake

Initialize:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
        ...
    },
    "clientInfo": {
        ...
    }
  }
}
```
Followed by `notifications/initialized`

---

### Old protocol: request

Request:
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

---

### New protocol: request, no handshake

Request:
```jsonc
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        //...
      },
      "io.modelcontextprotocol/clientCapabilities": {
        //...
      }
    }
  }
}
```

---

### Problem Statement

MCP clients (AI agents, IDE plugins, desktop assistants, etc.) are beginning to adopt the `2026-07-28` protocol version. MCP clients are expected to continue supporting older protocol versions for some time, so this is not an immediate compatibility crisis — but Liberty risks falling behind as the ecosystem moves forward.

A more compelling reason to adopt `2026-07-28` is architectural: the protocol is now **stateless**, which greatly eases scaling deployments and makes high availability straightforward without requiring sticky load balancers or shared session state. With earlier protocol versions, Liberty can be configured to run in a stateless mode, but with the loss of some functionality.

---

The `2026-07-28` specification makes several **breaking changes** to the core protocol compared to `2025-11-25`:

- The `initialize`/`notifications/initialized` handshake is **removed**; clients that implement `2026-07-28` will not send an `initialize` request before calling tools.
- A new `server/discover` RPC is **required**.
  - This provides information about the server that was previously communicated during the `initialize` handshake, such as its capabilities.
- The `Mcp-Session-Id` header and server-maintained session state are **removed**; stateless operation is now required.

---

Breaking changes (continued):

- The `ping` method is **removed**.
- `tools/list` results now **must** include `ttlMs` and `cacheScope` fields.
- Results must carry a `resultType` field (`"complete"` or `"input_required"`).
- Some protocol error responses have changed.

---

### Interested Users

- Users who are exposing Liberty applications as MCP servers so that AI agents can call their business logic as tools, and who need those servers to be compatible with the latest MCP client versions.
- Users who want to deploy Liberty MCP servers in cloud or container environments with horizontal scaling and high availability, without needing session-affinity routing or shared session state.
- Users who are integrating Liberty MCP servers with AI tooling that has already adopted the `2026-07-28` protocol version.

---

### High Level User Stories

- As a **Liberty application developer**, I want my MCP server to be compatible with `2026-07-28` clients so that AI agents using the latest protocol version can discover and invoke my tools.
- As a **Liberty application developer**, I want my MCP server to continue working with `2025-11-25`, `2025-06-18` and `2025-03-26` clients so that my consumers do not need to upgrade immediately.

---

- As a **system administrator**, I want to deploy my Liberty MCP server behind a standard HTTP load balancer so that I can scale horizontally and achieve high availability without configuring session affinity.
- As a **system administrator**, I want to route MCP requests to different backend services based on the tool being called or its arguments so that I can partition workloads across specialised servers.

---

- As a **system administrator**, I want my Liberty MCP server to emit OpenTelemetry traces for incoming requests so that I can see which tools are being called, how long they take, and whether they fail, alongside the rest of my distributed traces, including those of the calling AI agent.

---

### Story 1: Compatibility with `2026-07-28` clients

#### As-Is

The Liberty MCP feature supports `2025-11-25` and earlier versions. A `2026-07-28` client sends a request without performing an `initialize` handshake first. Liberty does not recognise the protocol version and rejects the request.

If the client also supports `2025-11-25`, it can detect the failure, fall back to the `initialize` handshake, and successfully negotiate `2025-11-25`, so clients that support both versions still work. However, clients that only support `2026-07-28` have no fallback and fail entirely.

---

#### To-Be

Liberty supports `2026-07-28` alongside the older versions (`2025-11-25`, `2025-06-18`, `2025-03-26`) on the same endpoint. A `2026-07-28` client sends a request with client and protocol information in `_meta` and Liberty responds correctly under `2026-07-28`.

A client using an older version sends an `initialize` handshake; Liberty recognises this and serves it under the negotiated older version. All clients work without any configuration changes.

---

### Story 2: Continue working with older clients

#### As-Is

N/A — this story is about preserving existing behaviour. Today's Liberty already supports `2025-11-25`, `2025-06-18` and `2025-03-26` clients correctly.

#### To-Be

After upgrading to the new Liberty version, existing `2025-11-25`, `2025-06-18` and `2025-03-26` clients continue to work without any changes on the client side.

---

### Story 3: Deploy behind a standard HTTP load balancer


#### As-Is

A system administrator deploying multiple Liberty MCP server instances must either
- configure session-affinity (sticky) routing on their load balancer
  - the `2025-11-25` protocol ties a client to a specific server instance via `Mcp-Session-Id`
  - without sticky routing, requests routed to a different instance fail.
- enable Liberty's `stateless` mode
  - some protocol features (e.g. cancelling a tool call) are unavailable

---

#### To-Be

Because `2026-07-28` is fully stateless, all Liberty instances handle any request identically.

When only `2026-07-28` is used, the administrator can deploy Liberty MCP servers behind a plain round-robin load balancer with no session affinity required, and with no protocol features lost.

If older protocol versions are also used, session affinity or Liberty's `stateless` mode are still required.

---

### Story 4: Route requests based on tool name or arguments

#### As-Is

All MCP requests are HTTP POSTs with a JSON body. The tool name and arguments are buried inside the JSON payload, so an HTTP load balancer cannot inspect them without parsing the body.

---

#### To-Be

`2026-07-28` requires clients to send additional HTTP headers:
- `Mcp-Method` on every POST
- `Mcp-Name` on every tool call
- `Mcp-Param-<name>` for every tool parameter annotated with `@McpParamHeader`

A system administrator can configure their load balancer to route on these standard headers — for example, sending calls to a `heavyProcessingTool` to a dedicated high-memory cluster — without any application changes.

---

For load balancer routing based on headers to be reliable, the administrator must ensure that only `2026-07-28` clients can connect (as older clients do not send these headers). Liberty supports this via the `minProtocolVersion` configuration option to restrict the accepted protocol versions.
Additionally, Liberty validates that the `Mcp-Method`, `Mcp-Name` and any `Mcp-Param-*` headers are present and consistent with the request body, rejecting requests where they are missing or mismatched.

---

### Story 5: Trace MCP requests with OpenTelemetry

#### As-Is

A system administrator running Liberty MCP servers gets basic HTTP traces from the servlet container, but these carry no MCP-specific information in their attributes. Every MCP request looks like an HTTP POST to the same endpoint, so the administrator cannot tell which tools are being called or whether they fail.

MCP trace context propagation information in the `_meta` parameter is not honoured.

---

#### To-Be

Liberty emits OpenTelemetry spans for incoming MCP requests, following the [OpenTelemetry MCP semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/mcp.md#server). The administrator can see which tools are called, how long they take and whether they fail, alongside the rest of their distributed traces.

MCP trace context propagation information is read from `_meta` and used as the parent span. When trace context is present, the HTTP span is added as a span link.

---

### Feature Design

This feature updates the existing `mcp-1.0` Liberty feature to support the `2026-07-28` protocol version alongside the existing `2025-11-25`, `2025-06-18` and `2025-03-26` versions.

---

#### Version negotiation and dual-protocol handling

All protocol versions since `2025-06-18` include an `Mcp-Protocol-Version` header which states the protocol version. A request without this header is assumed to be `2025-03-26`.

`2026-07-28` also includes this information in `_meta`, along with other client information, rather than sending it in an `initialize` handshake. The server always reads both the header and `_meta`. If `_meta` contains a protocol version, the header must be present and match it, otherwise the request is rejected. A header stating `2026-07-28` without a matching `_meta` is also rejected.

A new request parsing layer is introduced to detect which protocol version is in use and parse the message accordingly.

---

Old sequence (`2025-11-25` and earlier)

```mermaid
sequenceDiagram
    participant Client
    participant Server as Liberty MCP

      Note over Client,Server: Handshake
      Client->>Server: initialize (protocolVersion in body)
      Server-->>Client: InitializeResult (protocolVersion in body)
      Client->>Server: notifications/initialized
      Note over Client,Server: List tools
      Client->>Server: tools/list
      Server-->>Client: result
      Note over Client,Server: Call tool
      Client->>Server: tools/call
      Server-->>Client: result
```

---

New sequence (`2026-07-28`)

```mermaid
sequenceDiagram
    participant Client
    participant Server as Liberty MCP
      Note over Client,Server: List tools
      Client->>Server: tools/list (protocolVersion in _meta)
      Server-->>Client: result
      Note over Client,Server: Call tool
      Client->>Server: tools/call (protocolVersion in _meta)
      Server-->>Client: result
```

---

If the server receives a request with a protocol version it does not support, it returns an "Unsupported protocol version" JSON-RPC error with a 400 status code. The error body includes information about the protocol versions it does support.

`2025-11-25` just specified that an unknown protocol version should return a 400, so the new error response here contains more information but is compatible.

---

Old handshake methods (`initialize`, `notifications/initialized`) and `ping` are restricted to older protocol versions. If a request that invokes them carries the `2026-07-28` version header, it receives a "Method not found" JSON-RPC error.

Calling `initialize` without a version header and attempting to negotiate `2026-07-28` is also not permitted and the server will respond by selecting the latest version that supports `initialize` (`2025-11-25` unless changed via `maxProtocolVersion`).

---

#### Client request interface

In older protocol versions, some per-client data (such as client identity and capabilities) is established during the `initialize` handshake and stored in server-side session state. In `2026-07-28`, this same data is carried on every request in `_meta`.

A new internal interface is introduced to abstract over this difference, avoiding unnecessary protocol-version checks being scattered throughout the implementation.

---

#### `McpParamHeader` annotation

A new annotation is added to [MCP Java Annotations](https://github.com/mcp-java/java-mcp-annotations) to mark a tool parameter as one that should be promoted to an HTTP header on requests. This allows load balancers to route on tool arguments without needing to parse the JSON body.

```java
@Tool
public String myTool(@ToolArg(name = "targetRegion") @McpParamHeader("Target-Region") String targetRegion,
                     @ToolArg(name = "query") String query)
{ ... }
```

When a client calls this tool, the Liberty MCP server instructs the client (via the tool's input schema) that `targetRegion` should also be sent as an `Mcp-Param-Target-Region` HTTP header, making it visible to intermediary load balancers.

---

#### Changes to `tools/list` response

The `tools/list` response must now include `ttlMs` and `cacheScope` fields when using `2026-07-28`:

- **`ttlMs`**: a freshness hint (in milliseconds) allowing clients to cache the tool list and reduce polling. This value is configurable via Liberty server configuration.
- **`cacheScope`**: either `"public"` (shared intermediaries may cache) or `"private"`. The value is set to `"private"` if any tools have role restrictions, and `"public"` otherwise.
  - currently role restrictions are the only way that the tool list can be different for different callers

---

#### Changes to all responses

All results must now include a `resultType` field. For every call we process, this is always `"complete"`. This field is added automatically by the Liberty MCP runtime.

The spec allows tool calls to return a `resultType` of `input_required` to send an elicitation request to the client, but this is not currently supported in `mcp-1.0` and is not in scope for this feature.

---

#### Changes to error responses

Some error responses have changed their HTTP response code or body content:

| Error | `2025-11-25` | `2026-07-28` |
| ----- | -----------  | ------------ |
| Unsupported protocol | [HTTP `400`][old-bad-protocol] | [HTTP `400`][new-bad-protocol-http] + [JSON-RPC `-32022` with specified body][new-bad-protocol-schema] |
| Unknown JSON-RPC method | JSON-RPC `-32601` | [HTTP `404` + JSON-RPC `-32601`][new-unknown-method]

Note that all clients will receive the new unsupported protocol error response, since we don't understand the protocol they're attempting to use. Old clients should still recognise it as a 400 error.

[old-bad-protocol]: https://modelcontextprotocol.org/specification/2025-11-25/basic/transports#protocol-version-header
[new-bad-protocol-http]: https://modelcontextprotocol.org/specification/2026-07-28/basic/transports/streamable-http#protocol-version-header
[new-bad-protocol-schema]: https://modelcontextprotocol.org/specification/2026-07-28/basic/versioning#protocol-version-negotiation
[new-unknown-method]: https://modelcontextprotocol.org/specification/2026-07-28/basic/transports/streamable-http#protocol-version-header

---

#### `server/discover`

The `server/discover` method is implemented and must be supported on `2026-07-28`. It allows clients to probe the server's supported protocol versions and capabilities. In previous versions this information was included in the `initialize` handshake.

Like `tools/list`, the response contains `ttlMs` and `cacheScope` fields. `cacheScope` is always public because it is the same for all clients, while `ttlMs` can be configured with the `serverDiscoverTtl` attribute of the `mcp` element in `server.xml`.

---

`server/discover` response:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28", "2025-11-25", "2025-06-18", "2025-03-26"],
    "capabilities": {
      "tools": {}
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "ExampleServer",
        "version": "1.0.0"
      }
    },
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

_The request has no parameters other than the standard `_meta`._

---

#### Use of MCP Semantic Conventions

We will use the current draft version of the [MCP Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/mcp.md#server), which are not yet stable. If these semantic conventions are updated in the future, `mcp-1.0` will continue to use this version to maintain backwards compatibility with existing dashboards and alerts.

Once the MCP Semantic Conventions stabilize, or if they evolve significantly, a configuration option or new feature version may be introduced to adopt the updated conventions.

---

### End User Overview

```mermaid
graph LR
    A["🤖 AI Agent\n(2026-07-28)"]
    B["🔧 IDE Plugin\n(2025-11-25)"]
    S["Liberty MCP Server\nmcp-1.0\n───────\ntools/list\ntools/call\nserver/discover"]

    A <-->|"stateless request / result\n(_meta, no handshake)"| S
    B <-->|"initialize handshake + calls\n/ InitializeResult + responses"| S
```

<!-- `mcp-1.0` now supports the `2026-07-28` MCP protocol version alongside the existing `2025-11-25`, `2025-06-18`, and `2025-03-26` versions. Both old and new clients connect to the same Liberty endpoint — the server automatically detects which protocol version is in use and responds accordingly. Existing clients require no changes.

The main benefit of `2026-07-28` is that the protocol is fully stateless: there is no session setup handshake and no per-connection server state. This makes it straightforward to scale Liberty MCP servers horizontally behind a plain load balancer, with no sticky routing required. -->

---

## Externals Design
<!-- _class: lead -->

---

### Communication

This is a protocol version update to an existing feature rather than a net-new capability, so the primary communication channel is the standard beta and GA release blog posts. The following are recommended:

- **Beta blog post**: mention `mcp-1.0` now supports `2026-07-28`, highlighting the stateless operation benefit for scaled deployments. Target audience: Liberty application developers and system administrators evaluating the beta.
- **GA blog post**: include a summary of the `2026-07-28` support alongside other GA content.

<!--
A dedicated blog post or guide is not considered necessary for this release — the changes are additive and the existing MCP documentation covers the developer experience sufficiently.
-->

---

- **Docs update**: update the [MCP Server documentation page](https://openliberty.io/docs/latest/liberty-mcp-server.html) to document the `2026-07-28` support, the new `McpParamHeader` annotation, and the `toolListTtl` and `serverDiscoverTtl` configuration. Add a brief example showing the annotation usage.
- **Guide update**: a guide for `mcp-1.0` is being worked on, it will be reviewed for anything that needs updated.

---

### Java APIs/SPIs

The only new public API in this feature is the `@McpParamHeader` annotation, added to the [MCP Java Annotations](https://github.com/mcp-java/java-mcp-annotations) project (a third-party API that Liberty provides support for).

No new Liberty-owned Java APIs or SPIs are introduced by this feature.

<!--
@McpParamHeader was described on a previous slide
-->

---

### RESTful API Design

This feature does not expose any new REST endpoints. The `2026-07-28` protocol version introduces the following new HTTP headers on the existing MCP endpoint:

| Header | Direction | Description |
|---|---|---|
| `Mcp-Method` | Client → Server | The JSON-RPC method name (e.g. `tools/call`). Required on all `2026-07-28` POST requests. |
| `Mcp-Name` | Client → Server | The name of the tool being called. Required on `tools/call` requests. |
| `Mcp-Param-<HeaderName>` | Client → Server | A tool parameter value promoted to a header via `@McpParamHeader`. Present only for parameters annotated with `@McpParamHeader`. |

---

### Admin / Config / Command Line

By default, the Liberty MCP server accepts all supported protocol versions. Four new configuration attributes are added to the existing `mcp` server configuration element:

- **`minProtocolVersion`**: restricts the server to only accept requests using this protocol version or later. Requests using an older version receive an `UnsupportedProtocolVersionError`. This allows an administrator to enforce that only `2026-07-28` clients can connect, making header-based load balancer routing reliable.

---

- **`maxProtocolVersion`**: restricts the server to only accept requests using this protocol version or earlier. Requests using a newer version receive an `UnsupportedProtocolVersionError`. This allows an administrator to prevent newer protocol versions from being used if they cause unexpected behaviour in their environment. If `minProtocolVersion` is greater than `maxProtocolVersion`, the server will fail to start with a configuration error.
- **`toolListTtl`**: sets the `ttlMs` freshness hint returned in `tools/list` responses, expressed as a Liberty duration (e.g. `60s`, `5m`, `500ms`). Defaults to a reasonable value (TBD during implementation). Set to `0` to disable client-side caching.
- **`serverDiscoverTtl`**: sets the `ttlMs` freshness hint returned in `server/discover` responses, expressed as a Liberty duration (e.g. `60s`, `5m`, `500ms`). Defaults to a reasonable value (TBD during implementation). Set to `0` to disable client-side caching.

> **Note:** The existing `stateless` configuration attribute has no effect for `2026-07-28` clients, as this protocol version is always stateless. It continues to apply for older protocol versions.

---

Example — accept only `2026-07-28` (enforce latest):
```xml
<mcp minProtocolVersion="2026-07-28" toolListTtl="60s"/>
```

Example — cap at `2025-11-25` to disable `2026-07-28` if it causes issues:
```xml
<mcp maxProtocolVersion="2025-11-25"/>
```

> **Alternative considered: `protocolVersions` range attribute**
> An alternative design would expose a single `protocolVersions` attribute accepting a range (e.g. `protocolVersions="2025-11-25..2026-07-28"`) or a single pinned version (e.g. `protocolVersions="2025-11-25"`). This is more compact but the syntax is non-typical in Liberty config, and may be less intuitive than separate min/max attributes.

---

### Developer Experience

For most developers, this feature is transparent — existing MCP tool implementations require no code changes. The Liberty runtime handles the protocol version differences automatically.

---

The only new developer-facing change is the `@McpParamHeader` annotation, which is an opt-in addition to [MCP Java Annotations](https://github.com/mcp-java/java-mcp-annotations). Developers who want to enable header-based load balancer routing add the annotation to specific tool parameters; those who don't are unaffected.

- **Build tools (Maven/Gradle)**: the MCP Java Annotations dependency version will need to be updated to pick up `@McpParamHeader`, but this is a minor version bump with no breaking changes.
- **Deployment**: developers can safely deploy behind a simple load balancer without session affinity or stateless mode only once all clients have migrated to `2026-07-28`.

---

### Deprecation & Stabilization

No Liberty features are being stabilized by this change. The `mcp-1.0` feature continues as-is with additional protocol version support.

Nothing is being deprecated.

---

### Monitoring

No new metrics are required. Use of the `2026-07-28` protocol version can be tracked via the protocol version attributes on existing metrics.

Support for MP Telemetry Tracing will be added, creating spans according to [MCP Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/mcp.md#server). Trace context propagation information sent by clients in `_meta` is used as the parent of the MCP span, and the HTTP span created by the servlet container is added to it as a span link.

---

### InstantOn

This feature updates the `mcp-1.0` Liberty feature. InstantOn is supported.

- **Does the functionality support InstantOn?** Yes.
- **Can the feature respond to dynamic config updates?** Yes. The new `minProtocolVersion`, `maxProtocolVersion`, `toolListTtl`, and `serverDiscoverTtl` attributes are configuration-only and can be updated dynamically.
- **Do dynamic config updates require application restart?** Yes. The MCP configuration lives under the `<application>` element and the application is restarted when it is updated.

---

- **Is there configuration typically only known at deployment time?** No.
- **Does the feature establish state at startup that must be unique per instance?** No.

---

### Versionless Features

N/A — `mcp-1.0` is not a MicroProfile or Jakarta EE feature and does not participate in the versionless feature mechanism.

---

## Quality Assurance
<!-- _class: lead -->

---

### Open Source Software

The primary OSS dependency is [MCP Java Annotations](https://github.com/mcp-java/java-mcp-annotations), which already exists in Liberty as a dependency of `mcp-1.0`. This feature requires a version update to pick up the new `@McpParamHeader` annotation.

Andrew is a committer on MCP Java Annotations.

---

### Beta

- The new `minProtocolVersion`, `maxProtocolVersion`, `toolListTtl` and `serverDiscoverTtl` configuration attributes will be marked as `"ibm:beta"` in the metatype and ignored if set on a GA runtime.
- The `2026-07-28` protocol support itself will be gated behind the beta edition JVM property so that it is inaccessible in the GA image until the feature is complete and approved.
  - requests using `2026-07-28` will be treated as any other unknown protocol
  - `server/discover` will be treated as any other unknown method

---

- The new `UnsupportedProtocolVersionError` response will not be used, clients still receive a 400 with no body.
- The `McpParamHeader` will be excluded from the API jar in the `dev` directory until the feature is GA.
  - Beta users can depend directly on a newer version of Java MCP Annotations to compile their applications.

---

### Automated Testing

Tests will be added to the existing MCP FAT bucket. Existing tests for golden paths and scenarios where behaviour differs will be run on both the old and new protocols. No new FAT bucket is required.

---

Non-obvious scenarios that should be explicitly tested:

- A `2026-07-28` client and a `2025-11-25` client connecting to the same Liberty endpoint concurrently, verifying both are served correctly.
- Using an unrecognised or unsupported protocol version results in an `UnsupportedProtocolVersionError` (a JSON-RPC "Unsupported protocol version" error which lists the supported versions) with HTTP 400.
- `minProtocolVersion` set to `2026-07-28` — verify that a `2025-11-25` client receives an `UnsupportedProtocolVersionError`.
- `maxProtocolVersion` set to `2025-11-25` — verify that a `2026-07-28` client receives an `UnsupportedProtocolVersionError`.
- `minProtocolVersion` greater than `maxProtocolVersion` — verify the server fails to start with a clear configuration error message.

---

- `Mcp-Protocol-Version` header mismatched with the request body — verify the request is rejected with an appropriate error.
- `Mcp-Method` or `Mcp-Name` header missing or mismatched with the request body — verify the request is rejected with an appropriate error.
- `Mcp-Param-*` header value mismatched with the corresponding parameter in the request body — verify the request is rejected.

---

- `server/discover` and `initialize` return the correct list of supported protocol versions under various `minProtocolVersion`/`maxProtocolVersion` configurations.
- Calling `initialize` or `ping` with a `2026-07-28` protocol version header results in a "Method not found" error and HTTP 404.
- Attempting to use `initialize` to negotiate `2026-07-28` results in the selection of the latest enabled protocol version which supports `initialize`.
- Attempting to use `initialize` when `minProtocolVersion` is `2026-07-28` results in an `UnsupportedProtocolVersionError`.

---

### System Test Impact

System Test is required before GA. A governance request will be raised.

System test should include requests using both `2026-07-28` and `2025-11-25` on the same server instance.

---

### Performance

- **Server startup**: no expected impact. The protocol version support is loaded as part of the existing `mcp-1.0` feature.
- **Memory footprint**: no expected impact. The `2026-07-28` protocol eliminates server-side session state, which slightly reduces per-connection memory compared to older protocol versions.
- **Install footprint**: minimal impact from the updated MCP Java Annotations version.
- **Throughput**: no expected regression. The stateless nature of `2026-07-28` removes the overhead of session lookup on each request, which may provide a small improvement for `2026-07-28` clients.

No special performance team engagement is anticipated.

---

### Platform / Cloud Considerations

No platform-specific behaviour is required.

The minimum Java version is inherited from the existing `mcp-1.0` feature (Java 17 LTS).

The stateless nature of `2026-07-28` is particularly beneficial in cloud environments (Kubernetes, OpenShift, Cloud Foundry): Liberty MCP servers can be deployed behind a standard ingress or load balancer without session affinity, simplifying deployment manifests and enabling straightforward horizontal pod autoscaling.

Administrators still need to either require the `2026-07-28` version or enable `stateless` mode to deploy behind a load balancer without session affinity.

---

### Security

The security model of the MCP endpoint does not fundamentally change with this feature — authentication and authorisation are handled by Liberty's existing security infrastructure (e.g. HTTPS, application security). The following points are specific to this feature:

- **Header validation**: `Mcp-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, and `Mcp-Param-*` headers are validated against the request body. A mismatch is rejected to prevent a client from misrepresenting the method or tool name to bypass routing rules or deceive intermediaries.
  - If the value for one of these headers is not a valid HTTP header value, the value must be [encoded](https://modelcontextprotocol.org/specification/2026-07-28/basic/transports/streamable-http#value-encoding). The value is decoded before being compared with the body.

---

- **`server/discover`** is protected in the same way as `initialize`: access is controlled by the endpoint's `web.xml` restrictions.
- **Trace propagation** information is accepted from the client in `_meta`. This will have the same behaviour as when MP Telemetry receives trace propagation information in HTTP headers.

---

### Serviceability

Service for `mcp-1.0` is handled by the Liberty CDI team.

---

Most likely problems and resolutions:

- `minProtocolVersion` increased preventing old clients from connecting
  - older clients receive `UnsupportedProtocolVersionError`
  - client is expected to propogate this error to the user
  - either the client must be updated or the `minProtocolVersion` reduced
- `minProtocolVersion` configured greater than `maxProtocolVersion`
  - application fails to start with a configuration error message
  - config must be corrected
- `@McpParamHeader` used while pre-`2026-07-28` protocols are allowed
  - clients using older protocols will not send the headers
  - a warning is emitted at startup

---

Other serviceability considerations:

- A new INFO-level message will be logged at application startup listing the protocol versions the server is configured to accept, to aid in diagnosing version mismatch issues without requiring trace.
- Trace for the MCP request parsing and version negotiation logic will be added under the existing `MCP` trace group.

---

### Accessibility Compliance

N/A

---

### Migration Impact

This feature does not break Liberty's zero migration policy. Existing applications using `mcp-1.0` require no configuration changes — older protocol version clients continue to work exactly as before.

The only observable behaviour change is that clients that support `2026-07-28` will now use this protocol version to communicate with the server. This is additive but may result in existing clients switching to the new protocol version. This should not be a breaking change but has the potential to use different code paths and expose existing bugs. The `maxProtocolVersion` configuration attribute can be used to disallow the new version if necessary.

---

The new `minProtocolVersion` and `maxProtocolVersion` configuration attributes have no default values that change existing behaviour. Existing `server.xml` files without these attributes are unaffected.

The new `toolListTtl` and `serverDiscoverTtl` configuration attributes are only applicable to the new `2026-07-28` protocol and so cannot impact existing behaviour.

---

## End of UFO