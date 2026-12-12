---
title: "Controller 0.6 migration"
date: 2026-12-12T18:00:00+01:00
draft: false

tags:
  - updates
  - simplek8s-controller
authors:
  - José Luis Salvador Rufo <salvador.joseluis+simplek8s@gmail.com>
---

**TL;DR:** from 0.6.0 on the Controller records its own goal in
`simplek8s.org/controller-next-kernel`; when it differs from `next-kernel`
the node is pinned and gets no updates.

Upgrade the Controller:

```console
$ helm upgrade simplek8s-controller oci://ghcr.io/simplek8s/charts/simplek8s-controller \
    --version 0.6.1 --namespace simplek8s --reuse-values
```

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
