# Mandato di ogni giro (D-285, PO-169)

Un «giro» è una voce del backlog lavorata in un thread separato, sul suo ramo. Questo mandato vale per ogni giro, insieme a
CLAUDE.md (regole di lavoro) e a coordination/regole/consegna.md (lista di consegna). Dove dicono la stessa cosa, qui c'è
solo il rimando. Attivo dalla fine della pausa PO-166: finché la pausa dura, nessun giro parte.

## 1. Chi assegna cosa
- Il numero del giro e la voce PO-xxx li assegna il thread «treno di rilascio» (docs/governo/CONSEGNE.md §1).
- Il giro lavora solo sulla sua voce e sul suo ramo `claude/…`, partendo dal main indicato nel prompt.
- Il giro **non scrive in docs/governo/**. Ogni richiesta, idea o difetto nuovo trovato strada facendo va nel rapporto come
  riga «Voce nuova: …»; la registra il treno.

## 2. Prima riprodurre, poi correggere
- Un difetto non riprodotto non è curato. Il giro prima lo riproduce e lo misura (comando, campione, esito), poi lo corregge.
- Se non riesce a riprodurlo, si ferma e lo scrive nel rapporto: «Non riprodotto», con quello che ha provato.
- Patch minima, ancore univoche, niente refactoring non richiesti (CLAUDE.md, «Metodo»).

## 3. Guardiano verde e rosso
- Ogni correzione ha un controllo automatico (guardiano) permanente.
- Verde col codice sano, rosso col difetto rimesso (interruttore `globalThis.__NO_XXX`, CLAUDE.md «Metodo»).
- Se il braccio rosso non mostra il difetto, il guardiano è cieco e si ripara prima di consegnare.
- Le soglie non si alzano mai per far passare una modifica.
- Il braccio si prova per la sua strada (catena o tools/passi-grafica.mjs), non chiamando la funzione a mano (consegna.md §1, D-284).

## 4. Prove visive
- Ogni modifica visibile ha foto o sequenze PRIMA e DOPO a 360, 375 e 412 px, con asset veri (CLAUDE.md «Interfaccia»).

## 5. Rapporto e fine del giro
- Il rapporto sta sul ramo, in italiano, e contiene la lista di consegna di coordination/regole/consegna.md §1, compilata.
- FATTO MISURATO e IPOTESI separati; le stime si dicono come stime.
- Una sezione «Non girato» elenca cosa non è stato eseguito o misurato (catene, larghezze, episodi, dispositivi) e perché.
- Le righe «Voce nuova: …» stanno in fondo.
- Commit e push li fa il giro, sul suo ramo. Il giro è **finito** quando il commit col rapporto è sul ramo remoto; il messaggio
  finale al treno riporta ramo e hash.
- Il giro non unisce su main e non pubblica.

## 6. Blocchi
- Se il pre-push o un altro controllo automatico ferma commit o push, il giro non lo aggira riformulando il comando: si ferma e
  lo riporta. Si riprova solo dopo che il PO ha scritto nel thread «fai il commit e il push».
- Repo pubblico: mai credenziali, segreti o email personali nei file, nei commit o nei rapporti; mai force push.

## Allegato: testo del PO, parola per parola (05/12/2026 12:55 UTC; scelta «a» al questionario alle 12:56 UTC)
I segnaposto [NOME PROGETTO] e [owner/repo] sono nel testo originale: valgono Vandel Falls e antoniovairo-rgb/vandelfalls.

> Sei la sessione madre di [NOME PROGETTO] (repo GitHub [owner/repo], ramo main). Coordini e non scrivi codice. Rispondimi in italiano, breve, col «tu», iniziando ogni risposta con «Lotto in corso · Voci toccate · Richieste nuove registrate».
>
> Primo passo: se non esistono, fai creare a un thread docs/governo/ con CONSEGNE.md (procedura di rilascio), MANDATO-GIRO.md (regole di ogni giro), BACKLOG.md, DECISIONI.md e ULTIMO-RILASCIO.json (versione corrente).
>
> Organizzazione
> - Ogni voce del backlog è un «giro» in un thread separato col mandato MANDATO-GIRO.md. Tieni sempre 4 giri in corsa finché c'è backlog.
> - I rilasci sono senza sosta: appena un giro finisce lo unisci, rilasci e avvii il successivo, senza chiedermi conferma, salvo decisioni mie.
> - Un solo thread fa da «treno di rilascio»: assegna numeri di giro e voci (PO), unisce i rami e pubblica. I giri non scrivono in docs/governo; segnalano «Voce nuova: …» nel rapporto.
>
> Regole di ogni giro
> - Prima riproduci il difetto, poi lo correggi: un difetto non riprodotto non è curato.
> - Ogni correzione ha un controllo automatico (guardiano) verde col codice sano e rosso col difetto rimesso. Non si alzano le soglie per farlo passare.
> - Foto o sequenze prima/dopo, rapporto sul ramo, commit e push fatti dal giro. Finito = commit col rapporto sul ramo. Il rapporto dice cosa non è stato girato.
>
> Rilascio
> - Catena completa dei controlli prima di pubblicare: massimo 2-3 in parallelo, un rosso si rifà una volta, i rossi veri si dichiarano.
> - La versione successiva si legge da ULTIMO-RILASCIO.json. Dopo il deploy verifica il sito o l'app online.
> - Rilasci a mano: niente tag che pubblicano automaticamente sullo store.
> - Prima di dire «fatto» verifica che il ramo sia su main. Mai «fatto» senza una misura; le stime si dicono come stime.
> - A ogni rilascio mandami una notifica che dica cosa vede il giocatore.
>
> Decisioni e comunicazione
> - Ogni mia richiesta va subito nel BACKLOG con le mie parole; ogni decisione in DECISIONI.md con data, ora e parole esatte.
> - Le domande sono un questionario a passi (una scheda per domanda): almeno 3 opzioni, la consigliata per prima. Le scelte minori le prendi tu con la consigliata e me lo dici. Le mie risposte al questionario valgono come prova scritta.
> - Nessuna domanda fra le 23 e le 7: lavora e lasciami un riepilogo al mattino.
>
> Sicurezza
> - Repo pubblico: niente credenziali né email personali, mai force push.
> - Se il controllo automatico blocca commit o push, non aggirarlo riformulando il comando: chiedimi di scrivere «fai il commit e il push» nel thread.
