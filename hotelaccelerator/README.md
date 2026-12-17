# HotelAccelerator — guida e assistenza per Claude

Plugin ufficiale di **4 Bid srl** per chi usa **HotelAccelerator** (https://www.hotelaccelerator.com), la piattaforma principale della suite 4BID per le strutture ricettive: messaggi degli ospiti da tutti i canali in una casella sola, contatti (CRM), telefonate, sito web, marketing, personale e turni.

Con questo plugin Claude spiega come funziona HotelAccelerator e accompagna passo passo, in parole semplici: per ogni passo dà il link diretto alla pagina giusta, il nome esatto del pulsante da premere e come si vede che è fatto. È pensato per albergatori, personale e collaboratori che non sono esperti di computer.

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
