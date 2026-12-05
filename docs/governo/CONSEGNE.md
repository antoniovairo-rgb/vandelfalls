# Procedura di rilascio (D-285, PO-169)

Vale per il thread «treno di rilascio». Non sostituisce il rituale in 10 passi di docs/governo/ISTRUZIONI_PO.md §7: lo
richiama e aggiunge le regole del PO del 05/12/2026. Attiva dalla fine della pausa PO-166: finché la pausa dura, niente
unioni, niente catene, niente rilasci.

## 1. Il treno di rilascio
- Un solo thread fa da treno. Assegna i numeri di giro e le voci PO-xxx, registra in docs/governo/ le richieste e le righe
  «Voce nuova: …» dei rapporti, unisce i rami dei giri su main e pubblica (D-285: sostituisce «solo la sessione principale
  promuove su main»).
- La sessione principale (coordinatore) tiene 4 giri in corsa finché c'è backlog e avvia il successivo appena uno finisce.
- I rilasci sono senza sosta: un giro finito si unisce e si rilascia senza chiedere conferma al PO, salvo le decisioni che
  spettano a lui (gusto, priorità, ambito, compromessi; zone congelate di DECISIONI.md).

## 2. Ingresso di un giro
Un ramo entra solo se il rapporto sul ramo ha la lista di consegna compilata (coordination/regole/consegna.md §1) e la
sezione «Non girato» (MANDATO-GIRO.md §5). Per mappa e interfaccia vale la revisione a mente fresca (consegna.md §2).

## 3. Rilascio, passo per passo
1. **Versione.** La successiva si legge da docs/governo/ULTIMO-RILASCIO.json; si aumenta GAME_VERSION in src/versione.ts con
   il commento causa, misura, guardiano (CLAUDE.md «Architettura»). ISTRUZIONI_PO §7 passi 1-2.
2. **Catena completa.** `node tools/catena.mjs completa` sulla build del rilascio, mai ricostruendo durante la catena. Al
   massimo 2-3 catene in parallelo. Una catena rossa si rifà una volta da capo sulla stessa build; se resta rossa è un rosso
   vero e si dichiara (non si pubblica). Un rosso che passa al secondo tentativo è instabile: si ripara lo strumento
   (CLAUDE.md «Catene»). Mai filtrare l'uscita senza `set -o pipefail`. ISTRUZIONI_PO §7 passo 3.
3. **Commit, push e unione su main.** Commit piccoli, mai force push, mai rebase di rami condivisi. Il pre-push non si
   aggira: se blocca, ci si ferma e si chiede al PO di scrivere «fai il commit e il push» nel thread. ISTRUZIONI_PO §7 passi 4-5.
4. **Verifica di main.** Prima di dire «fatto» si verifica che il commit sia su origin/main (`git merge-base --is-ancestor`).
   ISTRUZIONI_PO §7 passo 6.
5. **Verifica online.** Il push su main pubblica il sito con .github/workflows/pagine.yml. Dopo il deploy si apre
   https://antoniovairo-rgb.github.io/vandelfalls/ e si controlla che mostri la versione nuova (Crediti). Mai «fatto» senza
   questa misura; le stime si dicono come stime.
6. **ULTIMO-RILASCIO.json.** Si aggiorna con versione, data e ora UTC, hash di main del rilascio.
7. **Notifica al PO.** Annuncio «Pubblicato — Vandel Falls x.y.z» (ISTRUZIONI_PO §7 passo 7) che dice in parole semplici
   **cosa vede il giocatore** di diverso. Fra le 23 e le 7 (Roma) niente domande: la notifica va nel riepilogo del mattino.
8. **Governo.** Verdetti nel backlog, ROADMAP chiusa coi numeri, governo.html rigenerato. ISTRUZIONI_PO §7 passi 8-10.

## 4. Store
- Rilasci a mano: nessun tag o workflow pubblica sullo store. Il pacchetto per il Play Store lo carica solo il PO dalla Play
  Console (CLAUDE.md «Sessioni e git»).
- Prima della versione per il Play Store vale il controllo sicurezza di coordination/regole/consegna.md §3.
