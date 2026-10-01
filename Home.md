Tools for re-creating different Liferay environments and sharing those environments with others, built on Liferay Workspace and Docker Compose.

## Quick start

This workspace is set up so you can immediately spin up an environment with Liferay, a database, Elasticsearch, and an NGINX webserver. Different features and services can be included or omitted as needed.

```sh
./gradlew start   # start the environment
./gradlew stop    # shut it down
```

For day-to-day use, set up the [`lec` CLI](lec-CLI), which creates per-ticket workspaces and wraps the common tasks.

## Requirements

- `docker` and `docker compose`
- Java 21

## Key concepts

- **Properties-driven.** Nearly everything is toggled in `gradle.properties`. See [Configuration](Configuration).
- **Ephemeral data by default.** Stopping the environment deletes container data so every start is a clean reproduction. See [Data and Sharing](Data-and-Sharing#keep-data-between-restarts) to change this.
- **No bind-mounts.** Container directories are never bind-mounted to the host, which avoids Docker user-permission issues. Use [`exportContainerData`](Data-and-Sharing#export-container-data) to save state instead.

## Guide

| Page | Covers |
|:--|:--|
| [Configuration](Configuration) | `gradle.properties`, enabling services, ports, image versions |
| [Liferay](Liferay) | Image version, deploying artifacts/configs/hotfixes, clustering, JVM args |
| [Document Library](Document-Library) | Importing a DL, store types, LibreOffice, media previews |
| [Databases](Databases) | MySQL, PostgreSQL, DB2, MariaDB, SQL Server, dump import, partitioning |
| [Elasticsearch](Elasticsearch) | Standalone Elasticsearch |
| [Webserver](Webserver) | NGINX, HTTPS, ModSecurity, hostnames |
| [Keycloak SAML](Keycloak-SAML) | Keycloak as a SAML IdP |
| [Mail](Mail) · [LDAP](LDAP) | Supporting services |
| [Profiling](Profiling) | Glowroot, YourKit |
| [Data and Sharing](Data-and-Sharing) | Export/import container data, share a workspace |
| [Gradle Tasks](Gradle-Tasks) | Every `./gradlew` task |
| [lec CLI](lec-CLI) | The convenience script |