# Engineering Requirements Document: Management Node as k3s Voter

## Problem Statement

A 2-node cluster has two etcd voters and tolerates zero failures: losing either node halts the API server, and with it pod rescheduling and VIP failover. The only third machine in the system is the management switch.

This is the ERD for the feature. It states what the design must achieve as requirements (R), then the decisions (D) taken to meet them, with links both ways. It changes only when a requirement or a decision changes. The work items that build the decisions are in [mgmt-voter-work.md](mgmt-voter-work.md); what real clusters showed is in [mgmt-voter-findings.md](mgmt-voter-findings.md).

## Requirements

| ID | Requirement | Met by |
|----|-------------|--------|
| [R1](#r1) | The control plane shall stay available through the loss of any single node. | [D1](#d1) |
| [R2](#r2) | The management node shall not run data-path workloads; nothing shall land on it without explicit opt-in. | [D2](#d2), [D3](#d3) |
| [R3](#r3) | Client traffic shall never be routed through the management node. | [D4](#d4) |
| [R4](#r4) | Membership shall survive reboot and upgrade with no manual step, and shall not disrupt the node's other functions. | [D3](#d3), [D5](#d5) |

### R1

**The control plane shall stay available through the loss of any single node.** Two voters tolerate no failures; this is why the work exists. Met by [D1](#d1).

### R2

**The management node shall not run data-path workloads; nothing shall land on it without explicit opt-in.** Becoming a cluster node makes it a scheduling target by default, and it is a 4-core switch. Met by [D2](#d2), [D3](#d3).

### R3

**Client traffic shall never be routed through the management node.** Scheduling controls do not cover this: the CNI advertises service addresses from every node it runs on. Met by [D4](#d4).

### R4

**Membership shall survive reboot and upgrade with no manual step, and shall not disrupt the node's other functions.** The node is also the provisioning plane. Met by [D3](#d3), [D5](#d5).

## Decisions

| ID | Decision | Satisfies |
|----|----------|-----------|
| [D1](#d1) | Full k3s server on the management node, not a standalone etcd member | [R1](#r1) |
| [D2](#d2) | Custom taint `example.com/management`, both `NoSchedule` and `NoExecute` | [R2](#r2) |
| [D3](#d3) | Taints applied at registration and reconciled by the node agent | [R2](#r2), [R4](#r4) |
| [D4](#d4) | BGP advertisement excludes nodes labelled `example.com/role=management` | [R3](#r3) |
| [D5](#d5) | k3s runs in a container with its data on the persistent partition | [R4](#r4) |

### D1

**Full k3s server on the management node, not a standalone etcd member.** Satisfies [R1](#r1).

A third voter gives 2-of-3 quorum. A bare etcd process would be lighter but gives the cluster no third schedulable node for the few services that need one.

### D2

**Custom taint `example.com/management`, both `NoSchedule` and `NoExecute`.** Satisfies [R2](#r2).

A custom key, because DaemonSet controllers auto-tolerate the built-in control-plane keys. Both effects, so nothing schedules there and nothing that bypasses the scheduler stays. Existing charts need no change.

### D3

**Taints applied at registration and reconciled by the node agent.** Satisfies [R2](#r2), [R4](#r4).

k3s honours `--node-taint` only when a node first registers, so a taint removed by hand or lost on rejoin stays gone unless something re-asserts it.

### D4

**BGP advertisement excludes nodes labelled `example.com/role=management`.** Satisfies [R3](#r3).

The taint cannot do this; the CNI tolerates everything. A selector on the advertisement is a separate enforcement point.

### D5

**k3s runs in a container with its data on the persistent partition.** Satisfies [R4](#r4).

Every service on the switch OS is a container, and container archives survive an OS upgrade where host installs do not. Rejected: a host systemd unit. The root filesystem is an overlay that the container runtime cannot stack on, so data lives on the persistent partition (see findings, first deploy).

## Architecture

The first storage node initializes the cluster and uploads credentials; the node agent then starts the k3s container, which joins as a server carrying the taint and role label. With any one node down, two voters remain and pods reschedule onto the surviving storage node. The design trades about 1 GiB of RAM on the switch and one more container to manage for single-failure tolerance.

## Related documents

- [mgmt-voter-work.md](mgmt-voter-work.md): work items, each naming the decisions it implements, with acceptance tests.
- [mgmt-voter-findings.md](mgmt-voter-findings.md): dated observations from real clusters.
