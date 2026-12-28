# Dory for Runtipi

This community app store packages [Dory](https://github.com/dorylab/dory), a self-hosted SQL client. Use it to explore database schemas, run queries and turn results into charts. AI assistance is optional.

## Install

1. In Runtipi 4.7.0 or newer, go to **Settings → App Stores → Add App Store**.
2. Name the store **Dory** and paste the repository URL below.
3. Find **Dory** in the app store and select **Install**. Choose one address for sign-in. On a trusted LAN, open the app port (default `3318`). For local HTTPS, choose local exposure and turn off the direct port.
4. Open Dory at the chosen address and register an account.

```text
https://github.com/dory-finn/runtipi-appstore
```

Registration is open without email verification. Keep access restricted to trusted users. For remote access use HTTPS with an access control layer such as Runtipi authentication. Installable native Dory Apps are disabled by default.

## Deployment details

| Component | Configuration |
| --- | --- |
| Dory | `dorylab/dory:v0.43.1`, internal port 3000 |
| PostgreSQL | `postgres:17.11-alpine`, private app network only |
| Architectures | arm64 and amd64 |
| Persistent storage | `data/postgres` and `data/localdata` under the app data directory |

Runtipi supplies the protocol and domain used by Dory for authentication. A public domain takes precedence over the LAN address. When both a direct port and local HTTPS are enabled without a public domain, use the LAN IP and port to log in. Update the exposure settings and restart the app after changing the address.

Runtipi generates the database password, authentication secret and data encryption key. A one-time initialization container assigns the local data directory to the Dory image's unprivileged user. Its successful exit is expected.

Before upgrading or moving servers, stop the app and back up the entire app data directory, including `app.env`. Keep backups private. Restoring saved database credentials requires the original `DORY_DATA_KEY`.

[App configuration](apps/dory/config.json) · [Compose definition](apps/dory/docker-compose.yml) · [Dory self-hosting guide](https://getdory.dev/docs/deploy/self-hosting) · [Runtipi custom stores](https://runtipi.io/docs/guides/create-your-own-app-store)

The [logo](https://github.com/dorylab/dory/blob/v0.43.1/public/dory.jpeg) comes from the upstream Dory project.
