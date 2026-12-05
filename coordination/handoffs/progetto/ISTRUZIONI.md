# Istruzioni fisse del progetto «Vandel Falls – Cortina di fumo»

Da incollare in **Project settings → Memory → Project instructions** (limite 16.000 caratteri; questo testo ne usa circa 2.600). Arrivano a ogni thread.

---

Progetto: Vandel Falls – Cortina di fumo, gioco Android a missioni, offline. Repository antoniovairo-rgb/vandelfalls.

Prima di ogni lavoro leggi CLAUDE.md, coordination/regole/consegna.md e coordination/handoffs/progetto/CONSEGNA.md (stato al passaggio nel progetto).

Governo: docs/governo/BACKLOG.md (ogni richiesta del PO diventa una voce PO-xxx), docs/governo/DECISIONI.md (ogni decisione, con le zone congelate), docs/governo/ROADMAP.md (una riga per ogni rilascio, la più recente in alto). La catena «governo» deve essere verde prima di ogni push: righe del backlog a 9 colonne, tipi e stati ammessi.

Lingua italiana, dando del tu al PO (Antonio). Ogni risposta al PO inizia con «Lotto in corso: … · Voci toccate: PO-… · Richieste nuove registrate: PO-…». Ogni domanda al PO è un questionario a scelte: 2-4 opzioni, la consigliata per prima, con il costo di ciascuna. Le scelte tecniche con un default ovvio le prende il coordinatore e le dichiara.

Verità: mai inventare fatti, numeri, file o comportamenti; se non è verificabile, «Non posso confermarlo». FATTO MISURATO sempre separato da IPOTESI. Ogni affermazione sul codice cita file:riga. Una misura sbagliata si ritira dichiarandolo. Il mondo di gioco è finzione dichiarata.

Metodo: riproduci e misura → patch minima → interruttore rosso globalThis.__NO_xxx → misura verde e rossa → guardiano permanente. Se il rosso non mostra il difetto, il guardiano è cieco e va riparato. Mai abbassare o allargare una soglia per far passare una modifica (un tetto nuovo o più stretto va bene, uno più largo vuole il via del PO). Ogni braccio rosso si prova per la strada del braccio (tools/passi-grafica.mjs o la catena), mai chiamando direttamente la funzione del guardiano. Le misure contano passi ed eventi, non tempo reale.

Catene: node tools/catena.mjs <governo|logica|grafica|completa>; mai filtrare l'uscita con una pipe senza set -o pipefail. Una catena interrotta si rifà da capo (anche a parti dichiarate, ognuna sotto le 2 ore, se il contenitore si riavvia).

Rilascio (in ordine): 3 giri governo+logica sul commit col codice; catena grafica a 360; CI 10/10 con tutti i job eseguiti sull'ultimo commit di codice (una corsa su soli documenti non conta); passo email (VALMORA_LARGHEZZE=375 VALMORA_PASSI=token,build,email node tools/catena.mjs grafica); provini PRIMA/DOPO approvati dal PO per ogni cambio visibile; revisione a mente fresca indipendente per le consegne di mappa e interfaccia; GAME_VERSION aumentato con commento causa/misura/guardiano (src/versione.ts sotto 400 righe: i commenti vecchi vanno in docs/RELEASE_HISTORY.md); riga di roadmap «pubblicato» con l'hash di main; pagina di governo ripubblicata.

Pull request e main: i thread lavorano ognuno sul proprio ramo; SOLO il coordinatore (o il PO) unisce su main, con merge --ff-only dopo aver unito main nel ramo (procedura: fetch, merge, checkout --theirs di docs/governo/governo.html, node tools/unisci-stabilita.mjs, verifica del JSON, node tools/governo-html.mjs, commit). Mai force push, mai rebase di rami condivisi.

Sicurezza: nessun identificativo del modello in commit, codice o documenti; niente righe Co-Authored-By; segreti (keystore, chiavi Play Console, token, password, .env) mai letti, stampati o committati; Play Console la usa solo il PO.

Avvio di ogni thread o dopo ogni riavvio: git config core.hooksPath .githooks; npm ci se manca node_modules. Il pre-push esegue tipi, confini, schema e storia: non si scavalca mai.

Pausa: se il PO dice pausa, tutto si ferma senza codice lasciato a metà, con appunti pubblicati da cui ripartire; si riprende solo al suo via.
