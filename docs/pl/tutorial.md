# WSODeployer – samouczek instalacji: od zera do pierwszego zainstalowanego urządzenia

English: [../tutorial.md](../tutorial.md) · PDF ze zrzutami ekranu (po angielsku): [../pdf/](../pdf/) – *WSODeployer-Installation-Tutorial*

Samouczek przechodzi przez całą instalację raz, po kolei: wymagania, serwer, pierwsze logowanie, lista kroków
konfiguracji w konsoli WWW, Workspace ONE, Cloud Connector, profil, obraz Windows, kod dołączenia, nośnik startowy i
pierwsza maszyna wirtualna. Dokumenty szczegółowe: [server-setup.md](server-setup.md) (serwer, klucze, kopia),
[connector.md](connector.md), [technician.md](technician.md), [enrollment.md](enrollment.md), [images.md](images.md).

Nazwy domen, serwerów, kont i adresów (corp.example.com, wso.corp.example.com, ds1234.awmdm.com) są przykładowe.
Nazwy stron i przycisków konsoli podano po angielsku, tak jak w interfejsie w języku angielskim.

## 1. Co zbudujesz

| Element | Gdzie działa | Co robi |
|---|---|---|
| Serwer | Linux z Dockerem albo Windows 10/11 z Docker Desktop | API i konsola WWW (nginx, TLS), PostgreSQL; trzyma urządzenia, profile, zaszyfrowane sekrety, Intelligent Hub i obrazy Windows |
| Konsola WWW | przeglądarka, `https://wso.corp.example.com/console` | cała konfiguracja: profile, Workspace ONE, kody dołączenia, zatwierdzanie, użytkownicy |
| Cloud Connector | serwer Windows należący do domeny | tylko dla urządzeń AD / hybrid: konta komputerów i bloby Offline Domain Join; łączy się do serwera wychodząco |
| Aplikacja technika | komputer z Windows 10/11 | instaluje Windows ADK, WinPE i moduł OSD, buduje nośnik (ISO / USB), importuje i aktualizuje obrazy Windows |
| Nośnik startowy | urządzenie (USB albo ISO) | WinPE z kreatorem WSODeployer: pyta serwer, instaluje Windows przez OSDCloud, dołącza do domeny i rejestruje |

Kolejność: wymagania (2) → serwer (3) → konfiguracja w konsoli (4) → nośnik (5) → pierwsza VM (6) → sprawdzenie (7).

## 2. Wymagania

### Serwer

| | Minimum (lab, do ~50 urządzeń) | Zalecane (produkcja) |
|---|---|---|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 4 GB | 8 GB |
| Dysk | 40 GB | 100 GB + ok. 6 GB na każdy obraz Windows i język trzymany w LAN |
| System | Ubuntu 22.04 / 24.04, Debian 12, RHEL 9 z Docker Engine 24+ i wtyczką compose; albo Windows 10/11 Pro / Enterprise z Docker Desktop (WSL 2, kontenery Linux) | VM z Linuksem, Ubuntu 24.04 LTS |

Docker Desktop nie działa na Windows Server – tam użyj VM z Linuksem. Linux potrzebuje też `curl` (`perl` tylko dla
`--domain`); skrypt uruchamiasz jako root albo członek grupy `docker`. Na Windows – w PowerShellu jako administrator, z
uruchomionym Docker Desktop.

### Sieć, DNS i certyfikat

| Co | Szczegóły |
|---|---|
| Nazwa DNS serwera | np. `wso.corp.example.com`, rozwiązywana przez urządzenia (także w WinPE), przeglądarki, komputer technika i Cloud Connector. Utwórz rekord przed instalacją. |
| Przychodzący 443/tcp | urządzenia, komputery admina / technika, Cloud Connector, przeglądarki → serwer. Gdy 443 jest zajęty, skrypt proponuje inny port. |
| Przychodzący 80/tcp | opcjonalnie, tylko przekierowanie na HTTPS |
| Wychodzący 443 z serwera | `ghcr.io` i Docker Hub (obrazy), `packages.omnissa.com` (Intelligent Hub), serwery pobierania Microsoft (obrazy Windows); z REST API UEM także `*.awmdm.com`, `*.uemauth.workspaceone.com` |
| Wychodzący 443 z urządzeń | serwer; Microsoft (Windows, sterowniki, aktualizacje), chyba że obraz pochodzi z kopii w LAN; serwer device services Workspace ONE |
| Certyfikat TLS | PFX z firmowego CA albo publicznego CA dla nazwy DNS (zalecane), **albo** certyfikat samopodpisany ze skryptu – wtedy jego `server.cer` muszą zaufać nośnik, komputer technika i Cloud Connector (narzędzia o niego pytają) |

### Active Directory (tylko dla urządzeń AD / hybrid)

- Serwer Windows **należący do domeny** dla Cloud Connectora (x64; usługa jest samowystarczalna, bez instalacji .NET), z
  wychodzącym HTTPS do serwera WSODeployer.
- **OU na komputery**, np. `OU=Workstations,DC=corp,DC=example,DC=com`.
- **Konto usługi** konektora: użytkownik domenowy albo gMSA, z prawem tworzenia i resetowania obiektów komputerów w tym
  OU (konsola daje skrypt delegacji).
- Urządzenia muszą widzieć kontroler domeny przy pierwszym logowaniu użytkownika (LAN, Workspace ONE Tunnel albo VPN
  przed logowaniem).
- Dla hybrid join: Entra Connect Sync i punkt SCP dla hybrid join.

Urządzenia w czasie instalacji nie łączą się z Active Directory – pracę w domenie wykonuje konektor.

### Workspace ONE UEM

- **Serwer device services** (nazwa hosta, np. `ds1234.awmdm.com`; UEM: Groups & Settings > All Settings > System >
  Advanced > Site URLs).
- **Group ID** grupy organizacyjnej, do której rejestrują się urządzenia.
- **Konto stagingowe** (użytkownik UEM z Device Staging). W grupie organizacyjnej: Device Staging włączony, a dla
  Windows *Single User Devices = Standard*.
- Opcjonalnie: **klient OAuth** dla REST API UEM (import urządzeń, wyszukiwanie po numerze seryjnym, AssetNumber).
- Niepotrzebne, gdy każdy profil rejestruje urządzenia przez Microsoft Entra.

### Komputer technika

- Windows 10 albo 11 (x64) z uprawnieniami lokalnego administratora, Windows PowerShell 5.1.
- Windows ADK + dodatek WinPE + moduł PowerShell OSD – wszystkie trzy instaluje aplikacja technika.
- Dostęp do internetu za pierwszym razem, ok. 10 GB wolnego miejsca; pendrive tylko dla nośnika USB (zostanie wyczyszczony).

### Pierwsze urządzenie

- VM (VMware Workstation / ESXi, Hyper-V albo Proxmox): UEFI z Secure Boot, vTPM 2.0, 4–8 GB RAM, dysk 64 GB lub
  większy, sieć z dostępem do serwera i internetu.
- Na ESXi najprościej karta E1000e; vmxnet3 działa ze sterownikami VMware w nośniku (domyślnie włączone).

**Lista przed startem**: rekord DNS · certyfikat TLS (PFX) albo decyzja o samopodpisanym · dla AD: serwer konektora, OU,
konto usługi · dla Workspace ONE: serwer device services, Group ID, konto stagingowe · komputer technika z prawami
administratora · VM do pierwszego testu.

## 3. Instalacja serwera

Pobierz `WSODeployer-server-X.Y.Z.zip` z **Releases** repozytorium `franekSoftSF/WSODeployer` i sprawdź jego `.sha256`.
Obrazy są pobierane z `ghcr.io/franeksoftsf` – nic nie budujesz.

Linux:
```bash
unzip WSODeployer-server-X.Y.Z.zip -d /tmp/wso
sudo mkdir -p /opt/wsodeployer && sudo cp -r /tmp/wso/WSODeployer-server-X.Y.Z/. /opt/wsodeployer/
cd /opt/wsodeployer
sudo ./server/scripts/run-linux.sh --host=wso.corp.example.com
```

Windows (PowerShell jako administrator, Docker Desktop uruchomiony):
```powershell
Expand-Archive .\WSODeployer-server-X.Y.Z.zip $env:TEMP\wso -Force
New-Item -ItemType Directory C:\WSODeployer -Force | Out-Null
Copy-Item $env:TEMP\wso\WSODeployer-server-X.Y.Z\* C:\WSODeployer -Recurse -Force
cd C:\WSODeployer
Get-ChildItem -Recurse .\server\scripts | Unblock-File
.\server\scripts\run-windows.ps1 -PublicHost wso.corp.example.com
```

Skrypt pyta o:
1. **Adres serwera** (`--host` / `-PublicHost`) – nazwę DNS z rozdziału 2.
2. **Porty** – 443 i 80, gdy są wolne, inaczej następne wolne.
3. **Certyfikat wdrożeniowy** `deploy.cer` – naciśnij **Enter** (starszy sposób; zastępują go kody dołączenia).
4. **Certyfikat TLS** – ścieżkę do PFX (potem hasło) albo **Enter** dla samopodpisanego.
5. Podsumowanie – potwierdź; obrazy zostaną pobrane, serwer wystartuje.

Opcjonalnie dla AD: `--domain=corp.example.com --ou="OU=Workstations,DC=corp,DC=example,DC=com"` (`-Domain` / `-DefaultOU`).
Odpowiedzi trafiają do `server/.env`; ponowne uruchomienie skryptu o nic nie pyta i nie nadpisuje kluczy ani haseł.

Na końcu skrypt wypisuje adres konsoli oraz **użytkownika `admin` z hasłem** (także w `server/secrets/local-admin.txt`).
Ten lokalny administrator istnieje zawsze.

> **Kopia kluczy**: `server/data/ca`, wolumen Dockera `keys`, `server/.env` i `server/secrets` to klucze zaszyfrowanych
> sekretów. Po konfiguracji uruchom `run-linux.sh backup` / `run-windows.ps1 -Action backup` i skopiuj wynik poza
> serwer ([server-setup.md](server-setup.md), rozdział 7).

> **Więcej w [server-setup.md](server-setup.md)**:
> - **bez pytań**: skopiuj `answers.env.example` do `answers.env`, uzupełnij i uruchom skrypt z `--unattended` /
>   `-NonInteractive` (rozdział 3);
> - **TLS z Twojego CA**: PFX albo certyfikat, klucz i łańcuch jako pliki PEM - łańcuch jest sprawdzany i łączony; firmowe
>   CA dla połączeń wychodzących serwera (proxy z inspekcją TLS) dodaje się tak samo (rozdział 4);
> - **strona Pobieranie**: MSI konektora i aplikacja technika są w obrazie serwera; `fetch-downloads` pobiera je z wydania
>   na żądanie (rozdział 9);
> - **aktualizacja**: `upgrade --check` mówi, co by zrobił, `upgrade` najpierw robi kopię zapasową, potem aktualizuje
>   (rozdział 10).

## 4. Konfiguracja serwera w konsoli WWW

### 4.1 Pierwsze logowanie
1. Otwórz `https://wso.corp.example.com/console` (przy certyfikacie samopodpisanym zaufaj `server.cer` na swoim komputerze).
2. Zaloguj się jako **admin** hasłem ze skryptu.
3. Baner mówi, że konfiguracja nie jest skończona: otwórz **Configuration → Setup**.

### 4.2 Lista kroków konfiguracji
Za każdym razem czyta stan serwera i prowadzi z każdego kroku do jego strony (**Configure** / **Open**). Które kroki
są wymagane, wynika z profili (domena tylko dla AD / hybrid, pakiety tylko dla Entra bulk albo Drop Ship). Kolejne
podrozdziały idą w jej kolejności. *Console sign-in* (Workspace ONE Access / Entra ID, strona **Sign-in**, role na
**Users**) może poczekać, aż reszta zadziała; *Encryption keys* serwer tworzy przy pierwszym starcie.

### 4.3 Rejestracja w Workspace ONE
1. **Configuration → Workspace ONE**, zakładka **Hub and staging account**; **Edit** przy środowisku *Default*.
2. **Device services server** (sama nazwa hosta), **Group ID**, **Ownership**; **Save**.
3. **Staging account**: **User name**, **Password**, **Encrypt and save** (zapisywane tylko zaszyfrowane).
4. Karta **Intelligent Hub**: **Download the current Hub from Omnissa** (ok. 300 MB, w tle) albo **Or upload a Hub**.
   Karta pokazuje **Ready**.

### 4.4 Cloud Connector (tylko AD i hybrid)
1. **Configuration → Cloud Connectors → Connector configurator**: konto usługi (użytkownik domenowy albo gMSA), domena,
   OU. Konfigurator daje kod rejestracyjny, skrypt delegacji i polecenie instalacji.
2. Na serwerze w domenie: MSI ze strony **Downloads**, skrypt delegacji jako administrator domeny, potem MSI z kodem
   rejestracyjnym.
3. **Cloud Connectors**: konektor jest *online*, a raport uprawnień w OU jest zielony.

Szczegóły: [connector.md](connector.md) i PDF *Cloud Connector installation guide*.

### 4.5 Profil instalacji
1. **Configuration → Profiles → New profile**.
2. Scenariusz: **Active Directory**, **Hybrid (AD + Entra)**, **Microsoft Entra - user in OOBE**, **Microsoft Entra -
   bulk package** albo **Workgroup**. Pokazuje, czego serwerowi jeszcze brakuje, każdy brak z linkiem **set up**.
3. Odpowiedz na pytania kreatora (wersja, edycja i język Windows, aplikacje, region) i zapisz. Pierwszy profil staje
   się domyślnym.

### 4.6 Obraz Windows w LAN (opcjonalnie)
Bez niego każde urządzenie pobiera Windows od Microsoftu (5–6 GB). Z nim urządzenia biorą obraz z serwera: uruchom
pobieranie na stronie **Images** albo w aplikacji technika (zakładka *Windows images*, **Download from Microsoft**). Ok.
6 GB na obraz i język; raz w miesiącu **Update images** dokłada najnowszą aktualizację zbiorczą. Zob. [images.md](images.md).

### 4.7 Kod dołączenia
1. **Configuration → Join codes → New token or pairing code**.
2. **Type** *Token for boot media*, **Name** (np. *Pierwszy test*), **Valid for (hours)** np. 168; **Create**.
3. Skopiuj wartość `WSOD1.…` – jest pokazywana raz. Chroń ją jak hasło.

Alternatywa: nośnik uniwersalny z samym adresem serwera i krótko ważne kody parowania wpisywane w WinPE
([enrollment.md](enrollment.md)). Sprawdź listę jeszcze raz: każdy wymagany krok **Done**; *Boot media* zostaje
*On the technician PC*.

## 5. Budowa nośnika startowego

1. Na komputerze technika: konsola → **Downloads → Technician tools**: pobierz `WSODeployer.Technician.zip` i uruchom
   jednolinijkowe polecenie **Unpack and unblock (PowerShell)** z tej samej karty (rozpakowuje do
   `C:\Temp\WSODeployer.Technician` i uruchamia aplikację; potwierdź UAC).
2. Zakładka **1. Workstation**: **Install / repair** (ADK, dodatek WinPE, moduł OSD – ok. 2 GB, raz). Wszystkie wiersze **OK**.
3. Zakładka **2. Boot media**: wklej kod dołączenia w **Join code from the console (page Join codes)**. Przy certyfikacie
   samopodpisanym albo firmowym: **Get it from the server** i potwierdź jego SHA-1 z administratorem serwera.
4. Opcje: **VMware drivers + VMware Tools** dla VMware, **VirtIO drivers for Proxmox / KVM** dla Proxmoxa. Wybierz
   **ISO file**, **Build the media**. Pierwsza budowa trwa kilka minut.

Szczegóły: [technician.md](technician.md) i PDF *Technician app guide*.

## 6. Instalacja pierwszej maszyny wirtualnej

1. Utwórz VM (rozdział 2) i podłącz ISO.
2. Opcjonalnie, żeby pominąć zatwierdzanie: numer seryjny (`Get-CimInstance Win32_BIOS`) albo MAC z numerem
   inwentarzowym w `assets.csv`, zaimportowanym na stronie **Devices**, albo import z UEM.
3. Uruchom VM z ISO. Kreator WinPE sprawdza sieć i serwer, po czym czeka na zatwierdzenie.
4. Konsola → **Approvals**: podaj **numer inwentarzowy** (z niego powstaje nazwa), profil i grupę; **Approve**.
5. Kreator pokazuje podsumowanie – **Install**. Dalej wszystko dzieje się samo: dysk wyczyszczony, Windows zainstalowany,
   dla AD konto komputera i blob Offline Domain Join z konektora, dołączenie do domeny w instalatorze Windows, rejestracja
   przez Intelligent Hub, restart do ekranu logowania.
6. Śledź instalację w **Deployments**; urządzenia AD / hybrid przechodzą też przez **Domain join queue**.

Wszystko, co może się nie udać (tożsamość, zatwierdzenie, blob dołączenia do domeny, konto stagingowe), jest sprawdzane w
WinPE **zanim** dysk zostanie wyczyszczony – usuń przyczynę w konsoli i uruchom VM ponownie.

## 7. Sprawdzenie wyniku i co dalej

- **Deployments**: *Succeeded*; strona urządzenia pokazuje każdy krok.
- VM: nazwa z numeru inwentarzowego, logowanie kontem domenowym (albo Entra); obiekt komputera jest w OU.
- Workspace ONE UEM: urządzenie w grupie organizacyjnej z Group ID, przypisane do użytkownika (nie do konta
  stagingowego); z REST API jego AssetNumber to numer inwentarzowy.
- Test reinstalacji: uruchom VM z ISO jeszcze raz – zachowa nazwę, obiekt w AD i rekord w UEM.

| Objaw | Gdzie szukać |
|---|---|
| WinPE nie łączy się z serwerem | nazwa DNS, port, zapora; niezaufany certyfikat (zbuduj nośnik z certyfikatem serwera) |
| Urządzenie czeka w WinPE | **Approvals**; kod dołączenia unieważniony, wygasły albo wykorzystany (**Join codes**) |
| Dołączenie do domeny czeka w kolejce | **Cloud Connectors**: konektor offline albo brak uprawnień w OU |
| Urządzenie nie zarejestrowane w UEM | **Workspace ONE**: konto stagingowe zapisane, Hub **Ready**; Device Staging i *Single User Devices = Standard* |
| Instalacja nieudana | strona instalacji; log urządzenia w `C:\ProgramData\WSODeployer\`; aplikacja technika: **Save logs for analysis** |

Dalej: logowanie do konsoli przez Workspace ONE Access albo Entra ID i role dla zespołu, grupy urządzeń, kolejne profile,
REST API UEM i **Groups from UEM**, harmonogram kopii, nośniki dla techników.
