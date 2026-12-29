# mcp-hub, offline packages

Docker images of mcp-hub for hosts without access to image registries. mcp-hub is a self-hosted gateway that gives AI clients
such as Claude Code access to company MCP servers, with sign-in through the company IdP or directory and per-server read, write
and destructive roles.

Each release has one archive per architecture and a `SHA256SUMS` of the archives. Download them from
[Releases](https://github.com/aiwcorpo/mcp-hub-offline/releases).

| Archive | Content | Size |
| --- | --- | --- |
| `mcp-hub-offline-<version>-linux-amd64.tar.gz` | mcp-hub, PostgreSQL, OpenBao and Keycloak images (`docker save`), Compose file, Keycloak realm, maintenance scripts | about 470 MB |

Target: Docker Engine with the Compose plugin on Linux x86_64.

Check and unpack:

```bash
sha256sum -c SHA256SUMS
tar xzf mcp-hub-offline-<version>-linux-amd64.tar.gz
cd mcp-hub-offline-<version>-linux-amd64
./load-images.sh
```

Then follow `README.md` in the unpacked directory: configuration, TLS certificate, private CA, sign-in through an external
OIDC IdP or Active Directory, backup, restore and upgrade.

Versions ending in `-SNAPSHOT` are test builds for pilots and are marked as pre-releases.

## Licenses

mcp-hub is under the Apache License 2.0 (`LICENSE`). The PostgreSQL, OpenBao and Keycloak images are the unmodified upstream
images under their own licenses; `THIRD-PARTY.md` in each archive lists them and the Go modules compiled into mcp-hub.
