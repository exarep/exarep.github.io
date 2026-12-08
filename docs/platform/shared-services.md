# Shared Services

Shared services are the company-wide services that run outside OpenShift: identity, artifacts, and secrets. They run as containers on a single services host in AWS, behind a TLS proxy that routes by hostname on port 443. The [iac](https://github.com/exarep/iac) repository provisions and configures all of them with Ansible.

## Services

| Service             | URL                               | Implementation                               | Status  |
| :---                | :---                              | :---                                         | :---    |
| Identity Provider   | <https://auth.exarep.com>         | Keycloak, realm `exarep`                     | Running |
| Artifact Repository | <https://artifacts.exarep.com>    | Sonatype Nexus Repository, Red Hat Lightwell | Running |
| Secrets Management  | <https://secrets.exarep.com>      | HashiCorp Vault                              | Running |
| PKI with ACME       | <https://certificates.exarep.com> | HashiCorp Vault                              | Planned |
| Pipelines           | <https://pipelines.exarep.com>    | OpenShift Pipelines                          | Planned |

## Principles

- **Single domain.** Every endpoint, internal or external, uses `exarep.com`. There is no separate internal domain.
- **OIDC everywhere.** Access goes through the Keycloak `exarep` realm.
- **Encrypted everywhere.** Caddy terminates TLS for every hostname with automatically issued certificates.
- **Trusted dependencies only.** The artifact repository proxies Red Hat Lightwell and nothing else.

## Services Host

```mermaid
graph LR
    USER[Users and clients] -->|HTTPS 443| CADDY[Caddy TLS proxy]

    subgraph Services host - services.exarep.com
        CADDY -->|auth.exarep.com| KC[Keycloak]
        CADDY -->|artifacts.exarep.com| OP[oauth2-proxy]
        CADDY -->|secrets.exarep.com| VAULT[Vault]
        OP --> NEXUS[Nexus]
        KC --> PG[(PostgreSQL)]
    end

    OP -.->|OIDC| KC
    NEXUS -->|Proxy| LW[Red Hat Lightwell]
    VAULT -->|Auto-unseal| KMS[AWS KMS]
```

| Component    | Detail                                                                                       |
| :---         | :---                                                                                         |
| Compute      | RHEL 9 EC2 instance in `us-east-2`, Podman containers                                        |
| Proxy        | Caddy, routing by hostname on port 443                                                       |
| DNS          | Route53 hosted zone; Cloudflare A records point to the host's Elastic IP                     |
| Provisioning | `pb-services-host.yaml` and `pb-services-stack.yaml` in [iac](https://github.com/exarep/iac) |

## Identity Provider

Keycloak at <https://auth.exarep.com> is the OIDC provider for Exarep. The realm is `exarep`, so the issuer URL is:

```
https://auth.exarep.com/realms/exarep
```

Shared services and applications authenticate against this realm.

## Artifact Repository

Nexus at <https://artifacts.exarep.com> is the single artifact repository for every Exarep project. It proxies [Red Hat Lightwell](https://www.redhat.com/en/lightwell) only. Lightwell provides remediated and validated open source packages that are digitally signed and ship with SBOMs (software bills of materials). There are no public upstreams such as Maven Central, PyPI, or npmjs.

Each group checks Lightwell remediated packages first, then Lightwell validated packages:

| Group          | Format | Members, in order                                           |
| :---           | :---   | :---                                                        |
| `exarep-maven` | Maven  | `lightwell-java-remediated`, `lightwell-java-validated`     |
| `exarep-pypi`  | PyPI   | `lightwell-python-remediated`, `lightwell-python-validated` |
| `exarep-npm`   | npm    | `lightwell-javascript-validated`                            |

The repository URLs follow the pattern `https://artifacts.exarep.com/repository/{group}/`. For PyPI, append `simple/`.

Users sign in to Nexus through Keycloak. oauth2-proxy handles the OIDC login and passes the user's identity to Nexus.

!!! warning "Command-line access is not available yet"
    Every request to `artifacts.exarep.com` goes through the browser sign-in, including repository URLs. Maven, pip, and npm cannot use the groups from the command line or from pipelines yet. Non-interactive access is planned alongside OpenShift Pipelines.

## Secrets Management

Vault at <https://secrets.exarep.com> stores secrets. It unseals automatically with an AWS KMS key (`exarep-vault-unseal`) through the EC2 instance role, so restarts need no manual unseal.

The root token and recovery key from the first initialization are kept outside Git. The [iac README](https://github.com/exarep/iac#vault-initialization) describes how to use them.

The External Secrets Operator on OpenShift will read application secrets from Vault.
