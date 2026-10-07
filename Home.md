# 🦄 La Tònica Màgica — Wiki

Benvingut a la wiki del projecte. Aquí trobaràs la documentació ampliada de
**La Tònica Màgica**, un joc educatiu per aprendre la **síl·laba tònica** en
català (paraules agudes, planes, esdrúixoles i sobresdrúixoles).

> ⚠️ Nota important: el projecte es desenvolupa en un **Mac**. La versió macOS
> està plenament verificada. Les versions **Linux i Windows** comparteixen el
> mateix nucli i tenen scripts de compilació, però no s'han executat en
> maquinari real d'aquestes plataformes. La wiki explica el procés **pas a pas**
> amb resolució de problemes per si alguna cosa no acaba de funcionar.

## Pàgines de la wiki

| Pàgina | Contingut |
|---|---|
| [Com funciona el joc](Com-funciona-el-joc) | Mecànica, regles sil·làbiques i modes de joc |
| [Arquitectura](Arquitectura) | Estructura del codi, MVVM i nucli compartit |
| [Guia d'usuari](Guia-d'usuari) | Manual complet de l'app (jugadors, sons, fons) |
| [Compilació i distribució](Compilació-i-distribució) | **Pas a pas per compilar a macOS, Linux i Windows** + problemes freqüents |
| [Manual de GitHub](Manual-de-GitHub) | Com es gestiona aquest repositori (branques, PR, issues) |
| [Manual de Releases](Manual-de-Releases) | Com es publiquen versions i binaris |

## Inici ràpid

```bash
# App de macOS (des del Mac):
./build_app.sh

# CLI (macOS / Linux / Windows, amb Swift 5.9+):
cd Multiplataforma && swift run laTonicaCLI
```

Per a qualsevol dubte de compilació en altres plataformes, ves a
[Compilació i distribució](Compilació-i-distribució).
