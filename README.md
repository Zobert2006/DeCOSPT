# DeCOSPT

**Derivated and Complete Open Source Personality Test** — *Protocollo di auto-valutazione della personalità e monitoraggio nel tempo*

> **[Apri DeCOSPT nel browser](https://zobert2006.github.io/DeCOSPT/)**  
> Funziona su computer, smartphone e tablet, senza registrazione e con salvataggio esclusivamente sul proprio dispositivo.

---

## Cos'è DeCOSPT

**DeCOSPT** è uno strumento pensato per aiutare chi desidera esplorare in modo ordinato e rigoroso la propria personalità, il proprio stato emotivo e il loro andamento nel tempo, oppure preparare una documentazione chiara e strutturata da condividere con uno psicologo o uno psichiatra.

Invece di affidarsi a un singolo questionario isolato — spesso facile da fraintendere — DeCOSPT riunisce in un unico ambiente **19 questionari psicometrici riconosciuti dalla letteratura scientifica e disponibili ad uso aperto**, organizzandoli in modo da distinguere sempre tre livelli molto diversi tra loro:

1. **Come sei di solito** (tratti stabili e funzionamento di personalità);
2. **Come stai in questo periodo** (umore, ansia, stress e sintomi recenti);
3. **Aree specifiche di approfondimento** (screening mirati da compilare solo se pertinenti).

> **Importante:** DeCOSPT **non è uno strumento diagnostico** né un dispositivo medico. Serve per osservare, organizzare e monitorare i propri vissuti in modo strutturato, non per formulare autodiagnosi.

---

## Cosa include il protocollo

I questionari sono divisi in tre categorie e **non vanno compilati tutti insieme**: puoi scegliere un modulo alla volta secondo le tue esigenze e ripeterlo nel tempo.

### 1. Strutturali · Tratto *(personalità e qualità delle risposte)*
Descrivono le caratteristiche più stabili nel tempo e verificano che le risposte siano state date in modo attento e coerente.
- **IPIP-NEO-120** *(120 domande)* — Profilo dei 5 grandi fattori della personalità (**Big Five**: Nevroticismo, Estroversione, Apertura mentale, Amicalità, Coscienziosità) e delle loro 30 sfaccettature.
- **LPFS-BF 2.0** *(12 domande)* — Valuta il funzionamento globale della personalità, suddiviso tra rapporto con sé stessi (identità, autodirezionalità) e rapporto con gli altri (empatia, intimità).
- **PID-5** *(220 domande)* — Esplora in dettaglio 5 grandi domini e 25 sfaccettature di tratti di personalità secondo il modello dimensionale del DSM-5 (Affettività Negativa, Distacco, Antagonismo, Disinibizione, Psicoticismo).
- **BIDR-16** *(16 domande)* — Rileva la naturale tendenza a presentarsi sotto una luce eccessivamente positiva o socialmente desiderabile.
- **CTRL-INF** *(6 domande)* — Breve controllo di lettura attenta e coerenza per segnalare eventuali distrazioni durante la compilazione.

### 2. Qui e Ora · Stato *(come stai nelle ultime settimane)*
Fotografano il momento presente e sono pensati per essere ripetuti a distanza di settimane o mesi per osservare miglioramenti o fasi di maggiore difficoltà.
- **DASS-21** *(21 domande)* — Depressione, ansia e stress negli ultimi 7 giorni.
- **PHQ-9** *(9 domande + item 10 di compromissione funzionale)* — Sintomi depressivi nelle ultime 2 settimane, con flag di sicurezza dedicato sull'Item 9.
- **GAD-7** *(7 domande)* — Ansia generalizzata nelle ultime 2 settimane.
- **PHQ-15** *(15 domande)* — Carico di sintomi fisici e somatici nelle ultime 4 settimane.

### 3. Screening Mirati *(aree specifiche, facoltativi)*
Questionari brevi ad alta sensibilità utili per raccogliere segnali preliminari su temi specifici da approfondire eventualmente in sede clinica.
- **MDQ** *(15 domande con ramificazione sugli item 14–15 e ancoraggio temporale pre-blocco)* — Episodi di umore elevato / spettro bipolare.
- **PQ-16** *(16 domande + scala di Distress 0–3 condizionale per ogni item «Vero»)* — Esperienze percettive o convinzioni insolite con valutazione del disagio associato (Ising et al., 2012).
- **PCL-5** *(20 domande)* — Sintomi legati a eventi traumatici (PTSD), con regola di positività di cluster DSM-5 (conteggio item ≥ 2) e ancoraggio al Criterio A.
- **DES-II** *(28 domande)* — Frequenza di esperienze dissociative (con fascia normativa < 15 e nota metodologica sul Taxon DES-T).
- **OCI-R** *(18 domande)* — Pensieri ossessivi e comportamenti compulsivi (spettro Internalizzante · Paura/DOC).
- **ASRS-v1.1** *(18 domande)* — Difficoltà attentive e impulsività nell'adulto (ADHD), con scoring ufficiale OMS a caselle ombreggiate asimmetriche sulla Parte A.
- **AQ-50** *(50 domande)* — Tratti legati allo spettro autistico.
- **AUDIT** *(10 domande)* e **DAST-10** *(10 domande con salto automatico da Item 1 = No)* — Rapporto con alcol e sostanze.
- **C-SSRS** *(triage gerarchico con ramificazione da Item 2 e doppia finestra temporale lifetime / ultimi 3 mesi su Item 6)* — Screening strutturato del rischio suicidario (facoltativo, di supporto al colloquio clinico).

---

## Come funziona

L'applicazione è divisa in **5 sezioni** semplici da seguire:

1. **Somministrazione**  
   Di default si apre in **Somministrazione semplificata** sul **Nucleo base (Tratto + Stato)** — con un'interfaccia ultra-minimale in **modalità Focus** (senza barra di navigazione, menu o footer durante la compilazione, opzioni sessione richiudibili e `Esc` per mettere in pausa). Il percorso sequenziale continuo preserva la scala e l'orizzonte temporale di ciascun modulo, integra in modo distribuito gli item di controllo attentivo (`CTRL-INF`) dentro il `PID-5` e salva automaticamente ogni risposta per mettere in pausa e riprendere quando vuoi. Con la spunta **Modalità dettagliata** puoi passare in qualsiasi momento alla vista per singolo modulo. Puoi inoltre attivare la **Modalità Blind** e gestire più profili separati sullo stesso dispositivo.
2. **Profili**  
   Appena completi un questionario, DeCOSPT calcola automaticamente i punteggi, li mostra con grafici puliti, affianca gli indicatori di qualità della compilazione (**PID-5-ORS / PID-5-INC** attivi di default, estremizzazione trasversale PID-5, tenuta 1ª vs. 2ª metà *split-half*, polarità e acquiescenza, coerenza *r*<sub>EO</sub> con guardia per profili piatti, controlli attentivi e latenze) e mostra i **riferimenti normativi italiani Open Access** pubblicati (`LPFS-BF 2.0` Gritti 2025, `DASS-21` Bottesi 2015, `AQ-50` Ruta 2012, `DES-II` Mazzotti 2016, `PCL-5` Di Tella 2022, `iPQ-16` Pelizza/Castelnovo).
3. **Comparazione**  
   Riunisce tutti i test completati in un unico quadro d'insieme — includendo un **Cruscotto Psicometrico di Validità a 4 Livelli** (rumore/coerenza/acquiescenza/2ª metà, sovra-segnalazione e incongruenze cross-strumento, desiderabilità sociale/difensività `BIDR-16` e sintesi decisionale con sospensione cautelativa AMPD) e generando in testa una **Relazione Narrativa Semplice giorno per giorno** (100% deterministica, **senza intelligenza artificiale**, scritta in italiano chiaro comprensibile a tutti, con punti di forza e spiegazione dei collegamenti tra i risultati) commutabile con un clic nella **Versione tecnica** per psicologi e psichiatri (HiTOP, AMPD, RCI/MCID, norme italiane).
4. **Materiali**  
   Consente di conservare nello stesso spazio note personali, diari, appunti di colloqui, **file allegati** (PDF, foto/immagini, Markdown, JSON, archivi ZIP e altri documenti, salvati localmente nel browser con anteprima integrata e inclusi nei backup JSON) e, se già possiedi referti clinici esterni (come **MMPI-2** o **MCMI-III/IV**), di trascriverne manualmente i punteggi — con lettura automatica integrata degli indici di validità MMPI-2 trascritti (`L`, `F`, `Fb`, `Fp`, `K`, `VRIN`, `TRIN`, stacco `Fb − F` e pattern `F`/`K`).
5. **Esportazione**  
   Permette di stampare o salvare un **report in PDF** completo che include la **Relazione Automatica giorno per giorno**, i profili grafici, le tabelle HiTOP/AMPD/RCI e il **contenuto espanso dei documenti allegati in Materiali** (pagine dei **PDF** rasterizzate ad alta definizione, **Markdown** formattato, **JSON** indentato, immagini e indice archivi ZIP), oltre al dossier Markdown e al backup JSON completo.

---

## Come usarlo su iPhone, smartphone o computer

- Apri **[https://zobert2006.github.io/DeCOSPT/](https://zobert2006.github.io/DeCOSPT/)** da qualsiasi browser moderno.
- **Su iPhone (consigliato):** aprilo in **Safari**, tocca l'icona **Condividi** e scegli **Aggiungi alla schermata Home**. Apparirà come una normale app a schermo intero e continuerà a funzionare anche **offline** dopo la prima apertura.
- **Consiglio per non perdere i dati:** poiché tutto è salvato solo sul tuo dispositivo, se cambi telefono o cancelli i dati del browser ricorda prima di scaricare un backup dalla sezione **Esportazione**.

---

## Privacy e riservatezza

La riservatezza è parte integrante del progetto:
- **Nessun dato viene inviato online:** GitHub pubblica esclusivamente la pagina vuota dell'applicazione; tutte le risposte, le note e i risultati rimangono **solo nella memoria del tuo browser**.
- **Nessun account, nessun tracciamento, nessun server esterno** raccoglie ciò che scrivi.
- La custodia e l'eventuale condivisione dei file esportati (PDF, backup, tabelle) rimangono sotto il controllo esclusivo dell'utente.

---

## Avvertenza clinica

I punteggi prodotti da DeCOSPT sono pensati per l'auto-osservazione e come base ordinata di confronto con uno specialista, ma **non sostituiscono mai una valutazione clinica professionale**.  
Gli strumenti di screening, in particolare, sono costruiti per segnalare aree da approfondire e possono produrre molti falsi positivi se letti da soli.

In caso di forte sofferenza emotiva o emergenza, rivolgiti subito a un professionista o ai servizi di supporto:
- Emergenze: **112 / 118**
- Telefono Amico Italia: **02 2327 2327**
- Samaritans Onlus: **06 77208977**

---

## Fonti, attribuzioni e distinzione delle licenze

Non tutti gli strumenti gratuiti sono di pubblico dominio. Per trasparenza giuridica e scientifica, i moduli sono distinti in due categorie:

- **Pubblico dominio / libera riproduzione (open):** IPIP-NEO-120 (Johnson, 2014 / IPIP), DASS-21 (Lovibond & Lovibond, 1995; it. Bottesi et al., 2015), PHQ-9, GAD-7 e PHQ-15 (Kroenke, Spitzer & Williams; distribuzione libera Pfizer), PCL-5 (Weathers et al., 2013; US Dept. of Veterans Affairs / NCPTSD), AUDIT (OMS / Babor et al., 2001), CTRL-INF (item di controllo aperti locali).
- **Gratuiti per uso clinico o ricerca individuale ma soggetti a copyright (ridistribuzione software soggetta a permesso degli editori/autori):** PID-5 (Krueger et al. / APA; it. Fossati et al.), LPFS-BF 2.0 (Weekers et al. / De Viersprong; it. Gritti et al., 2025), BIDR-16 (Paulhus; Hart et al., 2015), MDQ (Hirschfeld et al., 2000), PQ-16 (Ising et al., 2012; it. Pelizza, Azzali, Raballo), DES-II (Carlson & Putnam, 1993), OCI-R (Foa et al., 2002; it. Sica et al., 2009), ASRS-v1.1 (OMS / Kessler et al., 2005; Harvard/NYU), AQ-50 (Baron-Cohen et al. / Autism Research Centre; it. Ruta et al., 2012), DAST-10 (Skinner, 1982 / CAMH), C-SSRS Screener (Posner et al. / Columbia Lighthouse Project).

I riferimenti a MMPI-2 e MCMI-III/IV riguardano esclusivamente l'inserimento manuale di punteggi provenienti da referti clinici esterni già in possesso dell'utente: nessun item, chiave o algoritmo proprietario è presente in questo progetto.
