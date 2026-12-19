# ARCHITECTURE.md – Digimon World 2003 Native-Port (eigener Fork)

Immer gegen `main` zu halten (Regel in `AGENTS.md` §1). Nicht im Repo Belegbares ist markiert mit `extern, laut Operator/Chief`.

## 1. Was dieses Repo ist

- Fork von **Feerdus95/dw3-native-port** (MIT): nativer PC-Port von Digimon World 2003 (PS1, Europa, SLES-03936), gebaut aus dem C von **ReGame-Labs/dw3_decomp**. Kein Emulator, keine statische Rekompilierung.
- `origin` = `andreas-blaettlinger/dw3-native-port` (unser Fork), `upstream` = `Feerdus95/dw3-native-port`. Upstream wird nie gepusht.
- **Bring your own disc:** Repo und Artefakte enthalten keine Spieldaten. Das Disk-Abbild liegt ausschließlich lokal beim Operator, verlässt dessen Mac nie und wird nie auf GitHub hochgeladen. Das Referenz-Projekt (Godot-Remake `andreas-blaettlinger/digimon-world-2003-remake`) liegt unverändert als Referenz daneben; dessen `game/data/SOURCES.md` ist der Quellennachweis.

## 2. Zielplattform und Ausführen

- Ziel: **Windows 10/11 x64**, Grafikkarte mit OpenGL 3.3. Das Spiel ist ein Windows-Desktop-Spiel; es gibt keinen Web-Preview und keinen Prod-Deploy. „Hauptversion" = gemergter Stand auf `main`.
- Der Operator startet lokal. Windows-Builds (ZIP) gibt es als Actions-Artefakt (und auf ausdrücklichen Wunsch als GitHub Release). Start per Doppelklick oder über Steam als Nicht-Steam-Spiel / Proton auf dem Mac des Operators (`extern, laut Operator/Chief`).
- Verteilungsartefakt: `dw2003-native-x64.zip` (64 Bit, OpenGL + Direct3D 12). Der 32-Bit-Build (`dw2003-native.zip`, nur OpenGL) ist für Altgeräte; gebaut wird er in CI nicht.

## 3. Disk und `data/` (BYOD)

- Build **ohne** Disk: möglich und in CI so ausgeführt. Ohne `data/` beim Build bleiben die Tabellen des Spiels im exe (`tools/asset_scan.py::strip` ohne `data/` → leere `.fill`); das erste Start des exes extrahiert dann selbst vom Disk-Abbild des Operators nach `data/`.
- Laufzeit braucht die Disk einmalig: der Launcher (`dw3launcher.exe`) oder `dw2003.exe --extract <pfad>/…cue` liest das Abbild in wenigen Sekunden in den lokalen Ordner `data/` neben dem exe. Danach wird die Disk nicht mehr gebraucht. `data/` und `saves/` gehören dem Operator, werden nie geteilt und nie committet (`.gitignore` / `tools/package.py` verweigern).
- Formatpräferenz `.cue`/`.bin` (MODE2/2352); eine nackte `.iso` kann Probleme machen. Geprüft wird das `SLES_039.36` im Abbild, nicht das Abbild selbst; DW3 (US) und JP werden abgelehnt.
- CI-Artefakte enthalten darum den „dicken" exe mit Tabellen. Wollen wir „schlanke" Artefakte ohne Spieltabellen, muss ein Build mit ausgelesenem `data/` laufen (`package.py` verweigert sonst das Packaging: `refused: dw2003.exe has the game's bytes`). Das wäre ein eigener Task und braucht lokal eine Disk.

## 4. Build (Windows, llvm-mingw + SDL3, kein CMake)

Aus dem README-Abschnitt „Building"; es gibt kein CMake/Make und keine IDE-Project-Files, alles läuft über Python:

- **Toolchain:** llvm-mingw (`x86_64-w64-mingw32-clang`), via `LLVM_MINGW=` oder PATH. Python ≥ 3.10. GNU `patch` im PATH.
- **Zwei Repos seitengleich:** `dw3_decomp` **neben** diesem Repo (gleitebene, `../dw3_decomp`), ausgecheckt auf `DECOMP_COMMIT` aus `build.py`; `build.py` prüft den Commit und lehnt ab (`--allow-decomp-mismatch`). Benötigtes Untermodul davon: `external/psyq_headers`; die anderen (`m2c`, `maspsx`, `decomp-permuter`, `doxygen-awesome-css`) sind Werkzeuge der Dekompilierung, nicht Build-Abhängigkeit.
- **SDL3:** MinGW-Devel-Zip `SDL3-devel-3.4.16-mingw.zip` (SDL-Releases) nach `third_party/SDL3-3.4.16/`. `SDL3.dll` (BSD-lizenziert) kommt ins Build-Verzeichnis. Die Launcher-Sprache ist **C** (kein .NET/Electron), Resourcen bauen mit `windres`; `winhttp`+`bcrypt` für Update-Prüfung/Downloads.
- Befehle (vom Repo-Stamm, `--x64`):
  ```
  python build.py --x64                    # build-x64/dw2003.exe
  python tools/build_launcher.py --x64     # build-x64/dw3launcher.exe
  python tools/package.py --x64            # dist/dw2003-native-x64.zip (braucht data/!)
  ```
- Der 32-Bit-Weg (`--msvc`, `build.py` ohne `--x64`) braucht Visual Studio C++ x86 + SDL3-VC-Zip und ist Handarbeit; CI baut ihn nicht.

## 5. GitHub Actions (unsere Build-Pipeline)

`.github/workflows/build-windows.yml` (Job `build-x64`, windows-latest):

1. checkout (mit Tags für die Launcher-Version), Python 3.12
2. `git config --global core.autocrlf false`; `dw3_decomp` cloned neben das Repo, `checkout DECOMP_COMMIT`, `submodule update --init --depth 1 external/psyq_headers`
3. llvm-mingw `20250114-ucrt-x86_64` nach `$RUNNER_TEMP`, `LLVM_MINGW` gesetzt; SDL-Zip nach `third_party`
4. 16 `.patch`-Dateien ohne letzten Umbruch bekommen in der CI einen `\n` (Windows-`patch` ist hier strenger als GNU patch 2.7; Ergebnis identisch, da alle gepatchten `.c` mit Umbruch enden), dann `python build.py --x64` und `python tools/build_launcher.py --x64` (`shell: bash`, damit Fehler hart fehlschlagen)
5. Packen von `dist/dw2003-native-x64.zip`: `dw2003.exe`, `dw3launcher.exe`, `SDL3.dll`, `dw2003.fill`, `technique_visuals.ini` + README/CREDITS/CHANGELOG/LICENSE/`native.ini.example`. **Nicht** `package.py` (das ohne Disk nicht durchläuft, §3) und **ohne** Debug-Symbole/`build/report.md`.
6. `actions/upload-artifact@v4` → Artefakt `dw2003-native-x64` (ZIP). Trigger: Push auf `main`, PRs, manuell.

`.github/workflows/tests.yml` (upstream) bleibt unverändert: `python tools/run_tests.py`, `run_tests.py --x64`, `build.py --selftest`, `tools/package.py --selftest` — die Selftests bauen nicht das Spiel und brauchen kein `dw3_decomp`. Der CI-Testlauf war am ersten Tip rot; Stand siehe PR-Verlauf.

Lokale Mac-Alternative (falls Actions nicht verfügbar): `ghcr.io/msys2/msys2-x86_64`-Container mit llvm-mingw + SDL-Zip, Repo + `dw3_decomp` read-only eingecheckt. Bewiesen ist der Actions-Weg; der Container-Weg ist nicht gebaut.

## 6. Konfiguration und Stellschrauben

- `native.ini` (Schlüssel siehe `native.ini.example`): Bildrate 50/60, Preset, Auflösung, `subpixel`, `depthbuffer`, `widescreen_battles`, `perspective`, `smooth3d`, `truecolor`, `dither`, `softshadows`, `battleshadows`, `sharpen`, `brightness`/`gamma`/`saturation`, `scanlines`, `smaa`, `upscale`, `perf` u. a.
- Weitere Dateien neben dem exe: `dw2003.fill` (Tabellenzeiger, muss neben dem exe bleiben), `stages.ini` (Himmel/Nebel der Kampfarenen, vom exe geschrieben, editierbar), `technique_visuals.ini` (Effektbilder der Mods), `launcher.ini`/`launcher.log`.
- Fehlersuche: `launcher.log` ist immer an; Esc-Menü; `F10` schreibt `perf/battle_<time>.csv`. „The game's data doesn't match…" → `data/` löschen und Disk neu einlesen.

### Fork-defaults (beauty defaults)

Ein frischer Build **ohne** `native.ini` startet in diesem Fork sofort mit den geprüften Schön-Bild-Werten (vom Operator per Hand-Datei getestet und freigegeben, Notion-Aufgabe 21):

| Schlüssel | Upstream-Standard | Fork-Standard |
|---|---|---|
| `fps` | 50 | **60** (NTSC_MODE, zuerst in `platform/main.c`: `s_fps60`) |
| `render_scale` | „Fenstergröße, höchstens 4" (in `platform/main.c` aus dem Bildschirm abgeleitet) | **4** (fester Wert in `platform/main.c`, Ableitung ersetzt) |
| `smaa` | 0 | **1** (`platform/gfx.c`: `g_smaa`) |
| `sharpen` | 0 | **2** (`platform/gfx.c`: `g_sharpen`) |
| `soft_shadows` | 0 | **1** (`platform/gfx.c`: `g_soft_shadows`) |
| `battle_sky` | 0 | **1** (`platform/gfx.c`: `g_battle_sky`) |

Unverändert wie upstream (_already-on_, daher nicht doppelt gesetzt): `true_color`, `perspective`, `smooth_3d`, `battle_shadows`, `dither` sowie Sub-pixel 3D und Depth buffer (alle 1).

- Was der Operator **explizit in `native.ini` setzt, gewinnt weiterhin** — die Fork-Standards sind nur Erst-Werte ohne Datei; die Preset-Bündel (Original/Enhanced/Remaster in `platform/menu.c`) sind bewusst **nicht** geändert. Das Optionsmenü zeigt deshalb in der Zeile „Preset" beim frischen Start „Custom" (unsere Mischung entspricht keinem Bündel).
- Die Default-Tabelle des Launchers (`launcher/options.c`, `DEF`) spiegelt dieselben Werte, damit Launcher-Anzeige und „Zurücksetzen" dasselbe Bild ergeben.
- **Upstream-Sync:** genau diese Zeilen (`platform/gfx.c`, `platform/main.c`, `launcher/options.c`, `native.ini.example`, README) sind bevorzugte Merge-Konflikte bei Syncs mit `Feerdus95/dw3-native-port`. Die Fork-Standards sind dann **bewusst zu erhalten** (unsere Werte behalten, Upstream-Änderungen am übrigen Code übernehmen); der Chief prüft nach jedem Sync gegen diese Tabelle.

## 7. Speicherstände

- `saves/card1.mcd`: Standard-PSX-Memory-Card-Image (erster Start legt formatierte an), lädt auch im Originalspiel/emulator. Extras (BladeGarurumon, Mod-Digimon) in `saves/card1.dw3x` daneben, an den Stand gebunden; Karten-Export/-Import/-Restore über den Launcher mit `saves/backups/`. Details zu Stale-Karten in README („Extra Digimon and your saves").
- Agenten fassen persönliche Stände des Operators nicht an; für Tests immer eigenen technischen Stand.

## 8. Mod-Grenzen und Werkzeuge

- Mod-Packs: `.dw3`-Zip-Container in `mods/packs/` mit `manifest.json` (`docs/script-and-sound-mods.md`, `docs/images/mod-pack.png`). Kein DRM, keine Pflicht zu Mod-Formaten, keine Spieldaten im Repo.
- Externe Werkzeuge (eigene Repos, vom Launcher herunterladbar): `Feerdus95/dw3-model-viewer`, `Feerdus95/dw3-field-editor`. Als eigene Werkzeuge neben dem Spiel denkbar: Einstellungs-Pass, Modell-Betrachter-Fork, Feld-Werkzeuge, Artefakt-Hygiene.

## 9. Upstream-Sync und Rollback

- Sync: Upstream-Tag (z. B. `v…`) mergen; dabei `DECOMP_COMMIT` in `build.py` und `CREDITS.md` beachten. Offene PRs ziehen `main` per Merge nach (kein Rebase).
- Rollback: der letzte Upstream-Tag vor uns bzw. der letzte gemergte Stand von `main` (Revert-PR; Squash-Merge durch den Chief). Bei Formatänderungen an Speicherständen: Rollback je Formatversion wie in `AGENTS.md` §8 und README beschrieben; eine ausgelieferte Formatversion wird nie umbenannt.
- Vor jedem Merge notiert der Chief das Rollback-Ziel im PR.
