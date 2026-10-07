# Manual de Releases

Un **release** de GitHub és una etiqueta de versió del repo a la qual s'adjunten
**binaris precompilats** (assets) i notes de què ha canviat. Així un professor o
una família pot baixar i jugar **sense compilar res**.

## Què publica cada release

Per a La Tònica Màgica, l'ideal és adjuntar:
- **macOS**: `LaTonicaMagica-macOS.zip` (el `.app` comprimit, generat per
  `./build_app.sh`).
- **Linux**: `laTonicaCLI-linux` (de `Multiplataforma/build_linux.sh`).
- **Windows**: `laTonicaCLI-windows.exe` (de `Multiplataforma/build_windows.ps1`).
- **Codi font**: GitHub genera automàticament un `Source code (zip/tar.gz)`.

> Com que el desenvolupament és en un Mac, els binaris de Linux es poden
> obtenir amb Docker des del mateix Mac (opció B de
> [Compilació i distribució](Compilació-i-distribució)). El `.exe` de Windows
> s'ha de compilar en una màquina Windows.

## Versionat (SemVer)

Format `vMAJOR.MINOR.PATCH`, p. ex. `v1.0.0`:
- **MAJOR** — canvis incompatibles (redisseny del joc).
- **MINOR** — funcionalitat nova compatible (mode Internet, nous sons).
- **PATCH** — correccions d'errors.

La versió de l'app macOS també ve definida a `Packaging/Info.plist`
(`CFBundleShortVersionString`). Mantén l'etiqueta del release i el `Info.plist`
coherents.

## Crear un release des de la web

1. Ves a **Releases ▸ Draft a new release** (o **Create a new release**).
2. **Choose a tag** → escriu `v1.0.0` → **Create new tag**.
3. **Release title** → p. ex. *La Tònica Màgica 1.0.0*.
4. **Describe your release** → llista de canvis (es pot autogenerar amb *Auto
   generate release notes*).
5. **Attach binaries** → arrossega el `.zip` de macOS i els binaris de
   Linux/Windows.
6. (Opcional) marca *Set as a pre-release* si és una versió de prova.
7. **Publish release**.

## Crear un release des de la línia de comandes (CLI de GitHub, `gh`)

```bash
# 1. Compila i empaqueta el binari de macOS des del Mac
./build_app.sh /tmp/LTM-out
cd /tmp/LTM-out && zip -r -y LaTonicaMagica-macOS.zip "La Tònica Màgica.app"

# 2. Comprova que l'etiqueta no existeix i publica el release amb l'asset
gh release create v1.0.0 /tmp/LTM-out/LaTonicaMagica-macOS.zip \
  --repo jpuigbert/Latonicamagica \
  --title "La Tònica Màgica 1.0.0" \
  --notes "Primera versió pública: joc de la síl·laba tònica per a macOS, Linux i Windows."

# 3. Afegeix més assets a un release existent (per exemple el binari Linux)
gh release upload v1.0.0 Multiplataforma/dist/laTonicaCLI-linux \
  --repo jpuigbert/Latonicamagica --clobber
```

## Etiquetar un commit ja publicat

Si prefereixes marcar primer i publicar després:
```bash
git tag -a v1.0.0 -m "La Tònica Màgica 1.0.0"
git push origin v1.0.0
```
Després, a la web, **Draft a release** sobre l'etiqueta `v1.0.0` i adjunta-hi
els assets.

## Bones pràctiques

- **No** pugis binaris al repositori (fan que el clonatge sigui pesat); va a
  l'apartat d'assets del release.
- Publica **notes llegibles**: què s'ha afegit/corregit, no un llistat de
  commits en brut.
- Cada release hauria de correspondre a un **tag** i a una **versió al
  `Info.plist`**.
- Si un release té un error, es pot **esborrar i tornar a crear** la mateixa
  etiqueta, o editar els assets amb `gh release upload ... --clobber`.
