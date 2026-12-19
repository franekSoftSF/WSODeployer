# WSODeployer – installation tutorial: from zero to the first deployed device

Polski: [pl/tutorial.md](pl/tutorial.md) · PDF (with screenshots): [pdf/](pdf/) – *WSODeployer-Installation-Tutorial*

This tutorial goes through the whole installation once, in order: requirements, server, first sign-in, the setup
checklist of the web console, Workspace ONE, Cloud Connector, profile, Windows image, join code, boot media and the
first virtual machine. The reference documents go deeper: [server-setup.md](server-setup.md) (server, keys, backup),
[connector.md](connector.md), [technician.md](technician.md), [enrollment.md](enrollment.md), [images.md](images.md).

Names of domains, servers, accounts and addresses (corp.example.com, wso.corp.example.com, ds1234.awmdm.com) are examples.

## 1. What you will build

| Part | Where it runs | What it does |
|---|---|---|
| Server | Linux with Docker, or Windows 10/11 with Docker Desktop | API and web console (nginx, TLS), PostgreSQL; keeps devices, profiles, encrypted secrets, the Intelligent Hub and Windows images |
| Web console | a browser, `https://wso.corp.example.com/console` | everything you configure: profiles, Workspace ONE, join codes, approvals, users |
| Cloud Connector | a Windows server that is a domain member | only for AD / hybrid devices: computer accounts and Offline Domain Join blobs; connects outbound to the server |
| Technician app | a Windows 10/11 PC | installs Windows ADK, WinPE and the OSD module, builds the boot media (ISO / USB), imports and updates Windows images |
| Boot media | the device (USB or ISO) | WinPE with the WSODeployer wizard: asks the server, installs Windows with OSDCloud, joins and enrolls |

Order: requirements (2) → server (3) → console setup (4) → boot media (5) → first VM (6) → check (7).

## 2. Requirements

### Server

| | Minimum (lab, up to ~50 devices) | Recommended (production) |
|---|---|---|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 4 GB | 8 GB |
| Disk | 40 GB | 100 GB + about 6 GB per Windows image and language kept in the LAN |
| OS | Ubuntu 22.04 / 24.04, Debian 12, RHEL 9 with Docker Engine 24+ and the compose plugin; or Windows 10/11 Pro / Enterprise with Docker Desktop (WSL 2, Linux containers) | a Linux VM with Ubuntu 24.04 LTS |

Docker Desktop is not supported on Windows Server – use a Linux VM there. Linux also needs `curl` (`perl` only for
`--domain`); run the script as root or as a member of the `docker` group. On Windows run it in PowerShell as
administrator, with Docker Desktop started.

### Network, DNS and certificate

| What | Details |
|---|---|
| DNS name of the server | e.g. `wso.corp.example.com`, resolvable by the devices (also in WinPE), browsers, the technician PC and the Cloud Connector. Create the record first. |
| Inbound 443/tcp | devices, admin / technician PCs, Cloud Connector, browsers → server. The script offers another port when 443 is taken. |
| Inbound 80/tcp | optional, only redirects to HTTPS |
| Outbound 443 from the server | `ghcr.io` and Docker Hub (images), `packages.omnissa.com` (Intelligent Hub), Microsoft download servers (Windows images); with the UEM REST API also `*.awmdm.com`, `*.uemauth.workspaceone.com` |
| Outbound 443 from the devices | the server; Microsoft (Windows, drivers, updates) unless the image comes from the LAN copy; the Workspace ONE device services server |
| TLS certificate | a PFX of your company CA or a public CA for the DNS name (recommended), **or** a self-signed certificate made by the script – then its `server.cer` must be trusted by the boot media, the technician PC and the Cloud Connector (the tools ask for it) |

### Active Directory (only for AD / hybrid devices)

- A Windows server that is a **domain member** for the Cloud Connector (x64; the service is self-contained, no .NET to
  install), with outbound HTTPS to the WSODeployer server.
- An **OU for the computers**, e.g. `OU=Workstations,DC=corp,DC=example,DC=com`.
- A **service account** for the connector: a domain user or a gMSA, with the rights to create and reset computer objects
  in that OU (the console gives you the delegation script).
- The devices must reach a domain controller at the first sign-in of a user (LAN, Workspace ONE Tunnel or a VPN before logon).
- For hybrid join: Entra Connect Sync and the service connection point (SCP) for hybrid join.

The devices never talk to Active Directory during the installation – the connector does the domain work.

### Workspace ONE UEM

- **Device services server** (host name, e.g. `ds1234.awmdm.com`; UEM: Groups & Settings > All Settings > System >
  Advanced > Site URLs).
- **Group ID** of the organization group the devices enroll into.
- A **staging account** (a UEM user with Device Staging). In the organization group: Device Staging enabled and for
  Windows *Single User Devices = Standard*.
- Optional: an **OAuth client** for the UEM REST API (device import, look-up by serial number, AssetNumber).
- Not needed when every profile enrolls through Microsoft Entra.

### Technician PC

- Windows 10 or 11 (x64) with local administrator rights, Windows PowerShell 5.1.
- Windows ADK + WinPE add-on + the OSD PowerShell module – the technician app installs all three.
- Internet access the first time, about 10 GB free disk; a USB drive only for USB media (it is erased).

### The first device

- A VM (VMware Workstation / ESXi, Hyper-V or Proxmox): UEFI with Secure Boot, vTPM 2.0, 4–8 GB RAM, a disk of 64 GB or
  more, a network with access to the server and the internet.
- On ESXi an E1000e NIC is the simplest; vmxnet3 works with the VMware drivers in the media (default on).

**Checklist before you start**: DNS record · TLS certificate (PFX) or the decision for a self-signed one · for AD:
connector server, OU, service account · for Workspace ONE: device services server, Group ID, staging account ·
technician PC with administrator rights · a VM for the first test.

## 3. Install the server

Download `WSODeployer-server-X.Y.Z.zip` from the **Releases** of `franekSoftSF/WSODeployer` and check its `.sha256`.
The images are pulled from `ghcr.io/franeksoftsf` – nothing is built.

Linux:
```bash
unzip WSODeployer-server-X.Y.Z.zip -d /tmp/wso
sudo mkdir -p /opt/wsodeployer && sudo cp -r /tmp/wso/WSODeployer-server-X.Y.Z/. /opt/wsodeployer/
cd /opt/wsodeployer
sudo ./server/scripts/run-linux.sh --host=wso.corp.example.com
```

Windows (PowerShell as administrator, Docker Desktop running):
```powershell
Expand-Archive .\WSODeployer-server-X.Y.Z.zip $env:TEMP\wso -Force
New-Item -ItemType Directory C:\WSODeployer -Force | Out-Null
Copy-Item $env:TEMP\wso\WSODeployer-server-X.Y.Z\* C:\WSODeployer -Recurse -Force
cd C:\WSODeployer
Get-ChildItem -Recurse .\server\scripts | Unblock-File
.\server\scripts\run-windows.ps1 -PublicHost wso.corp.example.com
```

The script asks:
1. **Server address** (`--host` / `-PublicHost`) – the DNS name from section 2.
2. **Ports** – 443 and 80 when free, otherwise the next free ones.
3. **Deployment certificate** `deploy.cer` – press **Enter** (the older way; join codes replace it).
4. **TLS certificate** – the path to the PFX (then its password), or **Enter** for a self-signed one.
5. A summary – confirm; the images are pulled and the server starts.

Optional for AD: `--domain=corp.example.com --ou="OU=Workstations,DC=corp,DC=example,DC=com"` (`-Domain` / `-DefaultOU`).
Answers are kept in `server/.env`; running the script again asks nothing and never overwrites keys or passwords.

At the end the script prints the console address and **the user `admin` with its password** (also in
`server/secrets/local-admin.txt`). This local administrator always exists.

> **Back up the keys**: `server/data/ca`, the Docker volume `keys`, `server/.env` and `server/secrets` are the keys of
> the encrypted secrets. Run `run-linux.sh backup` / `run-windows.ps1 -Action backup` after the setup and copy the
> result off the host ([server-setup.md](server-setup.md), section 7).

> **More in [server-setup.md](server-setup.md)**:
> - **without questions**: copy `answers.env.example` to `answers.env`, fill it in and run the script with
>   `--unattended` / `-NonInteractive` (section 3);
> - **TLS from your CA**: a PFX, or certificate, key and chain as PEM files - the chain is checked and joined; a company CA
>   for the server's outbound calls (proxy with TLS inspection) is trusted the same way (section 4);
> - **Downloads page**: the connector MSI and the technician app come with the server image; `fetch-downloads` takes them
>   from a release on demand (section 9);
> - **update**: `upgrade --check` says what would happen, `upgrade` makes a backup first, then updates (section 10).

## 4. Configure the server in the web console

### 4.1 First sign-in
1. Open `https://wso.corp.example.com/console` (with a self-signed certificate trust `server.cer` on your PC).
2. Sign in with **admin** and the password from the script.
3. A banner says the setup is not finished: open **Configuration → Setup**.

### 4.2 The setup checklist
It reads the state of the server every time and links every step to its page (**Configure** / **Open**). Which steps
are required follows your profiles (domain only for AD / hybrid, packages only for Entra bulk or Drop Ship). The next
sections follow its order. *Console sign-in* (Workspace ONE Access / Entra ID, page **Sign-in**, roles on **Users**) can
wait until the rest works; *Encryption keys* are created by the server on its first start.

### 4.3 Workspace ONE enrollment
1. **Configuration → Workspace ONE**, tab **Hub and staging account**; **Edit** on the *Default* environment.
2. **Device services server** (host name only), **Group ID**, **Ownership**; **Save**.
3. **Staging account**: **User name**, **Password**, **Encrypt and save** (stored encrypted only).
4. **Intelligent Hub** card: **Download the current Hub from Omnissa** (about 300 MB, in the background) or
   **Or upload a Hub**. The card turns **Ready**.

### 4.4 Cloud Connector (AD and hybrid only)
1. **Configuration → Cloud Connectors → Connector configurator**: service account (domain user or gMSA), domain, OUs.
   It gives you the registration code, the delegation script and the install command.
2. On the domain server: the MSI from **Downloads**, the delegation script as a domain administrator, then the MSI with
   the registration code.
3. **Cloud Connectors**: the connector is *online* and its OU rights report is green.

Details: [connector.md](connector.md) and the PDF *Cloud Connector installation guide*.

### 4.5 Deployment profile
1. **Configuration → Profiles → New profile**.
2. A scenario: **Active Directory**, **Hybrid (AD + Entra)**, **Microsoft Entra - user in OOBE**, **Microsoft Entra -
   bulk package** or **Workgroup**. It shows what the server still lacks, each with a **set up** link.
3. Answer the guided questions (Windows version, edition, language, applications, region) and save. The first profile
   becomes the default.

### 4.6 Windows image in the LAN (optional)
Without it every device downloads Windows from Microsoft (5–6 GB). With it the devices take it from the server: start
the download on the page **Images** or in the technician app (tab *Windows images*, **Download from Microsoft**). About
6 GB per image and language; once a month **Update images** adds the newest cumulative update. See [images.md](images.md).

### 4.7 Join code
1. **Configuration → Join codes → New token or pairing code**.
2. **Type** *Token for boot media*, a **Name** (e.g. *First test*), **Valid for (hours)** e.g. 168; **Create**.
3. Copy the value `WSOD1.…` – it is shown once. Keep it like a password.

Alternative: universal media with only the server address, and short-lived pairing codes typed in WinPE
([enrollment.md](enrollment.md)). Check the checklist again: every required step **Done**; *Boot media* stays
*On the technician PC*.

## 5. Build the boot media

1. On the technician PC: console → **Downloads → Technician tools**: download `WSODeployer.Technician.zip` and run the
   one-line **Unpack and unblock (PowerShell)** command of the same card (it unpacks to `C:\Temp\WSODeployer.Technician`
   and starts the app; confirm UAC).
2. Tab **1. Workstation**: **Install / repair** (ADK, WinPE add-on, OSD module – about 2 GB, once). All rows **OK**.
3. Tab **2. Boot media**: paste the join code into **Join code from the console (page Join codes)**. With a self-signed
   or internal certificate: **Get it from the server** and confirm its SHA-1 with the server administrator.
4. Options: **VMware drivers + VMware Tools** for VMware, **VirtIO drivers for Proxmox / KVM** for Proxmox. Choose the
   **ISO file**, **Build the media**. The first build takes several minutes.

Details: [technician.md](technician.md) and the PDF *Technician app guide*.

## 6. Deploy the first virtual machine

1. Create the VM (section 2) and attach the ISO.
2. Optional, to skip the approval: its serial number (`Get-CimInstance Win32_BIOS`) or MAC with its inventory number in
   `assets.csv`, imported on the page **Devices**, or the import from UEM.
3. Boot from the ISO. The WinPE wizard checks the network and the server and waits for the approval.
4. Console → **Approvals**: give the **inventory number** (the name is made from it), the profile and the group;
   **Approve**.
5. The wizard shows a summary – **Install**. Then everything runs by itself: disk erased, Windows installed, for AD the
   computer account and the Offline Domain Join blob from the connector, domain join in Windows Setup, Intelligent Hub
   enrollment, restart to the sign-in screen.
6. Follow it in **Deployments**; AD / hybrid devices also pass the **Domain join queue**.

Everything that can fail (identity, approval, domain join blob, staging account) is checked in WinPE **before** the disk
is erased – fix the cause in the console and restart the VM.

## 7. Check the result and what next

- **Deployments**: *Succeeded*; the device page shows every step.
- The VM: name from the inventory number, signed in with a domain (or Entra) account; the computer object is in the OU.
- Workspace ONE UEM: enrolled in the organization group of the Group ID, assigned to the user (not to the staging
  account); with the REST API its AssetNumber is the inventory number.
- Re-install test: boot from the ISO again – the VM keeps its name, AD object and UEM record.

| Symptom | Where to look |
|---|---|
| WinPE cannot reach the server | DNS name, port, firewall; certificate not trusted (build the media with the server's certificate) |
| Device waits in WinPE | **Approvals**; the join code revoked, expired or used up (**Join codes**) |
| Domain join stays queued | **Cloud Connectors**: connector offline or no rights in the OU |
| Device not enrolled in UEM | **Workspace ONE**: staging account saved, Hub **Ready**; Device Staging and *Single User Devices = Standard* |
| Deployment failed | the deployment page; the device log in `C:\ProgramData\WSODeployer\`; technician app: **Save logs for analysis** |

Next: console sign-in with Workspace ONE Access or Entra ID and roles for your team, device groups, more profiles, the
UEM REST API and **Groups from UEM**, a backup schedule, boot media for the technicians.
