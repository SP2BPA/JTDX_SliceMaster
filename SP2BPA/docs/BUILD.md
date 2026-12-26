# Budowanie JTDX Slice Master v0.3h na Windows

Ta instrukcja dotyczy [wydania v0.3h](../release/RELEASE_NOTES.md). Do uruchomienia zainstalowanego JTDX wystarczy instalator MSI. Poniższe kroki są potrzebne tylko do samodzielnego zbudowania instalatora.

## Pliki potrzebne do kompilacji

Użyj pełnej paczki `JTDX_SuperHound_FT2_SliceMaster_v0.3h_Log4OM_builder.zip`. [Sumy SHA-256 wydania](../release/CHECKSUMS.txt) obejmują archiwum i instalator.

Katalog [builder](../builder/README.md) w repozytorium zawiera dokumentację i część plików. Sam plik `BUILD_MSI.bat` wymaga skryptu `BUILD_JTDX_SUPERHOUND_MSI.ps1` oraz pozostałych plików z pełnej paczki.

## Jak zbudować instalator

1. Rozpakuj całą paczkę do osobnego katalogu z krótką ścieżką.
2. W tym katalogu uruchom `BUILD_MSI.bat` jako administrator.
3. Po zakończeniu sprawdź katalog `OUTPUT`. W razie błędu zajrzyj do najnowszego pliku w `LOGS`.

Zweryfikowana nazwa instalatora dla v0.3h to `JTDX-SuperHound-FT2-SliceMaster-2.2.159-v0.3h-Log4OM-win64.msi`.

Katalog pamięci podręcznej możesz zachować lokalnie, aby wykorzystać pobrane zależności przy kolejnej kompilacji.

## Środowisko kompilacji

- Windows x64
- MSYS2
- MinGW-w64 GCC / GFortran
- Qt 5
- CMake
- Ninja
- Boost
- FFTW
- Hamlib
- WiX Toolset 3.14
- .NET Framework 3.5 (NetFx3) wymagany przez WiX 3.x

## Punkt bazowy JTDX

Skrypt pobiera ustaloną rewizję JTDX 2.2.159 i nakłada poprawki SuperHound, FT2 i SP2BPA. [Historia zmian](../CHANGELOG.md) opisuje zakres wydania.
