# Obrazy Windows: kopie LAN i obrazy serwisowane

## Po co
OSDCloud instaluje ESD Windows z katalogu Microsoftu. Microsoft odświeża te ESD tylko kilka razy w roku: w październiku 2026
najnowszy ESD 25H2 to nadal build 26200.8653 z czerwca, więc nowa stacja najpierw długo aktualizuje się w OOBE
(„Uzyskiwanie najnowszych funkcji i aktualizacji zabezpieczeń”). WSODeployer trzyma na serwerze dwa rodzaje obrazów:

| Rodzaj | Kto tworzy | Zawartość |
|---|---|---|
| **esd** (kopia LAN, v0.7) | serwer, pobrany raz od Microsoftu | ESD z katalogu bez zmian |
| **serwisowany** (v0.17) | `ServiceImage` na stanowisku admina | ESD + najnowsza aktualizacja zbiorcza, tylko edycje używane przez profile |

Urządzenie bierze najnowszy obraz **serwisowany** dla swojej nazwy systemu, języka, aktywacji i edycji; bez niego - kopię
LAN ESD (źródło obrazu w profilu Auto / LAN) albo Microsoft.

## Import Windows 11 na serwer
1. **Stanowisko, jednorazowo**: rozpakuj `WSODeployer.Technician.zip` (konsola → Pobieranie), otwórz w tym folderze
   PowerShell **jako administrator** i uruchom `.\client\Install-WsoWorkstation.ps1 -ServerUri https://wso.corp.example.com/`.
   Skrypt zapyta o klucz API administratora (na serwerze: `secrets/admin.key`). Potem otwórz nowe okno PowerShell.
2. **Profil**: wersja Windows, język, aktywacja i edycja, źródło obrazu **Auto** albo **LAN**.
3. **Import**: `.\client\WSODeployer.ps1 -Action ServerImages`. Serwer pobierze od Microsoftu obraz każdego takiego profilu;
   postęp widać w konsoli na stronie **Obrazy**. Bez tego kroku pierwsze urządzenie ze źródłem Auto zainstaluje się z
   Microsoftu, a serwer pobierze obraz dla następnych.

Inna wersja albo język (np. 25H2 → 26H2): zmień je w profilu, powtórz krok 3, a potem `ServiceImage`.

**To wszystko z menu**: `.\client\Update-WsoImages.ps1` (tryby List, Download, Update, Import) albo zakładka 3
[aplikacji technika](technician.md).

### Import własnego ISO, WIM albo ESD
`.\client\Update-WsoImages.ps1 -Mode Import -ImageFile D:\iso\windows11.iso` (Windows PowerShell 5.1 jako administrator).
Skrypt odczytuje z pliku wersję, język i edycje, eksportuje edycje pasujących profili i wysyła je jako WIM. Warunki:
- profil ze źródłem obrazu Auto / LAN używa tej samej wersji, języka, aktywacji i edycji;
- aktywacja: obraz z Enterprise to Volume, w przeciwnym razie Retail (zmienia to `-OSActivation`);
- build nie jest starszy niż obraz serwisowany na serwerze: urządzenia biorą obraz wysłany ostatnio (`-Force` to pomija).

Następny `ServiceImage` zaczyna znowu od ESD Microsoftu, nie od zaimportowanego obrazu: własne zmiany w WIM nie są
przenoszone.

**Miejsce na dysku**: serwer (od 0.25.3) odrzuca obraz, po którym zostałoby mniej niż 2 GB wolnego miejsca. Potrzeba: ok. 6 GB na ESD i 7 GB na obraz serwisowany, na każdy język. Najpierw usuń stare obrazy na stronie
Obrazy. Język, który ma obraz serwisowany, nie potrzebuje ESD na serwerze do instalowania urządzeń.

## ServiceImage - raz w miesiącu
Na stanowisku admina (po Install-WsoWorkstation.ps1, PowerShell jako administrator, ok. 25 GB wolnego miejsca):
```powershell
.\client\WSODeployer.ps1 -Action ServiceImage                       # wszystkie systemy z profili serwera
.\client\WSODeployer.ps1 -Action ServiceImage -OSName 'Windows 11 25H2 x64' -Force
```
Dla każdego systemu / języka / aktywacji z profili serwera (źródło obrazu Auto / LAN) z edycjami, których używają:
1. **Microsoft Update Catalog**: najnowsza wydana aktualizacja zbiorcza („RRRR-MM Cumulative Update for Windows 11, version
   25H2 for x64-based Systems (KB…) (build)”) - bez Preview i bez Dynamic. Jej pliki .msu (24H2 / 25H2: z aktualizacją
   checkpoint) są pobierane raz i sprawdzane z SHA-1 w nazwie oraz podpisem Microsoft.
2. Gdy serwer ma już ten obraz (ta sama nazwa = system, język, aktywacja, build, KB, wszystkie edycje): nic do zrobienia
   (`-Force` buduje go od nowa).
3. ESD bazowy: kopia LAN z serwera (szybko), w przeciwnym razie Microsoft - w pamięci podręcznej
   `%ProgramData%\WSODeployer\Servicing` (`-OutDir`).
4. DISM: edycje z ESD do WIM, aktualizacja do każdej, czyszczenie składników, eksport kompaktowy
   (`W11-25H2-x64-pl-pl-Volume-26200.9457-KB5129195.wim`).
5. Wysłanie na serwer (klucz admina, strumieniowo, SHA-256 porównany) - strona konsoli **Obrazy** pokazuje go z oznaczeniem
   *serwisowany*, buildem, KB, edycjami i wiekiem (na czerwono po 35 dniach: wyszła już kolejna miesięczna aktualizacja).

Uruchamiaj dzień po Patch Tuesday (drugi wtorek miesiąca), np. jako zadanie harmonogramu konta administratora.
Stare obrazy serwisowane można usunąć na stronie Obrazy; urządzenia zawsze biorą najnowszy.

## Sprawdzenie
- Konsola **Obrazy** → tabela *Profile i ich kopia LAN*: przy każdym profilu build serwisowany, który dostanie.
- Log urządzenia: `Serwisowany obraz Windows z serwera: … (build …, KB…)`; `winver` po instalacji.
