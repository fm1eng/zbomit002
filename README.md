# Nuova gestione classificazioni e indennità di posizione

## Scopo e stato del documento

Specifica funzionale e tecnica preliminare per sostituire il flusso di alimentazione
automatica ZBOMIT002 con un processo governato dagli utenti. La soluzione è destinata
a SAP ERP 6.0 EHP7 / NetWeaver 7.40. Il presente repository non contiene ancora gli
oggetti SAP, il codice sorgente di ZBOMIT002 o un'implementazione funzionante.

La fase 1 rileva le variazioni OM e supporta la valutazione; la fase 2 consente
l'applicazione autorizzata delle valutazioni alla nuova tabella. La rilevazione,
una rimozione OM o la sola valutazione **non** aggiornano automaticamente
classificazioni o indennità. Il passaggio dal vecchio flusso richiede
inizializzazione, riconciliazione e approvazione funzionale.

Nel seguito, **requisito** indica quanto richiesto; **proposta** indica una scelta
tecnica da confermare; **aperto** indica una decisione necessaria prima dello sviluppo
o del rilascio. Nomi tecnici, domini, transazioni e oggetti di autorizzazione sono
provvisori.

## 1. Regole di classificazione

### Contenuto della nuova tabella

La tabella custom provvisoria `ZTHR_CLASS_IND` deve contenere almeno:

| Campo | Significato |
|---|---|
| SHORT C | Codice della figura professionale |
| SHORT O | Codice dell'unità organizzativa |
| SHORT 1T | Codice del tipo ufficio |
| SHORT 1U | Codice del tipo funzione |
| BEGDA, ENDDA | Intervallo di validità della regola |
| ZTPCLAS, ZDESCR | Classificazione e relativa descrizione |
| INDPOS | Indennità di posizione |

I campi SHORT devono essere ricondotti agli identificativi OM corretti, verificando
tipo oggetto, univocità e validità nel periodo interessato. La conversione
SHORT ↔ OBJID deve distinguere codice inesistente, ambiguo e non valido alla data;
non deve scegliere arbitrariamente un oggetto. Anche la conversione inversa deve
verificare la validità temporale. La descrizione non deve sostituire l'identificativo
della classificazione.

**Proposta:** memorizzare anche gli identificativi OM risolti e la versione della
regola, mantenendo i codici leggibili come valori storici; verificare la coerenza
fra codici e identificativi prima del salvataggio. Le modifiche devono conservare
lo storico e non sovrascrivere valori passati senza tracciatura. La struttura DDIC,
il client, i domini e i riferimenti effettivi saranno definiti in progettazione.

**Aperto:**

- Chiave tecnica e naturale, vincoli di unicità, regole di storicizzazione e
  trattamento degli intervalli adiacenti e sovrapposti.
- Semantica delle regole generali per C e delle eccezioni per O, inclusa la
  precedenza rispetto a 1T e 1U e la gestione di più corrispondenze.
- Significato dei campi non valorizzati: valore assente, condizione generica o
  combinazione non ammessa. Non assumere che un campo vuoto sia un jolly.
- Granularità, unità e rappresentazione dell'indennità e provenienza della
  descrizione; eventuali regole economiche e arrotondamenti.
- Piano e versione OM, stati, tipi di relazione, direzione e criteri temporali
  effettivamente utilizzati nel sistema; relazione valida fra C e O.

Fino all'approvazione di tali regole, una determinazione mancante o ambigua deve
essere segnalata, senza restituire un valore economico arbitrario.

## 2. Componenti e contratti applicativi

La soluzione può suddividere le responsabilità tra più classi ABAP. Le interfacce
devono essere compatibili con NetWeaver 7.40; i dettagli di tipi, eccezioni e
persistenza saranno definiti dopo l'analisi del sistema sorgente.

| Metodo | Contratto minimo |
|---|---|
| `GET_CLASSIFICATION` | Riceve contesto OM e data; restituisce classificazione, indennità, regola applicata e motivazione oppure un'anomalia esplicita. È il punto di accesso previsto per CID. |
| `READ_RULES` | Legge regole e validità con filtri e autorizzazioni appropriate, senza modificarle. |
| `VALIDATE_RULE` | Verifica oggetti e relazioni OM, completezza, validità, conflitti, sovrapposizioni e permessi; restituisce errori utilizzabili dal cruscotto. |
| `SAVE_RULE` | Inserisce o modifica una regola solo tramite il percorso autorizzato e validato; preserva storico e controllo di concorrenza. |
| `CHECK_OM_CHANGES` | Acquisisce una fotografia coerente, la confronta con la precedente e registra le variazioni senza modificare le regole. |
| `GET_DASHBOARD_DATA` | Restituisce eventi, differenze, configurazione applicabile e stati, con filtri e autorizzazioni. |
| `SAVE_EVALUATION` | Salva esito, note e proposta, senza applicare le regole. |
| `APPLY_EVALUATION` | Rivalida e applica una valutazione autorizzata in modo atomico, aggiornando anche lo stato dell'evento. |
| `GET_STATISTICS` | Restituisce conteggi e anomalie filtrabili, precisando data e criteri dei conteggi. |

Prevedere inoltre operazioni di conversione SHORT ↔ OBJID con data e tipo oggetto
espliciti. Nessun programma chiamante, incluso CID, deve aggiornare direttamente
la tabella aggirando controlli, autorizzazioni e tracciatura. Il contratto CID
(parametri, consumatori, gestione errori e compatibilità con il risultato attuale)
è **aperto** e va concordato con i responsabili dell'integrazione.

## 3. Inizializzazione e dismissione del vecchio flusso

1. Analizzare ZBOMIT002 e le sue sorgenti effettive: criteri di determinazione,
   validità, eccezioni, programmi utilizzatori e dati economici.
2. Estrarre le configurazioni esistenti, convertire i codici OM per il periodo
   pertinente e proporre le regole della nuova tabella. Conservare provenienza
   e risultato della conversione; segnalare codici mancanti, ambigui, duplicati,
   sovrapposizioni e informazioni non convertibili.
3. Eseguire una simulazione senza scritture, confrontare conteggi e risultati
   per casi rappresentativi e produrre un elenco delle differenze da risolvere.
   Nessuna anomalia deve essere risolta scegliendo automaticamente un valore.
4. Dopo approvazione, caricare le regole in modo tracciato e riconciliare il
   risultato con l'estrazione. Ripetizioni e ripartenze non devono duplicare dati.
5. Acquisire una fotografia OM iniziale approvata come baseline, senza classificare
   automaticamente tutti gli oggetti esistenti come nuove variazioni.
6. Validare CID e gli altri utilizzatori, concordare data di cutover, responsabilità,
   arresto della vecchia alimentazione e procedura di ritorno. Disattivare il vecchio
   flusso solo dopo riconciliazione e autorizzazione esplicita.

Sorgenti, mapping, data di riferimento, perimetro e modalità operative di
caricamento e rollback sono **aperti**. La baseline non deve avanzare se
l'acquisizione o la registrazione delle variazioni fallisce.

## 4. Monitoraggio OM

Il monitoraggio periodico confronta una fotografia OM completa e coerente con
quella precedentemente acquisita, nel perimetro e alla data di riferimento
configurati. Deve rilevare almeno:

- nuova UO;
- modifica del collegamento UO → 1T o UO → 1U;
- figure C aggiunte, rimosse e rimaste invariate;
- altre modifiche alle relazioni organizzative incluse nel perimetro concordato.

Per ogni variazione conservare identificativo stabile, UO e identificativi OM,
tipo evento, tempi di rilevazione e validità rilevante, situazione precedente e
attuale, nonché l'insieme delle differenze. L'assenza di un valore precedente
per una nuova UO deve essere distinguibile da un dato non letto o non valido.
Il dettaglio deve includere le regole configurate applicabili, evidenziando
eventuali assenze o ambiguità.

**Proposta:** persistenti separati per fotografie, eventi/versioni, valutazioni e
tentativi di notifica, collegati da identificativi; l'esatta struttura DDIC è aperta.
La registrazione degli eventi e l'avanzamento della baseline devono essere coerenti:
una lettura incompleta o un errore non devono produrre falsi eventi di rimozione.
Ripetere un confronto sugli stessi dati non deve creare duplicati.

Una successiva variazione che rende obsoleta una valutazione deve renderla
**Da rivalutare**, conservando l'esito precedente. Il legame tra nuove differenze,
versione dell'evento e valutazione deve impedire di applicare una proposta basata
su una fotografia non più corrente. Aggregazione di più modifiche, gestione
di variazioni retroattive/future, cancellazioni di UO, frequenza e perimetro del
job sono **aperti**.

## 5. Cruscotto e valutazioni

Il cruscotto presenta le variazioni da valutare e permette ricerca e filtri almeno
per UO, tipo evento, date, stato di valutazione e stato di aggiornamento. Il dettaglio
mostra situazione precedente e attuale, 1T/1U, C aggiunte, rimosse e invariate,
regole e indennità configurate, proposte e storico delle valutazioni.

| Informazione | Valori o contenuto |
|---|---|
| Stato valutazione | Da valutare / In valutazione / Valutato / Da rivalutare |
| Flag valutazione | Verifica eseguita; distinto dall'applicazione |
| Utente e data valutazione | Autore e data della verifica |
| Note | Motivazione o osservazioni |
| Stato aggiornamento | Da applicare / Applicato / Non necessario / Errore |

L'utente autorizzato può salvare una valutazione e, nella fase 2, confermare o
modificare classificazione e indennità, indicare le date e applicare le modifiche.
Una valutazione può essere **Valutato / Da applicare**; il flag non dimostra
l'avvenuta scrittura. La definizione di valutazione completa, la gestione di
**Non necessario**, le transizioni ammesse e gli eventuali ruoli di approvazione
sono **aperti**. Ogni revisione conserva autore, data, note, versione dell'evento
e proposta; una rivalutazione non cancella lo storico.

Esempi di accettazione:

- Nuova UO `CRAS9A`, 1T `7UC`, C `105`, `124`, `126`: le tre figure sono
  presentate da valutare, con classificazione e indennità da confermare.
- Modifica 1T della UO `CRA8B` a `9C`: C `105` invariata, `756` aggiunta e
  `218` rimossa. L'utente valuta anche l'eventuale delimitazione di `218`;
  la rimozione OM non cancella né delimita automaticamente la regola.

## 6. Notifiche

Alla rilevazione di nuove variazioni inviare email ai destinatari configurati con
numero e tipologia degli eventi, UO coinvolte, numero delle situazioni da valutare
e indicazione di accesso al cruscotto. Per pochi eventi includere un riepilogo
dettagliato; oltre una soglia configurabile inviare un riepilogo sintetico.
Destinatari, soglia, collegamento, frequenza e autorizzazione alla loro manutenzione
sono **aperti**.

Tracciare evento e versione segnalati, destinatari, esito e tentativi. Un evento
già segnalato e non modificato non deve generare invii ripetuti; una nuova versione
può richiedere una nuova notifica. Un errore di invio deve restare visibile e
ritentabile senza perdere l'evento. Poiché l'invio email è esterno alla transazione
di rilevazione, gestire esplicitamente l'esito incerto e il rischio di duplicati
nei tentativi; non dichiarare l'invio riuscito prima della conferma disponibile
dal servizio SAP. Proteggere le informazioni incluse nelle email secondo le
autorizzazioni e le policy aziendali.

## 7. Applicazione controllata e audit

Prima di salvare o applicare, verificare:

1. autorizzazione dell'utente per l'operazione e il perimetro;
2. esistenza, tipo e validità degli oggetti OM, univocità della conversione e
   coerenza della combinazione C + O e delle relazioni richieste;
3. date valide, completezza della proposta, regole incompatibili o sovrapposte
   secondo le decisioni approvate;
4. versione corrente della valutazione, dell'evento, dei dati OM e delle regole,
   rilevando modifiche concorrenti dopo la valutazione.

**Proposta:** usare lock SAP e controllo di versione, rileggere e rivalidare sotto
lock prima della scrittura. L'applicazione di tutte le modifiche previste e il
passaggio dell'evento ad **Applicato** devono avvenire nella stessa SAP LUW:
in caso di errore, rollback delle regole e nessuno stato Applicato. Registrare
l'errore tramite una transazione separata solo dopo il rollback, senza compromettere
la coerenza; il conflitto deve richiedere nuova valutazione. Non eseguire commit
parziali in metodi intermedi.

Conservare per ogni operazione utente, data/ora, evento e versione, motivazione,
valori precedenti e nuovi, validità ed esito. Lo storico deve essere consultabile
dagli utenti autorizzati e protetto da modifiche indebite. Oggetti di autorizzazione,
durata di conservazione, modalità di audit e gestione dei lock sono **aperti**.

## 8. Controlli, test e rilascio

Prima del rilascio predisporre test ABAP e prove integrate nel sistema SAP,
con dati e autorizzazioni rappresentativi. Non esiste attualmente una suite o
un ambiente SAP in questo repository.

| Scenario | Risultato atteso |
|---|---|
| Conversione SHORT valida, inesistente, ambigua o scaduta | Identificativo univoco valido oppure anomalia esplicita; nessuna scelta arbitraria |
| Regole generali, eccezioni, campi vuoti e intervalli | Risultati conformi alle decisioni approvate; conflitti bloccati |
| Inizializzazione ripetuta e riconciliazione | Nessun duplicato; differenze e dati non convertibili visibili |
| Prima baseline e confronto ripetuto | Nessuna falsa nuova UO e nessun evento duplicato |
| Nuova UO, modifica 1T/1U e variazioni C | Differenze precedenti/attuali corrette; nessuna modifica automatica alle regole |
| Lettura OM incompleta o job interrotto | Nessuna falsa rimozione; baseline non avanzata e ripartenza possibile |
| Nuova modifica dopo valutazione | Rivalutazione richiesta, storico conservato e proposta obsoleta non applicabile |
| Salvataggio valutazione senza applicazione | Flag e stato valutato visibili; tabella invariata e stato Da applicare |
| Applicazione autorizzata e fallimento intermedio | Tutte le regole e stato Applicato coerenti, oppure rollback completo e errore visibile |
| Concorrenza, lock o autorizzazione insufficiente | Scrittura respinta senza perdita di dati; conflitto segnalato |
| Notifica riuscita, ripetizione, errore ed esito incerto | Nessun reinvio per eventi invariati già segnalati; esiti e tentativi tracciati |
| CID e altri utilizzatori | Risultati riconciliati con i casi approvati, errori espliciti e nessun aggiramento dei controlli |

Il piano di collaudo deve includere volumi elevati, date limite e retroattive,
storicizzazione, sicurezza delle autorizzazioni e procedura di cutover/ritorno.
Le decisioni aperte devono essere approvate e tradotte in criteri di accettazione
misurabili prima di implementazione e messa in esercizio.
