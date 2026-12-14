# Quality Assurance {.unnumbered}

```{=latex}
\sectionslide{Quality Assurance}
```

# Open Source Software

- None: the feature adds no new open source dependency


::: notes
No third-party code is pulled in.
:::

# Beta

- Delivered in the transaction feature, so the fence is per command
- The command is shipped as beta: it is shown in the help only when the Beta Edition JVM property is set, and prints a beta message when it is used
- Removed from the beta fence once feature focal approvals are obtained


::: notes
Assumption to confirm: this uses the Beta Edition JVM property approach (`-Dcom.ibm.ws.beta.edition=true`), because the command is not a new feature or config element. Please confirm the approach with the transaction and kernel owners, since the existing `server` script may need a different mechanism.
:::

# Automated Testing

- New FAT tests in the existing transaction recovery bucket
- Scenarios: no indoubt transactions, one indoubt transaction, several indoubt transactions across more than one resource, server not running, transaction feature not enabled
- To create an indoubt transaction, the test application halts the server after the prepare phase (the existing recovery FAT tests already do this)


::: notes
Assumption to confirm: the bucket name is decided with the transaction team. Test cases that need a stuck transaction must not leave the log in a state that affects other tests, so each test uses its own server.
:::

# System Test Impact

- System Test is not required for GA: the command is read-only and the scenarios are covered by FAT
- Suggested NEST scenario: after the existing failure-injection runs, run the command and verify that the list is empty once recovery completes


::: notes
Assumption to confirm: no System Test contact is needed. Adding the NEST check is optional but would give a regression check on recovery.
:::

# Performance

- Server startup: no effect
- Memory and install footprint: negligible
- Throughput: no effect, because the command only reads state when it is called and does not hold the transaction manager lock for longer than a snapshot of the list needs
- No performance team involvement is needed


::: notes
Assumption to confirm: the transaction manager can return a snapshot of the indoubt transactions without blocking active transactions. This should be verified during implementation.
:::

# Platform / Cloud Considerations

- Works on all platforms and on IBM and Oracle Java
- z/OS: confirm whether the started task needs an equivalent of the `server` script action
- Containers and Kubernetes: the command is run inside the container, for example `kubectl exec`
- Minimum Java level: the same as the transaction feature


::: notes
Assumption to confirm: in a container the command needs the server process to be running and to be reachable by the local mechanism, so it must be run inside the same container.
:::

# Security

- The command is run by a user with operating system access to the server installation: no new remote attack surface
- The listing includes transaction identifiers and resource names but no business data and no credentials
- Output is plain text: no injection or encoding risk
- Tasks: Java 2 security verification in full FAT mode, and audit instrumentation as agreed with the security team


::: notes
Assumption to confirm: the existing local connection mechanism already restricts access to users that can read the server's files, so no new access control is needed. Resource names are configuration and are not sensitive, but this should be confirmed.

No hardening guideline changes are expected because there is no new listener or protocol.
:::

# Serviceability

- The most likely problem is that the server is not running: the command prints a message that says so and returns a non-zero exit code
- The second most likely is that the transaction feature is not enabled: a message names the feature to enable
- The command is usable with no configuration beyond a running server with transactions enabled
- Messages are written for the command (message IDs to be allocated); no trace is needed to understand the output
- Service for downstream products: the Liberty transaction team


::: notes
Assumption to confirm: new messages are added to the transaction component's message bundle, and the doc page links to them.
:::

# Accessibility Compliance

- The command line is the only user interface, and its output is plain text
- Output is readable by screen readers, and does not rely on colour
- The documentation page for the command follows the standard accessibility rules


::: notes
Assumption to confirm: no web UI such as the admin center is changed in this UFO. If one is added later, accessibility testing is needed.
:::

# Migration Impact

- None: this is a new command and no existing behaviour changes
- Zero-migration policy is kept: no configuration is required or changed
- No new packages for the Migration Tools to associate with a feature


::: notes
The command does not change any default or existing interface.
:::

# End of UFO {.unnumbered}

```{=latex}
\sectionslide{End of UFO}
```
