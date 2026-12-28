# Dory

Browse schemas, follow table relationships and run SQL against PostgreSQL, MySQL, ClickHouse and other databases. Turn query results into charts or connect an AI provider for help writing and explaining SQL.

## First use

Open Dory at the address selected during installation and create an account. Dory uses a single sign-in origin. For local HTTPS, disable the direct app port. For LAN access, use the server IP and the selected port (default 3318).

Registration is open without email verification. Restrict access to trusted users and protect remote access with HTTPS and authentication. Native Dory Apps are disabled by default.

## Storage

Dory uses its own internal PostgreSQL instance. Runtipi generates the required secrets. Stop the app before backing up the entire app data directory, including `app.env`, which contains the encryption key for saved database credentials.

[Self-hosting guide](https://getdory.dev/docs/deploy/self-hosting) · [Source code](https://github.com/dorylab/dory)
