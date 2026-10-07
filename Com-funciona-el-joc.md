# Com funciona el joc

**La Tònica Màgica** ensenya a col·locar la **síl·laba tònica** (la síl·laba on
sona més fort la veu) en paraules catalanes.

## Les quatre classes de paraules

| Tipus | Posició de la tònica (comptant des del final) | Exemple | Explicació del joc |
|---|---|---|---|
| **Aguda** | 1a (última síl·laba) | `ca · MÍ` | la síl·laba tònica és l'última |
| **Plana** | 2a (penúltima) | `MU · SI · ca` | la síl·laba tònica és la penúltima |
| **Esdrúixola** | 3a (antepenúltima) | `PA · gi · na` | la síl·laba tònica és l'antepenúltima |
| **Sobresdrúixola** | 4a o superior | `RÀ · pi · da · ment` | la tònica va abans de l'antepenúltima |

> Aquestes definicions viuen al codi a `TipusTonica.explicacio` i són exactament
> el text que el joc mostra com a retroalimentació quan s'erra la resposta.

## Torn a torn

1. El joc tria una paraula (aleatòria, sense repetir-ne cap fins a esgotar el
   diccionari).
2. El jugador actiu selecciona un dels quatre tipus.
3. Prem **Intro (⏎)** per validar:
   - **Encert** → +1 punt i so d'encert 🌟.
   - **Error** → missatge explicant per què la paraula és del tipus correcte.
4. Prem **Intro** una altra vegada per passar al torn del jugador següent.
5. Controls addicionals: **Reinicia** (posar tothom a 0) i **Afegeix/Treu**
   jugadors.

## Jugadors

- Es juga **en cadena** (torns rotatoris) entre **1 i 6 jugadors**.
- Cada jugador rep un nom temàtic màgic: Fada 🌸, Unicorni 🦄, Sirena 🧜‍♀️,
  Drac 🐉, Gnomo 🍄, Estrella ⭐. Si se n'afegeixen més, «Jugador N 🎈».

## Dos modes d'obtenció de paraules

- **Mode local (per defecte)**: usa `DiccionariLocal`, un recull d'unes 160
  paraules prèviament classificades i verificades. Funciona **sense Internet**.
- **Mode Internet** (interruptor «🌐 Buscar paraules noves a Internet»):
  consulta paraules candidates a l'API i n'esbruna el tipus des de la
  transcripció fonètica. Si la xarxa falla, cau automàticament al mode local
  amb un avís.

## So i música

Quatre moments del joc tenen efecte sonor (encert, error, canvi de torn,
reinici) i hi ha música de fons. Tots els sons es poden personalitzar (vegeu
[Guia d'usuari](Guia-d'usuari)). Si l'usuari no tria res, el joc **sintetitza
uns WAV per defecte** a la primera arrencada, de manera que sempre sona alguna cosa.
