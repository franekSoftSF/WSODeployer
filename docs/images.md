# Windows images: LAN copies and serviced images

## Why
OSDCloud installs the Windows ESD of Microsoft's catalog. Microsoft refreshes those ESDs only a few times a year: in
October 2026 the newest 25H2 ESD is still build 26200.8653 of June, so a fresh device first spends a long time in OOBE
("Getting the newest updates"). WSODeployer keeps two kinds of images on the server:

| Kind | Made by | Content |
|---|---|---|
| **esd** (LAN copy, v0.7) | the server, downloaded once from Microsoft | the catalog ESD as it is |
| **serviced** (v0.17) | `ServiceImage` on the admin workstation | ESD + the newest cumulative update, only the editions the profiles use |

A device takes the newest **serviced** image of its OS name, language, activation and edition; without one, the LAN
copy of the ESD (profile image source Auto / LAN) or Microsoft.

## Import Windows 11 to the server
1. **Workstation, once**: unpack `WSODeployer.Technician.zip` (console → Downloads), open PowerShell **as administrator**
   in that folder and run `.\client\Install-WsoWorkstation.ps1 -ServerUri https://wso.corp.example.com/`. It asks for the
   admin API key (on the server: `secrets/admin.key`). Open a new PowerShell window afterwards.
2. **Profile**: Windows version, language, activation and edition, image source **Auto** or **LAN**.
3. **Import**: `.\client\WSODeployer.ps1 -Action ServerImages`. The server downloads the image of every such profile from
   Microsoft; the console page **Images** shows the progress. Without this step the first device with the source Auto
   installs from Microsoft and the server fetches the image for the next ones.

Another version or language (e.g. 25H2 → 26H2): change it in the profile and repeat step 3, then `ServiceImage`.

**All of this with a menu**: `.\client\Update-WsoImages.ps1` (modes List, Download, Update, Import), or tab 3 of the
[technician app](technician.md).

### Import an own ISO, WIM or ESD
`.\client\Update-WsoImages.ps1 -Mode Import -ImageFile D:\iso\windows11.iso` (elevated Windows PowerShell 5.1). The script
reads version, language and editions from the file, exports the editions of the matching profiles and uploads them as a
WIM. Conditions:
- a profile with the image source Auto / LAN uses the same version, language, activation and edition;
- activation: an image with Enterprise counts as Volume, otherwise Retail (`-OSActivation` changes it);
- the build is not older than the serviced image on the server: devices take the image uploaded last (`-Force` overrides).

The next `ServiceImage` starts from the Microsoft ESD again, not from the imported image: own changes in a WIM are not
carried over.

**Disk space**: the server (0.25.3 and later) refuses an image that would leave less than 2 GB free. Needed: about 6 GB per ESD and 7 GB per serviced image and language. Delete old images on the Images page first.
A language that has a serviced image does not need its ESD on the server to install devices.

## ServiceImage - once a month
On the admin workstation (Install-WsoWorkstation.ps1 done, elevated PowerShell, about 25 GB free):
```powershell
.\client\WSODeployer.ps1 -Action ServiceImage                       # every profile OS of the server
.\client\WSODeployer.ps1 -Action ServiceImage -OSName 'Windows 11 25H2 x64' -Force
```
For every OS / language / activation of the server's profiles (image source Auto / LAN) with the editions they use:
1. **Microsoft Update Catalog**: the newest released cumulative update ("YYYY-MM Cumulative Update for Windows 11,
   version 25H2 for x64-based Systems (KB…) (build)") - no Preview, no Dynamic updates. Its .msu files (24H2 / 25H2: with
   the checkpoint update) are downloaded once, checked against the SHA-1 in their names and the Microsoft signature.
2. When the server already has that serviced image (same name = OS, language, activation, build, KB, all editions):
   nothing to do (`-Force` builds it again).
3. Base ESD: the server's LAN copy (fast), else Microsoft - cached in `%ProgramData%\WSODeployer\Servicing` (`-OutDir`).
4. DISM: the editions out of the ESD into a WIM, the update into each one, component cleanup, compact export
   (`W11-25H2-x64-pl-pl-Volume-26200.9457-KB5129195.wim`).
5. Upload to the server (admin key, streamed, SHA-256 compared) - the console page **Images** shows it with the badge
   *serviced*, build, KB, editions and its age (red after 35 days: the next monthly update is out).

Run it the day after Patch Tuesday (second Tuesday of the month), e.g. as a scheduled task of the admin account.
Old serviced images can be deleted on the Images page; devices always take the newest one.

## Checks
- Console **Images** → table *Profiles and their LAN copy*: each profile shows the serviced build it gets.
- Device log: `Serviced Windows image from the server: … (build …, KB…)`; `winver` after the installation.
