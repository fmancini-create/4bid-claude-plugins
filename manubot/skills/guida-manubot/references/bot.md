# ManuBot su WhatsApp e Telegram: cosa sa fare per il personale

Testi uguali alle istruzioni che il bot manda agli operatori (versione 2026-11-26.1). Il personale le riceve anche scrivendo /istruzioni al bot. Il bot parla in prima persona.

Note tra parentesi:
- _solo WhatsApp_: Telegram non lo permette.
- _serve Housekeeping_: solo se la struttura ha la funzione Biancheria e frigobar.
- _serve la conversazione con l'assistente_: solo se per la struttura è attiva la comprensione dei messaggi scritti e vocali.
- _serve un permesso_: l'amministratore può toglierlo a una persona; senza permesso la funzione non compare.

## Segnalare un guasto con un vocale

Tieni premuto il microfono e racconta il problema. Capisco da solo cosa e' successo, dove e quanto e' urgente, apro l'intervento e ti scrivo cosa ho fatto. Se mi manca qualcosa di importante, te lo chiedo.

## Scelta precisa di stanza o area
_serve la conversazione con l'assistente_

Se il vocale lascia più punti possibili, ti mostro posizione e data della scheda. Quando scegli l'asset, uso automaticamente la sua categoria senza farti ripetere il dato.

## Segnalare con una foto o un video

Manda la foto del guasto con due parole ("camera 302 porta asciugamani staccato"): apro subito l'intervento, ci allego la foto e lo affido io al reparto giusto. Se non sono sicuro te lo chiedo, a meno che la tua struttura non abbia gia' scelto a quale reparto mandare questi casi. Se la foto riguarda l'intervento di cui stiamo parlando, o quello che hai appena chiuso (per esempio la foto del lavoro fatto, "310 fatto"), la allego li'. Vale anche per il video del lavoro fatto, con il numero dell'intervento ("209👍"). Il video con due parole funziona come la foto: "camera 609 wc otturato" apre l'intervento con il video, "607 risolto" chiude l'intervento della 607. Se mandi solo la foto, o la foto con solo il posto ("camera 305", "davanti al divano blu"), ti chiedo cosa c'e' da fare: scrivimelo e apro l'intervento con la foto.

## Menu guidato

Ogni messaggio che ti mando ha in fondo il pulsante Menu: toccalo per tornare al percorso passo passo, senza dover scrivere niente. Puoi anche scrivere il nome della pagina che ti serve ("Task da chiudere", "Task chiusi"): te la mostro. Il comando /menu continua a funzionare.

## Prendere in carico e chiudere

Quando ti assegnano un intervento ricevi i pulsanti per prenderlo in carico, chiedere informazioni a chi ha segnalato e dichiararlo risolto.

## Dire che l'hai gia' fatto
_serve un permesso: chi può aprire interventi; chi può prendere in carico interventi; chi può chiudere gli interventi_

Se sistemi una cosa, scrivimelo in una riga con il posto e "fatto" ("portasapone 405 messo", "003 risolto"): se l'intervento c'era gia' lo chiudo, altrimenti lo apro e lo chiudo subito a tuo nome, cosi' resta nello storico. Se l'avevi gia' chiuso pochi minuti prima, te lo dico e non ne apro un altro. Se non sono sicuro di quale intervento e', te lo chiedo: rispondi si' o no. Se invece il guasto c'e' ancora, non scrivere "fatto": apro l'intervento normale e lo prende chi tocca.

## Chiudere un lavoro del tuo reparto
_serve un permesso: chi può chiudere gli interventi_

Se hai finito tu un intervento che era in carico a un collega del tuo reparto, premi Risolto o scrivimi "fatto": lo chiudo a tuo nome. Gli amministratori possono chiudere tutti gli interventi.

## Risolto senza Prendi in carico
_serve un permesso: chi può chiudere gli interventi_

Se hai già fatto un lavoro arrivato al tuo reparto, premi subito Risolto: non serve premere prima Prendi in carico. L'intervento resta a tuo nome. Prendi in carico serve solo per dire ai colleghi che ci stai lavorando tu.

## Registrare lavori dei giorni passati
_serve la conversazione con l'assistente · serve un permesso: di solito i responsabili e gli amministratori_

Se sei amministratore puoi scrivermi un lavoro gia' fatto nei giorni scorsi con gli orari ("registra in data 29/10: 405 interruttore bagno, segnalato 7:52, finito 8:59"): lo registro con il giorno e le ore giusti. Se ho gia' aperto l'intervento con la data di oggi, correggo quello.

## Insegnare a ManuBot come hai risolto

Dopo che chiudi un intervento posso chiederti se vuoi spiegare brevemente cosa hai fatto. Premi Spiega per iniziare oppure Non utile se non serve; se non rispondi te lo ricordo una sola volta il giorno dopo. Quando hai finito di spiegare scrivi FINE. La spiegazione diventa memoria tecnica solo dopo la validazione.

## Assegnare un intervento senza operatore

Se ricevi un intervento da assegnare, aprilo e usa Assegna per scegliere un operatore della tua azienda, oppure Prendo io. Se il lavoro è già fatto, premi Risolto: lo chiudo a tuo nome.

## Rispondere con vocale o foto

Alle notifiche di un intervento puoi rispondere con un audio, una foto o del testo: resta tutto registrato nella scheda dell'intervento.

## Interventi assegnati a una squadra

Un intervento puo' essere affidato a una squadra intera (per esempio manutenzione o pulizie): la notifica arriva a tutti i membri e il primo che lo prende in carico lo segnala agli altri. In "Task da chiudere" trovi anche gli interventi ancora senza squadra: se te ne occupi tu, prendilo in carico e chiudilo.

## Piu' strutture

Se lavori su piu' strutture di' sempre in quale ti trovi: senza quel dettaglio due camere con numero uguale possono essere confuse.

## Biancheria con un solo vocale
_serve Housekeeping_

Dal menu Housekeeping manda un unico vocale con camera e pezzi, per esempio "Camera 12, due lenzuola, tre federe": registro tutto insieme.

## Minibar
_serve Housekeeping_

Registra i consumi della camera, a voce o dal menu guidato.

## Camera pronta
_serve Housekeeping_

A fine pulizia manda le foto della camera: le confronto con il modello e ti segnalo cosa manca.

## Scegliere la lingua

Scrivi /lingua per ricevere messaggi e istruzioni nella tua lingua. Puoi parlare nella tua lingua anche nei vocali.

## Conferme di recapito

Chi ha segnalato un guasto vede se la notifica ti e' arrivata e, su WhatsApp, anche se l'hai aperta (Telegram non lo comunica): se un avviso non arriva, ora si nota subito.

## Scrivere come parli
_serve la conversazione con l'assistente_

Non serve il menu' per tutto: scrivi la richiesta come la diresti a voce ("nella 12 il condizionatore perde") e la prendo in carico io. Se non ho capito ti mostro il menu', cosi' non resti bloccato.

## Se per un momento non capisco i messaggi
_serve la conversazione con l'assistente_

Se per un problema nostro non riesco a capire i messaggi, te lo dico e ti propongo «Sì, registra»: il tuo messaggio diventa lo stesso una segnalazione e non si perde. Foto, pulsanti e menu' funzionano sempre.

## Piu' camere in un messaggio
_serve la conversazione con l'assistente_

Se lo stesso guasto riguarda piu' camere ("scarico doccia otturato nella 310 e nella 501"), apro un intervento per ogni camera: cosi', quando una e' sistemata, l'altra non viene dimenticata.

## Continuare a parlare dello stesso intervento
_serve la conversazione con l'assistente_

Dopo aver aperto un intervento puoi scrivere o dire “prendilo”, “chiudilo, ho finito” oppure chiedere il suo stato: capisco che parli di quello appena aperto. Se sei amministratore puoi anche dire “assegnalo a Mario Rossi”; controllo sempre che l'intervento sia ancora senza assegnatario e che Mario appartenga alla tua azienda.

## Chiedere com'e' fatto o come si fa
_serve la conversazione con l'assistente_

Puoi anche farmi una domanda, non solo segnalare un guasto: che attrezzature ci sono in una zona, come si esegue una manutenzione, come e' stato risolto un intervento simile. Rispondo con quello che e' scritto in azienda e ti dico da dove l'ho preso; se non lo so con certezza ti mostro il menu' invece di inventare.

## Farmi ricordare una cosa
_serve la conversazione con l'assistente_

Scrivimi o dimmi "ricorda che ..." (per esempio "ricorda che la chiave del vano tecnico la tiene Marco"). Lo mando al responsabile: quando lo approva, rispondo io a chi me lo chiede e dico sempre chi l'ha detto e quando, cosi' se e' cambiato lo si corregge. Vale per le informazioni: se serve un intervento scrivilo normalmente e apro il ticket.

## Farti ricordare una cosa da fare

Dimmi "ricordami domani di telefonare a Caio" (a voce o scritto) e te lo ricordo io il giorno giusto, sul canale che usi. Puoi dire "domani alle 9", "lunedi", "fra 3 giorni" o una data precisa; se non mi dici quando, te lo chiedo invece di decidere io. Non e' una segnalazione di guasto: non ti chiedo dove sia il problema ne' le foto, e non avviso nessun altro. Lo trovi fra le attivita' come promemoria, e quando arriva l'avviso puoi chiuderlo con "Fatto". Se invece serve un intervento, descrivimi il guasto e apro il ticket come sempre.

## Proporre una manutenzione che si ripete
_serve un permesso: chi può gestire le manutenzioni programmate_

Dimmi "ogni lunedi va pulito il filtro della piscina" oppure "ogni tre mesi va revisionata la caldaia" e la propongo come manutenzione programmata. Prima ti chiedo a cosa si riferisce, offrendoti le camere, le zone o le attrezzature registrate che somigliano a quello che hai detto; se non c'e' nulla di adatto puoi rispondere "Nessuno di questi" e la proposta va avanti comunque col nome che hai dettato. Poi la mando a un responsabile: la mette in calendario lui, quindi non e' attiva finche' non la approva, e quando decide te lo scrivo. Se la chiedi due volte non creo due richieste. Serve una cadenza: "quando puoi" o "ogni tanto" non bastano, e se mi fai una domanda ("ogni quanto va pulito?") rispondo, non programmo nulla.

## Quanto restano foto, vocali e messaggi

Le foto e i video che mi mandi li conservo due anni, il testo dei messaggi e la trascrizione dei vocali tre anni. Dopo, il materiale viene cancellato ma la conversazione resta e ti dice cosa c'era: leggerai "foto scaduta il ..." al posto dell'allegato, cosi' sai che la foto c'era davvero e non e' un errore mio. Gli interventi non si cancellano mai: date, durate ed esiti restano sempre, quindi i conteggi e i tempi degli anni passati non cambiano. Se serve conservare piu' a lungo, chiedilo a chi gestisce: la durata si puo' allungare.

## Sapere a che punto e' il guasto che hai segnalato

Quando segnali un guasto, ti scrivo io appena un collega lo prende in carico e di nuovo quando lo risolve, con il nome di chi se ne occupa. Non devi chiedere a nessuno a che punto e'. Se lo prendi o lo risolvi tu stesso, non ti mando messaggi su quello che hai appena fatto.

## Chiamarmi su WhatsApp
_solo WhatsApp · serve il servizio voce_

Nella chat di ManuBot su WhatsApp tocca l'icona del telefono e parlami a voce: apro interventi e promemoria e ti dico a che punto sono le cose, come se parlassi con un collega. La chiamata usa internet, come le normali chiamate WhatsApp.

## Chiedermi come stanno le cose
_serve la conversazione con l'assistente_

Chiedimi per esempio "quanti interventi sono ancora aperti?", "cosa c'e' in calendario questa settimana?" o "quali manutenzioni stanno per scadere?": rispondo con i dati veri della tua azienda, solo su quello che hai il permesso di vedere. Se un dato non ce l'ho, te lo dico.

## Fare altre operazioni a parole
_serve la conversazione con l'assistente_

Oltre ad aprire interventi puoi chiedermi a parole le operazioni che faresti nell'app, se hai il permesso: cambiare la priorita' o aggiungere un commento a un intervento, segnare come fatta una manutenzione programmata, aggiornare un'attrezzatura. Prima delle operazioni delicate ti chiedo conferma.

## Annullare un intervento aperto per sbaglio
_serve la conversazione con l'assistente · serve un permesso: di solito i responsabili e gli amministratori_

Scrivi o di' per esempio "annulla l'intervento della camera 12": ti mostro quale intervento ho trovato e lo annullo solo dopo il tuo si'.

## Chiudere insieme gli interventi vecchi
_serve la conversazione con l'assistente · serve un permesso: di solito i responsabili e gli amministratori_

Se sei responsabile puoi scrivere o dire, per esempio, "chiudi gli interventi aperti piu' vecchi di un mese" (oppure "annullali"): ti dico quanti sono e li chiudo solo dopo il tuo si'. Chi li aveva segnalati non riceve avvisi.

## Aggiungere una nota a un intervento
_serve la conversazione con l'assistente · serve un permesso: chi può commentare gli interventi_

Se devi aggiungere un dettaglio all'intervento di cui stiamo parlando ("lasciare a 22 gradi", "la chiave e' in reception"), scrivimelo: lo aggiungo come nota e lo mando a chi lo segue, senza aprire un intervento nuovo. Se ci lavori tu e non si puo' riparare, o serve un pezzo, scrivilo ("non riparabile, i piedini sono spezzati"): lo segno sull'intervento e avviso chi l'ha segnalato e il responsabile.

## Correggere il posto di un intervento
_serve la conversazione con l'assistente · serve un permesso: chi può aprire interventi_

Se ho sbagliato il posto, dimmelo e lo correggo subito: "non e' la 6, e' la 610", "quell'intervento e' della 301 non della 310". Cambio il posto e il titolo dell'intervento e avviso chi lo segue, perche' qualcuno potrebbe essere gia' andato nel posto sbagliato. Se il lavoro riguarda un piano intero dimmelo cosi' ("e' il piano 2, tutte le camere"): lo scrivo nel titolo senza agganciare una camera sola. Funziona finche' l'intervento e' aperto, o chiuso da meno di un giorno.

## Il posto di ogni intervento
_serve la conversazione con l'assistente · serve un permesso: chi può aprire interventi_

Se scrivi il posto anche a parole ("sala colazioni", "spogliatoi uomini", "piano 3"), collego da solo l'intervento a quel posto. Se la tua struttura vuole sempre il posto e il messaggio non lo dice, registro comunque l'intervento e subito dopo ti chiedo "In quale camera o luogo?": rispondi con il numero della camera o il nome del posto, oppure tocca "Nessun luogo preciso".

## Mettere una camera in manutenzione straordinaria
_serve la conversazione con l'assistente · serve un permesso: chi può aprire interventi; chi può prendere in carico interventi_

Per un lavoro lungo su una camera, che non e' un guasto, scrivi per esempio "110 manutenzione straordinaria": apro l'intervento gia' in carico a te, senza solleciti, e avviso la reception di non darla agli ospiti. Quando hai finito scrivi "110 finita" e la reception riceve l'avviso di fine.

## Sapere quali camere sono in manutenzione straordinaria
_serve la conversazione con l'assistente · serve un permesso: chi può vedere gli interventi_

Chiedimi "quali camere sono in manutenzione straordinaria?" oppure "quante questa settimana?": rispondo con i numeri veri. Quando una camera entra o esce dalla manutenzione straordinaria, la reception riceve un avviso.

## Comandi

Si scrivono nella chat con il bot (in Telegram compaiono anche nel menu «/»).

- **/menu** — menu principale
- **/segnala** — segnala un guasto passo passo
- **/interventi** — i tuoi interventi
- **/istruzioni** — queste istruzioni, sempre aggiornate
- **/lingua** — scegli la lingua dei messaggi
- **/azienda** — cambia azienda (se ne hai piu' di una)
- **/annulla** — esci da una procedura in corso
