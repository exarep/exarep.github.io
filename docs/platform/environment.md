# Environment

Every Exarep endpoint uses the `exarep.com` domain. This page lists them all, with their status. To start using the environment, see [Getting Started](../development/getting-started.md#get-access).

## Shared Services

Company-wide services that run outside OpenShift. See [Shared Services](shared-services.md) for details.

| Service             | URL                               | Implementation                               | Status  |
| :---                | :---                              | :---                                         | :---    |
| Identity Provider   | <https://auth.exarep.com>         | Keycloak, realm `exarep`                     | Running |
| User Directory      | <https://directory.exarep.com>    | Red Hat IdM                                  | Running |
| Artifact Repository | <https://artifacts.exarep.com>    | Sonatype Nexus Repository, Red Hat Lightwell | Running |
| Secrets Management  | <https://secrets.exarep.com>      | HashiCorp Vault                              | Running |
| PKI with ACME       | <https://certificates.exarep.com> | HashiCorp Vault                              | Planned |
| Pipelines           | <https://pipelines.exarep.com>    | OpenShift Pipelines                          | Planned |

The OIDC issuer URL for the `exarep` realm is:

```
https://auth.exarep.com/realms/exarep
```

## Artifact Repository URLs

Build tools use these provider-neutral URLs. `artifacts-login` configures them for you.

| Ecosystem | URL                                         |
| :---      | :---                                        |
| Maven     | `https://artifacts.exarep.com/maven/`       |
| PyPI      | `https://artifacts.exarep.com/pypi/simple/` |
| npm       | `https://artifacts.exarep.com/npm/`         |

## Applications

| Application           | URL                                              | Audience                        | Status  |
| :---                  | :---                                             | :---                            | :---    |
| Public Portal         | <https://exarep.com>, <https://www.exarep.com>   | Marketing and customer sign-up  | Planned |
| Public API            | <https://api.exarep.com>                         | External data API               | Planned |
| Administration Portal | <https://administrator.exarep.com>               | Internal staff                  | Planned |
| Internal API          | <https://internal-api.exarep.com>                | Internal data API               | Planned |

## OpenShift Clusters

Cluster DNS follows `{type}.{env}.exarep.com`. See [OpenShift](openshift.md#cluster-naming-convention) for the convention.

| Cluster     | Type  | Base domain               | Console                                        | Status  |
| :---        | :---  | :---                      | :---                                           | :---    |
| Preprod Hub | Hub   | `mgmt.preprod.exarep.com` | <https://console.apps.mgmt.preprod.exarep.com> | Planned |
| Development | Spoke | `wl.dev.exarep.com`       | <https://console.apps.wl.dev.exarep.com>       | Planned |
| Test        | Spoke | `wl.test.exarep.com`      | <https://console.apps.wl.test.exarep.com>      | Planned |
| Prod Hub    | Hub   | `mgmt.prod.exarep.com`    | <https://console.apps.mgmt.prod.exarep.com>    | Planned |
| Production  | Spoke | `wl.prod.exarep.com`      | <https://console.apps.wl.prod.exarep.com>      | Planned |
