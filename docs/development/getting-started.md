# Getting Started

Get access to the Exarep environment, then set up your workstation to build and run Exarep services. For every Exarep URL, see [Environment](../platform/environment.md).

## Get Access

1. **Request an account.** Self-registration is turned off. Ask the platform team for an account in the Red Hat IdM user directory. Your access comes from the groups you are placed in; see [Shared Services](../platform/shared-services.md#identity-provider). Developers get read access to the artifact repository and read/write access to development secrets in Vault.
2. **Change your password** in the user directory at <https://directory.exarep.com>. Keycloak checks every sign-in against it. See [Shared Services](../platform/shared-services.md#user-directory).
3. **Open the artifact repository** at <https://artifacts.exarep.com>. You sign in through Keycloak.
4. **Set up your build tools** with [`artifacts-login`](#artifact-repository), after installing the prerequisites below.
5. **Sign in to Vault** at <https://secrets.exarep.com> with the **OIDC** method when you need development secrets. See [Secrets](#secrets).
6. **Sign in to your workstation** with your Exarep account, if the platform team has set it up. See [Workstation Sign-in](#workstation-sign-in).

| What you use        | URL                                                           | How you sign in                 |
| :---                | :---                                                          | :---                            |
| Password            | <https://directory.exarep.com>                                | Directory username and password |
| Account settings    | <https://auth.exarep.com/realms/exarep/account>               | Keycloak username and password  |
| Artifact repository | <https://artifacts.exarep.com>                                | Keycloak, in the browser        |
| Build tools         | `/maven/`, `/pypi/simple/`, `/npm/` on `artifacts.exarep.com` | Token from `artifacts-login`    |
| Secrets             | <https://secrets.exarep.com>                                  | Keycloak, with the OIDC method  |

!!! note
    Never put passwords or tokens in source code, Git, or chat. `artifacts-login` stores your token in files readable only by you, and the token expires after a working day.

## Workstation Sign-in

Fedora (42 or later) and RHEL 10 workstations can sign in with your Exarep account through Keycloak, with no domain join. The workstation only needs to reach <https://auth.exarep.com>.

!!! warning "Technology Preview"
    Workstation sign-in uses SSSD's identity provider support, which Red Hat ships as a Technology Preview in RHEL 10.

When you sign in at a console, over SSH, or with `su`, the workstation shows a link:

```
Authenticate at "https://auth.exarep.com/realms/exarep/device?user_code=ABCD-EFGH".
Press ENTER to continue.
```

1. Open the link on any device, for example your phone.
2. Sign in with your username, password, and a one-time code from an authenticator app such as FreeOTP or Google Authenticator. The first time, Keycloak shows a QR code to set up the app.
3. Approve the sign-in, then press ENTER on the workstation.

Every workstation sign-in asks for the one-time code, even if you are already signed in to Keycloak in the browser.

| Group                | Workstation access    |
| :---                 | :---                  |
| `developers`         | Sign in               |
| `ops`                | Sign in               |
| `platform-engineers` | Sign in and `sudo`    |
| `leadership`         | No                    |
| `pipelines`          | No                    |

`sudo` asks for another approval through the same link flow.

Things to know:

- **No offline sign-in.** Each sign-in needs Keycloak, so keep a local account on the workstation for emergencies.
- **Home directories** are created at your first sign-in, under `/home/<username>`.
- **Login screen:** GNOME can offer web sign-in on the login screen next to the password; Exarep has not verified this yet with identity provider accounts. Console, SSH, and `su` sign-in work.
- **Setup:** the platform team runs `pb-workstation.yaml` from [iac](https://github.com/exarep/iac) against the workstation.

## Prerequisites

Install the following tools on your Fedora/RHEL workstation:

```bash
sudo dnf install java-latest-openjdk-devel maven podman git python3
```

Install Node.js (for frontend development):

```bash
sudo dnf install nodejs npm
npm install -g @angular/cli
```

## Artifact Repository

All dependencies come from the Exarep artifact repository, which serves Red Hat Lightwell packages first. Sign in once per working day with `artifacts-login`. It opens a browser sign-in through Keycloak, then configures Maven, npm, and pip:

```bash
curl -fsSL --create-dirs https://raw.githubusercontent.com/exarep/iac/main/scripts/artifacts-login -o ~/.local/bin/artifacts-login
chmod +x ~/.local/bin/artifacts-login
artifacts-login
```

Run `artifacts-login` again when the token expires (after about 8 hours). Builds then resolve dependencies through these URLs:

| Ecosystem | URL                                         | Configured in                           |
| :---      | :---                                        | :---                                    |
| Maven     | `https://artifacts.exarep.com/maven/`       | `~/.m2/settings.xml`                    |
| PyPI      | `https://artifacts.exarep.com/pypi/simple/` | `~/.config/pip/pip.conf` and `~/.netrc` |
| npm       | `https://artifacts.exarep.com/npm/`         | `~/.npmrc`                              |

!!! info "Where packages come from"
    Every ecosystem checks Red Hat Lightwell first. Maven then falls back to the Red Hat Maven repository and Maven Central, so standard Maven builds work with no extra repositories. npm falls back to the public npm registry, so frameworks Lightwell doesn't carry, such as Angular, still install. PyPI uses Lightwell only: a package that Lightwell does not provide returns `404`, so ask the platform team if a build needs one.

??? info "Keeping your own Maven settings.xml"
    `artifacts-login` never overwrites a `settings.xml` it did not create. It always writes `~/.m2/settings-exarep.xml`, which you can pass with `mvn -s ~/.m2/settings-exarep.xml` or merge into your own file. The Maven configuration mirrors every repository (`*`) to the Exarep URL and sends the token as an `Authorization: Bearer` header.

### Maven Projects

A Maven project needs no repository configuration. `artifacts-login` writes a mirror for every repository (`*`) into `~/.m2/settings.xml`, so leave `<repositories>` and `<pluginRepositories>` out of the POM. The `central` repository you see in `mvn help:effective-pom` comes from Maven's built-in super POM, and the mirror redirects it too.

Check that the mirror is active:

```bash
mvn help:effective-settings | grep -A4 '<mirror>'
```

The output shows the `exarep` mirror with `https://artifacts.exarep.com/maven/`. Build logs then read `Downloading from exarep:`. If they read `Downloading from central:`, run `artifacts-login` again or merge `~/.m2/settings-exarep.xml` into your own settings file.

#### Pin every version

The Maven group merges version lists from all its upstreams, so version ranges, `LATEST`, and `RELEASE` can pick a version that only Maven Central has. Use exact versions for dependencies, parent POMs, and plugins. Maven's default plugin versions change with the Maven release, so declare them in `<pluginManagement>`:

```xml
<properties>
  <maven.compiler.release>25</maven.compiler.release>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

<build>
  <pluginManagement>
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.13.0</version>
      </plugin>
      <plugin>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
      </plugin>
      <plugin>
        <artifactId>maven-jar-plugin</artifactId>
        <version>3.4.1</version>
      </plugin>
      <plugin>
        <artifactId>maven-resources-plugin</artifactId>
        <version>3.3.1</version>
      </plugin>
      <plugin>
        <artifactId>maven-clean-plugin</artifactId>
        <version>3.2.0</version>
      </plugin>
      <plugin>
        <artifactId>maven-install-plugin</artifactId>
        <version>3.1.2</version>
      </plugin>
    </plugins>
  </pluginManagement>
</build>
```

The first build that needs a new artifact is slower while the artifact repository caches it.

#### Use Lightwell remediated versions

Lightwell remediated builds have their own version strings with an `rhlw` qualifier. The group order only decides which repository serves a version that several repositories share, so a remediated jar is used only when the POM asks for its exact version. For example:

| Artifact                                      | Remediated version        | Upstream version |
| :---                                          | :---                      | :---             |
| `com.fasterxml.jackson.core:jackson-databind` | `2.18.0.rhlw-00010`       | `2.18.0`         |
| `org.apache.commons:commons-lang3`            | `3.17.0.rhlw-00013`       | `3.17.0`         |
| `com.google.guava:guava`                      | `33.5.0.jre-rhlw-00001`   | `33.5.0-jre`     |
| `io.netty:netty-codec-http`                   | `4.2.13.Final-rhlw-00014` | `4.2.13.Final`   |

If a POM asks for `jackson-databind:2.18.0`, the remediated repository has no such version, and the build gets the upstream jar. Within one upstream version, the highest `rhlw-NNNNN` number is the latest rebuild.

1. List the versions available for an artifact, using the token `artifacts-login` saved:

    ```bash
    curl -s -H "Authorization: Bearer $(cat ~/.config/exarep/artifacts-token)" \
      https://artifacts.exarep.com/maven/com/fasterxml/jackson/core/jackson-databind/maven-metadata.xml \
      | grep rhlw
    ```

2. List remediated versions for every dependency in the project. The ignore pattern hides every version without `rhlw`:

    ```bash
    mvn org.codehaus.mojo:versions-maven-plugin:2.18.0:display-dependency-updates \
      -Dmaven.version.ignore='(?!.*rhlw).*'
    ```

    Treat the output as a list to choose from. The newest remediated build can be on a different major line from the one you use.

3. Pin the remediated versions in `<dependencyManagement>`. This also covers transitive dependencies, which is where most vulnerable jars come from:

    ```xml
    <dependencyManagement>
      <dependencies>
        <dependency>
          <groupId>com.fasterxml.jackson.core</groupId>
          <artifactId>jackson-databind</artifactId>
          <version>2.18.0.rhlw-00010</version>
        </dependency>
      </dependencies>
    </dependencyManagement>
    ```

    When the project imports a BOM, such as the Quarkus BOM, put these entries before the import. The first declaration wins.

4. Check what the build resolved. Every line in this output came from somewhere other than the remediated repository:

    ```bash
    mvn dependency:list | grep -v rhlw
    ```

#### Quarkus

Use the Red Hat build of Quarkus: platform group `com.redhat.quarkus.platform` with a `*.redhat-*` version.

```xml
<properties>
  <quarkus.platform.group-id>com.redhat.quarkus.platform</quarkus.platform.group-id>
  <quarkus.platform.version>3.40.1.redhat-00004</quarkus.platform.version>
</properties>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>${quarkus.platform.group-id}</groupId>
      <artifactId>quarkus-bom</artifactId>
      <version>${quarkus.platform.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

Use the same group and version for `quarkus-maven-plugin`.

#### Pipelines, the Maven wrapper, and publishing

- **Pipelines** sign in with the pipeline client. Keep the secret in the pipeline's secret store or Vault, never in the repository:

    ```bash
    EXAREP_ARTIFACTS_CLIENT_SECRET=... artifacts-login --pipeline --tools maven
    mvn -B package
    ```

- **The Maven wrapper** (`./mvnw`) downloads Maven itself from the `distributionUrl` in `.mvn/wrapper/maven-wrapper.properties`, not through the mirror. Dependencies and plugins still come through the artifact repository.
- **Publishing** your own artifacts with `mvn deploy` is not available yet: the artifact repository has no hosted repository, and pipeline tokens are read-only.

## Secrets

Development secrets live in Vault under `secret/dev/`; members of `developers`, `ops`, and `platform-engineers` can read and write them. Sign in with your Keycloak account from the [Vault CLI](https://developer.hashicorp.com/vault/install):

```bash
export VAULT_ADDR=https://secrets.exarep.com
vault login -method=oidc
vault kv put secret/dev/my-service db-password=example
vault kv get secret/dev/my-service
```

`vault login` opens a browser sign-in and keeps the session for 8 hours. Never copy secrets into source code or Git; read them from Vault at runtime.

## Clone Repositories

Clone the repositories you need into the organization folder:

```bash
mkdir -p ~/projects/github/exarep
cd ~/projects/github/exarep

git clone https://github.com/exarep/api-customer.git
git clone https://github.com/exarep/api-enrollment.git
git clone https://github.com/exarep/api-billing.git
git clone https://github.com/exarep/api-usage.git
git clone https://github.com/exarep/api-market.git
git clone https://github.com/exarep/api-product.git
git clone https://github.com/exarep/portal-customer.git
git clone https://github.com/exarep/portal-internal.git
```

## Run a Service

Start any API service in Quarkus dev mode:

```bash
cd ~/projects/github/exarep/api-customer
./mvnw quarkus:dev
```

Quarkus dev services will automatically start:

- **PostgreSQL** — local database with Flyway migrations applied
- **Kafka** — local broker for event streaming
- **Keycloak** — local OIDC provider with test realm

The service will be available at [http://localhost:8080](http://localhost:8080).

## Run a Portal

Start a frontend portal in development mode:

```bash
cd ~/projects/github/exarep/portal-customer
npm install
ng serve
```

The portal will be available at [http://localhost:4200](http://localhost:4200).

## Build a Container Image

Build a container image using Podman:

```bash
cd ~/projects/github/exarep/api-customer
./mvnw package -DskipTests
podman build -t api-customer:latest -f Containerfile .
```

## Run the Documentation Site

```bash
cd ~/projects/github/exarep/exarep.github.io
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve --livereload
```

The documentation site will be available at [http://localhost:8000](http://localhost:8000).

## Verify Your Setup

After starting a service in dev mode, verify it is running:

```bash
curl http://localhost:8080/q/health
```

You should receive a response indicating the service is healthy:

```json
{
  "status": "UP",
  "checks": []
}
```
