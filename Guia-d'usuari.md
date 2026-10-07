# Guia d'usuari

Manual complet de l'app de macOS **La Tònica Màgica**. (La versió CLI comparteix
la mecànica de joc, però amb entrada per teclat numèric.)

## Pantalla principal

De dalt a baix:
- **Capçalera** amb el títol i el botó **⚙️ Música i sons**.
- **Marcador**: puntuació de cada jugador, amb el torn actual ressaltat.
- **La paraula** del torn, en gran.
- **Els quatre botons de classificació**: Aguda 🔥 / Plana 🌿 / Esdrúixola 🎈 /
  Sobresdrúixola 🚀.
- **Zona de retroalimentació**: missatge d'encert o d'error amb l'explicació.
- **Controls**: Validar / Següent torn, Reinicia, i Afegeix/Treu jugadors.

## Jugar

1. La paraula apareix sola. El jugador actiu (resaltat al marcador) tria un tipus.
2. Prem **Intro** (o el botó *Validar*) per comprovar la resposta.
   - Si és correcta: suma 1 punt i sent el so d'encert.
   - Si no: l'app t'explica per què la paraula és d'un altre tipus.
3. Prem **Intro** de nou per passar al torn seguent.

## Gestió de jugadors (1 a 6)

- **Afegeix** (+) un jugador nou; rep el primer nom màgic lliure.
- **Treu** (−) elimina l'últim jugador (mai es baixa d'1).
- Si el jugador eliminat era l'actiu, el torn es reajusta a l'inici.
- **Reinicia** posa tothom a 0 punts i torna a començar.

## Música, sons i efectes

Obre el panell **⚙️ Música i sons** (o menú **Joc ▸ Configura els sons…**,
drecera **⌘,**):
- **Música de fons**: activa o desactiva; pots triar la teva pista (es posa en
  bucle).
- **Quatre efectes** (encert 🌟, error 💭, canvi de torn ➡️, reinici 🔄): cadascun
  accepta un fitxer de so propi (WAV/MP3). Si no en tries cap, el joc usa els
  **sons per defecte** generats per síntesi.
- Hi ha interruptors globals per **silenciar la música** i **silenciar els
  efectes** a part.

## Fons de pantalla

En el mateix panell pots triar una **imatge de fons**. L'app la **copia** a
`~/Library/Application Support/LaTonicaEnCadena/`, així que es conserva encara
que moguis o esborris l'original.

## Mode Internet

L'interruptor **«🌐 Buscar paraules noves a Internet»** fa que cada torn es
consulti una paraula a un diccionari en línia i se n'esbruni el tipus a partir
de la pronúncia. Avantatges i limitacions:
- ✅ Paraules noves cada partida.
- ⚠️ Cal connexió. Si falla, l'app avisa i **torna al diccionari local**.
- ⚠️ La classificació automàtica depèn que el diccionari en línia tingui
  transcripció fonètica de la paraula; si no, usa una heurística que pot errar.

## Dreceres de teclat

| Tecla | Acció |
|---|---|
| **Intro / ⏎** | Validar resposta; si ja està resposta, següent torn |
| **⌘,** | Obre *Configura els sons…* |

## On es desa l'estat

Els sons per defecte, la còpia del fons i la preferència de ruta del fons es
guarden a `~/Library/Application Support/LaTonicaEnCadena/` i a `UserDefaults`.
Per tornar a un estat de fàbrica, esborra aquesta carpeta.
