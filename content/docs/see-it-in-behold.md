---
title: See it in behold
weight: 7
---

# See it in behold

One path from a fresh clone to a MicroVM drawn in [behold](https://github.com/INTENTIUS/behold), with no AWS account and nothing to pay for. You need Docker running; `./go` offers to install everything else.

## 1. Clone and stand it up

```sh
git clone https://github.com/INTENTIUS/kubemicrovm-ops
cd kubemicrovm-ops
./go --yes
```

`--yes` installs any missing tool without asking first. Leave it off and `./go` asks before each install. It never installs Docker. It takes about four minutes and ends with the operator's connectivity line:

```
operator: AWS connectivity confirmed: account=000000000000 arn=arn:aws:iam::000000000000:root
```

This is the `minimal` tier: one image and one MicroVM in the `microvm-demo` namespace. To check that it converged before you look at it:

```sh
kubectl -n microvm-demo get microvmimages,microvms
just validate
```

[Quick start]({{< relref "quickstart" >}}) covers what `./go` does step by step, and `just doctor` says which piece is wrong if something did not come up.

## 2. Open it

```sh
just view
```

This runs `behold serve` on the project with the live overlay on (`--env dev`), so it reads the cluster you just created rather than only your source. With no behold checkout beside this one, it runs the published `@intentius/behold` CLI through `npx`, which needs only npm. A checkout at `../behold`, or wherever `BEHOLD_DIR` points, is used instead when one exists. behold serves on port 4600 by default; open `http://localhost:4600` if your browser does not open on its own.

## 3. What to look at

- **The MicroVM node.** The `MicroVM` custom resource sits in the Kubernetes half of the graph, next to the `MicroVMImage` it references. Select it to open the inspect pane, which shows its declared spec and its live status. The `minimal` tier is enough to show one.
- **Both planes in one graph.** The AWS roles and the artifact bucket are drawn beside the custom resources that refer to them, joined by the references that cross the boundary. Step the zoom dial from components through resources to see the same estate at each level.
- **Drift colouring.** Declared and standing at the same time is green. The other states are blue for declared but not deployed, foreign for live but not declared, and drifted for managed but changed. With only `minimal` standing, the tier picker lists `prod` and `prod-ha` as declared-not-deployed.
- **Make the colours change.** `just break-it` deliberately breaks the estate through m80's failure-injection levers and checks that the operator reports what broke. It deletes and recreates the image, so run it only against this throwaway estate, then `just apply-tier minimal` to put it back. [Operating with behold]({{< relref "behold" >}}) covers drift and actions in detail.

For the whole estate in one picture, a class, a connector and a replica set rather than a single VM, stand up the larger tier before `just view`:

```sh
just prod-ha-local-e2e
just view
```

## 4. Tear it down

Stop `just view` with Ctrl-C, then:

```sh
just local-down
```

This runs the teardown Op, then deletes the k3d cluster and the floci container. Nothing was ever in AWS, so there is nothing else to clean up.
