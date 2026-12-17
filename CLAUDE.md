# Modello 3D – P.zza S. Spirito 3 (Firenze)

Indice di tutte le app: `K:\Il mio Drive\Le mie app.md`. Scritto il 17/12/2026.

## A cosa serve
Modello 3D interattivo, nel browser, dell'appartamento di P.zza S. Spirito 3 a Firenze, nella "Soluzione D" con le finiture del **capitolato FIP**. Serve a vedere e confrontare scelte di progetto: arredi, luci, colori, soluzioni per la nicchia, il bagno.

- Online: https://filippodecarlo-cloud.github.io/Santo-Spirito/
- Repository: `filippodecarlo-cloud/Santo-Spirito` (pubblico, GitHub Pages dal ramo `main`, radice)
- Cartella locale: `K:\Il mio Drive\01 IO\GitHub\Santo Spirito\Santo-Spirito`
- Link anche nella scheda "Personale" di https://filippodecarlo-cloud.github.io/app.html

## Come si avvia
Basta aprire `index.html` nel browser (doppio clic va bene): non c'è build. Serve internet, perché Three.js 0.160 arriva da `unpkg.com` tramite import map.

## File
- `index.html`: tutto. HTML del pannello, CSS e un unico `<script type="module">` (~1100 righe) con la scena Three.js.
- Non ci sono immagini: tutte le texture (parquet, Calacatta, mattoni, rosette del soffitto…) sono disegnate su `<canvas>` all'avvio. Le venature del marmo usano `Math.random()`, quindi cambiano un po' a ogni apertura.

## Com'è fatto il codice (in ordine)
1. Texture procedurali e materiali (`customMaterials` = i materiali che si ricolorano dalla scheda Colori).
2. Costanti di quota in metri: `H_SOG` 4,01 (altezza soggiorno), `H_CUC` 3,83, `Y_SOP` 1,58 (piano del soppalco), `X_EST`, `Z_*` (limiti di bagno, soppalco, scala). Asse X = ovest→est, asse Z = nord→sud, Y = altezza.
3. Geometria, a blocchi commentati: pavimenti e battiscopa, solaio del soppalco, sottosoppalco con muretti da 8 cm e dispensa recuperata, pareti nord/est/ovest/sud, nicchia scavata (5 varianti, `nicheVariants`), lavatoio con oblò, soffitto a travi con bottoncini a scacchiera, scala, bagno FIP (doccia Kronos "saloon", Ceraline, vaso I.Life S, placca TECEnow, lavabo tondo Ø35, specchio `Reflector` vero).
4. Porte (`createDoor`, oggetto `doors`): si aprono cliccandole nel 3D o dai bottoni.
5. Arredi spostabili (`registerFurniture`): frigo, scrivania ribaltabile, sedia, armadi, divano, tavolo sotto l'arco, cucina, letto, comodini, fan coil… Si selezionano col clic e si muovono con `TransformControls`.
6. Luci: 8 circuiti (`registerCircuit`) con accensione, intensità e temperatura in kelvin; scenari in `lightPresets`; luce esterna con `setEnvMode` (reale / notte / tecnica).
7. Colori: `colorConfig` (selettori) e `palettes` (stili rapidi).
8. Viste preimpostate (`presets` + `goToView`), etichette 3D, modalità "Cammina" in prima persona (`updateFP`, con salita automatica su scala e soppalco).

## Regole decise dall'utente (ricavate dalla storia)
- Le finiture seguono il capitolato FIP: pareti bagno Calacatta 60×120, parquet Essential Oak 19×123 posato trasversale in tutta la casa (anche nel bagno, escluso il piatto doccia), battiscopa RAL 9010.
- Bagno: rubinetteria doccia Ceraline sul lato lungo est; lavabo **tondo** Ø35.
- Pavimento bagno: di base parquet (capitolato); nella scheda Colori si può scegliere in alternativa Calacatta (come le pareti) o Calacatta Oro, lastre 60×120 con il lato lungo lungo la stanza (`setBathFloorMode`). Il colore di fondo segue "Pareti Bagno".
- Soffitto a scacchiera: un bottoncino sì e uno no.
- Nicchia: per default "Specchio + LED", colonne verniciate del colore della parete.

## Come provare
Non ci sono dati da proteggere: nulla viene salvato (né `localStorage` né server). Ricaricando la pagina tutto torna allo stato iniziale. Per provare una modifica apri il file locale nel browser.

Nel browser interno di Claude il file aperto direttamente non carica Three.js (risorse esterne bloccate): usa il server di prova `santo-spirito` definito in `..\.claude\launch.json` (cartella sopra il repository; `python -m http.server 8765`). Se il riquadro del browser è nascosto la scena 3D non si disegna.

## Come pubblicare
`git pull`, modifica, commit come `filippodecarlo-cloud@users.noreply.github.com`, `git push` su `main`. GitHub Pages si aggiorna in un minuto circa.

## Storia
- 23/11–02/12/2026: sviluppato dentro `filippodecarlo-cloud.github.io`, cartella `santo-spirito/` (primo modello, parquet trasversale, progetto illuminotecnico, bagno con doccia saloon, scrivania ribaltabile, 5 idee per la nicchia, specchio riflettente, sottosoppalco, soffitto a scacchiera, poi capitolato FIP e versione compattata).
- 02/12/2026: spostato nel repository dedicato `Santo-Spirito`; la cartella nel sito principale è stata cancellata (il vecchio indirizzo `/santo-spirito/` dà 404).
- 17/12/2026: scritto questo file. Aggiunta la scelta del pavimento bagno (Parquet / Calacatta / Calacatta Oro).
