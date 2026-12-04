# vm-ubuntu-test

A test virtual machine for KubeVirt: Ubuntu 22.04 booted from a container disk.

## What is here

| File | What it holds |
|------|---------------|
| `deploy/ubuntu-desktop-vm.yaml` | The VirtualMachine `ubuntu-2204-vm` (`kubevirt.io/v1alpha3`), set to run, with 512Mi of memory, its system disk from the container disk `quay.io/containerdisks/ubuntu:22.04`, and a cloud-init disk for its first-boot settings |

The manifest names no namespace. It needs KubeVirt on the cluster.

## How it is deployed

By Argo CD. The Application `vm-ubuntu-test` in the GitOps repository `cd-wodgenet` (in `clusters-k8s/workload/argo/posture/minimum/`) points at this repository's `deploy` folder.

## State

Not deployed, going by git on 4th December 2026: that Application belongs to the `minimum` posture of the lab's workload cluster, and the active posture is a different one (`openclaw`).
