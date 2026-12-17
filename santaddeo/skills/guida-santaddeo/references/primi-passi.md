# Primi passi in Santaddeo

Per far calcolare i prezzi a Santaddeo servono, nell'ordine:

1. **Collegare il gestionale delle prenotazioni (PMS).** Impostazioni → scheda «PMS»: https://www.santaddeo.com/settings/pms — da lì arrivano prenotazioni, disponibilità, tipologie e tariffe, e lì partono i prezzi.
2. **Controllare tipologie e tariffe.** Impostazioni → «Mappature»: https://www.santaddeo.com/settings/mappings — tipologie e tariffe arrivano dal gestionale (pulsante «Sincronizza»). Quelle spente in Santaddeo non contano nei numeri e i loro prezzi non partono mai verso il gestionale; quelle attive partono tutte, anche le tariffe calcolate da un'altra.
3. **Scegliere la camera e la tariffa di riferimento.** L'algoritmo parte dal prezzo di una sola camera, con una tariffa e un numero di persone (per esempio: Doppia, tariffa flessibile, 2 persone) e da lì ricava tutti gli altri prezzi. Pagina https://www.santaddeo.com/accelerator/pricing/settings, riquadro «Cella di riferimento dell'algoritmo»: scegliere e premere «Salva impostazioni».
4. **Inserire la Tariffa di partenza dei prossimi 30 giorni.** È il prezzo della camera di riferimento, giorno per giorno. Pagina Prezzi https://www.santaddeo.com/accelerator/pricing, riga «Tariffa di partenza»: con il doppio clic su una casella si riempiono più giorni insieme.
5. **Impostare stagioni e fasce di occupazione.** L'algoritmo alza o abbassa il prezzo in base a quante camere sono già vendute, stagione per stagione. Impostazioni → «Fasce Occ.»: https://www.santaddeo.com/settings/occupancy-bands
6. **Scegliere come inviare i prezzi.** Nella pagina Prezzi, in alto accanto a «Invia al PMS»: «Solo notifiche» avvisa quando i prezzi cambiano, «Autopilot» li manda da solo al gestionale, «Autopilot + email» li manda e scrive un'email. Si può tornare a «Disabilitato» quando si vuole.

Con l'**algoritmo avanzato** (acquistato) Santaddeo guarda anche domanda, prenotazioni, eventi e meteo. Si accende da solo dopo l'acquisto, in pochi minuti: nella pagina Prezzi, in alto nel riquadro «Algoritmo», c'è scritto «K-DRIVEN».

Chi non sa da dove partire con stagioni e fasce può usare **Market Setup AI** (https://www.santaddeo.com/accelerator/market-setup): l'IA studia prezzi e domanda della zona e propone stagioni, fasce e prezzi di partenza; si applica con «Applica la configurazione proposta» e si può cambiare tutto dopo.
