# HotelAccelerator — guida e assistenza in Claude

**Chiedi a Claude come si fa una cosa in HotelAccelerator: in pochi secondi hai i passi giusti, con il link alla pagina e il nome esatto del pulsante da premere.** Niente manuali da cercare, niente attese al telefono.

Plugin ufficiale di **4 Bid srl** per chi usa **HotelAccelerator** (https://www.hotelaccelerator.com), la piattaforma principale della suite 4BID per le strutture ricettive: messaggi degli ospiti da tutti i canali in una casella sola, contatti (CRM), telefonate, sito web, marketing, personale e turni.

*English below: Claude answers in the language you write in.*

## Perché usarlo

- **Risposte subito, a qualsiasi ora:** anche la sera e nel fine settimana.
- **Un passo alla volta:** link diretto alla pagina, nome esatto del pulsante e come si vede che è fatto.
- **Per tutta la squadra:** titolari, reception e collaboratori, anche chi non è esperto di computer.
- **In ogni lingua:** risponde nella lingua di chi scrive; voci e pulsanti restano scritti come in HotelAccelerator, con la traduzione.
- **Scritto da chi ha costruito HotelAccelerator:** le guide seguono le pagine vere della piattaforma.

## Cosa sa fare

- Spiegare a cosa serve ogni voce del menu e dove si trova una funzione.
- Accompagnare nella prima configurazione di HotelAccelerator.
- Accompagnare nella configurazione di ogni funzione aggiuntiva (add-on), con gli stessi passi della procedura guidata della piattaforma.
- Spiegare i colori del menu, come si attiva una funzione e come si chiede aiuto.
- Rispondere alle domande più frequenti.

## Esempi di domande

- «Come collego WhatsApp della struttura a HotelAccelerator?»
- «Voglio che i messaggi delle prenotazioni li veda solo la reception: come faccio?»
- «Devo installare un codice sul sito per le offerte dell'ultimo minuto?»
- «Perché alcune voci del menu sono rosse?»

## English

**Ask Claude how to do something in HotelAccelerator and get the right steps in seconds, with a direct link to the page and the exact button to press.** No manuals to dig through, no waiting on the phone.

HotelAccelerator is the main platform of the 4BID suite for hotels and other accommodation: guest messages from every channel in one inbox, contacts (CRM), phone calls, website, marketing, staff and shifts. This official 4 Bid srl plugin teaches Claude how HotelAccelerator works, so it can guide owners, front desk staff and collaborators step by step, in plain words and in any language. HotelAccelerator's screens are in Italian: Claude quotes menu items and buttons exactly as they appear on screen, with a translation.

What it can do:

- Explain what every menu item is for and where to find a feature.
- Guide you through the first setup of HotelAccelerator and of each add-on.
- Explain menu colours, how to switch on a feature and how to get help.
- Answer the most frequent questions.

Example questions:

- “How do I connect the hotel's WhatsApp to HotelAccelerator?”
- “I want only the front desk to see booking messages: how do I do that?”
- “Do I need to install code on my website for last-minute offers?”
- “Why are some menu items red?”

How to add it: in Claude, open “Plugins” (or “Customize”) in the left sidebar, go to “Discover”, search for “HotelAccelerator” and press “Add”.

It does not read your data or change anything in HotelAccelerator: it explains how to do it. It contains only text and instructions, runs no programs, connects to no service and sends, collects or stores no data. Privacy policy: https://www.4bid.it/privacy — Contact: clienti@4bid.it

## Come si aggiunge

- **In Claude (web, app e telefono):** è pubblicato nella directory di Claude. Nella barra a sinistra apri «Plugins» (o «Customize»), vai su «Discover», cerca «HotelAccelerator» e premi «Add».
- **In Claude Code (solo per il team 4BID, dal repository di 4BID):**

```
/plugin install hotelaccelerator --marketplace fmancini-create/4bid-claude-plugins
```

## Cosa non fa

- Non legge i dati della struttura e non fa operazioni dentro HotelAccelerator: dice come farle. Per i numeri veri e per far fare le operazioni a un assistente c'è 4BID Intelligence, dentro le piattaforme, per chi lo ha attivo.
- Non dice prezzi: i prezzi delle funzioni sono solo nel Marketplace 4BID (https://www.4bid.it/marketplace).
- Non chiede password, codici o dati di pagamento.

## Dati e privacy

Il plugin contiene solo testi e istruzioni (una skill con i suoi file di riferimento) e un'icona. Non esegue programmi, non si collega a nessun servizio, non scarica nulla e non invia, raccoglie o salva dati. Le risposte le scrive Claude usando questi testi. I link nelle risposte portano alle pagine di HotelAccelerator, che l'utente apre se vuole.

Informativa privacy di 4 Bid srl: https://www.4bid.it/privacy

## Se qualcosa non va

- **La risposta non corrisponde a quello che vedi sullo schermo:** vale lo schermo. Le guide sono aggiornate alla data della versione del plugin; scrivici a clienti@4bid.it indicando la pagina e la domanda.
- **Una voce del menu è rossa o grigia «Verifica»:** è normale. Rossa vuol dire funzione da attivare; grigia vuol dire che in quel momento non si riesce a controllare lo stato, e di solito la pagina si apre lo stesso.
- **Serve aiuto su un guasto:** dentro HotelAccelerator c'è la voce «Assistenza Tecnica» (funzione a ore). Per il plugin scrivici a clienti@4bid.it.

## Assistenza e contatti

- Editore: 4 Bid srl, Via Sorripa 10, 50026 San Casciano in Val di Pesa (FI), Italia — P.IVA 06241710489
- Email: clienti@4bid.it
- Sito: https://www.4bid.it

## Licenza

Tutti i diritti riservati. Il plugin si può usare all'interno di Claude per ricevere aiuto sulle piattaforme 4BID; non si può copiare né riusare altrove. Testo completo nel file `LICENSE`.

## Contenuto del plugin

- `skills/guida-hotelaccelerator/SKILL.md` — come Claude deve rispondere.
- `skills/guida-hotelaccelerator/references/menu.md` — tutte le voci del menu con link e a cosa servono
- `skills/guida-hotelaccelerator/references/primi-passi.md` — la prima configurazione, passo per passo
- `skills/guida-hotelaccelerator/references/add-on.md` — ogni funzione aggiuntiva: cosa fa e come si configura
- `skills/guida-hotelaccelerator/references/domande-frequenti.md` — problemi e domande comuni con la risposta
- `skills/guida-hotelaccelerator/references/regole-suite.md` — regole comuni della suite 4BID

## In English

This is the official plugin by 4 Bid srl for users of HotelAccelerator (https://www.hotelaccelerator.com), an Italian SaaS platform for hotels and hospitality businesses. It is a skills-only plugin, written in Italian: it teaches Claude how HotelAccelerator works (menus, first setup, add-on setup steps, frequently asked questions) so Claude can guide users step by step with direct links and exact button names. It runs no code, connects to no service, and sends, collects, or stores no data. It does not quote prices and never asks for passwords or payment details. Example prompt: "Come collego WhatsApp della struttura a HotelAccelerator?" Contact: clienti@4bid.it.
