# Platform Overview

The Exarep platform is built on **Red Hat OpenShift** with a complete set of supporting services for running production microservices.

## Platform Components

```mermaid
graph TB
    subgraph OpenShift Cluster
        subgraph Platform Services
            GITOPS[OpenShift GitOps]
            PIPELINES[OpenShift Pipelines]
            MESH[Service Mesh]
            ESO[External Secrets Operator]
            KAFKA[AMQ Streams]
        end

        subgraph Application Namespaces
            DEV[exarep-dev]
            TEST[exarep-test]
            PROD[exarep-prod]
        end
    end

    subgraph Shared Services
        KC[Keycloak<br/>auth.exarep.com]
        IDM[Red Hat IdM<br/>directory.exarep.com]
        NEXUS[Nexus<br/>artifacts.exarep.com]
        VAULT[Vault<br/>secrets.exarep.com]
    end

    subgraph External
        GH[GitHub]
        ERCOT[ERCOT]
        LW[Red Hat Lightwell]
        MVN[Red Hat Maven and Maven Central]
    end

    GITOPS --> DEV
    GITOPS --> TEST
    GITOPS --> PROD
    PIPELINES --> GITOPS
    GH --> PIPELINES
    ESO --> VAULT
    PIPELINES --> NEXUS
    NEXUS --> LW
    NEXUS --> MVN
    KC --> IDM
```

Identity, the user directory, artifacts, and secrets run outside the clusters as [shared services](shared-services.md).

## Cluster Topology

Exarep targets a multi-cluster OpenShift topology managed by Red Hat Advanced Cluster Management (ACM).

| Cluster     | Type  | Base domain               | Role                                            | Environment |
| :---        | :---  | :---                      | :---                                            | :---        |
| Preprod Hub | Hub   | `mgmt.preprod.exarep.com` | ACM, ACS, GitOps, Pipelines, DevSpaces, Dev Hub | preprod     |
| Prod Hub    | Hub   | `mgmt.prod.exarep.com`    | ACM, ACS, GitOps                                | prod        |
| Development | Spoke | `wl.dev.exarep.com`       | Development workloads                           | dev         |
| Test        | Spoke | `wl.test.exarep.com`      | Test and integration workloads                  | test        |
| Production  | Spoke | `wl.prod.exarep.com`      | Production workloads                            | prod        |

See [OpenShift](openshift.md#cluster-naming-convention) for the naming convention.

## Namespace Strategy

Each environment uses a dedicated namespace with consistent naming:

| Namespace              | Purpose                        |
| :---                   | :---                           |
| `exarep-dev`           | Development workloads          |
| `exarep-test`          | Test and integration workloads |
| `exarep-prod`          | Production workloads           |
| `exarep-kafka`         | AMQ Streams (Kafka) cluster    |
| `exarep-observability` | Monitoring and logging         |

All namespaces include the `openshift.io/cluster-monitoring: "true"` label for cluster monitoring integration.

## Platform Services

| Service                   | Purpose                                   | Operator / Product                |
| :---                      | :---                                      | :---                              |
| OpenShift GitOps          | Declarative cluster and app configuration | Red Hat OpenShift GitOps          |
| OpenShift Pipelines       | CI/CD pipelines and Tekton Chains signing | Red Hat OpenShift Pipelines       |
| Trusted Artifact Signer   | Keyless image signing (Sigstore)          | Red Hat Trusted Artifact Signer   |
| Trusted Profile Analyzer  | SBOM and vulnerability record             | Red Hat Trusted Profile Analyzer  |
| Conforma                  | Policy gate before promotion              | Red Hat Advanced Developer Suite  |
| Red Hat Service Mesh      | mTLS, traffic management, observability   | Red Hat Service Mesh              |
| AMQ Streams               | Event streaming                           | Red Hat AMQ Streams               |
| Red Hat Developer Hub     | Developer portal and service catalog      | Red Hat Developer Hub             |
| Red Hat Connectivity Link | API management and gateway                | Red Hat Connectivity Link         |
| External Secrets Operator | Secrets management from external stores   | External Secrets Operator         |
| Red Hat ACS               | Container and Kubernetes security         | Red Hat Advanced Cluster Security |
| Red Hat ACM               | Multi-cluster management                  | Red Hat Advanced Cluster Mgmt     |
