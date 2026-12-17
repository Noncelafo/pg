# Art Massage · Giuliano Cardone — Valutazione tecnica ed economica

Per Sara Marino · 17 dicembre 2026 · basata sul brief del 17/12 e sul preventivo del 16/12/2026

Legenda usata nel documento:
- **[Previsto]**: è già nel preventivo o nel brief.
- **[Suggerito]**: lo propongo io in aggiunta.
- **[Ipotesi]**: una mia stima o assunzione, da confermare.
- **[Da verificare]**: un dato di fornitore che non sono riuscito a confermare sulla pagina ufficiale (vedi §10).

---

## 1. Raccomandazione

**Tieni WordPress + Amelia Standard, come nel preventivo.** Prima di incassare l'acconto, però, fai una prova tecnica di 2–3 ore che ripeta i 4 casi pratici (§8, settimana 0). Non sviluppare in codice le prenotazioni a questo prezzo.

Perché:
1. **Rientra in 1.200 € e 3–4 settimane con margine.** Stimo 29–50 h di lavoro, cioè circa 24–41 €/h sulla sola realizzazione. Un sistema su misura richiede 90–170 h: con questo budget diventano 7–15 €/h, e ti assumi la responsabilità di un software critico per anni.
2. **Giuliano diventa autonomo subito.** Tiene l'agenda su Google Calendar dal telefono: un evento "occupato" blocca il sito. Cancella e sposta gli appuntamenti dal pannello Amelia. I testi li modifica da WordPress.
3. **Lavori con strumenti che conosci.** Così il rischio sta solo nella configurazione dell'agenda, e la prova tecnica lo verifica prima che tu ti impegni.
4. **I dati restano su un hosting che scegli tu** (UE o Svizzera) e si esportano da WordPress e Amelia.

**Cosa mi farebbe cambiare scelta:**

| Se succede questo… | …allora |
| --- | --- |
| La prova fallisce su sedi diverse per fascia oraria, pausa prima di un impegno Google o email in francese | Sito WordPress + **SimplyBook.me** in widget (variante dell'opzione 2) |
| Non vuoi più la responsabilità degli aggiornamenti WordPress, oppure Giuliano non modificherà mai i testi da solo | **Opzione 2 completa**: sito statico in codice + SimplyBook.me. Costa uguale e richiede meno manutenzione (§4) |
| Servono tempi di trasferimento automatici solo quando la sede cambia, regole sullo storico cliente o flussi particolari, **e** Giuliano paga 4.000–6.500 € più un canone | **Opzione 3** su misura |
| Le prenotazioni superano ~100 al mese | Nell'opzione 2 serve un piano SimplyBook superiore; per Amelia non cambia nulla |

---

## 2. Le tre soluzioni a confronto (a parità di requisiti)

### 2.1 Copertura dei requisiti

| Requisito | 1 · WordPress + Amelia Standard | 2 · Sito in codice + SimplyBook.me | 3 · Su misura |
| --- | --- | --- | --- |
| Un professionista, agenda unica fra tutte le sedi | Sì: 1 dipendente, quindi una prenotazione lo occupa ovunque | Sì: 1 fornitore con plugin *Locations* | Sì, per costruzione |
| Disponibilità diverse per sede | Sì: ogni fascia oraria ha la sua sede, sia nell'orario settimanale sia nei giorni speciali (documentato, vedi §11) | Plugin *Locations*; orari per sede [Da verificare] | Sì |
| Pausa di 15' dopo ogni seduta | Sì: buffer "dopo" impostato per servizio | Sì: buffer per servizio (documentato) | Sì |
| Gli impegni su Google bloccano il sito | Sì: gli eventi "occupato" bloccano gli slot, quelli "libero" no (documentato) | Sì: sync bidirezionale, ritardo fino a ~10 minuti (documentato) | Sì: query free/busy in tempo reale |
| Le prenotazioni compaiono su Google | Sì | Sì | Sì |
| Email in francese con la sede | Sì: modelli modificabili, scritti direttamente in francese (il sito è monolingue) | Sì: interfaccia e notifiche in francese [Da verificare] | Sì |
| Promemoria programmati | Sì (cron di WordPress; consiglio un cron di sistema) [Suggerito] | Sì | Da costruire |
| Pagamento sul posto, nessun incasso online | Sì | Sì | Sì |
| Esportazione appuntamenti | CSV dal pannello + database tuo | Export dal pannello [Da verificare] | Database tuo |
| Esportazione contenuti | XML di WordPress (standard) | File nel repository | File nel repository |

### 2.2 Valutazione qualitativa

| | 1 · WordPress + Amelia | 2 · Codice + SimplyBook.me | 3 · Su misura |
| --- | --- | --- | --- |
| **Limiti** | Dipende da plugin e aggiornamenti; Elementor appesantisce un po'; licenza in USD | Ogni modifica ai testi passa da te (salvo un CMS, +4–8 h); prenotazione nel widget di terzi; limite di prenotazioni mensili per piano | Tutto da costruire e mantenere; il rischio di malfunzionamento è tuo |
| **Facilità per Giuliano** | Alta: Google Calendar per i blocchi, Amelia per gli appuntamenti, WordPress per i testi | Alta per l'agenda (app e pannello SaaS); nulla per i testi | Alta solo se investi molto nel pannello |
| **Tua autonomia** | Massima, è il tuo strumento | Media: codice con supporto AI, configurazione SaaS semplice | Bassa senza supporto continuo: ogni bug è tuo |
| **Prestazioni** | Buone con cache e immagini ottimizzate | Ottime (pagine statiche) | Ottime |
| **SEO** | Ottima (Rank Math o Yoast, schema LocalBusiness) | Ottima, ma meta, sitemap e schema li fai a mano | Ottima, idem |
| **Dipendenze** | Hosting, WordPress, Elementor, Amelia (TMS) | Hosting statico, SimplyBook.me | Hosting, database, email, Google API |
| **Uscita / portabilità** | Buona | Buona per il sito; per le prenotazioni dipende dall'export SaaS | Totale |

### 2.3 Opzione 1 nel dettaglio: Amelia Standard

Dalla documentazione e dalle pagine di confronto pubblicate sul sito del produttore:
- **Prezzo**: le pagine più recenti (dicembre 2026, prezzi indicati come controllati il 13/10/2026) riportano **Standard a 99 $/anno per 1 sito** oppure 299 $ lifetime. Pagine più vecchie riportano 79–89 $. La valuta è USD e l'IVA è probabilmente esclusa. **[Da verificare sulla pagina prezzi prima di riconfermare il pacchetto da 450 €]**
- **Google Calendar**: la documentazione ufficiale lo dà incluso in **Standard, Pro ed Elite**; non è in Starter né nella versione gratuita ([Google Calendar & Google Meet](https://wpamelia.com/documentation/google-calendar-google-meet/), [Integrations introduction](https://wpamelia.com/documentation/integrations-introduction/)). Alcune pagine di confronto più vecchie dicevano che la sincronizzazione bidirezionale completa era solo nel Pro, ma la pagina più recente e la documentazione la collocano nello Standard.
- **Limiti noti**:
  - **Correzione (17/12):** dalla versione 9.9 la sincronizzazione è bidirezionale. Se Giuliano sposta un appuntamento su Google, Amelia lo ripianifica e invia la notifica di spostamento, se è attiva. Se cambia la durata, cambia anche in Amelia. Se cancella l'evento, l'appuntamento passa a "Rejected". **Però Amelia non controlla le modifiche fatte su Google**: accetta sovrapposizioni, orari fuori turno e giorni liberi. Va spiegato in formazione. I siti collegati prima della 9.9 vanno scollegati e ricollegati ([Google Calendar & Google Meet](https://wpamelia.com/documentation/google-calendar-google-meet/)).
  - Amelia legge un numero massimo di eventi Google: la documentazione consiglia almeno 1000 con eventi ricorrenti.
  - La versione 9.9 ha corretto un bug sugli slot occupati di Google: va installata l'ultima versione.
- **Tempi di trasferimento fra sedi**: Amelia non aggiunge pause solo quando la sede cambia (nessuno dei due SaaS lo fa). Soluzione pratica: fasce orarie per sede che non si toccano, ad esempio sede A al mattino e sede B al pomeriggio con un'ora di stacco.

### 2.4 Opzione 2 nel dettaglio: SimplyBook.me

Ho considerato due servizi:
- **Cal.com**: gratuito per 1 utente, buffer dopo l'evento, una disponibilità per ogni tipo di evento, controllo dei conflitti con Google. Però le email tradotte automaticamente nella lingua del cliente sono documentate solo nel piano Organizations (28 $/utente/mese), il marchio Cal.com resta nel piano gratuito e non ho trovato informazioni sull'hosting UE. Con 2 sedi servono 4 tipi di evento (prima/successiva × sede A/B).
- **SimplyBook.me (consigliato per l'opzione 2)**: gestisce sedi, buffer, sync bidirezionale con Google e francese in modo nativo. Piano **Basic indicato a 13,90 €/mese** (meno con fatturazione annuale), **100 prenotazioni/mese e 3 "custom features"**. Sedi e Calendar Sync occupano 2 delle 3 [Da verificare].

**Esperienza da mobile**:
- Il cliente apre la pagina *Réserver* del sito, sceglie la sede, poi la seduta (prima o successiva), poi la data e l'ora, compila il modulo e conferma. Riceve subito l'email in francese con l'indirizzo della sede. Il widget è responsive; su smartphone conviene un link a pagina intera invece dell'iframe.
- Giuliano vede tutto su Google Calendar. Cancella e sposta dal pannello web o dall'app del servizio (esistenza e funzioni dell'app [Da verificare]).

**Variante**: puoi abbinare SimplyBook.me a un sito WordPress. Tieni i tuoi strumenti ed elimini Amelia. È il piano B più rapido se la prova tecnica fallisce.

### 2.5 Opzione 3: architettura essenziale su misura

| Componente | Scelta consigliata | Gestito da terzi? |
| --- | --- | --- |
| Interfaccia pubblica | Astro (pagine statiche + 1 pagina dinamica di prenotazione) | Hosting statico gestito |
| API di prenotazione | Funzioni serverless sullo stesso hosting | Sì |
| Database | PostgreSQL gestito, regione UE o CH, con backup automatici | Sì |
| Pannello riservato | Area `/admin` con accesso via email (magic link) + 2FA | Autenticazione gestita |
| Google | API Calendar: free/busy, inserimento eventi, notifiche di modifica | Google |
| Email | Provider transazionale (es. Brevo, Postmark, Resend) con dominio verificato (SPF, DKIM, DMARC) | Sì |
| Job programmati | Promemoria, ritentativi, rinnovo canali Google | Scheduler gestito |
| Contenuti / blog | Markdown nel repository + CMS git-based (Keystatic o Decap) + anteprime di deploy | Sì |
| Monitoraggio | Uptime check + tracciamento errori + avviso email | Sì |

Il dettaglio tecnico è nel §6: serve anche se non scegli questa strada, perché chiarisce cosa la prova tecnica deve verificare su Amelia.

---

## 3. Come ciascuna soluzione affronta i 4 casi pratici

| Caso | Amelia | SimplyBook.me | Su misura |
| --- | --- | --- | --- |
| **1.** Prima seduta alle 10 nella sede A: occupato anche in B fino alle 11.30 | Un solo dipendente, quindi l'occupazione vale per tutte le sedi. Il buffer di 15' rientra nell'intervallo occupato. **Test** | Un solo fornitore: stesso comportamento. **Test** | Vincolo di esclusione sul database (§6.3) |
| **2.** Restano 60' prima di un impegno Google: sì alla successiva (45+15), no alla prima (75+15) | Gli slot si calcolano sulla durata più il buffer. Va verificato che il buffer "dopo" debba stare **prima** dell'evento Google. **Test critico** | Idem. **Test critico** | Lo slot si offre solo se `inizio + durata + pausa ≤ prossimo occupato` |
| **3.** Due conferme simultanee su sedi diverse | Amelia ricontrolla la disponibilità al salvataggio; chi arriva secondo vede "créneau plus disponible" e torna alla scelta dell'orario. Una collisione nello stesso millisecondo è teoricamente possibile ma improbabile a questi volumi. **Test con due browser** | Gestito dal servizio. **Test** | Garantito dal database: chi perde riceve un errore e altri orari proposti (§6.3) |
| **4.** Google o l'email non rispondono | La prenotazione resta salvata in Amelia. Ritentativi automatici verso Google non documentati [Da verificare]. Mitigazioni [Suggerito]: plugin SMTP con log e reinvio (es. FluentSMTP + provider transazionale); notifica di ogni prenotazione anche a Giuliano via email; controllo settimanale "Amelia ↔ Google" di 5 minuti, che nei primi mesi faccio io | Gestito dal servizio, con sync entro ~10 minuti | Outbox con ritentativi e identificativi idempotenti (§6.4) |

---

## 4. Tabella economica

### Ipotesi comuni
- I ricavi sono quelli del preventivo: 1.650 € nel primo anno (1.200 di realizzazione + 450 di servizi), poi 450 €/anno. **Tre anni senza blog = 2.550 €.**
- I costi esterni annui sono stime **[Ipotesi]**:
  - hosting WordPress UE/CH 80–180 €;
  - dominio .ch o .com 10–25 €;
  - Amelia Standard 99 $, cioè **circa 85–95 €** (cambio e IVA da verificare);
  - SimplyBook Basic circa 140–170 €;
  - per l'opzione 3, da 100 € (piani gratuiti, sconsigliati) a 400 € (database con backup).
- Le ore includono uso dell'AI, revisione e debug. Il margine è prima delle imposte e dei costi fissi della tua attività. Il compenso orario implicito è il margine diviso per le tue ore.

### 4.1 Ore di lavoro (intervalli realistici)

| Attività | 1 · WP + Amelia | 2 · Codice + SimplyBook | 3 · Su misura |
| --- | ---: | ---: | ---: |
| Setup, hosting, staging, struttura | 2–4 | 2–4 | 3–5 |
| Grafica e sviluppo pagine (responsive) | 10–16 | 12–22 | 14–24 |
| Inserimento materiali + SEO di base | 3–5 | 3–5 | 3–5 |
| Configurazione o sviluppo prenotazioni | 5–9 | 5–9 | 46–86 |
| Pannello Giuliano | incluso | incluso | (compreso sopra) |
| Privacy tecnica, backup, monitoraggio, deploy | incluso | incluso | 8–14 |
| Test (4 casi, mobile, email) e debug | 4–7 | 4–7 | 12–24 |
| Formazione e guida breve | 2–3 | 2–3 | 3–5 |
| Revisioni e coordinamento | 3–6 | 3–6 | 5–10 |
| **Totale realizzazione** | **29–50 h** | **31–56 h** | **94–173 h** |
| Manutenzione annua (aggiornamenti, controlli, piccoli interventi) | 8–14 h | 4–8 h | 15–30 h |

### 4.2 Costi, ricavi, margini

| | 1 · WP + Amelia | 2 · Codice + SimplyBook | 3 · Su misura |
| --- | ---: | ---: | ---: |
| Costi esterni / anno | 180–300 € | 155–195 € | 100–400 € |
| **Anno 1** ricavi | 1.650 € | 1.650 € | 1.650 € |
| Anno 1 margine | 1.350–1.470 € | 1.455–1.495 € | 1.250–1.550 € |
| Anno 1 ore (realizzazione + manutenzione) | 37–64 h | 35–64 h | 109–203 h |
| **Anno 1 compenso orario implicito** | **21–40 €/h** | **23–43 €/h** | **6–14 €/h** |
| **3 anni** ricavi | 2.550 € | 2.550 € | 2.550 € |
| 3 anni margine | 1.650–2.010 € | 1.965–2.085 € | 1.350–2.250 € |
| 3 anni ore | 53–92 h | 43–80 h | 139–263 h |
| **3 anni compenso orario implicito** | **18–38 €/h** | **25–48 €/h** | **5–16 €/h** |
| Solo rinnovi (dal 2° anno): margine / ore | 150–270 € su 8–14 h | 255–295 € su 4–8 h | 50–350 € su 15–30 h |

**Lettura:**
- Opzioni 1 e 2 si equivalgono. La 2 rende un po' di più nel tempo perché un sito statico non richiede aggiornamenti di sicurezza, ma ti toglie lo strumento che conosci e la modifica dei testi da parte di Giuliano. La differenza sta dentro l'incertezza delle stime.
- **I rinnovi da 450 € sono il punto debole dell'opzione 1.** Rendono poco e il preventivo esclude la manutenzione continuativa, ma un sito WordPress senza aggiornamenti diventa un rischio, e la responsabilità ricade di fatto su di te. Suggerisco di scrivere che i 450 € comprendono **aggiornamenti di sicurezza mensili e backup** [Suggerito], oppure di proporre un piano manutenzione separato da 15–30 €/mese.
- L'opzione 3 non è sostenibile a questo prezzo (§5).

**Licenza Elementor Pro (aggiunta del 17/12).** Sara la fa pagare ai clienti circa 90–100 €/anno. Nel preventivo attuale non compare. Due strade:
- **Riga separata** (consigliata): "Licenza Elementor Pro, 95 €/anno". Il totale iniziale diventa circa 1.745 € e il rinnovo circa 545 €/anno; il margine aumenta della differenza fra prezzo al cliente e costo reale per sito.
- **Dentro i 450 €**: il margine dei rinnovi scende del costo reale per sito. Con una licenza multi-sito il costo è basso; con una licenza singola potrebbe annullare quasi tutto il margine.

### 4.3 Blog facoltativo (editoriale separato dal tecnico)

| Voce | WordPress | Sito in codice |
| --- | --- | --- |
| Setup tecnico (una tantum) | ~0 h: è nativo | 3–6 h: modelli articolo, categorie, RSS, sitemap, immagini social, CMS git-based. **Va aggiunto al costo tecnico, non ai 900 €** |
| Bozze e anteprime | Bozze e anteprima native; Giuliano approva da un link | Bozza in un branch, deploy di anteprima con URL da mandare a Giuliano |
| Immagini | Libreria media + ottimizzazione automatica | Cartella del repository, ottimizzazione automatica da Astro |
| Pubblicazione | Pulsante o programmazione | Merge del branch; pubblicazione programmata con build schedulata (+1 h) |
| Ore editoriali (ricerca iniziale 2–4 h + 6 articoli × 3–5 h) | 20–34 h | 20–34 h |
| Compenso implicito su 900 € | 26–45 €/h | 26–45 €/h (meno, se conti il setup tecnico) |

---

## 5. Fattibilità entro 1.200 € e 3–4 settimane

| Soluzione | 1.200 € | 3–4 settimane | Verdetto |
| --- | --- | --- | --- |
| 1 · WP + Amelia | Sì (24–41 €/h) | Sì | **Fattibile** |
| 2 · Codice + SimplyBook | Sì (21–39 €/h) | Sì, se i materiali arrivano puntuali | Fattibile. Riformula il pacchetto servizi: abbonamento SaaS al posto di Amelia, intestato a Giuliano [Suggerito] |
| 3 · Su misura | **No** | **No**: servono 6–10 settimane | Per avere 30–40 €/h servono **4.000–6.500 € di realizzazione + 50–100 €/mese** di hosting, monitoraggio e manutenzione con tempi di intervento definiti |

**Se elimini Amelia, come riformulare il pacchetto da 450 €:**
- **Con l'opzione 2**: "Dominio, hosting del sito e assistenza sul sistema di prenotazione". Conviene che l'abbonamento SimplyBook sia **intestato a Giuliano e pagato da lui**: titolarità dei dati, nessun rischio di cambio per te, nessun blocco se smetti di seguirlo. Tu fatturi solo dominio, hosting, assistenza e configurazione (es. 250–300 €/anno).
- **Con l'opzione 3**: "Hosting applicativo, database con backup, email transazionali, monitoraggio e manutenzione correttiva". Va legato a un **contratto di manutenzione obbligatorio**, perché senza di te il sistema non sta in piedi.

---

## 6. Approfondimento sulla soluzione in codice (opzione 3)

### 6.1 Flusso di prenotazione
1. Il cliente sceglie la sede e poi la seduta (*Première séance* 75' o *Séance de suivi* 45').
2. L'API calcola gli slot dei prossimi N giorni a partire da: orari ricorrenti della sede, eccezioni, prenotazioni nel database ed eventi occupati su Google (free/busy, con cache di 1–2 minuti).
3. Il cliente sceglie l'ora e compila nome, email, telefono ed eventuali note brevi.
4. Alla conferma l'API apre una transazione, ricontrolla free/busy su Google, inserisce la prenotazione (il vincolo del §6.3 fa da garanzia finale), salva gli eventi da inviare (Google + email) nella tabella *outbox* e conferma.
5. Un worker svuota l'outbox: crea l'evento Google e invia l'email di conferma. I promemoria (es. 24 h prima) sono righe dell'outbox con data di esecuzione futura.

### 6.2 Origine dei dati di disponibilità
- **Database**: sedi, orari settimanali per sede, eccezioni (ferie, festività, giorni speciali), servizi con durata e pausa, prenotazioni.
- **Google Calendar**: è solo una fonte di blocchi. Tutto ciò che è "occupato" toglie disponibilità; gli eventi creati dal sistema si riconoscono da un identificativo proprio.
- La **fonte di verità per le prenotazioni è il database**, non Google.

### 6.3 Protezione dalle sovrapposizioni
- Ogni prenotazione occupa l'intervallo `[inizio, inizio + durata + pausa)`.
- PostgreSQL: un vincolo `EXCLUDE USING gist (professionista WITH =, intervallo WITH &&)` su un intervallo `tstzrange` impedisce a livello di database due prenotazioni sovrapposte, **in qualunque sede**. Con un solo professionista vale globalmente.
- Caso 3: le due transazioni arrivano insieme e una sola passa. L'altra riceve un errore di vincolo e l'API risponde con un messaggio del tipo *"Ce créneau vient d'être réservé. Voici les prochaines disponibilités"* e nuovi orari.
- Gli impegni Google non possono stare nel vincolo. Per questo si ricontrollano al momento della conferma: resta una finestra di pochi secondi, accettabile.

### 6.4 Guasti di Google o dell'email (caso 4)
- La prenotazione si conferma al cliente appena è nel database; Google ed email sono **asincroni** tramite l'outbox.
- **Nessun duplicato su Google**: l'ID dell'evento si deriva dall'ID della prenotazione (l'API Google accetta ID scelti dal client). Se un ritentativo trova l'evento già esistente (409), conta come successo.
- **Email**: chiave di idempotenza dove il provider la supporta, altrimenti flag "inviata" salvato insieme alla risposta del provider.
- **Ritentativi** con attesa crescente (1', 5', 30', 2 h…). Dopo N fallimenti la riga passa allo stato "in errore" e parte un avviso email a te e a Giuliano. Nel pannello, Giuliano vede un'icona rossa su quella prenotazione.
- **Riallineamento**: un job notturno confronta prenotazioni ed eventi Google dei prossimi 60 giorni, ricrea gli eventi mancanti e segnala le differenze.

### 6.5 Modifiche fatte da Giuliano su Google Calendar
- **Sincronizzazione incrementale** (sync token) ogni 5–10 minuti, oppure notifiche push di Google. I canali push scadono e vanno rinnovati con un job.
- **Evento personale nuovo o modificato**: aggiorna solo i blocchi, nessuna azione sulle prenotazioni.
- **Evento di prenotazione spostato o cancellato su Google**: **non** si cancella né si sposta la prenotazione e non si scrive al cliente. La prenotazione passa allo stato "da verificare" e Giuliano decide dal pannello. Il comportamento definitivo va concordato con lui (§9).

### 6.6 Accessi, dati, backup, monitoraggio, aggiornamenti, responsabilità

| Tema | Proposta |
| --- | --- |
| Accessi | Giuliano: ruolo "gestore" (appuntamenti, disponibilità, eccezioni). Tu: ruolo "amministratore" (sedi, servizi, prezzi, modelli email). Accesso con magic link + 2FA; nessuna password condivisa. Google: OAuth con il solo scope del calendario, token cifrato |
| Dati personali minimi | Nome, email, telefono, sede, tipo di seduta, data e ora, consenso all'informativa. **Nessun campo sanitario.** Le note sono facoltative e con avviso di non inserire dati sanitari. Conservazione: periodo da definire (es. 24 mesi), poi anonimizzazione automatica |
| Backup e ripristino | Backup giornaliero gestito del database (point-in-time se il piano lo consente) + dump settimanale cifrato su uno storage diverso. **Prova di ripristino trimestrale** su un database di test, annotata |
| Monitoraggio | Uptime della pagina di prenotazione ogni 5'; tracciamento errori; allarme su outbox in errore e su canale Google scaduto; riepilogo giornaliero a Giuliano con gli appuntamenti del giorno dopo, che fa anche da verifica |
| Aggiornamenti | Dipendenze mensili tramite pull request automatiche; ambiente di staging; versioni del runtime con supporto a lungo termine |
| Responsabilità | Contratto con tempi di presa in carico (es. entro 1 giorno lavorativo), esclusione dei guasti dei fornitori (Google, hosting, email), procedura manuale di emergenza (prenotazioni via telefono ed email), limite di responsabilità pari al canone annuo. Da far rivedere a un legale |

> **Nota**: quasi tutto il §6 vale anche per Amelia, solo che lì è "nascosto" nel plugin. La prova tecnica serve a verificare che Amelia si comporti in modo equivalente sui punti 6.3–6.5.

---

## 7. Cosa è previsto e cosa suggerisco di aggiungere

| Voce | Stato |
| --- | --- |
| 4 pagine, responsive, SEO di base, configurazione sedi e orari, test prenotazione e sync, formazione breve | [Previsto] |
| Testi, foto, loghi, certificazioni, indirizzi forniti e approvati da Giuliano | [Previsto] |
| Traduzione, servizi fotografici, testi legali, funzioni extra | Esclusi [Previsto] |
| Prova tecnica Amelia prima dell'acconto (2–3 h, a tuo carico) | [Suggerito] |
| Ambiente di staging | [Suggerito] |
| SMTP transazionale con log (dominio con SPF, DKIM, DMARC) | [Suggerito]: senza, le email di conferma rischiano lo spam |
| Backup giornalieri esterni all'hosting + prova di ripristino | [Suggerito] |
| Monitoraggio uptime gratuito | [Suggerito] |
| Aggiornamenti di sicurezza dichiarati nel pacchetto da 450 € | [Suggerito] |
| Guida di 1 pagina per Giuliano ("cosa faccio io, cosa chiedo a Sara") | [Suggerito] |
| Schema LocalBusiness per ogni sede + scheda Google Business Profile (a cura di Giuliano) | [Suggerito] |

**Cosa fa Giuliano da solo (opzione 1):**
- bloccare tempo: un evento "occupato" su Google Calendar;
- vedere, spostare e cancellare appuntamenti in Amelia;
- ferie e giorni speciali in Amelia;
- piccole modifiche ai testi in WordPress.

**Cosa richiede te:**
- nuova sede o nuovi servizi;
- cambio di prezzi e durate (fattibile anche da lui, ma consiglio di farlo insieme);
- modelli email;
- aggiornamenti e problemi tecnici;
- ricollegamento a Google se il token scade.

---

## 8. Piano di lavoro (opzione 1)

| Settimana | Attività | Uscita |
| --- | --- | --- |
| **0: prova tecnica** (prima dell'acconto, 2–3 h) | Staging con Amelia Standard (licenza reale) e un calendario Google di prova. 1 dipendente, 2 sedi con fasce diverse nello **stesso giorno**, 2 servizi con buffer di 15', notifiche in francese. Esegui i 4 casi pratici, prova i due browser in contemporanea e un evento Google spostato | **Vai / non vai**. Se non vai: variante SimplyBook.me |
| 1 | Accettazione e acconto; raccolta materiali e accessi; hosting e dominio; struttura del sito; bozza grafica della home | Bozza home approvata |
| 2 | Pagine *Accueil*, *À propos*, *Contact*, *Réserver*; configurazione reale di Amelia (sedi, orari, eccezioni, Google, modelli email, SMTP) | Sito completo in staging |
| 3 | Test completi (4 casi, mobile iOS e Android, consegna email); SEO di base e schema; revisioni; approvazione di testi e qualifiche | Approvazione finale |
| 4 | Pubblicazione, test in produzione, formazione di Giuliano (1 h + guida), monitoraggio stretto della prima settimana | Consegna e saldo |

**La parte più rischiosa** è la combinazione **"stesso professionista, sedi diverse a fasce orarie, buffer che deve stare prima di un evento Google"** (casi 1 e 2). Va provata per prima, perché decide la tecnologia.

---

## 9. Punti da chiarire con Giuliano

| Punto | Incide sulla tecnologia? |
| --- | --- |
| Numero e indirizzi delle sedi, orari ricorrenti, eccezioni, festività | Il numero no; **orari diversi per sede nello stesso giorno sì** (è il test della settimana 0) |
| **Tempi di trasferimento fra sedi** | **Sì**: se devono essere automatici solo al cambio di sede, nessun SaaS lo fa. Con fasce separate per sede si risolve in configurazione |
| Intervallo fra gli orari di inizio, anticipo minimo e massimo, pausa oltre la chiusura | No: configurazione |
| Prima seduta a scelta libera o verificata sullo storico | **Sì** se serve una verifica automatica (oggi solo su misura). La scelta libera con avviso nella pagina è configurazione |
| Conferma immediata o manuale; spostamenti e cancellazioni da parte del cliente; limiti | Per lo più configurazione (tutte e tre le opzioni lo supportano) |
| Calendari da collegare, fuso orario, comportamento alle modifiche su Google | **Sì**: se Giuliano vuole gestire le prenotazioni **da Google** (spostarle lì), Amelia non basta e la soluzione va ripensata |
| Dati del modulo, tempi dei promemoria, lingua del pannello | No: configurazione (Amelia ha l'interfaccia di amministrazione anche in italiano e francese) |
| Volume di prenotazioni | Solo per il piano SimplyBook (limite di 100/mese sul Basic) |
| Dominio e hosting esistenti | No, salvo hosting incompatibili con WordPress |
| Paese di esercizio e gestione dei dati | Sì per la scelta del fornitore: se opera in Svizzera vale la nLPD; per clienti nell'UE anche il GDPR. Hosting in UE o CH consigliato. **Non serve raccogliere dati sanitari**, e lo eviterei |
| Blog al lancio o dopo | No per l'opzione 1; nel codice aggiunge 3–6 h di setup |

Altri due punti per te:
- Le tariffe sono in CHF e il preventivo in euro: verifica con il commercialista la fatturazione verso un cliente estero, se Giuliano è in Svizzera.
- La licenza Amelia in USD ti espone al cambio sui rinnovi: la clausola "variazioni comunicate prima del rinnovo" ti copre.

### Le tre domande da fare per prime
1. **"In quali sedi riceve, con quali giorni e orari? Le capita di lavorare in due sedi nello stesso giorno, e quanto tempo le serve per spostarsi?"** Decide la configurazione e il test di fattibilità.
2. **"Quando un appuntamento cambia, preferisce gestirlo dal pannello del sito o spostarlo direttamente su Google Calendar? E i clienti possono annullare o spostare da soli, con quale preavviso?"** Decide se Amelia basta.
3. **"In quale paese esercita, quante sedute fa in media al mese, e ha già dominio, hosting o un account Google dedicato all'attività?"** Decide fornitori, piano, dati e tempi di avvio.

---

## 10. Fonti e limiti della verifica

Verifica eseguita il **17 dicembre 2026**.

**Limite importante**: da questo ambiente non ho potuto aprire direttamente le pagine ufficiali (wpamelia.com, cal.com, simplybook.me sono bloccati dalla rete). I dati vengono dagli estratti delle pagine ufficiali indicizzate dal motore di ricerca, con le date indicate dove disponibili. **Ricontrolla le pagine prezzi prima di inviare la versione definitiva del preventivo.**

| Dato | Fonte | Stato |
| --- | --- | --- |
| Amelia Standard 99 $/anno (1 sito), 299 $ lifetime; Starter senza sync; prezzi indicati come controllati il 13/10/2026 | [wpamelia.com: confronto plugin di prenotazione](https://wpamelia.com/wordpress-schedule-plugin/), [wpamelia.com: Setmore alternatives](https://wpamelia.com/setmore-alternatives/) | Pagine del produttore ma non la pagina prezzi: **[Da verificare]** su [wpamelia.com/pricing](https://wpamelia.com/pricing/) |
| Pagine Amelia più vecchie con prezzi diversi (79–89 $) | [wpamelia.com: Amelia vs Acuity](https://wpamelia.com/amelia-vs-acuity-scheduling/), [wpamelia.com: LatePoint](https://wpamelia.com/latepoint/) | Superate |
| Amelia: eventi Google "occupati" bloccano gli slot, "liberi" ignorati; fino a 6 calendari controllati; limite di eventi letti | [Google Calendar settings](https://wpamelia.com/documentation/google-calendar-settings/), [Connecting employees to Google Calendar](https://wpamelia.com/documentation/google-calendar-employees/), [Google Calendar advanced setup](https://wpamelia.com/documentation/google-calendar-advanced-setup/) | Documentazione ufficiale |
| Amelia: giorni speciali con più fasce, ciascuna con servizi e sede | [Special days](https://wpamelia.com/documentation/special-days/) | Documentazione ufficiale; sede per fascia nell'orario settimanale **[Da verificare]** |
| Amelia: correzioni sugli slot Google nelle versioni 9.7 e 9.9 | [Changelog](https://wpamelia.com/documentation/changelog/) | Documentazione ufficiale |
| Recensioni di terzi con dati Amelia contrastanti | [WPBeginner](https://www.wpbeginner.com/solutions/amelia/), [aThemes](https://athemes.com/reviews/amelia-plugin-review/), [Capterra](https://www.capterra.com/p/200413/Amelia/pricing/) | Solo per contesto |
| Cal.com: Individuals gratuito (1 utente); Teams 12 $/utente/mese annuale; Organizations 28 $ | [cal.com/pricing](https://cal.com/pricing) | Estratto di circa 8 mesi fa: **[Da verificare]** |
| Cal.com: buffer prima e dopo per tipo di evento; disponibilità per tipo di evento; conflitti con Google | [How to set buffer time](https://cal.com/help/event-types/how-to-set-buffer), [Slot display issues](https://cal.com/docs/troubleshooting-guides/booking-page/event-type-slot-availability-issues) | Documentazione ufficiale |
| Cal.com: traduzione automatica delle email ai clienti solo nel piano Organizations | [Workflows overview](https://cal.com/help/workflows/workflowsoverview), [General settings](https://cal.com/help/my-account/general-settings) | Documentazione ufficiale |
| Cal.com: hosting UE | Non trovato | **Non verificato** |
| SimplyBook.me: Basic 13,90 €/mese, 100 prenotazioni, 3 custom features; Standard 29,90 €; Premium 59,90 € | [simplybook.me/pricing](https://simplybook.me/pricing?_locale=br), [Calcolatore piani](https://simplybook.me/en/get-subscription-plan) | Estratti: **[Da verificare]**; prezzi annuali e IVA non verificati |
| SimplyBook.me: sync Google bidirezionale, eventi "occupati" bloccano, ritardo fino a 10 minuti; buffer per servizio | [Calendar Sync custom feature](https://help.simplybook.me/index.php/Calendar_Sync_custom_feature), [Booking system features](https://simplybook.me/en/booking-system-features), [FAQ](https://simplybook.me/en/faq) | Documentazione ufficiale (circa 11 mesi fa) |
| SimplyBook.me: orari per sede, app mobile per l'amministratore, hosting dei dati, export | — | **Non verificato** |
| Prezzi di hosting, dominio, provider email, database gestiti; cambio USD/EUR | — | **Stime mie [Ipotesi]**, non verificate |

---

## 11. Amelia nel dettaglio: requisito per requisito, e dove servono snippet

Aggiunta del 17/12/2026. Chiarimento: la raccomandazione resta **Amelia**. SimplyBook.me è solo il piano B, se la prova tecnica fallisce.

Legenda: **Nativo** = si fa con le impostazioni. **Config** = si ottiene con una scelta di configurazione. **Snippet** = serve un po' di codice (plugin Code Snippets o mu-plugin). **Test** = da confermare nella prova della settimana 0.

### 11.1 Copertura dei requisiti

| Requisito | Amelia | Come | Fonte |
| --- | --- | --- | --- |
| 1 professionista, agenda unica fra le sedi | **Nativo** | 1 dipendente ("Giuliano"); ogni prenotazione lo occupa in tutte le sedi | [Work hours](https://wpamelia.com/documentation/work-hours/) |
| Orari diversi per sede, anche nello stesso giorno | **Nativo** | Ogni giorno ha più fasce; ogni fascia ha orario, servizi e **sede**, ad esempio sede A al mattino e B al pomeriggio | [Work hours](https://wpamelia.com/documentation/work-hours/), [Multiple locations](https://wpamelia.com/documentation/multiple-locations/) |
| Più sedi nella stessa fascia | **Nativo** | Una fascia può avere più sedi: se ne prenoti una, le altre si bloccano per quello slot | [Work hours](https://wpamelia.com/documentation/work-hours/) |
| Eccezioni, ferie, festività | **Nativo** | Giorni speciali (con fasce e sedi proprie) e giorni liberi, anche ricorrenti ogni anno | [Special days](https://wpamelia.com/documentation/special-days/) |
| Aggiungere sedi | **Nativo** | Menu Sedi, poi associare la sede alle fasce | [Multiple locations](https://wpamelia.com/documentation/multiple-locations/) |
| Pausa di 15' dopo la seduta | **Nativo** | Buffer "dopo" impostato su ciascun servizio | [Appointment settings](https://wpamelia.com/documentation/appointment-settings/) |
| Caso 2 (60' prima di un impegno Google) | **Config + Test** | L'opzione *Include service buffer time in time slots* decide se il buffer è una griglia fissa o si applica dopo la prenotazione. Vanno provate entrambe le impostazioni | [Google Calendar settings](https://wpamelia.com/documentation/google-calendar-settings/) |
| Gli impegni Google bloccano il sito | **Nativo** | *Remove Google Calendar busy slots*: gli eventi "occupato" bloccano, quelli "libero" no. Impostare almeno 1000 eventi letti | [Google Calendar settings](https://wpamelia.com/documentation/google-calendar-settings/) |
| Le prenotazioni vanno su Google, pausa inclusa | **Nativo** | *Include buffer time in calendar events* | [Google Calendar settings](https://wpamelia.com/documentation/google-calendar-settings/) |
| Sito ed email in francese | **Config** | Etichette del modulo modificabili in *Customize*. I modelli email nascono in inglese: vanno **riscritti in francese** (circa 1–2 h, testi da far approvare a Giuliano). Con un sito solo francese non serve un plugin multilingue | [Multilingual support](https://wpamelia.com/documentation/multilingual-support/), [Customize](https://wpamelia.com/documentation/customize/) |
| Sede indicata nelle email | **Nativo + Test** | Ci sono segnaposto per i dati della sede; il segnaposto per l'indirizzo è da verificare. In alternativa, indirizzo e indicazioni nella descrizione della sede con `%location_description%` | [Notification placeholders](https://wpamelia.com/documentation/notification-placeholders/) |
| Promemoria | **Nativo** | Notifiche programmate ("next day reminder" e simili). Consiglio un cron di sistema al posto di WP-cron [Suggerito] | [Customer notifications](https://wpamelia.com/documentation/customer-notifications/) |
| Anticipo minimo di prenotazione | **Nativo** | Globale, oppure diverso per servizio | [General settings](https://wpamelia.com/documentation/general-settings/) |
| Cancellazione e spostamento dal cliente, con preavviso minimo | **Nativo** | Pannello cliente + link di cancellazione nelle email; preavvisi separati per annullare e per spostare | [Customer panel](https://wpamelia.com/documentation/customer-panel/) |
| Pannello per Giuliano | **Nativo** | Back-end Amelia (calendario, appuntamenti) oppure Employee Panel sul sito, usabile dal telefono. Lui può gestire da solo giorni speciali e ferie se gli dai il permesso | [Employee panel](https://wpamelia.com/documentation/employee-panel/) |
| Grafica | **Config** | *Customize*: colori, pulsanti e font globali, più opzioni, etichette e colori per ogni passaggio del modulo. Integrazione Elementor. Per i dettagli fini, CSS personalizzato | [Customize](https://wpamelia.com/documentation/customize/), [Step-by-step customization](https://wpamelia.com/documentation/step-by-step-customization/), [Elementor integration](https://wpamelia.com/documentation/elementor-integration/) |
| Più professionisti in futuro | **Nativo** | Basta aggiungere dipendenti. È il punto forte di Amelia rispetto a Cal.com | — |
| Prima seduta solo per clienti nuovi | **Snippet** se serve la verifica | Vedi 11.2 | [WP hooks bookings](https://wpamelia.com/documentation/wp-hooks-bookings/) |
| Tempo di trasferimento solo al cambio di sede | **Config** (non con snippet) | Vedi 11.2 | — |
| Due conferme simultanee (caso 3) | **Test** | Amelia ricontrolla la disponibilità al salvataggio. Va provato con due browser | — |
| Google o email non rispondono (caso 4) | **Config + snippet facoltativo** | Vedi 11.2 | — |

### 11.2 Dove ha senso uno snippet, e dove no

Amelia espone hook WordPress documentati: [panoramica](https://wpamelia.com/documentation/wordpress-hooks-overview/), [prenotazioni](https://wpamelia.com/documentation/wp-hooks-bookings/), [appuntamenti](https://wpamelia.com/documentation/wp-hooks-appointments/). Il più utile è il filtro `amelia_before_booking_added_filter`, che consente di modificare o **bloccare** una prenotazione lanciando un'eccezione: il messaggio compare al cliente al posto della conferma.

| Esigenza | Snippet? | Proposta | Ore |
| --- | --- | --- | ---: |
| **Prima seduta solo per nuovi clienti** | **Sì**, se Giuliano vuole la verifica | Nel filtro sopra: se il servizio è *Première séance* e l'email ha già appuntamenti passati, blocca con *"Vous êtes déjà venu·e : merci de choisir une Séance de suivi."* Senza verifica basta una nota nel modulo (config) | 2–4 |
| **Tempo di trasferimento solo al cambio sede** | **No** | Non ho trovato un hook documentato per filtrare gli slot mostrati. Uno snippet potrebbe solo rifiutare la prenotazione dopo che il cliente ha scelto l'orario, che è una pessima esperienza. Meglio la configurazione: fasce per sede separate da uno stacco (es. A 9–13, B 14–19) | 0 |
| **Avviso se un appuntamento non è arrivato su Google** | Facoltativo | Job giornaliero che elenca gli appuntamenti futuri senza evento Google collegato e manda un'email a Giuliano e a te. Va letto il campo dell'ID evento nel database di Amelia [Da verificare] | 2–3 |
| **Email non consegnate** | No | Plugin SMTP con log e reinvio + provider transazionale (config) | 0 |
| **Grafica oltre Customize** | CSS | Poche regole CSS nel tema o in Elementor | 1–2 |
| **Concorrenza (caso 3)** | Solo se il test fallisce | Prima si prova, poi si decide | — |

**Rischio degli snippet**: gli hook possono cambiare con gli aggiornamenti di Amelia.
- Tienine pochi, documentati, in un unico plugin "Art Massage – personalizzazioni" sotto il tuo controllo.
- Dopo ogni aggiornamento di Amelia, prova la prenotazione in staging.
- Sono anche un motivo in più per includere gli aggiornamenti nel canone da 450 €.

### 11.3 Effetto sulla stima

- **Senza snippet**: invariata (29–50 h).
- **Con verifica della prima seduta + avviso Google**: +4–7 h, cioè 33–57 h. Il compenso implicito sulla sola realizzazione passa da circa 24–41 a circa 21–36 €/h.
- **Se Giuliano vuole la verifica della prima seduta**, quotala come extra (es. 150–250 €), perché nel preventivo le "funzionalità extra" sono escluse.

### 11.4 Cosa manca ancora da verificare (nella prova della settimana 0)

1. Il caso 2 con le due impostazioni del buffer.
2. Il segnaposto dell'indirizzo della sede nelle email.
3. ~~Che il piano Standard includa Google Calendar~~: **confermato** dalla documentazione ufficiale (Standard, Pro ed Elite; non Starter né la versione gratuita). Resta solo da controllare nella prova che il blocco degli impegni Google funzioni come previsto.
4. Il caso 3 con due browser.
5. Cosa succede quando un evento creato da Amelia viene spostato o cancellato su Google: la notifica al cliente, la sede indicata e il messaggio di cancellazione ("Rejected") in francese.
