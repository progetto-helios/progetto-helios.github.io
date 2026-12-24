# Progetto Helios

Mappa concettuale interattiva di pensatori, tutta in un unico file: `helios.html`. Si apre con un doppio clic: non serve nessuna installazione né connessione.

## Scopo

Collegare autori e concetti per aiutare chi legge a capirli. La metafora visiva (gli autori sono soli, le idee pianeti, i concetti lune) serve solo a rendere l'idea. Quando la chiarezza per il lettore e la fedeltà alla metafora entrano in conflitto, vince la chiarezza.

## Autori presenti

Evola, Guénon, Nietzsche, Gentile, Spengler, Jünger, Platone, Schmitt, Heidegger, Drieu La Rochelle, Codreanu, Degrelle, Bardèche, Locchi, de Benoist, Raspail, Venner, Faye, José Antonio Primo de Rivera, Eraclito, Maurras, Wagner, Brasillach, Mussolini, Ezra Pound.

## Come si aggiunge un autore

L'utente scrive solo il nome; tutto il resto lo prepara Claude, nell'oggetto `DATA` all'inizio dello script.

1. **`DATA.pensatori`**: aggiungere un oggetto con questi campi:
   - `id`, `nome`, `anni`, `colore`, `coloreBordo`;
   - `bio` e `nota`: la nota è storica e neutra, sugli aspetti controversi;
   - `opere`: coppie `[titolo, anno]`;
   - `idee`: circa 8, ciascuna con `nome`, `colore`, `size`, `desc`, `opere` e `lune` (2–3 per idea, ognuna con `nome`, `desc` e `testo`): `desc` è una frase breve sempre visibile, `testo` è l'approfondimento di 40–60 parole che si apre toccando la luna (che cosa significa il concetto, da dove viene, che ruolo ha nell'idea). Il lettore non ha per forza una formazione classica: spiegare i termini, usare esempi concreti, segnalare critiche e dubbi. Se un dato non è sicuro, scrivere meno invece di riempire;
   - `influenze`: con `id` se l'autore ha già un sistema proprio, così l'astro lontano viene nascosto.

   Non servono coordinate: la disposizione è automatica.
2. **`DATA.legami`**: i ponti tra autori, solo dove esiste un rapporto storico documentato.
   - Influenza (predefinita): `{ da, a, titolo, desc, divergenze }`.
   - Affinità e contrasto: `tipo: "affinita"`, con in più `convergenze`.
3. **`DATA.concetti`**: i legami tra idee di autori diversi, `{ da: "id/Nome idea", a: "id/Nome idea", tipo, nota }`.
   - I tipi sono `eredita` (da → a), `affine` e `contrasto`.
   - Il nome dell'idea deve coincidere esattamente con quello scritto in `idee`; se non coincide, nella console compare un avviso.
4. **`DATA.argomenti`**: aggiungere la voce del nuovo autore in **ogni** argomento (se manca, la console avvisa) e, se servono, i suoi `legami` sul tema.
5. Verificare nel browser che la console non mostri errori, poi riassumere in italiano.

## Come si aggiunge un argomento

Gli argomenti stanno in `DATA.argomenti`; la schermata si disegna da sola e, con due o più argomenti, compare il selettore. Meglio pochi e ben scelti (6–8 al massimo).

- `id`, `nome`, `colore`, `domanda`, `desc`.
- `posizioni`: circa 5 atteggiamenti possibili verso il tema, dal più vicino al più distante, `{ id, nome, colore, desc }`.
- `voci`: una per ogni autore della mappa, `{ autore, posizione, peso, idea, sintesi, testo, opere }`.
  - `peso`: 3 centrale, 2 presente, 1 marginale, 0 nessuna posizione diretta (senza `posizione`). Non attribuire a un autore un pensiero che non ha: in quel caso usare 0.
  - `idea`: nome esatto dell'idea più vicina nella mappa.
  - `testo`: 40–60 parole, con le stesse regole del `testo` delle lune.
- `legami`: `{ da, a, tipo, nota }` tra autori, con gli stessi tipi di `DATA.concetti`.

## Funzioni della pagina

- **Schermata Argomenti** (selettore Autori | Argomenti): l'argomento è il sole, ogni posizione è un'orbita (nell'ordine scritto in `posizioni`: la prima è la più vicina, cioè la più favorevole) e gli autori sono pianeti che girano tutti alla stessa velocità, con angoli calcolati per non sovrapporre i nomi. La grandezza dice quanto il tema conta per l'autore. Passando su un autore si accendono i suoi legami; il clic apre la sua voce. Sotto i 900 px diventa un elenco.
- **Disposizione automatica a forze**: i ponti e i legami avvicinano gli autori, gli autori più collegati vanno verso il centro. Ogni nuovo autore può riorganizzare la mappa.
- **Ponti tra autori**: curvatura e posizione delle etichette sono calcolate in automatico.
- **Legami tra idee**: passando il mouse su un'idea si accendono i suoi legami verso gli altri autori e le idee non collegate si attenuano.
- **Pannello laterale**: per autori, idee, ponti e influenze, con i pulsanti «Vai a»; nel pannello di un autore le idee dell'elenco sono cliccabili; nel pannello di un'idea le lune si aprono per leggere l'approfondimento, e arrivando dalla ricerca di un concetto la sua luna è già aperta. Aprendo un'idea da un collegamento o dalla ricerca, la vista si avvicina al pianeta e le orbite rallentano finché l'idea resta aperta.
- **Ricerca globale** (tasto `/` oppure `Ctrl+K`): ignora gli accenti e cerca in autori, idee, concetti, opere, influenze, ponti e legami.
- **Legenda** riducibile, pulsanti Pausa e Centra.
- **Smartphone** (larghezza fino a 700 px): il pannello sale dal basso, si espande toccando la maniglia e si trascina con il dito (giù per chiuderlo, su per espanderlo); la ricerca occupa tutta la larghezza; si trascina con un dito e si fa lo zoom pizzicando con due. I legami di un'idea si accendono toccandola.

## Stile dei contenuti

- Italiano, tono neutro e accademico.
- Nessuna citazione letterale lunga: solo parafrasi.

## Pubblicazione

- Il sito è su GitHub Pages: https://progetto-helios.github.io/ (account `progetto-helios`). Dopo ogni modifica: commit e `git push`.
- A ogni pubblicazione aumentare di uno la riga `versione N · data` in fondo alla legenda: serve a chi legge per capire se il browser mostra la pagina aggiornata, perché GitHub Pages la tiene in cache fino a 10 minuti.
