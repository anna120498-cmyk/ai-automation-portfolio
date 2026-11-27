# Importazione e configurazione della demo

[Torna alla scheda del progetto](README.md) · [Workflow JSON](workflow.json)

## Cosa contiene

`workflow.json` contiene i 15 nodi della demo: modulo di caricamento, lettura Excel, unione degli input, mappatura, confronto, sintesi del periodo, generazione del commento e creazione del file HTML. Codice JavaScript e prompt sono inclusi nei nodi.

La copia pubblica non include la credenziale Anthropic, gli identificativi del workflow e dell’istanza di origine o dati di esecuzione salvati. Il workflow è disattivato. Il webhook del modulo ha un nuovo identificativo.

I tre file Excel di input non sono inclusi in questa cartella: devono rispettare lo schema descritto sotto. Le schermate nella scheda del progetto provengono dal dataset dimostrativo, con dati fittizi.

## Prima esecuzione in n8n

1. Crea un nuovo workflow in un ambiente n8n con supporto ai nodi presenti nell’esportazione. La demo originale è stata eseguita in n8n Cloud; la versione esatta dell’istanza non è registrata nel JSON.
2. Dal menu del workflow scegli **Import from File** e seleziona `workflow.json`. I nomi delle voci possono cambiare con la versione di n8n. Vedi la [guida ufficiale all’importazione](https://docs.n8n.io/workflows/export-import/).
3. Apri **Anthropic Chat Model** e collega una tua credenziale Anthropic. La chiave va nel gestore credenziali di n8n. Vedi la [configurazione ufficiale](https://docs.n8n.io/integrations/builtin/credentials/anthropic/).
4. Nello stesso nodo scegli un modello disponibile per il tuo account. L’identificativo presente nell’esportazione potrebbe non essere disponibile nella tua istanza. Le chiamate al modello richiedono accesso API e possono generare costi.
5. Prepara i tre file Excel con lo schema seguente. Mantieni i nomi dei nodi: il codice li usa per recuperare i dati.
6. Avvia **Execute Workflow** e usa il modulo di test di **Caricamento dei file**. Carica tutti e tre i file, scegli il periodo e invia il modulo. Il [Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/) distingue esecuzione del singolo nodo ed esecuzione dell’intero workflow.
7. Al termine apri **Prepara report HTML**, scarica il file dall’output binario e aprilo nel browser. Il modulo non restituisce automaticamente la dashboard al visitatore.

Per la prima prova usa dati fittizi. L’importazione della copia pubblica in una seconda istanza Cloud non è stata verificata: potrebbe richiedere adeguamenti alle versioni dei nodi.

## Schema dei file Excel

Prima riga con le intestazioni esatte, importi come celle numeriche e date lette come testo ISO (`2025-06` o `2025-06-01`). Se l’estrazione restituisce numeri seriali Excel per le date, normalizzali prima dei nodi di calcolo. Mantieni coerenti maiuscole, spazi e denominazioni.

| File caricato nel modulo | Foglio letto | Colonne richieste dal codice |
| --- | --- | --- |
| **Budget annuale** | Primo foglio | `Mese`, `Centro`, `Voce`, `Tipo`, `Budget_EUR` |
| **Consuntivo contabile** | Primo foglio | `Periodo`, `Codice_conto`, `Codice_centro`, `Saldo_EUR` |
| **Mappatura conti e cdc** | `Conti` | `Codice_conto`, `Voce_report`, `Tipo`, `Moltiplicatore` |
| **Mappatura conti e cdc** | `Centri` | `Codice_centro`, `Centro_report` |

- `Tipo` deve essere `Ricavo` o `Costo`.
- Nel consuntivo della demo i ricavi contabili sono negativi e i costi positivi. La mappatura richiede `Moltiplicatore = -1` per i ricavi e `1` per i costi. Altri criteri contabili richiedono di adattare il codice.
- Nel budget `Centro` deve corrispondere a `Centro_report` e `Voce` a `Voce_report`. Gli importi del budget usano la stessa convenzione gestionale del consuntivo dopo la normalizzazione.
- Ogni combinazione di mese, centro, voce e tipo deve comparire una sola volta nel budget e nel consuntivo normalizzato. Più registrazioni contabili sulla stessa chiave vanno aggregate prima: il prototipo le segnala come duplicati.
- Budget e consuntivo devono avere le stesse chiavi anche fuori dal periodo scelto: il confronto completo precede il filtro del periodo.
- Nel modulo, i file sono attualmente campi facoltativi, ma il flusso richiede tutti e tre gli input per funzionare.

## Periodo e soglie

Il modulo include gli anni dal 2025 al 2028 e i mesi da `01` a `12`. Per altri anni modifica le opzioni del modulo. **Anno intero** richiede dati per tutti e 12 i mesi; **Mesi selezionati** richiede almeno un mese.

Le soglie dimostrative sono 5% e 5.000 EUR, entrambe richieste; un budget zero con consuntivo diverso da zero genera una segnalazione. Per modificarle, aggiorna sia **Confronto budget consuntivo** sia **Sintesi del periodo**.

Il commento è una sintesi dell’intera azienda, anche quando si filtra la dashboard per centro. I risultati aggregati e i dettagli del periodo sono inviati al servizio Anthropic per generarlo. Per dati aziendali reali occorre concordare prima il trattamento dei dati e la configurazione del servizio.

## Verifiche sulla copia pubblica

- JSON valido, 15 nodi e collegamenti interni coerenti.
- Parametri dei nodi, codice, prompt e collegamenti identici all’esportazione originale.
- Controllo statico: nessuna chiave API riconoscibile, indirizzo email o riferimento alla credenziale originale rilevato nella copia pubblica.
- Esecuzione locale dei nodi JavaScript su 300 righe dimostrative: giugno, febbraio e marzo, gennaio e dicembre, anno intero. Verificata la riconciliazione tra impatti sul margine e scostamento totale.
- Provati errori per mappatura duplicata, budget mancante e consuntivo mancante.
- Generazione HTML verificata con commento simulato, senza chiamare l’API AI. Questi controlli non verificano l’importazione Cloud, i nodi di estrazione Excel o la disponibilità del modello.
