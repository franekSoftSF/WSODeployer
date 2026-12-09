# WSODeployer

Cloud OS deployment for **Omnissa Workspace ONE UEM** endpoints - physical PCs, off-network laptops and VMs. In the
spirit of PSD / MDT, built on **OSD / OSDCloud**: a device boots the WSODeployer media, gets its identity from the
server (name from the inventory number, the same name and AD computer account on every re-install), joins Active
Directory (Offline Domain Join) or Entra ID, or stays in a workgroup, and enrolls into Workspace ONE.

**Community project, lab preview** - not an Omnissa product. Tested end to end on VMs: Entra ID with a bulk package and
Entra ID in the OOBE. Active Directory: the domain join works, the Workspace ONE enrollment is still being tested.
Hybrid join (AD + Entra) is implemented but not tested yet.

Polski: [README.pl.md](README.pl.md)

This repository has the **documentation, the admin package and the server images**. The source code is kept in a
private repository.

## What it does

- **One boot media for every device** - USB or ISO, the same for PCs, laptops and VMs. A technician types the inventory
  number; the server gives the name, the domain, the Windows edition and language, the Workspace ONE
  settings. A device off the company network only needs the internet.
- **Same identity on re-install** - the computer keeps its name, its AD computer account and its Workspace ONE record.
- **Domain join without a line of sight to a DC** - the Cloud Connector in the domain prepares an Offline Domain Join blob,
  the server keeps it encrypted, the device uses it in Windows Setup. Entra ID (bulk package or OOBE) and workgroup too.
- **Workspace ONE enrollment** - the Intelligent Hub is installed and enrolled with a staging account; the console downloads
  the current Hub from Omnissa and shows whether a newer one is out.
- **Windows images in the LAN** - Windows 11 ESDs downloaded by the server, monthly updates applied by the technician app,
  or your own ISO / WIM imported; devices take the image from the server instead of the internet.
- **Web console** - devices and their deployments live, approvals of new devices (join codes), deployment profiles,
  Workspace ONE UEM environments and device import, users and roles, audit log. Sign-in with Workspace ONE Access (SAML)
  or Entra ID (OIDC), English and Polish.
- **Technician app** (Windows) - checks ADK / WinPE / OSD, builds the boot media, updates and imports Windows images,
  saves logs for support.

## Get it

| What | Where |
|---|---|
| Server `WSODeployer-server-0.25.3.zip` | [Releases](../../releases) - `docker-compose.yml`, `.env.example`, `run-linux.sh` / `run-windows.ps1` (keys, TLS certificate, admin password), sample content, connector MSI and technician app |
| Admin package `WSODeployer-0.25.3.zip` | [Releases](../../releases) - the server above plus the scripts of the admin workstation, domain agent and boot media, and the device engine |
| `docker-compose.yml`, `env.example` | [Releases](../../releases) - the same two files on their own |
| Server images | `docker pull ghcr.io/franeksoftsf/wsodeployer-api:0.25.3` and `ghcr.io/franeksoftsf/wsodeployer-nginx:0.25.3` - the server scripts of the package pull them, nothing to build |

The running server reports its version at `/api/health`.

## Documentation

| Document | About |
|---|---|
| [Installation tutorial](docs/tutorial.md) | **from zero to the first deployed device**: requirements, server, setup checklist of the console, Workspace ONE, Cloud Connector, profile, image, boot media, first VM (also as PDF in [docs/pdf](docs/pdf)) |
| [Server setup](docs/server-setup.md) | **start here**: requirements (minimum / recommended), ports, step by step install on Linux or Windows (Docker Desktop), TLS certificate (self-signed or PFX), keys, folders and volumes, backup, first sign-in as `admin` |
| [Installation](docs/installation.md) | step by step: server, admin workstation, content, domain agent, boot media, first VM |
| [Server and web console](docs/server.md) | server scripts, TLS, console sign-in (Workspace ONE Access / Entra ID), Workspace ONE UEM REST API |
| [Cloud Connector](docs/connector.md) | Windows service in the domain: Offline Domain Join, computer accounts |
| [Device enrollment](docs/enrollment.md) | media without deploy.pfx: join codes, approvals |
| [Device identity](docs/identity-design.md) | AD, Hybrid, Entra ID, workgroup - lab preparation |
| [Windows images](docs/images.md) | LAN copy and monthly servicing of the Windows image |
| [Technician app](docs/technician.md) | ADK / WinPE / OSD check and media builder for technicians |
| [OpenVPN before logon](docs/prelogon-vpn.md) | lab / sites without Workspace ONE Tunnel |
| [Windows feature upgrade](docs/windows-feature-upgrade.md) | in-place upgrade script for Workspace ONE |

Admin guides as PDF (English) - web console, technician app, Cloud Connector, with screenshots: [docs/pdf](docs/pdf).

Every document also exists in Polish under [docs/pl](docs/pl). Names of domains, accounts and servers in the
documentation are examples.

## Requirements in short

Details, minimum and recommended sizes: [server setup](docs/server-setup.md).

- Server: Linux with Docker Engine, or Windows 10/11 with Docker Desktop (Linux containers); 2-4 vCPU, 4-8 GB RAM,
  40-100 GB disk plus about 6 GB per Windows image and language kept in the LAN.
- Admin workstation: Windows 10/11 or Server, PowerShell 5.1, Windows ADK + WinPE add-on (installed by the script).
- Domain: a domain-joined Windows server for the connector (Offline Domain Join).
- Workspace ONE UEM: Device Services host, Group ID, staging account; optional REST API OAuth client.

## Author

Szymon Frankiewicz - [digitalworkspace.pl](https://digitalworkspace.pl)

License: MIT (see [LICENSE](LICENSE)).
