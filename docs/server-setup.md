# WSODeployer server – setup from the release

Polski: [pl/server-setup.md](pl/server-setup.md)

This guide takes you from an empty host to the first sign-in to the web console. The rest (admin workstation, content,
Cloud Connector, boot media) is in [installation.md](installation.md).

## 1. What to download

Everything is in the **Releases** of the public repository `franekSoftSF/WSODeployer`. `SHA256SUMS.txt` holds the
SHA-256 of every file of the release (every ZIP also has its own `.sha256`). The scripts check every file they download
against it.

| File | What it is | Where it goes |
|---|---|---|
| `WSODeployer-server-X.Y.Z.zip` | **The server alone**: `server\docker-compose.yml`, `server\.env.example`, `server\answers.env.example`, `server\scripts\` (`run-linux.sh`, `run-windows.ps1`, `tls-import.sh`), the connector MSI and the technician app in `server\data\downloads`, the sample content in `content\` | the Docker host |
| `WSODeployer-X.Y.Z.zip` | **The full admin package**: the server above, plus the scripts of the admin workstation (`client\`), of the domain agent / connector (`agent\`), the device engine (`engine\`) and the UEM console extension | the admin workstation (and the Docker host, if it is the same machine) |
| `docker-compose.yml`, `env.example`, `answers.env.example`, `run-linux.sh`, `run-windows.ps1`, `tls-import.sh` | The server files on their own: to read before downloading anything, and what `upgrade` replaces | - |
| `downloads.json`, `WSODeployer.Technician.zip`, connector MSI, `Grant-WsoConnectorRights.ps1` | The files of the console page **Downloads** on their own: what `fetch-downloads` takes | - |
| `SHA256SUMS.txt` | Checksums of all the files above | - |

The server images are pulled by the scripts. You do not build anything:
`ghcr.io/franeksoftsf/wsodeployer-api:X.Y.Z` and `ghcr.io/franeksoftsf/wsodeployer-nginx:X.Y.Z`, plus `postgres:17-alpine`.

## 2. Requirements

### Host

| | Minimum (lab, up to ~50 devices) | Recommended (production) |
|---|---|---|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 4 GB | 8 GB |
| Disk for the server | 40 GB | 100 GB + about 6 GB per Windows image and language kept in the LAN |
| OS | Ubuntu 22.04/24.04, Debian 12, RHEL 9 (Docker Engine), or Windows 10/11 Pro/Enterprise with Docker Desktop | a Linux VM (Ubuntu 24.04 LTS) |

The sizes are estimates for planning, not limits. Measured on a test server: the three containers use about 200 MB RAM when idle (API ~125 MB, PostgreSQL ~50 MB,
nginx ~25 MB). The images take about 0.9 GB. Most of the disk goes to the LAN copies of Windows images (`data/os`) and
to the packages / applications you upload.

### Software

**Linux** (`run-linux.sh`):
- Docker Engine 24 or newer with the compose plugin (`docker compose version` must work). Install it from
  https://docs.docker.com/engine/install/.
- `curl`, `sha256sum`. `perl` is only needed for `--domain`. `openssl` is not needed on the host: the certificates are
  read inside the nginx container.
- root, or a user in the `docker` group.

**Windows** (`run-windows.ps1`):
- **Docker Desktop** (https://www.docker.com/products/docker-desktop/) with the **WSL 2** backend. It must be **running**
  and set to **Linux containers** (tray icon → *Switch to Linux containers…* if it offers that).
- Windows 10/11 Pro or Enterprise. Docker Desktop is not supported on Windows Server: there, use a Linux VM.
- PowerShell 5.1 or 7, **run as administrator**. `curl.exe` is part of Windows.
- If the ZIP came from the internet, unblock the scripts first:
  `Get-ChildItem -Recurse .\server\scripts | Unblock-File`.

### Network

| Port | Direction | Why |
|---|---|---|
| 443/tcp (or your `WSO_HTTPS_PORT`) | devices, admin workstation, Cloud Connector, browsers → server | API and web console (nginx, TLS) |
| 80/tcp (optional) | → server | only redirects to HTTPS |
| outbound 443 | server → `ghcr.io`, Docker Hub | images (first run and updates) |
| outbound 443 | server → `github.com`, `objects.githubusercontent.com` | release files for `fetch-downloads` and `upgrade` |
| outbound 443 | server → `*.awmdm.com`, `*.uemauth.workspaceone.com` | only with the Workspace ONE UEM REST API |

The devices do **not** need Active Directory access: the **Cloud Connector** (a Windows service on a domain member)
connects outbound to the server and does the domain work (Offline Domain Join, computer accounts).

## 3. Install, step by step

### Linux
The server lives in one fixed folder (`/opt/wsodeployer`, `C:\WSODeployer`); `upgrade` keeps it current.
```bash
unzip WSODeployer-server-X.Y.Z.zip -d /tmp/wso
sudo mkdir -p /opt/wsodeployer && sudo cp -r /tmp/wso/WSODeployer-server-X.Y.Z/. /opt/wsodeployer/
cd /opt/wsodeployer
sudo bash server/scripts/run-linux.sh --host=wso.corp.example.com
```
Call it with `bash`: a ZIP does not keep the execute bit of the script.

### Windows (PowerShell as administrator)
```powershell
Expand-Archive .\WSODeployer-server-X.Y.Z.zip $env:TEMP\wso -Force
New-Item -ItemType Directory C:\WSODeployer -Force | Out-Null
Copy-Item $env:TEMP\wso\WSODeployer-server-X.Y.Z\* C:\WSODeployer -Recurse -Force
cd C:\WSODeployer
Get-ChildItem -Recurse .\server\scripts | Unblock-File
.\server\scripts\run-windows.ps1 -PublicHost wso.corp.example.com
```

### What the script asks
1. **Server address** (`--host` / `-PublicHost`): the DNS name the devices and browsers use. Add it to your DNS first.
2. **Ports**: 443 / 80 when they are free, otherwise it offers the next free ones.
3. **Deployment certificate** `deploy.cer`: press **Enter** if you have none yet. You create it later on the admin
   workstation and give it to the server with `--deployment-cert=` / `-DeploymentCertificate`.
4. **TLS certificate**: the path to a **PFX** (then its password) or to a **PEM / DER certificate** (then its key and
   chain) of your company / CA, or **Enter** for a self-signed certificate. See section 4.
5. A summary. Confirm it, and the script downloads the images, checks the certificates and starts the server.

Every file you name (certificate, key, chain, `deploy.cer`, company CA) is checked **before anything changes**, every
certificate again before the stack starts. Everything you answer is kept in `.env`. Running the script again (any time)
asks nothing and never overwrites keys or passwords. An unchanged certificate stays as it is.

### Without questions: the answers file
For a scripted install, put the answers into `server/answers.env` (copy `server/answers.env.example`; it lists every
key) and run with `--unattended` (`-NonInteractive` / `-Unattended` on Windows). The script then never asks. A value
that is missing and has no default stops it with the name of the key.

```bash
cp server/answers.env.example server/answers.env && chmod 600 server/answers.env   # then fill it in
sudo bash server/scripts/run-linux.sh --unattended            # or --answers=/root/wso-answers.env
```
```powershell
.\server\scripts\run-windows.ps1 -NonInteractive -AnswersFile C:\install\answers.env
```
Where a value comes from, strongest first: the option on the command line, an environment variable of the same name
(e.g. `WSO_PFX_PASSWORD`), the answers file, the `.env` of an earlier run. The file is read as `KEY=value` lines and is
never executed; relative paths in it are relative to the file. A password is better given as an environment variable;
if it is in the file, the script warns when others can read the file. Delete the file when the server runs.

### At the end
The script waits until `https://<server>/api/health` answers, then prints:
- the console address: `https://<server>/console`;
- **the user `admin` and its password**. The password is also in `server/secrets/local-admin.txt`, readable by you only.
  Sign in with it. This local administrator always exists, also when you later sign in through Workspace ONE Access or
  Entra ID. A new password: `run-linux.sh local-admin` / `run-windows.ps1 -Action local-admin`.

## 4. TLS certificate

| Option | How | Then |
|---|---|---|
| **Self-signed** (default) | Enter at the question; nginx creates it for `WSO_PUBLIC_HOST` (+ `WSO_EXTRA_SAN`) | give `server/tls/server.cer` to the admin workstations, the Cloud Connector and the boot media (Trusted Root) – the scripts there ask for it |
| **PFX** of your company / a public CA | `--pfx=/path/wso.pfx` / `-TlsPfx C:\path\wso.pfx`, or the path at the question | with a public CA nothing to distribute; with an internal CA its root must be trusted (it usually already is in the domain) |
| **PEM / DER files** (certificate, key, chain) | `--tls-cert=wso.crt --tls-key=wso.key --tls-chain=chain.crt` / `-TlsCert -TlsKey -TlsChain` | as with a PFX |

Change it later without touching anything else (the old certificate goes to `tls/old-<time>`):
```bash
sudo bash server/scripts/run-linux.sh tls --pfx=/root/wso.pfx      # or: tls --self-signed
```
```powershell
.\server\scripts\run-windows.ps1 -Action tls -TlsPfx C:\certs\wso.pfx   # or: -Action tls -SelfSigned
```
The certificate is read inside the nginx container (openssl, `tls-import.sh`), with a password only in the environment
of that one process. Before anything is replaced, the script checks:

| Check | Result when it fails |
|---|---|
| the file can be read (wrong PFX password, not a certificate, no key in the PFX) | stops |
| the key belongs to the certificate | stops |
| the certificate is valid now | stops when expired, warns when it ends within 30 days |
| the certificate names the server (`WSO_PUBLIC_HOST`, name or IP) | stops |
| the chain: intermediates sorted from the server certificate up, a root left out | warns when an intermediate is missing, when a certificate does not belong to the chain, or when the certificate is self-signed |

The server certificate and its intermediates become `server.crt` (what nginx sends), the key `server.key`, a DER copy
`server.cer`. PFX files exported from Windows (3DES) work. Running the script again with the same certificate changes
nothing; a new one restarts nginx.

### Company CA for the server's outbound calls
If a proxy inspects TLS (it signs the HTTPS of `packages.omnissa.com`, the UEM API or Microsoft with a company CA), the
API must trust that CA:
```bash
sudo bash server/scripts/run-linux.sh trust --trust-ca=/root/corp-root.crt --trust-ca=/root/corp-proxy.crt
```
```powershell
.\server\scripts\run-windows.ps1 -Action trust -TrustCa C:\certs\corp-root.crt, C:\certs\corp-proxy.crt
```
The certificates are checked (a certificate, no private key), kept in `data/trust/extra/` and added to the CA list of the
API image (`data/trust/ca-bundle.crt`, `WSO_CA_BUNDLE` in `.env`); the API is restarted. `trust` without `--trust-ca`
removes them again. The same also on the first run (`--trust-ca` / `WSO_TRUST_CA`). Docker itself does not use this
list: when the proxy also inspects `ghcr.io`, add the CA to the host's own store (Linux: `/usr/local/share/ca-certificates/`
and `update-ca-certificates`, then restart Docker; Windows: *Trusted Root Certification Authorities*). The scripts say
so when a pull fails on a certificate.

## 5. Keys and secrets (made by the script on the first run)

| What | Where | Used for |
|---|---|---|
| Database password | `.env` `WSO_DB_PASSWORD` | PostgreSQL |
| Admin API key | `secrets/admin.key` (only its SHA-256 in `.env`) | the admin workstation (`Install-WsoWorkstation.ps1 -AdminKeyFile`) |
| Agent key | `secrets/agent-1.key` (hash in `.env`) | the domain agent (older setups; the Cloud Connector gets its code in the console) |
| Local console administrator | `secrets/local-admin.txt` (PBKDF2 hash in `.env`) | the first sign-in |
| Secret vault + device CA | `data/ca/` (created by the API on its first start) | encrypts the staging account, packages, local admin passwords; signs the device certificates |
| Data protection keys | Docker volume `keys` | encrypts the console settings in the database (UEM API secret, SAML certificate, OIDC secret) and the sign-in cookies |
| TLS certificate | `tls/` | HTTPS |

There is no separate master key (KEK) to type in or keep apart: **the secret vault in `data/ca` and the data protection
keys in the `keys` volume are the keys**. A database backup without them is useless, because its encrypted secrets
cannot be read. Keep them like keys: the `backup` action below saves them, and whoever holds the backup can read the
secrets.

## 6. Folders and volumes

All folders are next to `docker-compose.yml` (`server/`). Paths change with `WSO_DATA` / `WSO_TLS` in `.env`.

| Folder / volume | Container | Contents | Size | Backup |
|---|---|---|---|---|
| `data/content` | api `/data/content` | `deploy.json`, `assets.csv`, Hub, apps, encrypted secrets (`secrets/*.cms`) | Hub ~300 MB + your apps | **yes** |
| `data/ca` | api `/data/ca` | secret vault + device CA | KB | **yes – critical** |
| `data/cert` | api (read-only) | `deploy.cer` (public part of the deployment certificate) | KB | yes |
| `data/os` | api `/data/os` | LAN copies of Windows images | ~6 GB per image and language | no (made again from Microsoft) |
| `data/packages` | api `/data/packages` | provisioning packages uploaded in the console | your packages | yes |
| `data/downloads` | api (read-only) | your files for the console page Downloads, over those of the image (section 9) | ~100 MB | yes, if they are your own |
| `data/trust` | api (read-only) | company CAs and the CA list of the API (section 4) | KB | yes |
| `tls/` | nginx `/etc/nginx/certs` | `server.crt`, `server.key`, `server.cer` | KB | yes |
| volume `pgdata` | db | the database: devices, deployments, profiles, audit | tens of MB | **yes** (`pg_dump`) |
| volume `keys` | api `/keys` | data protection keys | KB | **yes – critical** |
| `secrets/`, `.env` | – (host only) | keys and passwords of section 5 | KB | **yes** |

## 7. Backup and restore

```bash
sudo bash server/scripts/run-linux.sh backup
```
```powershell
.\server\scripts\run-windows.ps1 -Action backup
```
This writes `backups/wso-<time>.dump` (the database, checked with `pg_restore --list`) and `backups/wso-<time>-keys/`
(`data/ca`, `data/cert`, `data/trust`, `.env`, `secrets`, `tls`, data protection keys). Copy both off the host. `data/content` and `data/packages` are plain files:
add them to your file backup.

Restore on a new host:
1. Unpack the same release. Copy `.env`, `secrets/`, `tls/` and `data/` back (including `ca` and `cert` from the keys
   backup).
2. Run the script once: it creates the containers and keeps all values.
3. Put the data protection keys back into the `keys` volume, and the database back with `pg_restore` (in `server/`):
   ```bash
   docker compose -p wsodeployer cp backups/wso-<time>-keys/dataprotection-keys/. api:/keys/
   docker compose -p wsodeployer exec -T db pg_restore -U wso -d wso --clean < backups/wso-<time>.dump
   docker compose -p wsodeployer restart api
   ```

## 8. Active Directory

The server does not join the domain. The domain work is done by the **Cloud Connector**: console → **Cloud Connectors**
→ **Connector configurator** (service account, domain, OUs, the MSI on a domain member). See [connector.md](connector.md).
Optional shortcut on the first run: `--domain=corp.example.com --ou="OU=Workstations,DC=corp,DC=example,DC=com"`
(`-Domain` / `-DefaultOU`) writes the domain and the default computer OU into the server's `deploy.json`.

## 9. Downloads page files

The console page **Downloads** offers the connector MSI, the connector in PowerShell, the technician app and
`Grant-WsoConnectorRights.ps1`. **Those of the server's release come with the API image**: a server started from the
images alone has them, and an upgrade brings the new ones. Nothing has to be copied.

Files in `data/downloads` (with their `downloads.json`) go over them, per kind: a file of the **same or a newer version**
is offered instead of the image's (e.g. your signed MSI), an older one (left from an earlier release) is ignored. The
API writes nothing there and never deletes your files; it logs on its start which file it offers from where.

To put the files of a release into `data/downloads` (a newer technician app, or a server whose image has none):
```bash
sudo bash server/scripts/run-linux.sh fetch-downloads --match-server   # the release of the running server
sudo bash server/scripts/run-linux.sh fetch-downloads                  # the latest release (or --version=X.Y.Z)
```
```powershell
.\server\scripts\run-windows.ps1 -Action fetch-downloads -MatchServer
```
Every file is checked against `SHA256SUMS.txt` and against `downloads.json`; nothing in the folder changes until all of
them are correct. Then the release's files and its `downloads.json` replace those of the same name: keep your own
files under another name and add them to `downloads.json` again. A version other than the server's gets a warning: the
connector and the technician app should match it.

## 10. Update

```bash
sudo bash server/scripts/run-linux.sh upgrade --check    # what it would do, changes nothing
sudo bash server/scripts/run-linux.sh upgrade            # to the latest release (or --version=X.Y.Z)
```
```powershell
.\server\scripts\run-windows.ps1 -Action upgrade -Check
.\server\scripts\run-windows.ps1 -Action upgrade
```
In this order, and it stops at the first error:
1. Downloads `SHA256SUMS.txt` and the server files of the release (`docker-compose.yml`, `env.example`,
   `answers.env.example`, the scripts) and checks them. It refuses an older release (`--force` / `-Force` to do it
   anyway) and a release whose images are not in the registry. Nothing is changed so far.
2. **Backup** (section 7), before anything else changes.
3. Keeps the current server files in `backups/wso-<time>-release-<old version>/files/` and puts the new ones in place.
   `.env`, `secrets/`, `tls/` and `data/` are never touched.
4. Pulls the images (on an error the old files go back and nothing else has changed), starts the stack and waits
   until `/api/health` reports the new version. The Downloads files of the new version come with its image (section 9).

**The way back.** The API migrates the database on its start, and the migrations are one-way: an older API cannot run on
a migrated database. So the way back is the backup of step 2. The script writes the commands into
`backups/wso-<time>-release-<old version>/ROLLBACK.txt` and prints them when the upgrade fails. They look like this
(Linux, in `server/`):
```bash
cp -a backups/wso-<time>-release-<old version>/files/. .
docker compose -p wsodeployer --env-file .env stop api nginx
docker compose -p wsodeployer --env-file .env exec -T db dropdb -U wso --force wso
docker compose -p wsodeployer --env-file .env exec -T db createdb -U wso wso
docker compose -p wsodeployer --env-file .env exec -T db pg_restore -U wso -d wso < backups/wso-<time>.dump
docker compose -p wsodeployer --env-file .env up -d
```
When the new version did not migrate anything (the script says so), putting the old files back and `up -d` is enough.
Without internet access: copy the new `WSODeployer-server-X.Y.Z.zip` into the folder as in section 3, then run the
script (action `all`); take a backup first.

## 11. Next

Sign in as `admin`, then continue with [installation.md](installation.md): admin workstation, deployment certificate,
content, Cloud Connector, boot media, first device.
