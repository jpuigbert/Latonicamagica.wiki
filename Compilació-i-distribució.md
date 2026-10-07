# Compilació i distribució

Aquesta guia explica **com compilar cada versió pas a pas**, i què fer si algo
no funciona. Recorda: el desenvolupament es fa en un **Mac**, així que la
versió macOS és l'única verificada directament; per a Linux i Windows s'usa el
**mateix nucli** (`LaTonicaCore`) i cal seguir els passos amb atenció.

---

## Índex
1. [macOS — app gràfica](#1-macos--app-gràfica-des-del-mac)
2. [CLI natiu (els tres SO)](#2-cli-natiu-funciona-a-macos-linux-i-windows)
3. [Linux — pas a pas](#3-linux--pas-a-pas)
4. [Windows — pas a pas](#4-windows--pas-a-pas)
5. [Cross-compile des del Mac amb Docker](#5-cross-compile-de-linux-des-del-mac-amb-docker)
6. [Taula de problemes freqüents](#6-taula-de-problemes-freqüents)

---

## 1 · macOS — app gràfica (des del Mac)

**Requisits:** macOS 13+ i Command Line Tools (`xcode-select --install`). **No**
cal Xcode complet.

```bash
# Des de l'arrel del repo:
./build_app.sh                    # compila + signa ad-hoc + instal·la a /Applications
./build_app.sh ~/Applications     # o en un altre destí
open "/Applications/La Tònica Màgica.app"
```

Què fa el script, en 4 passos:
1. `xcrun swiftc` sobre tots els `.swift` de `LaTonicaEnCadena/` (target
   `macos13.0`), aplicant una **ombra VFS** (`Packaging/clt_overlay.yaml`).
2. Munta el bundle `.app` (`Contents/MacOS`, `Info.plist`, `PkgInfo`, icona).
3. Ho signa **ad-hoc** amb `codesign --sign -`.
4. Copia el `.app` al destí.

> Si l'arrencada falla: en macOS les apps ad-hoc poden trobar-se amb el
> Gatekeeper. Obre-la amb clic dret → **Obre** la primera vegada, o
> `xattr -dr com.apple.quarantine "/Applications/La Tònica Màgica.app"`.

---

## 2 · CLI natiu (funciona a macOS, Linux i Windows)

El CLI només necessita el **Swift toolchain 5.9+**. El mateix comandament
funciona als tres sistemes:

```bash
cd Multiplataforma
swift run laTonicaCLI        # compila i executa (mode debug)
swift build -c release       # només compila → .build/release/laTonicaCLI(.exe)
```

Comprovació ràpida que tens Swift ben instal·lat:
```bash
swift --version              # ha de mostrar swift-5.9 o superior
```

---

## 3 · Linux — pas a pas

### Pas 1 — Instal·lar Swift
Segueix https://swift.org/install/linux/ per a la teva distribució. A Ubuntu/Debian:
```bash
sudo apt update && sudo apt install -y swiftlang   # si el teu repo el proveeix
# o bé descarga el toolchain .tar.gz de swift.org i afegeix-ne bin/ al PATH
swift --version
```

### Pas 2 — Clonar el repo
```bash
git clone https://github.com/jpuigbert/Latonicamagica.git
cd Latonicamagica/Multiplataforma
```

### Pas 3 — Compilar amb el script
```bash
./build_linux.sh
```
El script detecta que **ets a Linux** i fa `swift build -c release` directament.
El binari queda a `dist/laTonicaCLI-linux`.

### Pas 4 — Jugar
```bash
chmod +x dist/laTonicaCLI-linux
./dist/laTonicaCLI-linux
```

> **Comprovació visual:** la interfície de text usa caixes i emojis. Si es veuen
> com a `?` o quadradets, activa UTF-8: `export LANG=C.UTF-8`.

---

## 4 · Windows — pas a pas

### Pas 1 — Instal·lar Swift per a Windows
Baixa l'instal·lador `.msi` des de https://www.swift.org/download/#windows.
Durant la instal·lació **marca l'opció d'afegir Swift al PATH**.

### Pas 2 — Instal·lar Visual Studio Build Tools
SwiftPM necessita un enllaçador C++. Instal·la **Build Tools for Visual Studio**
amb el component *Desktop development with C++*.

### Pas 3 — Clonar el repo
```powershell
git clone https://github.com/jpuigbert/Latonicamagica.git
cd Latonicamagica\Multiplataforma
```

### Pas 4 — Compilar amb el script
```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows.ps1
```
Aquest script:
- Fa `chcp 65001` (UTF-8 per als accents i emojis de la consola).
- Executa `swift build -c release`.
- Copia el binari a `dist\laTonicaCLI-windows.exe`.

### Pas 5 — Jugar
```powershell
dist\laTonicaCLI-windows.exe
```

---

## 5 · Cross-compile de Linux des del Mac amb Docker

Si vols el binari Linux **sense sortir del Mac** (per provar o per adjuntar-lo a
un release):

```bash
# Cal Docker Desktop en marxa.
cd Multiplataforma
./build_linux.sh
```
Com que `uname` no és `Linux`, el script usa `Dockerfile.linux` (imatge
`swift:5.9-jammy`), compila dins del contenidor i n'extreu el binari a
`dist/laTonicaCLI-linux`.

---

## 6 · Taula de problemes freqüents

| Símtoma | Plataforma | Causa i solució |
|---|---|---|
| `command not found: swift` / `swift no es reconeix` | Linux / Windows | El toolchain no és al PATH. Afegeix `…/swift/usr/bin` (Windows: `C:\Program Files\Swift\usr\bin`) al PATH i reobre la terminal. |
| `link.exe not found`, errors d'enllaç | Windows | Falta **VS Build Tools** amb *Desktop development with C++*. |
| PowerShell no executa el `.ps1` | Windows | Política d'execució. Fes servir `-ExecutionPolicy Bypass` o `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. |
| `docker: permission denied` | Mac/Linux (Docker) | Afegeix l'usuari al grup docker (`sudo usermod -aG docker $USER`) i reobre sessió. |
| `redefinition of module 'SwiftBridging'` | macOS | CLT amb SDK desfasat. `build_app.sh` i `build_cli_mac.sh` ja ho resolen amb l'overlay VFS; no executis `swiftc` a mà sense el flag `-vfsoverlay`. |
| Emoji/accents com a `?` | Totes | Terminal sense UTF-8. `export LANG=C.UTF-8` (Linux/macOS) o `chcp 65001` (Windows). |
| `.exe` no arrenca en un altre equip | Windows | El destí necessita el runtime Swift. Proveu distribuir-lo des d'un equip amb la mateixa toolchain o bé documenteu el requisit. |
| L'app macOS no s'obre (Gatekeeper) | macOS | Signatura ad-hoc. Clic dret → Obre, o treu atributs quarentena amb `xattr`. |

### Comprovació d'embarcament (smoke test)
Després de compilar, arrenca el CLI i comprova que:
1. Imprimeix la capçalera `🦄 LA TÒNICA MÀGICA 🦄`.
2. Mostra una paraula i les 4 opcions numerades.
3. Responder `1`-`4` + Intro dona puntuació correcta i `p` mostra el marcador.

Si falla la compilació a Linux o Windows, ** obre una [Issue](../../issues)**
amb: sistema operatiu i versió, sortida de `swift --version` i el missatge
d'error complet.
