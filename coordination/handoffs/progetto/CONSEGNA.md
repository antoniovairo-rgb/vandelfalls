# Passaggio di consegna nel progetto (PO-167, 05/12/2026)

Il lavoro di Vandel Falls passa dalla «sessione principale» al coordinatore del progetto «Vandel Falls – Cortina di fumo». Questo file elenca tutto quello che serve per ripartire senza perdere niente. Lo ha scritto la sessione principale uscente; dove un dato non è verificato lo dice.

## 1. Stato al passaggio

- **Pausa in corso** (PO-166, dal 17/11): niente lavoro e niente pubblicazioni finché il PO non dà il via. Il primo messaggio del coordinatore al PO dovrebbe chiedere se riprendere e da cosa.
- **main** = ultima versione pubblicata **0.71.0** (rilascio 74e02d8, «correzioni grafiche piccole», D-283). Pagine GitHub e CI verdi su quel rilascio.
- **Ramo principale di lavoro**: `claude/valmora-l1-setup-schema-xdrbx7`, allineato con main (solo governo e documenti in più rispetto al codice di main).
- **Pagina di governo** (artefatto privato del PO): https://claude.ai/artifact/F9Bn7fHTSDD5V3P8bk6Eo7 — si rigenera con `node tools/governo-html.mjs` da `docs/governo/` e si ripubblica dopo ogni rilascio.
- **APK di prova**: https://antoniovairo-rgb.github.io/vandelfalls/vandelfalls.apk e release `apk-debug` (PO-157). Il controllo che l'APK sia stato rigenerato con la 0.71.0 non è stato fatto: Non posso confermarlo.

## 2. Lavoro aperto, in ordine

### 2.1 Rilascio 0.72.0 — pastiglie ferme sulla mappa (D-279, D-281, D-282, D-284)

- Ramo `claude/valmora-pastiglie-ferme`, codice **b5582d56** (testa eec1d63e, solo appunti e STABILITA).
- Approvazioni del PO già date: provini (D-281, 16/11), ricalcolo leggero (D-281), e34 lasciato così (D-282), pubblicare con le 10 coperte dichiarate (D-284).
- Misure su 36 episodi (oltre 44 px / massimo): 360 → 329/176, 375 → 347/134, 412 → 90/134 (main 818/596/246). Coperte «sotto il proprio nome» 10/0/0, «sotto il nome di altri» 26/20/0 (main 31/20/0).
- Fatto: CI 1496 verde 10/10 su b5582d56; parte g1 della catena grafica a 360 (token, build, email, foto) verde.
- **Da fare per pubblicare:**
  1. Riparare lo strumento del giro «immediata» (`tools/spostamento-po152b.mjs:85` e `:163-183`): dipende dai segni ▲/▼ che durano 1,8 s veri; e21 ha dato 7/69 in 1 prova su 3 contro il tetto 8/83 (rilievo R1 della quarta revisione, D-284). Dopo la correzione: verde e rosso C281O01 per la strada del braccio, 3 prove ciascuno.
  2. Misurare le pastiglie di settori diversi sovrapposte dopo la mossa (75/818 contro 52/787 su main, nota R3): se è un peggioramento, decidere col PO.
  3. Catena grafica a 360: g2 (build, schieramenti, offline, caratteri, altezze) e g3 (build, bracci-rossi-grafica), ognuna sotto le 2 ore.
  4. 3 giri governo + logica.
  5. Unione con main: conflitti attesi su STABILITA.json, governo.html e due righe di `tools/passi-grafica.mjs` (PARTE_ROSSO e l'elenco dei bracci: tenere C279F01, C281T01, C281O01, C281S01 del ramo e C283F01 di main), poi rifare bracci-rossi-grafica.
  6. GAME_VERSION 0.72.0 con commento, docs/RILASCIO.md, riga di roadmap, CI 10/10 sull'ultimo commit di codice, passo email, promozione, roadmap «pubblicato», pagina di governo.
- Appunti completi della sviluppatrice alla pausa: `coordination/handoffs/sviluppatrice/s11-po152b/PAUSA.md`.
- Revisioni a mente fresca già fatte su questo lotto: 4 (D-280 e D-284). Dopo le correzioni dei punti 1-2 serve una revisione breve solo sul delta.

### 2.2 Lotto mappa di D-283 (dopo la 0.72.0)

Già deciso dal PO (D-283), da fare in quest'ordine:
- riquadro «Mossa fatta» mai sopra le unità (difetto alto a 360/375);
- forma della tensione dei settori oltre al colore (spicchio che cresce, croce al massimo, nessun numero);
- freccia piena «da → a» dopo la mossa, striscia dell'ondata, vassoio più chiaro;
- pila delle pastiglie sotto i 375 px;
- residui dichiarati da chiudere qui: 10 coperte sotto il proprio nome a 360 (tetto da portare a 0), coperte sotto il nome di altri (e06 ×20 anche su main), e08 squadre@piazzale sotto il disco di strada_cinderwick;
- D-16: costo ripetuto nella radio (misure in `docs/foto/d283/d16/APPUNTI.md`, ramo `claude/valmora-grafica-piccole`);
- verbale di e36: pulsante mappa con la sola icona (incoerente con «Mappa» degli altri episodi);
- braccio deterministico per lo strumento dello spostamento: un aggancio di prova che allunghi l'ingresso della risposta, come `__VALMORA_SECONDO_MS`.
- Per ultima: chiamata «a cassetto» sugli schermi corti, da provare col PO su 2-3 episodi.

Rapporto del collaudo grafico da cui nasce il lotto: `docs/collaudo/grafica-fable/RAPPORTO.md` sul ramo `claude/valmora-collaudo-grafico-fable`.

### 2.3 Dopo

- Controllo sicurezza per il Play dentro `tools/aab.mjs` (D-277, PO-161).
- Testo al 130% (C52-04/05) e prova col carattere di sistema grande su un telefono.
- Secondo collaudo da tester esterno.
- L3: test chiuso su Play (catena completa 3/3, il PO firma l'AAB; PO-144, PO-151).

## 3. Sessioni al momento del passaggio

| Sessione | Stato | Cosa fare |
|---|---|---|
| S-11 (sviluppatrice, ramo pastiglie ferme) | in pausa, nessun processo attivo | non si può spostare nel progetto: un thread del progetto riparte dal ramo e dagli appunti; poi la sessione principale la archivia |
| S-26, S-27, S-28, revisioni con il modello più capace | archiviate | — |
| Sessione principale uscente | resta per domande, non coordina più | — |

## 4. Abitudini che hanno funzionato (e perché)

- **Revisione a mente fresca col modello più capace** (D-280): 5 revisioni, difetti veri in tutte e nessun falso allarme sul codice; costo 6-11 $ a listino ciascuna. Le si dà il codice e il requisito del PO, mai le conclusioni dei colleghi.
- **I contenitori cloud si riavviano ogni 2-2,5 ore** durante i giri lunghi: pubblicare spesso sul ramo (anche commit di soli appunti), spezzare le catene in parti dichiarate sotto le 2 ore.
- **Bracci ciechi**: tre volte un braccio è risultato cieco solo in CI perché provato fuori dalla sua strada (regola in consegna.md).
- **Il PO approva i provini prima del rilascio** e vuole le scelte col questionario; le decisioni tecniche le prende il coordinatore e le scrive in DECISIONI.
- **Strumenti instabili**: un rosso che passa al nuovo tentativo è instabilità dello strumento, si ripara lo strumento (esempi: C272A01, salti nella «completa», spostamento a finestre di tempo).

## 5. Primo messaggio suggerito al PO dal coordinatore

«Lotto in corso: passaggio nel progetto (PO-167) · Voci toccate: PO-166, PO-167 · Richieste nuove registrate: nessuna. Ho letto la consegna: siamo in pausa dal 17/11, con la 0.72.0 (pastiglie ferme) quasi pronta. Riprendiamo dalla 0.72.0?» — con un questionario: riprendere dalla 0.72.0 (consigliata) / restare in pausa / altro.
