# Serwer WSODeployer – instalacja z wydania

English: [../server-setup.md](../server-setup.md)

Ten przewodnik prowadzi od pustego hosta do pierwszego logowania w konsoli WWW. Resztę (stanowisko administratora, treść,
Cloud Connector, nośnik) opisuje [installation.md](installation.md).

## 1. Co pobrać

Wszystko jest w **Releases** publicznego repozytorium `franekSoftSF/WSODeployer`. `SHA256SUMS.txt` zawiera SHA-256
każdego pliku wydania (każdy ZIP ma też własny `.sha256`). Skrypty sprawdzają z nim każdy pobierany plik.

| Plik | Co to jest | Gdzie trafia |
|---|---|---|
| `WSODeployer-server-X.Y.Z.zip` | **Sam serwer**: `server\docker-compose.yml`, `server\.env.example`, `server\answers.env.example`, `server\scripts\` (`run-linux.sh`, `run-windows.ps1`, `tls-import.sh`), MSI konektora i aplikacja technika w `server\data\downloads`, przykładowa treść w `content\` | host z Dockerem |
| `WSODeployer-X.Y.Z.zip` | **Pełna paczka administratora**: serwer jak wyżej oraz skrypty stanowiska administratora (`client\`), agenta domenowego / konektora (`agent\`), silnik urządzenia (`engine\`) i rozszerzenie konsoli UEM | stanowisko administratora (i host z Dockerem, jeśli to ta sama maszyna) |
| `docker-compose.yml`, `env.example`, `answers.env.example`, `run-linux.sh`, `run-windows.ps1`, `tls-import.sh` | Pliki serwera osobno: do przejrzenia przed pobraniem czegokolwiek; to je podmienia `upgrade` | - |
| `downloads.json`, `WSODeployer.Technician.zip`, MSI konektora, `Grant-WsoConnectorRights.ps1` | Pliki strony konsoli **Pobieranie** osobno: to je pobiera `fetch-downloads` | - |
| `SHA256SUMS.txt` | Sumy kontrolne wszystkich plików powyżej | - |

Obrazy serwera pobierają skrypty, nic nie budujesz:
`ghcr.io/franeksoftsf/wsodeployer-api:X.Y.Z` i `ghcr.io/franeksoftsf/wsodeployer-nginx:X.Y.Z`, oraz `postgres:17-alpine`.

## 2. Wymagania

### Host

| | Minimum (lab, do ok. 50 urządzeń) | Zalecane (produkcja) |
|---|---|---|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 4 GB | 8 GB |
| Dysk na serwer | 40 GB | 100 GB + ok. 6 GB na każdy obraz i język Windows trzymany w LAN |
| System | Ubuntu 22.04/24.04, Debian 12, RHEL 9 (Docker Engine) albo Windows 10/11 Pro/Enterprise z Docker Desktop | maszyna wirtualna z Linuksem (Ubuntu 24.04 LTS) |

Rozmiary to szacunki do planowania, nie limity. Zmierzone na serwerze testowym: trzy kontenery bez obciążenia zajmują ok.
200 MB RAM (API ok. 125 MB, PostgreSQL ok. 50 MB, nginx ok. 25 MB). Obrazy zajmują ok. 0,9 GB. Większość dysku zajmują
kopie obrazów Windows w LAN (`data/os`) oraz pakiety i aplikacje, które wgrywasz.

### Oprogramowanie

**Linux** (`run-linux.sh`):
- Docker Engine 24 lub nowszy z wtyczką compose (`docker compose version` musi działać). Instalacja:
  https://docs.docker.com/engine/install/.
- `curl`, `sha256sum`. `perl` jest potrzebny tylko do `--domain`. `openssl` na hoście nie jest potrzebny: certyfikaty
  są odczytywane w kontenerze nginx.
- root albo użytkownik w grupie `docker`.

**Windows** (`run-windows.ps1`):
- **Docker Desktop** (https://www.docker.com/products/docker-desktop/) z backendem **WSL 2**. Musi być **uruchomiony** i
  ustawiony na **kontenery Linux** (ikona w zasobniku → *Switch to Linux containers…*, jeśli to proponuje).
- Windows 10/11 Pro albo Enterprise. Docker Desktop nie jest obsługiwany na Windows Server: tam użyj maszyny z Linuksem.
- PowerShell 5.1 lub 7, **uruchomiony jako administrator**. `curl.exe` jest częścią Windows.
- Jeśli ZIP pochodzi z internetu, najpierw odblokuj skrypty:
  `Get-ChildItem -Recurse .\server\scripts | Unblock-File`.

### Sieć

| Port | Kierunek | Po co |
|---|---|---|
| 443/tcp (albo Twój `WSO_HTTPS_PORT`) | urządzenia, stanowisko administratora, Cloud Connector, przeglądarki → serwer | API i konsola WWW (nginx, TLS) |
| 80/tcp (opcjonalnie) | → serwer | tylko przekierowanie na HTTPS |
| wychodzący 443 | serwer → `ghcr.io`, Docker Hub | obrazy (pierwsze uruchomienie i aktualizacje) |
| wychodzący 443 | serwer → `github.com`, `objects.githubusercontent.com` | pliki wydania dla `fetch-downloads` i `upgrade` |
| wychodzący 443 | serwer → `*.awmdm.com`, `*.uemauth.workspaceone.com` | tylko z REST API Workspace ONE UEM |

Urządzenia **nie** potrzebują dostępu do Active Directory. Pracę w domenie (Offline Domain Join, konta komputerów)
wykonuje **Cloud Connector**: usługa Windows na serwerze w domenie, która sama łączy się z serwerem WSODeployer.

## 3. Instalacja krok po kroku

### Linux
Serwer mieszka w jednym stałym folderze (`/opt/wsodeployer`, `C:\WSODeployer`); `upgrade` utrzymuje go aktualnym.
```bash
unzip WSODeployer-server-X.Y.Z.zip -d /tmp/wso
sudo mkdir -p /opt/wsodeployer && sudo cp -r /tmp/wso/WSODeployer-server-X.Y.Z/. /opt/wsodeployer/
cd /opt/wsodeployer
sudo bash server/scripts/run-linux.sh --host=wso.firma.pl
```
Wywołuj go przez `bash`: ZIP nie zachowuje prawa wykonywania skryptu.

### Windows (PowerShell jako administrator)
```powershell
Expand-Archive .\WSODeployer-server-X.Y.Z.zip $env:TEMP\wso -Force
New-Item -ItemType Directory C:\WSODeployer -Force | Out-Null
Copy-Item $env:TEMP\wso\WSODeployer-server-X.Y.Z\* C:\WSODeployer -Recurse -Force
cd C:\WSODeployer
Get-ChildItem -Recurse .\server\scripts | Unblock-File
.\server\scripts\run-windows.ps1 -PublicHost wso.firma.pl
```

### O co pyta skrypt
1. **Adres serwera** (`--host` / `-PublicHost`): nazwa DNS, której używają urządzenia i przeglądarki. Najpierw dodaj ją do DNS.
2. **Porty**: 443 / 80, jeśli są wolne, inaczej proponuje kolejne wolne.
3. **Certyfikat wdrożeniowy** `deploy.cer`: naciśnij **Enter**, jeśli jeszcze go nie masz. Utworzysz go później na
   stanowisku administratora i przekażesz serwerowi przez `--deployment-cert=` / `-DeploymentCertificate`.
4. **Certyfikat TLS**: ścieżka do **PFX** (potem hasło) albo do **certyfikatu PEM / DER** (potem klucz i łańcuch) Twojej
   firmy / CA, albo **Enter** dla certyfikatu samopodpisanego. Zobacz sekcję 4.
5. Podsumowanie. Po potwierdzeniu skrypt pobiera obrazy, sprawdza certyfikaty i uruchamia serwer.

Każdy podany plik (certyfikat, klucz, łańcuch, `deploy.cer`, CA firmy) jest sprawdzany **zanim cokolwiek się zmieni**,
a każdy certyfikat jeszcze raz przed startem stosu. Wszystkie odpowiedzi trafiają do `.env`. Ponowne uruchomienie
skryptu (w każdej chwili) o nic nie pyta i nigdy nie nadpisuje kluczy ani haseł. Niezmieniony certyfikat zostaje.

### Bez pytań: plik odpowiedzi
Do instalacji skryptem wpisz odpowiedzi do `server/answers.env` (skopiuj `server/answers.env.example`, są tam wszystkie
klucze) i uruchom z `--unattended` (`-NonInteractive` / `-Unattended` na Windows). Skrypt wtedy o nic nie pyta. Brak
wartości bez domyślnej zatrzymuje go z nazwą klucza.

```bash
cp server/answers.env.example server/answers.env && chmod 600 server/answers.env   # potem go wypełnij
sudo bash server/scripts/run-linux.sh --unattended            # albo --answers=/root/wso-answers.env
```
```powershell
.\server\scripts\run-windows.ps1 -NonInteractive -AnswersFile C:\install\answers.env
```
Skąd bierze się wartość, od najsilniejszego: opcja w wierszu poleceń, zmienna środowiskowa o tej samej nazwie (np.
`WSO_PFX_PASSWORD`), plik odpowiedzi, `.env` z wcześniejszego uruchomienia. Plik jest czytany jako wiersze `KLUCZ=wartość`
i nigdy nie jest wykonywany; ścieżki względne w nim są względem pliku. Hasło lepiej podać zmienną środowiskową; jeśli
jest w pliku, skrypt ostrzega, gdy inni mogą plik czytać. Usuń plik, gdy serwer działa.

### Na koniec
Skrypt czeka, aż odpowie `https://<serwer>/api/health`, i wypisuje:
- adres konsoli: `https://<serwer>/console`;
- **użytkownika `admin` i jego hasło**. Hasło jest też w `server/secrets/local-admin.txt` (dostęp tylko dla Ciebie).
  Zaloguj się nim. Ten lokalny administrator istnieje zawsze, także gdy później logujesz się przez Workspace ONE Access
  albo Entra ID. Nowe hasło: `run-linux.sh local-admin` / `run-windows.ps1 -Action local-admin`.

## 4. Certyfikat TLS

| Wybór | Jak | Potem |
|---|---|---|
| **Samopodpisany** (domyślnie) | Enter przy pytaniu; nginx tworzy go dla `WSO_PUBLIC_HOST` (+ `WSO_EXTRA_SAN`) | daj `server/tls/server.cer` stanowiskom administratora, Cloud Connectorowi i nośnikom (Trusted Root) – tamtejsze skrypty o niego pytają |
| **PFX** Twojej firmy / publicznego CA | `--pfx=/ścieżka/wso.pfx` / `-TlsPfx C:\ścieżka\wso.pfx` albo ścieżka przy pytaniu | z publicznym CA nic nie rozdajesz; z wewnętrznym CA jego root musi być zaufany (w domenie zwykle już jest) |
| **Pliki PEM / DER** (certyfikat, klucz, łańcuch) | `--tls-cert=wso.crt --tls-key=wso.key --tls-chain=chain.crt` / `-TlsCert -TlsKey -TlsChain` | jak przy PFX |

Zmiana później, bez ruszania reszty (stary certyfikat trafia do `tls/old-<czas>`):
```bash
sudo bash server/scripts/run-linux.sh tls --pfx=/root/wso.pfx      # albo: tls --self-signed
```
```powershell
.\server\scripts\run-windows.ps1 -Action tls -TlsPfx C:\certs\wso.pfx   # albo: -Action tls -SelfSigned
```
Certyfikat jest odczytywany w kontenerze nginx (openssl, `tls-import.sh`), a hasło jest tylko w środowisku tego jednego
procesu. Zanim cokolwiek zostanie podmienione, skrypt sprawdza:

| Sprawdzenie | Gdy się nie uda |
|---|---|
| plik da się odczytać (złe hasło PFX, to nie certyfikat, brak klucza w PFX) | zatrzymuje |
| klucz pasuje do certyfikatu | zatrzymuje |
| certyfikat jest teraz ważny | zatrzymuje, gdy wygasł; ostrzega, gdy kończy się w ciągu 30 dni |
| certyfikat zawiera adres serwera (`WSO_PUBLIC_HOST`, nazwa albo IP) | zatrzymuje |
| łańcuch: pośrednie ułożone od certyfikatu serwera w górę, bez roota | ostrzega, gdy brakuje pośredniego, gdy certyfikat nie należy do łańcucha albo gdy certyfikat jest samopodpisany |

Certyfikat serwera z pośrednimi trafia do `server.crt` (to wysyła nginx), klucz do `server.key`, kopia DER do
`server.cer`. PFX wyeksportowane z Windows (3DES) działają. Ponowne uruchomienie z tym samym certyfikatem niczego nie
zmienia; nowy restartuje nginx.

### CA firmy dla połączeń wychodzących serwera
Jeśli proxy przegląda TLS (podpisuje HTTPS `packages.omnissa.com`, API UEM albo Microsoftu CA firmy), API musi temu CA
ufać:
```bash
sudo bash server/scripts/run-linux.sh trust --trust-ca=/root/corp-root.crt --trust-ca=/root/corp-proxy.crt
```
```powershell
.\server\scripts\run-windows.ps1 -Action trust -TrustCa C:\certs\corp-root.crt, C:\certs\corp-proxy.crt
```
Certyfikaty są sprawdzane (certyfikat, bez klucza prywatnego), trafiają do `data/trust/extra/` i są dopisywane do listy
CA z obrazu API (`data/trust/ca-bundle.crt`, `WSO_CA_BUNDLE` w `.env`); API jest restartowane. `trust` bez `--trust-ca`
usuwa je z powrotem. To samo przy pierwszym uruchomieniu (`--trust-ca` / `WSO_TRUST_CA`). Sam Docker tej listy nie
używa: gdy proxy przegląda też `ghcr.io`, dodaj CA do magazynu hosta (Linux: `/usr/local/share/ca-certificates/` i
`update-ca-certificates`, potem restart Dockera; Windows: *Zaufane główne urzędy certyfikacji*). Skrypty o tym
przypominają, gdy pobranie obrazu nie uda się przez certyfikat.

## 5. Klucze i sekrety (tworzy je skrypt przy pierwszym uruchomieniu)

| Co | Gdzie | Do czego |
|---|---|---|
| Hasło bazy danych | `.env` `WSO_DB_PASSWORD` | PostgreSQL |
| Klucz API administratora | `secrets/admin.key` (w `.env` tylko jego SHA-256) | stanowisko administratora (`Install-WsoWorkstation.ps1 -AdminKeyFile`) |
| Klucz agenta | `secrets/agent-1.key` (skrót w `.env`) | agent domenowy (starsze instalacje; Cloud Connector dostaje kod w konsoli) |
| Lokalny administrator konsoli | `secrets/local-admin.txt` (skrót PBKDF2 w `.env`) | pierwsze logowanie |
| Sejf sekretów + CA urządzeń | `data/ca/` (tworzy go API przy pierwszym starcie) | szyfruje konto staging, pakiety i hasła lokalnego administratora; podpisuje certyfikaty urządzeń |
| Klucze ochrony danych | wolumen Dockera `keys` | szyfrują ustawienia konsoli w bazie (sekret API UEM, certyfikat SAML, sekret OIDC) i ciasteczka logowania |
| Certyfikat TLS | `tls/` | HTTPS |

Nie ma osobnego klucza głównego (KEK), który trzeba wpisywać albo przechowywać osobno: **kluczami są sejf sekretów w
`data/ca` i klucze ochrony danych w wolumenie `keys`**. Kopia bazy bez nich jest bezużyteczna, bo zaszyfrowanych sekretów
nie da się odczytać. Przechowuj je jak klucze: zapisuje je akcja `backup` (niżej), a kto ma kopię, odczyta sekrety.

## 6. Foldery i wolumeny

Wszystkie foldery są obok `docker-compose.yml` (`server/`). Ścieżki zmieniasz przez `WSO_DATA` / `WSO_TLS` w `.env`.

| Folder / wolumen | Kontener | Zawartość | Rozmiar | Kopia |
|---|---|---|---|---|
| `data/content` | api `/data/content` | `deploy.json`, `assets.csv`, Hub, aplikacje, zaszyfrowane sekrety (`secrets/*.cms`) | Hub ok. 300 MB + Twoje aplikacje | **tak** |
| `data/ca` | api `/data/ca` | sejf sekretów + CA urządzeń | KB | **tak – krytyczne** |
| `data/cert` | api (tylko odczyt) | `deploy.cer` (publiczna część certyfikatu wdrożeniowego) | KB | tak |
| `data/os` | api `/data/os` | kopie obrazów Windows w LAN | ok. 6 GB na obraz i język | nie (powstają ponownie z Microsoftu) |
| `data/packages` | api `/data/packages` | pakiety provisioning wgrane w konsoli | Twoje pakiety | tak |
| `data/downloads` | api (tylko odczyt) | Twoje pliki strony konsoli Pobieranie, na wierzchu plików z obrazu (sekcja 9) | ok. 100 MB | tak, jeśli są Twoje |
| `data/trust` | api (tylko odczyt) | CA firmy i lista CA dla API (sekcja 4) | KB | tak |
| `tls/` | nginx `/etc/nginx/certs` | `server.crt`, `server.key`, `server.cer` | KB | tak |
| wolumen `pgdata` | db | baza: urządzenia, wdrożenia, profile, audyt | dziesiątki MB | **tak** (`pg_dump`) |
| wolumen `keys` | api `/keys` | klucze ochrony danych | KB | **tak – krytyczne** |
| `secrets/`, `.env` | – (tylko host) | klucze i hasła z sekcji 5 | KB | **tak** |

## 7. Kopia i odtwarzanie

```bash
sudo bash server/scripts/run-linux.sh backup
```
```powershell
.\server\scripts\run-windows.ps1 -Action backup
```
Powstaje `backups/wso-<czas>.dump` (baza, sprawdzona przez `pg_restore --list`) i `backups/wso-<czas>-keys/` (`data/ca`,
`data/cert`, `data/trust`, `.env`, `secrets`, `tls`, klucze ochrony danych). Skopiuj oba poza host. `data/content` i `data/packages` to zwykłe pliki: dodaj je do kopii plików.

Odtwarzanie na nowym hoście:
1. Rozpakuj to samo wydanie. Skopiuj z powrotem `.env`, `secrets/`, `tls/` i `data/` (razem z `ca` i `cert` z kopii kluczy).
2. Uruchom skrypt raz: utworzy kontenery i zachowa wszystkie wartości.
3. Przywróć klucze ochrony danych do wolumenu `keys`, a bazę przez `pg_restore` (w `server/`):
   ```bash
   docker compose -p wsodeployer cp backups/wso-<czas>-keys/dataprotection-keys/. api:/keys/
   docker compose -p wsodeployer exec -T db pg_restore -U wso -d wso --clean < backups/wso-<czas>.dump
   docker compose -p wsodeployer restart api
   ```

## 8. Active Directory

Serwer nie dołącza do domeny. Pracę w domenie wykonuje **Cloud Connector**: konsola → **Cloud Connectors** →
**Konfigurator konektora** (konto usługi, domena, OU, MSI na serwerze w domenie). Zobacz [connector.md](connector.md).
Opcjonalny skrót przy pierwszym uruchomieniu: `--domain=ad.firma.pl --ou="OU=Komputery,DC=ad,DC=firma,DC=pl"`
(`-Domain` / `-DefaultOU`) wpisuje domenę i domyślne OU komputerów do `deploy.json` serwera.

## 9. Pliki strony Pobieranie

Strona konsoli **Pobieranie** udostępnia MSI konektora, konektor w PowerShell, aplikację technika i
`Grant-WsoConnectorRights.ps1`. **Pliki wydania serwera są w obrazie API**: serwer postawiony z samych obrazów je ma, a
aktualizacja przynosi nowe. Niczego nie trzeba kopiować.

Pliki w `data/downloads` (z ich `downloads.json`) idą na wierzch, osobno dla każdego rodzaju: plik w **tej samej albo
nowszej wersji** jest oferowany zamiast pliku z obrazu (np. Twój podpisany MSI), starszy (pozostały z wcześniejszego
wydania) jest pomijany. API niczego tam nie zapisuje i nie usuwa Twoich plików; przy starcie zapisuje w logu, który plik
oferuje i skąd.

Pliki wydania do `data/downloads` (nowsza aplikacja technika albo serwer, którego obraz ich nie ma):
```bash
sudo bash server/scripts/run-linux.sh fetch-downloads --match-server   # wydanie działającego serwera
sudo bash server/scripts/run-linux.sh fetch-downloads                  # najnowsze wydanie (albo --version=X.Y.Z)
```
```powershell
.\server\scripts\run-windows.ps1 -Action fetch-downloads -MatchServer
```
Każdy plik jest sprawdzany z `SHA256SUMS.txt` i z `downloads.json`; w folderze nic się nie zmienia, dopóki wszystkie się
nie zgadzają. Potem pliki wydania i jego `downloads.json` zastępują pliki o tych samych nazwach: własne pliki trzymaj pod
inną nazwą i dopisz je ponownie do `downloads.json`. Wersja inna niż serwera daje ostrzeżenie: konektor i aplikacja
technika powinny do niego pasować.

## 10. Aktualizacja

```bash
sudo bash server/scripts/run-linux.sh upgrade --check    # co by zrobił, niczego nie zmienia
sudo bash server/scripts/run-linux.sh upgrade            # do najnowszego wydania (albo --version=X.Y.Z)
```
```powershell
.\server\scripts\run-windows.ps1 -Action upgrade -Check
.\server\scripts\run-windows.ps1 -Action upgrade
```
W tej kolejności, z zatrzymaniem na pierwszym błędzie:
1. Pobiera `SHA256SUMS.txt` i pliki serwera z wydania (`docker-compose.yml`, `env.example`, `answers.env.example`,
   skrypty) i je sprawdza. Odmawia starszego wydania (`--force` / `-Force`, żeby mimo to) i wydania, którego obrazów nie
   ma w rejestrze. Do tej chwili nic się nie zmienia.
2. **Kopia** (sekcja 7), zanim cokolwiek innego się zmieni.
3. Odkłada obecne pliki serwera do `backups/wso-<czas>-release-<stara wersja>/files/` i wstawia nowe. `.env`,
   `secrets/`, `tls/` i `data/` nie są ruszane.
4. Pobiera obrazy (przy błędzie wracają stare pliki i nic innego się nie zmieniło), uruchamia stos i czeka, aż
   `/api/health` poda nową wersję. Pliki strony Pobieranie nowej wersji są w jej obrazie (sekcja 9).

**Droga powrotu.** API przy starcie migruje bazę, a migracje są jednokierunkowe: starsze API nie zadziała na
zmigrowanej bazie. Droga powrotu to więc kopia z kroku 2. Skrypt zapisuje polecenia do
`backups/wso-<czas>-release-<stara wersja>/ROLLBACK.txt` i wypisuje je, gdy aktualizacja się nie uda. Wyglądają tak
(Linux, w `server/`):
```bash
cp -a backups/wso-<czas>-release-<stara wersja>/files/. .
docker compose -p wsodeployer --env-file .env stop api nginx
docker compose -p wsodeployer --env-file .env exec -T db dropdb -U wso --force wso
docker compose -p wsodeployer --env-file .env exec -T db createdb -U wso wso
docker compose -p wsodeployer --env-file .env exec -T db pg_restore -U wso -d wso < backups/wso-<czas>.dump
docker compose -p wsodeployer --env-file .env up -d
```
Gdy nowa wersja niczego nie migrowała (skrypt to mówi), wystarczy przywrócić stare pliki i `up -d`. Bez dostępu do
internetu: skopiuj nowy `WSODeployer-server-X.Y.Z.zip` do folderu jak w sekcji 3 i uruchom skrypt (akcja `all`);
wcześniej zrób kopię.

## 11. Dalej

Zaloguj się jako `admin` i przejdź do [installation.md](installation.md): stanowisko administratora, certyfikat
wdrożeniowy, treść, Cloud Connector, nośnik, pierwsze urządzenie.
