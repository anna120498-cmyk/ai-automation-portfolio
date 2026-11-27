# Reporting budget–consuntivo con commento AI

**Dai file Excel a una dashboard del periodo, con calcoli verificabili e commento da revisionare.**

**Stato:** prototipo dimostrativo eseguito in n8n Cloud su dati fittizi. La configurazione su un cliente reale richiede l’analisi delle sue esportazioni e delle sue regole gestionali.

[Workflow n8n](workflow.json) · [Guida all’importazione e schema degli input](GUIDA.md)

[![Dashboard del periodo febbraio–marzo 2025](assets/dashboard-preview.png)](assets/dashboard-full.png)

## Il problema

Il responsabile amministrativo prepara il report confrontando un budget Excel con un’esportazione del gestionale. Conti e centri possono avere codici diversi dalle voci del report: prima del confronto occorre associarli e verificare i dati.

## Il percorso automatizzato

```mermaid
flowchart LR
  A[Budget Excel] --> D[Controlli e mappatura]
  B[Consuntivo del gestionale] --> D
  C[Mappatura conti e centri] --> D
  D --> E[Selezione del periodo e confronto]
  E --> F[Sintesi numerica]
  F --> G[Commento AI da verificare]
  F --> H[Dashboard HTML]
  G --> H
```

Il calcolo di totali, scostamenti e segnalazioni è eseguito con regole JavaScript. L’AI riceve i risultati già calcolati e prepara un commento sintetico.

## Cosa si può fare nella demo

- Caricare i tre file e scegliere uno o più mesi, anche non consecutivi, oppure l’intero anno disponibile.
- Associare i conti e i centri alle voci gestionali; segnalare codici sconosciuti, dati mancanti e duplicati.
- Confrontare budget e consuntivo sullo stesso periodo.
- Consultare ricavi, costi, margine e scostamento del margine.
- Filtrare la dashboard per centro, cercare una voce e visualizzare anche le voci sotto soglia.
- Leggere il commento AI, riferito all’intera azienda e identificato come bozza da verificare.
- Stampare la vista dal browser o salvarla in PDF.

## Dati dimostrativi

Il dataset rappresenta un’azienda industriale fittizia: tre linee di business e un centro per i costi comuni, 12 mesi del 2025 e 300 righe mensili. I tre input separano budget, saldi del consuntivo e mappature di 13 conti e 4 centri.

Le schermate presentano **febbraio e marzo 2025**:

| Indicatore del periodo | Budget | Consuntivo |
| :--- | ---: | ---: |
| Ricavi | 3.700.000 € | 3.662.900 € |
| Costi | 3.525.000 € | 3.528.100 € |
| Margine | 175.000 € | 134.800 € |

**Scostamento del margine: −40.200 €.** Le quattro segnalazioni applicano le soglie della demo agli importi aggregati del periodo. Si tratta di valori di prova, non di risultati economici ottenuti per un cliente.

## Regole e verifiche

| Controllo | Comportamento verificato |
| :--- | :--- |
| Riconciliazione degli input | Le 300 righe di budget e consuntivo sono state confrontate con il dataset originale. |
| Periodi | Provati un mese, due mesi, mesi non consecutivi e anno intero. Un mese richiesto assente viene segnalato. |
| Importi e chiavi | Provati casi di budget mancante, consuntivo mancante, duplicati e budget zero. |
| Segni | Scostamento = consuntivo − budget. L’impatto sul margine inverte il segno per i costi. |
| Aggregazione | Prima si sommano gli importi dei mesi selezionati, poi si ricalcolano percentuali e soglie. |
| Dashboard | Verificati caricamento, filtro per centro, ricerca, visualizzazione di tutte le voci e layout mobile. |
| Commento | Revisionato un output di 133 parole: corretta distinzione tra margine e scostamento, cause formulate come verifiche. |

Le verifiche riguardano il prototipo e i casi osservati; non equivalgono a un collaudo su un gestionale reale o a una garanzia generale di accuratezza dell’AI.

## Limiti attuali e passo successivo

- L’acquisizione avviene tramite caricamento di file; il collegamento diretto al gestionale non è incluso nella demo.
- Il margine è ricavi meno i costi presenti nel dataset: non è definito come utile netto.
- Le soglie dimostrative sono 5% e 5.000 € in valore assoluto, entrambe richieste, con gestione specifica del budget zero.
- Il commento richiede revisione umana. Il filtro per centro aggiorna numeri e grafici; il commento mantiene esplicitamente il perimetro aziendale.
- La dashboard è un file generato a ogni esecuzione. Un link condiviso sempre aggiornato richiede una pubblicazione separata.
- Tempo risparmiato, costi di esercizio e affidabilità operativa saranno misurati su un pilota reale.

Il passo successivo proposto è un pilota su una società, un formato di budget e un formato di consuntivo, con riconciliazione e confronto del tempo di preparazione rispetto al processo manuale.

## Materiali di questa scheda

- [Workflow n8n completo della demo](workflow.json), con codice e prompt; credenziale e riferimenti all’istanza rimossi.
- [Guida alla configurazione](GUIDA.md), schema dei tre file Excel e verifiche sulla copia pubblica.
- [Anteprima della dashboard](assets/dashboard-preview.png).
- [Schermata completa](assets/dashboard-full.png).
- Descrizione del flusso, regole, verifiche e limiti riportati in questa pagina.

La cartella pubblica include il workflow della demo. Per eseguirlo occorrono una propria configurazione Anthropic e tre file Excel nello schema documentato. La versione originale e gli adattamenti per i clienti sono conservati separatamente.

[Torna al portfolio](../README.md)
