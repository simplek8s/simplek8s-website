---
title: "SimpleK8s Controller"
date: 2026-09-17T00:00:00Z
draft: false
toc: true
---
## Description

The SimpleK8s Controller automates distro updates and reboots across
a whole Kubernetes cluster. It runs as a privileged DaemonSet (one
pod per node) with two jobs:

- **Distro updates**: each pod checks the signed release repo on a
  schedule, verifies every artifact against the GPG-signed sha256
  index, and stages new kernels on its own boot partition. Nodes only
  ever consider their own board flavor (`x86-64`, `rpi4`, `rpi5`).
- **Node reboots**: a small HTTP API schedules reboots with a global
  queue — workers before control planes, at most one control plane at
  a time — with PodDisruptionBudget-aware, concurrency-limited drains
  and one Kubernetes Event per state transition.

Reboots only ever start inside a **maintenance window** you configure;
by default nothing reboots automatically.

## Installation

```console
$ helm install simplek8s-controller oci://ghcr.io/simplek8s/charts/simplek8s-controller \
    --namespace simplek8s --create-namespace
```

Upgrade to a new version (keeps your configuration):

```console
$ helm upgrade simplek8s-controller oci://ghcr.io/simplek8s/charts/simplek8s-controller \
    --version X.Y.Z --namespace simplek8s --reuse-values
```

The code and the design document live at
[github.com/simplek8s/simplek8s-controller](https://github.com/simplek8s/simplek8s-controller).

## Configuration

One flat ConfigMap (`<namespace>/simplek8s-controller`):

| Key | Default | Meaning |
| --- | --- | --- |
| `updates.url` | `https://dl.simplek8s.org/simplek8s/stable` | release channel (`dev`/`rolling`/`stable`) or custom URL |
| `updates.preserve` | `3` | staged kernels to keep per node |
| `updates.max-percent-usage` | `75` | boot-partition usage cap |
| `updates.windows` | `["@every 12h"]` | when update work (checks, staging) may run; `[]` turns it off |
| `updates.window-grace` | `5m` | how long each window stays open |
| `reboots.windows` | `[]` | when reboots may start (**empty = opt-in**; nothing auto-reboots until you set it) |
| `reboots.window-grace` | `5m` | how long each window stays open |
| `reboots.max-concurrent` | `1` | parallel reboots (control planes always one at a time) |
| `reboots.on-failure` | `pause` | `pause` holds the queue while a node is `failed`; `continue` skips it |
| `reboots.drain-timeout` | `10m` | stuck drains fail instead of hanging |
| `reboots.issue-grace` | `15m` | a reboot that does not take effect (host boot ID unchanged) within this fails the node |

## Node annotations

Per-node state lives in annotations, so it survives restarts:

- `simplek8s.org/next-kernel`: the node's boot goal (a release `ts`).
  Point it at a staged version and the local pod re-points the
  bootloader; while `reboots.windows` is open, a node whose goal
  differs from the running kernel becomes reboot-eligible by
  derivation and is enqueued automatically.
- `simplek8s.org/controller-next-kernel`: **computed, do not edit.** The
  goal the Controller installed itself. Equal to `next-kernel` → the goal
  is *managed* and follows the newest release; different → the goal is a
  *pin* (your edit) and the node receives no updates until you release it
  (delete `next-kernel`, or set it equal to the marker). A missing marker
  is *unknown*, never a pin. See the [0.6 migration
  note](/news/2026-12/controller-0_6-update-goals/).
- `simplek8s.org/update-url`: per-node release repo override (takes
  precedence over `updates.url`).
- Reboot state (`requested → draining → rebooting →
  completed|failed`) tracks an in-flight reboot.

## Reboot API

There is no Service by design — reach it with a port-forward:

```console
$ kubectl port-forward -n simplek8s daemonset/simplek8s-controller 1880:8080
```

```console
$ # Schedule a reboot (nodes: one, several, or "*" for the whole cluster):
$ curl -X POST localhost:1880/api/v1/reboots -d '{"nodes":["my-node"],"force":false}'
$ # Inspect the queue / one node:
$ curl localhost:1880/api/v1/reboots
$ curl localhost:1880/api/v1/reboots/my-node
$ # Cancel the queued attempt (an update intent is re-queued, not dropped):
$ curl -X DELETE localhost:1880/api/v1/reboots/my-node
```

A **non-forced** request needs `reboots.windows` configured: with it
empty the node is rejected with `422 NoWindowsConfigured`. `force: true`
queues regardless (and bypasses PDB), but still serializes through the
queue.

By default the API is loopback-only (no token, no Service). With
`secret.create=true` the chart generates a bearer token and every call
needs it:

```console
$ TOKEN=$(kubectl -n simplek8s get secret simplek8s-controller-api-token -o jsonpath='{.data.token}' | base64 -d)
$ curl -H "Authorization: Bearer $TOKEN" localhost:1880/api/v1/reboots
```

## Manual updates and rollback

For one node without (or outside) the Controller, use
[nodectl](/documentation/commands/nodectl/) — it writes the same files
and the boot entry. To have the Controller follow it, annotate
`next-kernel` with the staged version (that is a pin: release it when you
are done, see below).

A hand edit of `next-kernel` is a **pin**: the node stays on that version,
across reboots, and receives no updates until you release it. Old kernels
stay on the boot partition under retention, so a rollback is one edit plus
a reboot.

List the pinned nodes:

```console
$ kubectl get nodes -o json | jq -r '.items[]
    | select(.metadata.annotations["simplek8s.org/controller-next-kernel"] != null)
    | select(.metadata.annotations["simplek8s.org/controller-next-kernel"]
             != .metadata.annotations["simplek8s.org/next-kernel"])
    | .metadata.name'
```

Pin a node (it stays on that version, across reboots):

```console
$ kubectl annotate node my-node --overwrite simplek8s.org/next-kernel=202612110354
```

Unpin a node (it follows the newest release again):

```console
$ kubectl annotate node my-node simplek8s.org/next-kernel-
```
