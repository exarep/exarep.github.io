# OpenShift

Exarep runs on Red Hat OpenShift, the enterprise Kubernetes platform. This page covers the cluster configuration and node topology.

## Cluster Naming Convention

Cluster DNS follows the pattern `{type}.{env}.exarep.com`, with the cluster role first and the environment second:

| Field | Values                                                                 |
| :---  | :---                                                                   |
| type  | `mgmt` for hub clusters, `wl` for workload (spoke) clusters            |
| env   | `preprod` and `prod` for hubs; `dev`, `test`, and `prod` for workloads |

Preprod workload clusters use their own environment names (`dev`, `test`), not `wl.preprod`. Prod hub and workload clusters both use `prod`.

| Cluster     | Base domain               | Console                                        |
| :---        | :---                      | :---                                           |
| Preprod Hub | `mgmt.preprod.exarep.com` | <https://console.apps.mgmt.preprod.exarep.com> |
| Development | `wl.dev.exarep.com`       | <https://console.apps.wl.dev.exarep.com>       |
| Test        | `wl.test.exarep.com`      | <https://console.apps.wl.test.exarep.com>      |
| Prod Hub    | `mgmt.prod.exarep.com`    | <https://console.apps.mgmt.prod.exarep.com>    |
| Production  | `wl.prod.exarep.com`      | <https://console.apps.wl.prod.exarep.com>      |

Shared services such as `auth.exarep.com` stay directly under `exarep.com` and do not use this pattern.

## Node Roles

| Role           | Purpose                                         |
| :---           | :---                                            |
| control-plane  | Kubernetes API server, etcd, scheduler          |
| worker         | Application workloads                           |
| infrastructure | Platform services (router, monitoring, logging) |

!!! warning
    The `master` role label is deprecated. Always use `control-plane`.

## Cluster Bootstrap

Cluster bootstrapping follows a two-phase approach:

1. **Infrastructure provisioning** — Ansible provisions AWS resources (VPC, DNS, compute) from the `iac` repository.
2. **Cluster configuration** — OpenShift GitOps reconciles the desired state from the `gitops-platform` repository.

```mermaid
sequenceDiagram
    participant T as Ansible
    participant AWS as AWS
    participant OCP as OpenShift
    participant GIT as gitops-platform
    participant ARGO as Argo CD

    T->>AWS: Provision infrastructure
    AWS->>OCP: Install OpenShift
    OCP->>ARGO: Bootstrap Argo CD
    ARGO->>GIT: Sync cluster state
    GIT->>ARGO: Desired state manifests
    ARGO->>OCP: Apply configuration
```

## Operators

The following operators are installed and managed via GitOps:

| Operator                          | Namespace              | Purpose                            |
| :---                              | :---                   | :---                               |
| OpenShift GitOps                  | openshift-gitops       | Argo CD for declarative management |
| OpenShift Pipelines               | openshift-pipelines    | Tekton engine that Konflux runs on |
| Konflux Operator                  | konflux-operator       | Build, test and release pipelines  |
| Red Hat Service Mesh              | openshift-service-mesh | Istio-based service mesh           |
| AMQ Streams                       | exarep-kafka           | Kafka for event streaming          |
| External Secrets Operator         | external-secrets       | Secrets from external stores       |
| Red Hat Advanced Cluster Security | stackrox               | Container security                 |
| Red Hat Developer Hub             | developer-hub          | Developer portal                   |
| Red Hat Connectivity Link         | connectivity-link      | API gateway                        |
