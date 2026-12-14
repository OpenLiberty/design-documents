# Design Thinking {.unnumbered}

```{=latex}
\sectionslide{Design Thinking}
```


::: notes
This section covers the user-focused design thinking for the feature.
:::

# Technical Background

In WebSphere Application Server there are wsadmin scripts available to list indoubt transactions as documented in the KnowledgeCenter below:
https://www.ibm.com/docs/en/was/8.5.5?topic=tsi-resolving-indoubt-transactions

In situations where transactions are stuck in indoubt state, Liberty customers end up deleting the tran and partner logs to recover from the situation since there is no facility/option available to commit or rollback these indoubt transactions. It would be useful to have similar functionality in WebSphere Liberty/Open Liberty to resolve indoubt transactions without the need to delete the tran/partner logs.

- A transaction is **indoubt** when every resource has voted to commit but the outcome has not yet been delivered
- Indoubt transactions hold locks in the resource managers until they are resolved


::: notes
Describe background information that will be useful to help understand how this feature will be used or integrated into the product.  Use this slide to cover existing concepts and the Key Concepts chart to cover new material that will need documentation.

Assumption to confirm: this UFO covers listing indoubt transactions only. Committing or rolling them back is the follow-on step that the background describes.
:::

# Problem Statement

- There is no simple way to see which transactions are indoubt in a Liberty server
- Administrators need that list to decide whether recovery is progressing or manual action is needed
- Indoubt transactions are rare, and they appear at the worst moments: after a failure, with locks blocking applications
- Without a list, administrators must dig through logs, trace or the resource manager's own tooling


::: notes
This slide describes the problem from the administrator's point of view, without the details of the solution.

Assumption to confirm: today there is no supported way to list indoubt transactions from the Liberty command line.
:::

# Interested Users

- Administrators who need to find out what is blocking locks in a resource manager after a server failure
- Operators who need to confirm that recovery has finished before a planned shutdown or maintenance
- Support and SRE teams who need quick diagnostic evidence for a stuck-transaction incident
- Automation authors who want to script health checks around transaction recovery


::: notes
No customer names are listed. Users are described by the task they cannot do easily today.
:::

# High Level User Stories

- As an administrator, I want to list all indoubt transactions from the command line so that I can see what is waiting for resolution
- As an operator, I want a clear "no indoubt transactions" result so that I can confirm it is safe to stop or move a server
- As an SRE, I want the transaction identifier and the participating resources so that I can match the transaction to locks in the resource manager
- As an automation author, I want a stable exit code and a parseable output so that I can use the command in scripts


::: notes
Minimum Viable Product (MVP): the first story only, with the second and third covered by the output format. Machine-readable output and exit codes are a stretch goal to confirm.

Out of scope for this UFO: resolving (committing or rolling back) the listed transactions.
:::

# As-Is

::: columns
::: column
**Admin lists indoubt transactions**

- Search `messages.log` for transaction recovery warnings
- Enable trace for the transaction component and restart or reproduce
- Query the database or message broker for prepared transactions
- Correlate the identifiers by hand
:::
::: column
**Operator checks it is safe to stop**

- No reliable check
- Stop the server and look for recovery messages on restart
:::
:::


::: notes
It is possible today, but only by indirect and error-prone means. Trace is not an acceptable way to get routine operational information.

Assumption to confirm: these are the current workarounds.
:::

# To-Be

::: columns
::: column
**Admin lists indoubt transactions**

- Run one command against the server
- Get each indoubt transaction with its identifier, state and resources
:::
::: column
**Operator checks it is safe to stop**

- Run the same command
- An empty list (and exit code 0) means nothing is indoubt
:::
:::


::: notes
Each To-Be matches the As-Is slide. The feature is complete when both flows work without trace, log searching or resource manager tooling.
:::

# Feature Design

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "$cvdblue",
  "primaryBorderColor": "$ufoteal",
  "primaryTextColor": "$ufonavydark",
  "lineColor": "$ufonavydark",
  "clusterBkg": "#f0f0ff",
  "clusterBorder": "$ufoteal"
}, "flowchart": {"curve": "stepBefore"}} }%%
flowchart LR
  A([Administrator]) --> B[Liberty command line]
  B -->|local connection| C[Running server]
  subgraph Server
    C --> D[Transaction manager]
    D --> E[(Transaction log)]
  end
  D -->|indoubt list| B
  B --> F([Formatted list])
  classDef new fill:$cvdviolet,stroke:$ufoteal,color:#ffffff
  classDef existing fill:$cvdblue,stroke:$ufoteal,color:$ufonavydark
  class B new
  class C,D,E existing
```


::: notes
The command line is the only new component. It connects to the running server, asks the transaction manager for its indoubt transactions and prints them.

Impact on existing components: the transaction manager needs a read-only way to expose its list of indoubt transactions. No change to recovery behaviour.

Assumptions to confirm: the command reaches the server through the existing local connection mechanism used by other server commands. The server must be running. Reading the transaction log of a stopped server is out of scope.

Considerations: no new open source dependencies. Multi-version co-existence is not an issue because the command and server ship together. High availability is not affected because the command is read-only and runs on one server at a time. The feature does not depend on a programming model, so OSGi applications are not relevant.
:::

# End User Overview

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "$cvdblue",
  "primaryBorderColor": "$ufoteal",
  "primaryTextColor": "$ufonavydark",
  "lineColor": "$ufonavydark"
}, "flowchart": {"curve": "stepBefore"}} }%%
flowchart LR
  A([Failure leaves transactions indoubt]) --> B[Run the list command]
  B --> C{Any indoubt?}
  C -->|no| D([Safe to stop or move the server])
  C -->|yes| E[Review ID, state and resources]
  E --> F([Take action in the resource manager or wait for recovery])
  classDef decision fill:$cvdblue,stroke:$ufoteal,color:$ufonavydark
  classDef terminal fill:$cvdviolet,stroke:$ufoteal,color:#ffffff
  class C decision
  class A,D,F terminal
```


::: notes
After a failure, the administrator runs one command to see whether any transactions are still indoubt. If the list is empty the server is clean. If not, the list tells the administrator which transactions are waiting and where, so they can decide whether to wait for automatic recovery or act in the resource manager.
:::
