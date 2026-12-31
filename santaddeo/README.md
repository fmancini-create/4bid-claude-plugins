# Santaddeo — guida e assistenza in Claude

**Chiedi a Claude come si fa una cosa in Santaddeo: in pochi secondi hai i passi giusti, con il link alla pagina e il nome esatto del pulsante da premere.** Niente manuali da cercare, niente attese al telefono.

Plugin ufficiale di **4 Bid srl** per chi usa **Santaddeo** (https://www.santaddeo.com), la piattaforma 4BID di revenue management: calcola i prezzi delle camere, li invia al gestionale delle prenotazioni (PMS) e mostra produzione, prenotazioni, andamento e recensioni.

*English below: Claude answers in the language you write in.*

## Perché usarlo

- **Risposte subito, a qualsiasi ora:** anche la sera e nel fine settimana.
- **Un passo alla volta:** link diretto alla pagina, nome esatto del pulsante e come si vede che è fatto.
- **Per tutta la squadra:** titolari, reception e collaboratori, anche chi non è esperto di computer.
- **In ogni lingua:** risponde nella lingua di chi scrive; voci e pulsanti restano scritti come in Santaddeo, con la traduzione.
- **Scritto da chi ha costruito Santaddeo:** le guide seguono le pagine vere della piattaforma.

## Cosa sa fare

- Spiegare a cosa serve ogni voce del menu e dove si trova una funzione.
- Accompagnare nella prima configurazione di Santaddeo.
- Accompagnare nella configurazione di ogni funzione aggiuntiva (add-on), con gli stessi passi della procedura guidata della piattaforma.
- Spiegare i colori del menu, come si attiva una funzione e come si chiede aiuto.
- Rispondere alle domande più frequenti.
- **Leggere i numeri veri della tua struttura**, se colleghi il tuo account 4BID: occupazione, prezzo medio delle camere vendute (ADR), ricavo per camera disponibile (RevPAR) e camere vendute. Solo lettura.

## Esempi di domande

- «Come collego le recensioni di Google e Booking.com in Santaddeo?»
- «Da dove comincio per far calcolare i prezzi a Santaddeo?»
- «La struttura è chiusa a novembre: come lo dico a Santaddeo?»
- «I prezzi non arrivano al gestionale: cosa controllo?»
- «Che occupazione abbiamo avuto a novembre, e a che prezzo medio?» (con l'account collegato)

## English

**Ask Claude how to do something in Santaddeo and get the right steps in seconds, with a direct link to the page and the exact button to press.** No manuals to dig through, no waiting on the phone.

Santaddeo is 4BID's revenue management platform for hotels: it calculates room rates, sends them to your property management system (PMS) and shows production, bookings, booking pace and reviews. This official 4 Bid srl plugin teaches Claude how Santaddeo works, so it can guide owners, front desk staff and collaborators step by step, in plain words and in any language. Santaddeo's screens are in Italian: Claude quotes menu items and buttons exactly as they appear on screen, with a translation.

What it can do:

- Explain what every menu item is for and where to find a feature.
- Guide you through the first setup of Santaddeo and of each add-on.
- Explain menu colours, how to switch on a feature and how to get help.
- Answer the most frequent questions.
- **Read your property's real figures** if you connect your 4BID account: occupancy, average daily rate (ADR), revenue per available room (RevPAR) and rooms sold. Read-only.

Example questions:

- “How do I connect Google and Booking.com reviews in Santaddeo?”
- “Where do I start to let Santaddeo calculate my rates?”
- “The hotel is closed in November: how do I tell Santaddeo?”
- “Rates are not reaching my PMS: what should I check?”
- “What was our occupancy and average rate in November?” (with your account connected)

How to add it: in Claude, open “Plugins” (or “Customize”) in the left sidebar, go to “Discover”, search for “Santaddeo” and press “Add”.

It works as a guide without connecting anything. If you choose to connect your 4BID account, Claude can also read the totals listed above through 4BID's own server (https://www.4bid-intelligence.com), only for the property and the data your account is allowed to see. It is read-only: it cannot change anything in Santaddeo, and it never sees guest data, messages or payments. You can disconnect it at any time in HotelAccelerator, under “Il mio profilo” (My profile) → “App collegate” (Connected apps). The plugin runs no programs on your computer. Privacy policy: https://www.4bid.it/privacy — Contact: clienti@4bid.it

## Come si aggiunge

- **In Claude (web, app e telefono):** è pubblicato nella directory di Claude. Nella barra a sinistra apri «Plugins» (o «Customize»), vai su «Discover», cerca «Santaddeo» e premi «Add».
- **In Claude Code (solo per il team 4BID, dal repository di 4BID):**

```
/plugin install santaddeo --marketplace fmancini-create/4bid-claude-plugins
```

## Cosa non fa

- Non cambia niente dentro Santaddeo: spiega come farlo. Per far fare le operazioni a un assistente c'è 4BID Intelligence, dentro le piattaforme, per chi lo ha attivo.
- Senza account collegato non vede nessun dato della struttura. Con l'account collegato legge solo i totali scritti sopra: mai dati degli ospiti, messaggi o pagamenti.
- Non dice prezzi: i prezzi delle funzioni sono solo nel Marketplace 4BID (https://www.4bid.it/marketplace).
- Non chiede password, codici o dati di pagamento.

## Dati e privacy

Il plugin contiene testi e istruzioni (una skill con i suoi file di riferimento) e l'indirizzo del collegamento a 4BID. Non esegue programmi sul tuo computer e non scarica nulla.

**Se non colleghi l'account**, il plugin non manda e non legge nessun dato.

**Se colleghi l'account 4BID** (lo decidi tu, con «Consenti»):

- Claude chiede i numeri al server di 4BID, https://www.4bid-intelligence.com, mandando solo la struttura e le date.
- Riceve solo totali: occupazione, prezzo medio delle camere vendute (ADR), ricavo per camera disponibile (RevPAR) e camere vendute.
- Vede solo quello che il tuo account può vedere, e 4BID lo ricontrolla a ogni lettura.
- 4BID conserva il permesso che hai dato e la data dell'ultimo uso. Non riceve la tua conversazione con Claude.
- La password si scrive solo nella pagina di HotelAccelerator, mai in Claude.
- Lo scolleghi quando vuoi da HotelAccelerator: «Il mio profilo» → «App collegate».

I link nelle risposte portano alle pagine di Santaddeo, che apri se vuoi.

Informativa privacy di 4 Bid srl: https://www.4bid.it/privacy

## Se qualcosa non va

- **La risposta non corrisponde a quello che vedi sullo schermo:** vale lo schermo. Le guide sono aggiornate alla data della versione del plugin; scrivici a clienti@4bid.it indicando la pagina e la domanda.
- **Una voce del menu è rossa o grigia «Verifica»:** è normale. Rossa vuol dire funzione da attivare; grigia vuol dire che in quel momento non si riesce a controllare lo stato, e di solito la pagina si apre lo stesso.
- **Serve aiuto su un guasto:** dentro Santaddeo c'è la voce «Assistenza Tecnica» (funzione a ore). Per il plugin scrivici a clienti@4bid.it.

## Assistenza e contatti

- Editore: 4 Bid srl, Via Sorripa 10, 50026 San Casciano in Val di Pesa (FI), Italia — P.IVA 06241710489
- Email: clienti@4bid.it
- Sito: https://www.4bid.it

## Licenza

Tutti i diritti riservati. Il plugin si può usare all'interno di Claude per ricevere aiuto sulle piattaforme 4BID; non si può copiare né riusare altrove. Testo completo nel file `LICENSE`.

## Contenuto del plugin

- `.mcp.json` — indirizzo del collegamento a 4BID (sola lettura, si usa solo se colleghi il tuo account)
- `skills/guida-santaddeo/SKILL.md` — come Claude deve rispondere.
- `skills/guida-santaddeo/references/menu.md` — tutte le voci del menu con link e a cosa servono
- `skills/guida-santaddeo/references/primi-passi.md` — la prima configurazione, passo per passo
- `skills/guida-santaddeo/references/add-on.md` — ogni funzione aggiuntiva: cosa fa e come si configura
- `skills/guida-santaddeo/references/domande-frequenti.md` — problemi e domande comuni con la risposta
- `skills/guida-santaddeo/references/regole-suite.md` — regole comuni della suite 4BID

## In English

This is the official plugin by 4 Bid srl for users of Santaddeo (https://www.santaddeo.com), an Italian SaaS platform for hotels and hospitality businesses. It contains one skill, written in Italian, that teaches Claude how Santaddeo works (menus, first setup, add-on setup steps, frequently asked questions), and one remote MCP server run by 4 Bid srl (https://www.4bid-intelligence.com/api/mcp/santaddeo). The server is optional for the user: it needs an OAuth sign-in with the user's own 4BID account and offers two read-only tools, `list_authorized_properties` and `get_santaddeo_summary`, which return aggregate figures only (occupancy, average daily rate (ADR), revenue per available room (RevPAR) and rooms sold). It receives a property and a date range, returns no guest data, messages or payment details, and cannot change anything. The plugin runs no code on the user's computer. It does not quote prices and never asks for passwords or payment details. Example prompt: "Come collego le recensioni di Google e Booking.com in Santaddeo?" Contact: clienti@4bid.it.
