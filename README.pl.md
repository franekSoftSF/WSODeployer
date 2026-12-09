# WSODeployer

Instalacja systemu z chmury dla urządzeń **Omnissa Workspace ONE UEM** - komputerów stacjonarnych, laptopów poza siecią
firmy i maszyn wirtualnych. W duchu PSD / MDT, oparta na **OSD / OSDCloud**: urządzenie startuje z nośnika WSODeployer,
dostaje tożsamość z serwera (nazwa z numeru inwentarzowego, ta sama nazwa i konto komputera w AD przy każdej
reinstalacji), dołącza do Active Directory (Offline Domain Join) albo Entra ID, albo zostaje w grupie roboczej, i
rejestruje się w Workspace ONE.

**Projekt społecznościowy, wersja laboratoryjna** - to nie jest produkt Omnissa. Przetestowane od początku do końca na
VM: Entra ID z pakietem bulk i Entra ID w OOBE. Active Directory: dołączenie do domeny działa, rejestracja w Workspace
ONE jest jeszcze testowana. Hybrid join (AD + Entra) jest zaimplementowany, ale jeszcze nietestowany.

English: [README.md](README.md)

W tym repozytorium jest **dokumentacja, paczka administratora i obrazy serwera**. Kod źródłowy jest w prywatnym
repozytorium.

## Co robi

- **Jeden nośnik dla każdego urządzenia** - USB albo ISO, ten sam dla komputerów, laptopów i VM. Technik wpisuje numer
  inwentarzowy; serwer podaje nazwę, domenę, edycję i język Windows, ustawienia Workspace ONE. Urządzenie
  poza siecią firmy potrzebuje tylko internetu.
- **Ta sama tożsamość przy reinstalacji** - komputer zachowuje nazwę, konto komputera w AD i rekord w Workspace ONE.
- **Dołączenie do domeny bez widoczności kontrolera** - Cloud Connector w domenie przygotowuje blob Offline Domain Join,
  serwer trzyma go zaszyfrowany, urządzenie używa go w instalatorze Windows. Także Entra ID (pakiet bulk albo OOBE) i grupa
  robocza.
- **Rejestracja w Workspace ONE** - Intelligent Hub instalowany i rejestrowany kontem stagingowym; konsola pobiera aktualny
  Hub od Omnissa i pokazuje, czy jest nowszy.
- **Obrazy Windows w LAN** - ESD Windows 11 pobierane przez serwer, comiesięczne aktualizacje nakładane w aplikacji
  technika albo import własnego ISO / WIM; urządzenia biorą obraz z serwera zamiast z internetu.
- **Konsola WWW** - urządzenia i ich instalacje na żywo, zatwierdzanie nowych urządzeń (kody dołączenia), profile
  instalacji, środowiska Workspace ONE UEM i import urządzeń, użytkownicy i role, dziennik audytu. Logowanie przez
  Workspace ONE Access (SAML) albo Entra ID (OIDC), po angielsku i po polsku.
- **Aplikacja technika** (Windows) - sprawdza ADK / WinPE / OSD, buduje nośnik, aktualizuje i importuje obrazy Windows,
  zapisuje logi dla wsparcia.

## Do pobrania

| Co | Gdzie |
|---|---|
| Serwer `WSODeployer-server-0.25.3.zip` | [Releases](../../releases) - `docker-compose.yml`, `.env.example`, `run-linux.sh` / `run-windows.ps1` (klucze, certyfikat TLS, hasło admina), przykładowa treść, MSI konektora i aplikacja technika |
| Paczka administratora `WSODeployer-0.25.3.zip` | [Releases](../../releases) - serwer jak wyżej oraz skrypty stanowiska administratora, agenta domenowego i nośnika, silnik urządzenia |
| `docker-compose.yml`, `env.example` | [Releases](../../releases) - te same dwa pliki osobno |
| Obrazy serwera | `docker pull ghcr.io/franeksoftsf/wsodeployer-api:0.25.3` i `ghcr.io/franeksoftsf/wsodeployer-nginx:0.25.3` - pobierają je skrypty serwera z paczki, nic nie budujesz |

Uruchomiony serwer podaje swoją wersję pod `/api/health`.

## Dokumentacja

| Dokument | O czym |
|---|---|
| [Samouczek instalacji](docs/pl/tutorial.md) | **od zera do pierwszego zainstalowanego urządzenia**: wymagania, serwer, lista kroków w konsoli, Workspace ONE, Cloud Connector, profil, obraz, nośnik, pierwsza VM (także jako PDF w [docs/pdf](docs/pdf)) |
| [Instalacja serwera](docs/pl/server-setup.md) | **zacznij tutaj**: wymagania (minimalne / zalecane), porty, instalacja krok po kroku na Linuksie albo Windows (Docker Desktop), certyfikat TLS (samopodpisany albo PFX), klucze, foldery i wolumeny, kopia, pierwsze logowanie jako `admin` |
| [Instalacja](docs/pl/installation.md) | krok po kroku: serwer, stanowisko administratora, treść, agent domenowy, nośnik, pierwsza VM |
| [Serwer i konsola WWW](docs/server.md) (EN) | skrypty serwera, TLS, logowanie do konsoli (Workspace ONE Access / Entra ID), REST API Workspace ONE UEM |
| [Cloud Connector](docs/pl/connector.md) | usługa Windows w domenie: Offline Domain Join, konta komputerów |
| [Rejestracja urządzeń](docs/pl/enrollment.md) | nośnik bez deploy.pfx: kody dołączenia, zatwierdzanie |
| [Tożsamość urządzenia](docs/pl/identity-design.md) | AD, Hybrid, Entra ID, grupa robocza - przygotowanie labu |
| [Obrazy Windows](docs/pl/images.md) | kopia w LAN i comiesięczna aktualizacja obrazu |
| [Aplikacja technika](docs/pl/technician.md) | sprawdzenie ADK / WinPE / OSD i budowa nośnika przez techników |
| [OpenVPN przed logowaniem](docs/pl/prelogon-vpn.md) | lab / lokalizacje bez Workspace ONE Tunnel |
| [Aktualizacja wersji Windows](docs/pl/windows-feature-upgrade.md) | skrypt aktualizacji w miejscu dla Workspace ONE |

Przewodniki administratora w PDF (po angielsku) - konsola WWW, aplikacja technika, Cloud Connector, ze zrzutami ekranu:
[docs/pdf](docs/pdf).

Nazwy domen, kont i serwerów w dokumentacji są przykładowe.

## Wymagania w skrócie

Szczegóły, rozmiary minimalne i zalecane: [instalacja serwera](docs/pl/server-setup.md).

- Serwer: Linux z Docker Engine albo Windows 10/11 z Docker Desktop (kontenery Linux); 2-4 vCPU, 4-8 GB RAM,
  40-100 GB dysku plus ok. 6 GB na każdy obraz i język Windows trzymany w LAN.
- Stanowisko administratora: Windows 10/11 albo Server, PowerShell 5.1, Windows ADK + dodatek WinPE (instaluje je skrypt).
- Domena: serwer Windows w domenie dla konektora (Offline Domain Join).
- Workspace ONE UEM: adres Device Services, Group ID, konto staging; opcjonalnie klient OAuth REST API.

## Autor

Szymon Frankiewicz - [digitalworkspace.pl](https://digitalworkspace.pl)

Licencja: MIT (zobacz [LICENSE](LICENSE)).
