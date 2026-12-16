# Shared Services

Shared services are the company-wide services that run outside OpenShift: identity, the user directory, artifacts, and secrets. For every Exarep URL in one place, see [Environment](environment.md). Identity, artifacts, and secrets run as containers on a single services host in AWS, behind a TLS proxy that routes by hostname on port 443. The user directory, Red Hat IdM, runs on its own host. The [iac](https://github.com/exarep/iac) repository provisions and configures all of them with Ansible.

## Services

| Service             | URL                               | Implementation                               | Status  |
| :---                | :---                              | :---                                         | :---    |
| Identity Provider   | <https://auth.exarep.com>         | Keycloak, realm `exarep`                     | Running |
| User Directory      | <https://directory.exarep.com>    | Red Hat IdM                                  | Running |
| Artifact Repository | <https://artifacts.exarep.com>    | Sonatype Nexus Repository, Red Hat Lightwell | Running |
| Secrets Management  | <https://secrets.exarep.com>      | HashiCorp Vault                              | Running |
| PKI with ACME       | <https://certificates.exarep.com> | HashiCorp Vault                              | Planned |
| Pipelines           | <https://pipelines.exarep.com>    | OpenShift Pipelines                          | Planned |

## Principles

- **Single domain.** Every endpoint, internal or external, uses `exarep.com`. There is no separate internal domain.
- **OIDC everywhere.** Access goes through the Keycloak `exarep` realm.
- **Encrypted everywhere.** Every public hostname has a Let's Encrypt certificate that renews automatically: Caddy on the services host, certbot on the directory host.
- **Trusted dependencies first.** The artifact repository serves Red Hat Lightwell first. For Maven, Red Hat's Maven repository and then Maven Central fill what Lightwell lacks.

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

    subgraph Directory host - directory.exarep.com
        IDM[Red Hat IdM]
    end

    KC -->|LDAPS, private network| IDM
    NEXUS -->|LDAPS, private network| IDM
    OP -.->|OIDC| KC
    NEXUS -->|1. Proxy| LW[Red Hat Lightwell]
    NEXUS -->|2. Maven only| RHGA[Red Hat Maven repository]
    NEXUS -->|3. Maven only| CENTRAL[Maven Central]
    VAULT -->|Auto-unseal| KMS[AWS KMS]
```

| Component    | Detail                                                                                                                                                                                                 |
| :---         | :---                                                                                                                                                                                                   |
| Compute      | RHEL 9 EC2 instances in `us-east-2`: the services host (Podman containers) and the directory host (Red Hat IdM)                                                                                        |
| Proxy        | Caddy, routing by hostname on port 443, with Let's Encrypt certificates                                                                                                                                |
| DNS          | Cloudflare is authoritative; a Route53 hosted zone mirrors it. A records point to each host's Elastic IP                                                                                               |
| Provisioning | `pb-configure-aws.yaml` (network, Elastic IPs, DNS), then `pb-services-host.yaml`, `pb-directory-host.yaml`, `pb-directory.yaml`, and `pb-services-stack.yaml` in [iac](https://github.com/exarep/iac) |

## Identity Provider

Keycloak at <https://auth.exarep.com> is the OIDC provider for Exarep. The realm is `exarep`, so the issuer URL is:

```
https://auth.exarep.com/realms/exarep
```

Shared services and applications authenticate against this realm. Keycloak does not store users itself: it reads users and groups from the [user directory](#user-directory) read-only.

The directory includes example users for each persona:

| Username  | Name           | Persona             |
| :---      | :---           | :---                |
| `frank`   | Frank Frontend | Frontend developer  |
| `alice`   | Alice Api      | API developer       |
| `olivia`  | Olivia Ops     | Operations engineer |
| `priya`   | Priya Platform | Platform engineer   |
| `mary`    | Mary Manager   | Manager             |
| `dana`    | Dana Director  | Director            |
| `vanessa` | Vanessa Vicep  | Vice president      |

The example users are for demonstrations. Their passwords are not published; ask the platform team for access.

Access is granted through directory groups, not individual accounts. Tokens carry a `groups` claim, and each service maps groups to its own permissions:

| Group                | Members             | Nexus role     | Vault policies                      |
| :---                 | :---                | :---           | :---                                |
| `developers`         | Frank, Alice        | `exarep-read`  | `exarep-dev-rw`                     |
| `ops`                | Olivia              | `exarep-read`  | `exarep-dev-rw`, `exarep-prod-read` |
| `platform-engineers` | Priya               | `exarep-admin` | `exarep-secrets-admin`              |
| `leadership`         | Mary, Dana, Vanessa | `exarep-read`  | none                                |
| `pipelines`          | Pipeline user       | `exarep-read`  | none                                |

## User Directory

Red Hat IdM at <https://directory.exarep.com> is the user directory: people, passwords, and group membership live here.

| Setting        | Value              |
| :---           | :---               |
| IdM domain     | `exarep.com`       |
| Kerberos realm | `EXAREP.COM`       |
| LDAP base DN   | `dc=exarep,dc=com` |

- Keycloak federates IdM read-only over LDAPS, so every sign-in checks the IdM password. Only the access groups above reach tokens.
- Nexus reads the same groups through its LDAP realm, so artifact repository roles follow group membership with no per-user setup.
- Workstations sign in through Keycloak with SSSD, using a one-time code on every sign-in. They need no domain join and no access to IdM. See [Workstation Sign-in](../development/getting-started.md#workstation-sign-in).
- LDAPS is reachable only from the services host and uses a certificate from the IdM certificate authority. The web UI is public, with a Let's Encrypt certificate; change your password there.

## Artifact Repository

Nexus at <https://artifacts.exarep.com> is the single artifact repository for every Exarep project. It proxies [Red Hat Lightwell](https://www.redhat.com/en/lightwell) first. Lightwell provides remediated and validated open source packages that are digitally signed and ship with SBOMs (software bills of materials).

Lightwell alone cannot build a Maven project: it lacks the plugins Maven uses by default and many parent POMs. The Maven group therefore falls back to the [Red Hat Maven repository](https://maven.repository.redhat.com/ga/), which also carries the Red Hat build of Quarkus, and then to Maven Central. Lightwell's npm packages don't include Angular, among others, so the npm group falls back to the public npm registry. PyPI uses Lightwell only.

Each group serves the first member that has the package:

| Group          | Format | Members, in order                                                                           |
| :---           | :---   | :---                                                                                        |
| `exarep-maven` | Maven  | `lightwell-java-remediated`, `lightwell-java-validated`, `redhat-maven-ga`, `central-maven` |
| `exarep-pypi`  | PyPI   | `lightwell-python-remediated`, `lightwell-python-validated`                                 |
| `exarep-npm`   | npm    | `lightwell-javascript-validated`, `npmjs`                                                   |

A group only picks the first member for a version that several members share. Lightwell remediated Maven builds have their own versions with an `rhlw` qualifier, such as `2.18.0.rhlw-00010`, so projects pin those versions to get the patched jars. See [Use Lightwell remediated versions](../development/getting-started.md#use-lightwell-remediated-versions).

Clients use stable, provider-neutral URLs. The proxy maps each one to the provider's repository, so the provider can change without any client changes:

| Ecosystem | URL                                         |
| :---      | :---                                        |
| Maven     | `https://artifacts.exarep.com/maven/`       |
| PyPI      | `https://artifacts.exarep.com/pypi/simple/` |
| npm       | `https://artifacts.exarep.com/npm/`         |

Every request needs a Keycloak access token. Developers get one with a browser sign-in that lasts a working day; pipelines use a service account and fetch a fresh token per run. The [`artifacts-login`](https://github.com/exarep/iac/blob/main/scripts/artifacts-login) command does the sign-in and configures Maven, npm, and pip. See [Getting Started](../development/getting-started.md#artifact-repository).

In the browser, users sign in to Nexus through Keycloak. Nexus roles come from directory groups.

## Secrets Management

Vault at <https://secrets.exarep.com> stores secrets. It unseals automatically with AWS KMS, so restarts need no manual unseal.

Users sign in with their Keycloak account, in the UI with the **OIDC** method or from the CLI with `vault login -method=oidc`. Sessions last 8 hours. What you can do depends on your groups:

| Vault policy           | Access                                    |
| :---                   | :---                                      |
| `exarep-dev-rw`        | Read and write `secret/dev/`              |
| `exarep-prod-read`     | Read `secret/prod/`                       |
| `exarep-secrets-admin` | Read and write everything under `secret/` |

The External Secrets Operator on OpenShift will read application secrets from Vault.
