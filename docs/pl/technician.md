# Aplikacja technika (WSODeployer.Technician.exe)

Okno nad skryptami technika z `client\`. Nie ma własnej logiki wdrożenia: pod spodem działają `Install-WsoWorkstation.ps1`
i `New-WsoBootMedia.ps1` (Windows PowerShell 5.1), a ich komunikaty widać na żywo.

## Skąd ją wziąć
Konsola WWW → **Pobieranie** → *WSODeployer.Technician.zip*. Rozpakuj **cały** ZIP (program szuka obok siebie
`client\New-WsoBootMedia.ps1`) i uruchom `WSODeployer.Technician.exe`; poprosi o uprawnienia administratora (WinPE, ADK i
DISM ich wymagają). Język (EN / PL) jak w Windows, przycisk w nagłówku go przełącza.
Dziennik i zapisane logi są zawsze po angielsku.

**Odblokuj pliki.** Windows oznacza pliki z pobranego ZIP-a („Ten plik pochodzi z innego komputera”) i może odmówić
uruchomienia skryptów. Wystarczy jeden ze sposobów:
- przed rozpakowaniem: prawy przycisk na ZIP-ie → Właściwości → **Odblokuj** → OK;
- po rozpakowaniu: kliknij dwukrotnie `client\Unblock-WsoFiles.cmd`;
- w aplikacji: zakładka 1 → **Zainstaluj / napraw**;
- w PowerShell, w rozpakowanym folderze: `Get-ChildItem -Recurse -File | Unblock-File`;
- wszystko w jednym wierszu (rozpakowanie, odblokowanie, uruchomienie): strona Pobieranie w konsoli pokazuje go z przyciskiem kopiowania.

## Zakładka 1 – Stanowisko
| Sprawdzenie | Brak → |
|---|---|
| Uprawnienia administratora | uruchom program ponownie (sam o nie poprosi) |
| Windows PowerShell 5.1 | część Windows |
| Windows ADK + dodatek WinPE | **Zainstaluj / napraw** (jednorazowo, po instalacji ok. 2 GB) |
| Moduł OSD (OSDCloud) | **Zainstaluj / napraw** |
| Pliki nieblokowane przez Windows | **Zainstaluj / napraw** |

**Pełna lista zależności** wypisuje w dzienniku wszystko, czego potrzebują narzędzia, oraz każdą paczkę z rozmiarem,
źródłem i informacją, czy źródło stąd odpowiada. To samo w PowerShell: `.\client\Install-WsoDependencies.ps1` (tylko
sprawdza), a z `-Install` (jako administrator) odblokowuje pliki i instaluje to, czego brakuje.

**Aktualizacje OSD i sterowników WinPE** (przy starcie i po *Sprawdź ponownie*) porównują moduł OSD z PowerShell Gallery, a paczki
sterowników Dell, HP i Intel z ostatnim WinPE zbudowanym na tym stanowisku. To tylko odczyt: nowe sterowniki wejdą po
*Zbuduj WinPE od nowa*, a wersja OSD niesprawdzona jeszcze z WSODeployerem powinna poczekać. To samo w PowerShell:
`.\client\WSODeployer.ps1 -Action PackageStatus`.

## Zakładka 2 – Nośnik startowy
1. **Kod dołączenia** z konsoli (strona *Rejestracja urządzeń*):
   - *Token dla nośnika* → nośnik **z tokenem**: urządzenia rejestrują się same (nowa stacja nadal czeka na zatwierdzenie);
   - sam **adres serwera** (`https://…`) albo polecenie nośnika uniwersalnego z tej strony → **nośnik uniwersalny**: technik
     wpisuje w WinPE kod parowania (na nośniku nie ma sekretu).
2. **Certyfikat TLS serwera** – *Pobierz z serwera*: gdy certyfikat serwera nie jest publicznie zaufany (self-signed / własne
   CA), program zapisuje główny certyfikat łańcucha do `work\cert\server.cer` dla WinPE i pokazuje jego SHA-1 – porównaj
   z serwerem (`server\tls\server.cer`) przed budową.
3. **Opcje**: sterowniki VMware + VMware Tools (domyślnie – rozdzielczość w WinPE, vmxnet3, pvscsi; narzędzia dla urządzeń,
   których deploy.json ich nie ma), VirtIO dla Proxmox / KVM, pendrive (OSDCloud zapyta o dysk – wszystkie dane na nim
   zostaną usunięte), język kreatora WinPE, ścieżka ISO (domyślnie `work\media\WSODeployer.iso`).
4. **Zbuduj nośnik** – za pierwszym razem kilka minut; potem WinPE jest używany ponownie, dopóki jego sterowniki się nie zmienią (od nowa powstaje tylko folder WSODeployer i ISO), *Zbuduj WinPE od nowa* to wymusza; *Przerwij* kończy skrypt, *Otwórz folder* pokazuje ISO.

## Zakładka 3 – Obrazy Windows
Raz podaj adres serwera i klucz API administratora (na serwerze: `secrets/admin.key`); **Sprawdź i zapisz** zapisuje klucz
zaszyfrowany dla tego użytkownika Windows. Potem:
- **Pokaż / odśwież** – obrazy na serwerze i wolne miejsce;
- **Pobierz z Microsoftu** – serwer ściąga obraz Windows dla każdego profilu (źródło obrazu Auto / LAN);
- **Zaktualizuj obrazy** – najnowsza aktualizacja zbiorcza w obrazach, raz w miesiącu, ok. godziny na język;
- **Importuj ISO / WIM / ESD** – obraz z tego komputera, zobacz [images.md](images.md).

W PowerShell: `.\client\Update-WsoImages.ps1` (menu).

## Logi do analizy
**Zapisz logi do analizy** (nad dziennikiem) pakuje dziennik okna, `%TEMP%\WSODeployer.log`, logi workspace OSDCloud
(`C:\OSDCloud\WSODeployer\Logs`) i podsumowanie stanowiska do jednego ZIP-a w `work\logs`. Kody dołączenia są zamaskowane
(`WSOD1.***`); certyfikatów ani kluczy program nie zbiera - ZIP można przekazać do wsparcia.

## Dla programistów
`technician\WSODeployer.Technician` (.NET 10 WPF), testy w `technician\WSODeployer.Technician.Tests` (uruchamia je
`tests\Invoke-Tests.ps1`). `client\Build-WsoDownloads.ps1` publikuje ją jako jeden samodzielny plik (ok. 70 MB) do paczki
technika.
