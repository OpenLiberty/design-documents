# Externals Design {.unnumbered}

```{=latex}
\sectionslide{Externals Design}
```

# Communication

- Release blog posts (beta and GA): describe the new command
- Open Liberty documentation: new reference page for the command, plus a task topic on investigating indoubt transactions
- Audience: administrators and operators in the operate and troubleshoot stages of the dev/ops lifecycle
- No dedicated guide, video or sample is planned for the first release


::: notes
Assumption to confirm: no extra blog post or guide is needed. Reconsider if the follow-on work to resolve indoubt transactions is delivered, since a combined guide would then make sense.
:::

# Java APIs/SPIs

- No new public Java API or SPI
- The transaction manager needs an internal, read-only way to return its indoubt transactions to the command
- That internal hook lives in `io.openliberty.transaction.internal` and is not exposed to applications


::: notes
Assumption to confirm: the existing internal packages of the transaction component are used, and the exact package names are decided during implementation. Nothing is exposed publicly because the only consumer is the command line.
:::

# RESTful API Design

- N/A: this feature does not expose a REST endpoint


::: notes
The scope is the command line. A REST endpoint could be considered later if remote administration is needed.
:::

# Admin / Config / Command Line

**Proposed command** (name to be confirmed)

```
server listIndoubtTransactions <serverName>
```

**Example output**

```
Indoubt transactions: 2

ID                             STATE      RESOURCES
00000001:4a7f...:0001          PREPARED   jdbc/orders, jms/queue1
00000001:4a7f...:0002          PREPARED   jdbc/orders
```

- No configuration: the command works when the transaction feature is enabled
- Exit code 0 when the command succeeds, including when the list is empty
- A non-zero exit code if the server is not running or the transaction feature is not enabled


::: notes
Assumptions to confirm: the command is a new action of the existing `server` script, and it reaches the running server through the same local mechanism as other server actions. The column set and layout are a first proposal. Machine-readable output, such as JSON, is a stretch goal.

The command is read-only, so it has no effect on the transaction state or recovery.

Pauseable: not applicable, because the feature does not handle external requests.

The z/OS started task bypasses the `server` script, so if the command is a new action of that script, we need to confirm whether an equivalent change is needed on z/OS.

Do not make the command resolve (commit or roll back) transactions. That is a separate piece of work.
:::

# Developer Experience

- Primarily an operations feature: there is no impact on application development
- Developers can use the command in dev mode to check for indoubt transactions after a failed test
- No change to Liberty Starter, IDE tooling, build plug-ins or configuration language servers
- The command can be called from CI/CD or automation scripts, which makes use of the exit code


::: notes
No work is needed for the Maven or Gradle plug-ins in the first release. We could consider a `liberty:` goal later if there is demand.
:::

# Deprecation & Stabilization

- N/A: nothing is deprecated or stabilized by this feature


::: notes
This feature adds a new command only. Existing behaviour and existing test applications are not affected.
:::

# Monitoring

- The command itself is the monitoring tool: it shows the current indoubt transactions on demand
- No new PMI metrics
- No new request probes
- Consider a message in `messages.log` that records the number of indoubt transactions found, to help correlate with support requests


::: notes
Assumption to confirm: a continuous metric (for example MicroProfile Metrics counting indoubt transactions) is out of scope for this UFO. It would be a useful follow-on for alerting.
:::

# InstantOn

- Supported: the feature adds no state at server start or application start
- No configuration is associated with the feature, so there is nothing to update dynamically or to parameterize at deployment time
- The command works against a restored instance in the same way as against any running server


::: notes
All six InstantOn questions have the same answer: the command is a client of the running server and keeps no state of its own. The transaction manager hook is read-only and runs only when the command is called.
:::

# Versionless Features

- No effect on versionless features
- The command does not add to or remove from a Jakarta EE or MicroProfile platform
- No new internal versionless feature and no new tolerations are needed


::: notes
The feature does not belong to the MicroProfile or Jakarta EE platforms. The answer to every versionless question is no.
:::
