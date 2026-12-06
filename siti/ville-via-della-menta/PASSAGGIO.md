# Passaggio di consegne – Sito delle Ville di Via della Menta

Stato al 2026-12-06, per riprendere il lavoro in una nuova chat. Dettagli tecnici e istruzioni d'uso in
[LEGGIMI.md](LEGGIMI.md).

## Dove si trova
- Ramo: `claude/intelligent-mendel-kh8fj7` del repository `andreloi887-dot/arch_agents`, cartella `siti/ville-via-della-menta/`.
- Anteprima privata (bozza): https://claude.ai/artifact/Lm6Lne9s8nth393QJswYgh. Si aggiorna ripubblicando
  `index.html` con gli altri file della cartella.
- In locale: `python -m http.server 8000` dalla cartella, poi `http://localhost:8000`.

## Decisioni prese da Andrea
| Tema | Scelta |
|---|---|
| Obiettivo | Vetrina + contatti. La vendita si chiude di persona |
| Prezzi | Mai pubblici ("su richiesta"); ogni villa mostra lo stato: disponibile / in trattativa / venduta |
| Pubblicazione | Sito statico (HTML/CSS/JS senza server), dove pubblicarlo si decide dopo |
| Stile | Dinamico come il reel di riferimento (collective.ia, "Dúplex Bernabéu"): scena ferma, lo scorrimento muove la camera dentro la casa |
| Percorsi | **Uno per villa**, ognuno nella pagina della villa, più uno d'insieme facoltativo in apertura del sito |
| Render | **Unreal Engine 5**, coerente con la filiera di [PROCEDIMENTO.md](../../PROCEDIMENTO.md) |
| Ordine dei lavori | Prima tutta l'architettura del sito (fatta), poi i render |

## Cosa è fatto
- Pagina principale e pagina della villa (`villa.html?id=…`), riempite da `dati.js`.
- Percorso guidato dallo scorrimento (`percorso.js`): disegna fotogrammi su una tela, li carica a passate sempre
  più fitte, ha didascalie degli ambienti e una barra di avanzamento.
- Tappa "cartello": pannello chiaro a tutto schermo con camere, bagni, piani e posti auto e il titolo
  "Saliamo al piano superiore". Copre i cambi di piano, così la scala non va resa.
- Segnaposto animato finché mancano i fotogrammi (solo in bozza). Fuori bozza, oppure con "riduci movimento",
  resta una copertina ferma.
- Galleria di render e interni, planimetrie, PDF della villa, modulo con la villa già selezionata, villa
  venduta gestita, planimetria del lotto dal perimetro di progetto.
- `prepara_percorso.sh nome video|sequenza [fotogrammi] [verticale]`: fotogrammi WebP per desktop e telefono.
- Provato in Chromium su desktop e telefono, anche con fotogrammi veri da un video di prova: nessun errore.

## Cosa manca, in ordine
1. **Planimetrie delle ville** (da Edificius): servono per definire il tragitto della camera ambiente per ambiente.
2. **Prova Unreal su una villa e un piano**, per misurare tempi e qualità prima dei cinque percorsi.
   Impostazioni: niente sfocatura di movimento, esposizione fissa, camera su binario a velocità costante,
   grandangolo, sequenza di 180–240 immagini a 1920 × 1080 più la versione verticale per il telefono.
   Prima vanno fatti materiali PBR, luci e arredo degli interni (oggi il progetto ha i colori di Edificius).
3. **Dati delle quattro ville**: superficie, giardino, piani, camere, bagni, posti auto, classe energetica di
   progetto, due righe di descrizione per ciascuna.
4. **Contatti**: chi vende, telefono, email; servizio di inoltro del modulo (Formspree o simili) per la pubblicazione.
5. **Capitolato** e data di consegna prevista.
6. **Informativa privacy**: obbligatoria prima di pubblicare, perché il modulo raccoglie dati personali.
7. Testi di `index.html` da confermare (frasi sulla zona e sui collegamenti scritte da Claude, non verificate).
8. Didascalie dei percorsi da riposizionare sui fotogrammi veri; poi `bozza: false`.

## Lavorare in locale sul PC (Windows)
- Anteprima: doppio clic su `index.html` basta; con `python -m http.server 8000` dalla cartella si prova come online.
- `prepara_percorso.sh` è uno script bash: su Windows si lancia da Git Bash, con FFmpeg nel PATH
  (`winget install Gyan.FFmpeg`). Unreal, Edificius e i render stanno sul PC: le sequenze vanno copiate o
  indicate con il loro percorso.
- Fotogrammi e render pesano: prima di metterli in git va deciso se versionarli o tenerli fuori (`.gitignore`).

## Da sapere
- Non verificato: il passaggio dalla pagina principale a `villa.html` dentro l'anteprima pubblicata su claude.ai
  (in locale funziona).
- Instagram non era raggiungibile dalla sessione cloud; in locale potrebbe esserlo, altrimenti si passa una registrazione dello schermo.
- Il sito sta in questo repository di strumenti; quando va online conviene un repository suo.
- Peso atteso: 10–20 MB per percorso su desktop, circa la metà su telefono; ogni pagina carica solo il proprio.
