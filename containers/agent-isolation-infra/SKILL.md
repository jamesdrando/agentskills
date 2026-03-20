# Isolation Notes: Agent vs Plumbing

## Core Lesson

Do not treat the thing you are trying to sandbox and the infrastructure that supports it as the same compatibility problem.

In this class of system, there are usually at least two different trust domains:

- The **agent**, which is untrusted or semi-trusted and should be sandboxed aggressively.
- The **support plane**, which includes proxying, DNS, bootstrap config, auth seeding, runtime orchestration, and observability.

A hardened runtime like gVisor may be ideal for the agent while being a poor fit for infrastructure components that rely on Docker networking assumptions.

The practical rule:

> Sandbox the actor, not every piece of stage machinery.

---

## What Went Wrong in Alcatraz

We hit several separate issues that stacked together:

1. **Docker service-name DNS was unreliable under `runsc`**
   - The agent could not reliably resolve `egress-proxy`.
   - Fix: start the proxy first and inject its actual container IP into the agent proxy environment.

2. **The proxy itself was a poor fit for `runsc`**
   - The support service depended on Docker networking behavior that gVisor did not emulate cleanly in this setup.
   - Fix: keep the agent on `runsc`, but run the proxy on the Docker default runtime (`runc`).

3. **A security-looking config change broke the proxy**
   - Adding both `chatgpt.com` and `.chatgpt.com` caused Squid to reject the ACL and crash on startup.
   - Fix: remove the redundant entry and keep the allowlist minimal and valid.

4. **A derived infrastructure value was silently bad**
   - The proxy URL inside the agent became `http://invalid IP:3128`.
   - Fix: validate discovered container IPs and fail immediately if they are not real IP addresses.

5. **The auth/config path inside the container did not match the host trust path**
   - Codex trusted the host repo path, but inside the container it ran in `/workspace`.
   - Fix: seed trust for `/workspace` in the container’s Codex config.

6. **Failure handling destroyed the evidence**
   - Broken runs were being torn down immediately.
   - Fix: preserve failed runs and print the compose project name so the environment can be inspected.

---

## Reusable Problem Classes

These are likely to recur in any similar sandboxed-agent system:

- **Runtime compatibility gaps**
  - Hardened runtimes are not drop-in replacements for standard Docker behavior.
  - DNS, networking, resolver semantics, and process features may differ.

- **Support-plane fragility**
  - Proxies, auth bootstrap, startup ordering, config seeding, and network policy are easy places for breakage.

- **Path identity mismatch**
  - A host path and a container path may refer to the same project but be treated differently by tooling.

- **Config changes that “look secure” but reduce operability**
  - An allowlist tweak or runtime restriction can break startup completely.

- **Silent failures from orchestration**
  - If startup exits with only a code, debugging becomes expensive.

---

## Design Principles Going Forward

### 1. Split the trust domains

Use different policies for different roles.

- **Agent**: maximum sandboxing
- **Proxy / DNS / bootstrap services**: compatible, observable, minimal, predictable

Do not assume every sidecar should use the same hardened runtime.

### 2. Avoid depending on Docker magic under hardened runtimes

Do not assume these will behave normally:

- service-name DNS
- embedded resolvers
- bridge-network naming behavior
- runtime-specific network metadata

Prefer:

- explicit IP injection when necessary
- explicit resolver configuration
- startup checks that validate assumptions

### 3. Validate infrastructure-derived values

Treat runtime-discovered values as untrusted input.

Examples:

- proxy IP
- container runtime name
- DNS server values
- staged auth/config paths

If a discovered value is malformed, fail early with a human-readable error.

### 4. Preflight before launching the interactive tool

Before starting the agent UI:

- verify the proxy is reachable
- verify the target auth/API domain is reachable from inside the agent container
- verify the support service is healthy
- surface logs inline if the preflight fails

This saves time and avoids debugging through an interactive shell.

### 5. Preserve failure state

On failure:

- do not auto-destroy the environment immediately
- print the project/container identity
- make logs easy to retrieve
- preserve the run for inspection

Debuggability is a security feature in systems like this.

### 6. Make bootstrap config idempotent

If the tool requires a workspace to be trusted or configured in a certain way:

- seed that automatically
- make it safe to run multiple times
- do not rely on first-run interactive prompts

### 7. Keep the security boundary simple

Complexity in the support plane can become the actual failure domain.

Prefer:

- one obvious proxy path
- one obvious runtime decision per role
- one obvious startup check
- one obvious place where trust is seeded

---

## Practical Architecture Pattern

A good default architecture for future systems in this family:

- **Agent container**
  - hardened runtime
  - minimal privileges
  - controlled mounts
  - explicit proxy env
  - preflighted before launch

- **Support services**
  - conventional runtime unless there is a proven reason to harden further
  - strict but valid egress controls
  - strong logging and health visibility
  - stable bootstrap behavior

- **Coordinator**
  - starts support plane first
  - validates support plane health
  - injects concrete runtime values
  - starts agent only after checks pass
  - preserves failed runs

---

## Short Version

The lesson is not “how to fix Squid” or “how to configure gVisor.”

The lesson is:

1. Separate **agent isolation** from **support-plane operability**.
2. Harden the untrusted actor first.
3. Keep the plumbing compatible and observable.
4. Add explicit checks at the boundary.
5. Preserve failures instead of hiding them.

That pattern will likely matter again in any future “Alcatraz-like” system.
