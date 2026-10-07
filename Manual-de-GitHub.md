# Manual de GitHub

Com es gestiona aquest repositori a GitHub. Pensat per a qui hi treballa des del
Mac (i per a qui ho fa des de Linux/Windows amb Git instal·lat).

## El repositori

- URL: `https://github.com/jpuigbert/Latonicamagica`
- Conté el codi font, els scripts de compilació i aquesta **wiki**.
- La **pestanya Wiki** és un repositori Git separat:
  `Latonicamagica.wiki.git`.

## Flux bàsic de treball (branques + PR)

```bash
# 1. Clonar (només la primera vegada)
git clone https://github.com/jpuigbert/Latonicamagica.git
cd Latonicamagica

# 2. Crear una branca per a la teva cambia
git switch -c feature/so-nou-encert

# 3. Treballar, guardar canvis en commits petits i descriptius
git add LaTonicaEnCadena/Services/MusicService.swift
git commit -m "Musica: afegeix efecte de campana a l'encert"

# 4. Pujar la branca i obrir una Pull Request
git push -u origin feature/so-nou-encert
```

Després, a la web de GitHub: **Compare & pull request** → revisa el *diff* →
**Create pull request**. Un cop aprovada, **Squash and merge** a `main`.

## Regles de commit (conventional commits)

Prefix curt + descripció en català:
- `feat:` funcionalitat nova  ·  `fix:` correcció d'error  ·  `docs:` documentació
- `build:` scripts de compilació  ·  `chore:` manteniment

Exemple: `fix(cli): evita bucle infinit quan el diccionari s'esgota`.

## Què hi ha dins i què no (`.gitignore`)

S'ignoregen deliberadament els **artefactes de compilació** i els logs:
`.build/`, `build/`, `build-install/`, `Multiplataforma/dist/`, `*.log`,
`Packaging/clt_overlay.yaml` (generat), `.DS_Store`. Només es puja **codi font i
documentació**. Els binaris es publiquen com a **assets d'un release**, no al
repo (vegeu [Manual de Releases](Manual-de-Releases)).

## Issues (informes d'error i millores)

Per reportar un problema de compilació a Linux/Windows, obre una
**Issue** amb:
1. Sistema operatiu i versió.
2. Sortida de `swift --version`.
3. El missatge d'error **complet** del script de compilació.
4. Passos per reproduir-ho.

## Etiquetes (labels)

Consell: crea labels com `bug`, `enhancement`, `documentation`,
`build-linux`, `build-windows` per classificar issues i PR.

## Editar la wiki des de la línia de comandes

```bash
git clone https://github.com/jpuigbert/Latonicamagica.wiki.git
cd Latonicamagica.wiki
# edita o afegeix fitxers .md (el nom del fitxer = el títol de la pàgina)
git add . && git commit -m "docs: actualitza guia de compilació" && git push
```
Els enllaços entre pàgines usen el títol exacte, p. ex. `[Arquitectura](Arquitectura)`.
