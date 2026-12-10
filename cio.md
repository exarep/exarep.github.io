---
name: CIO
description: Here's the high level of what's important and what's not
---

## Security

- All access should be managed through OpenID Connect (OIDC).
- All communications should be encrypted. 

## Developer

- As a developer, I want access to an artifact repository to support my projects. I do not care about the underlying implementation. I just want it to work.  
- As a developer, I do not want to have to maintain CICD or build infrastrcture. I just want my git commits and merges to be sent to a single webhook and have it produce the correct artifacts, execute all the testing and perform any other security requirements. 

## Platform Engineer

- As a platform engineer, I need to provide a single artifact repository to support all of the company's projects.
  - Developers and build pipelines should be restricted from accessing any external or unapproved artifact repositories. 
  - Use Red Hat Lightwell for every dependency it covers. Maven falls back to the Red Hat Maven repository, then Maven Central, for what Lightwell lacks; PyPI and npm use Lightwell only.
- As a platform engineer, I want to provide a single set of build and test pipelines for projects. They should be accessed using a single pipeline callback endpoint. 

### Services

| Service               | URL                             | Implementation                   |
| :---                  | :---                            | :---                             |
| PKI with ACME Support | https://certificates.exarep.com | HashiCorp Vault                  |
| Secrets Management    | https://secrets.exarep.com      | HashiCorp Vault                  |
| Artifact Repository   | https://artifacts.exarep.com    | Sonatype Nexus Repository        |
| Pipelines             | https://pipelines.exarep.com    | OpenShift Pipelines              |

