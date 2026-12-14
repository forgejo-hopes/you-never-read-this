Nell’ottobre 2022 Gitea ha annunciato la costituzione di una società. Pochi giorni dopo è iniziata la raccolta di firme per una lettera aperta a nome della comunità di Gitea. Due mesi dopo è nato Forgejo. Probabilmente è così che la maggior parte delle persone conosce questa storia. Nei comunicati e negli articoli del blog degli anni successivi, Forgejo ha presentato la propria nascita come la risposta della comunità alla commercializzazione di Gitea e a quella che ha descritto come una presa di controllo del progetto da parte di un’azienda. I temi ricorrenti erano la gestione affidata alla comunità, la trasparenza, la libertà del software e uno sviluppo indipendente da Gitea.

Volevo capire quanto di questo racconto trovasse riscontro nei fatti. Ho quindi riletto la lettera aperta, i verbali delle elezioni, l’elenco dei firmatari e i comunicati di entrambi i progetti. Poi sono andato a spulciare le rispettive cronologie Git. Ho scoperto che i fatti raccontavano una storia ben diversa da quella che conosce la maggior parte delle persone. Partiamo dall’inizio.

## Parte I — Com’è cominciata

### Perché Gitea ha costituito una società?

Al suo sesto anno, Gitea aveva già provato con bounty, donazioni e grant. Dove altro avrebbe potuto trovare un reddito costante per le persone che mantengono il software?

[L'annuncio di Gitea del 25 ottobre 2022](https://blog.gitea.com/open-source-sustainment/) ha fornito un esempio pratico. Alcune aziende erano disposte a pagare per il supporto, ma avevano regole interne che vietavano la stipula di contratti con singoli individui. Una società avrebbe potuto firmare tali contratti e pagare i maintainer per svolgere il lavoro. Gitea ha dichiarato di aver già offerto a diversi maintainer impieghi part-time e di sperare di trasformarli in full-time.

Lo stesso post affermava che Lunny Xiao avesse già trasferito i domini e i marchi di Gitea alla nuova società. Nei giorni successivi sono emersi 2 interrogativi. Gitea aveva bisogno di una società per pagare i propri sviluppatori? E anche se così fosse stato, perché la società avrebbe dovuto ottenere il nome Gitea?

### Se non ha richiesto 50.000 euro, vuol dire che Gitea aveva soldi da vendere?

Il 31 ottobre 2022, Loïc Dachary ha offerto una spiegazione molto diversa sul [suo blog personale](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Ha affermato di essere stato pagato per il suo lavoro su Gitea fin dall'inizio. Secondo la sua visione, il progetto non aveva problemi a pagare gli sviluppatori. I core maintainer avevano così tanto denaro, sosteneva, da potersi permettere di rinunciare a 50.000 €. Ha accusato gli azionisti di usare la sostenibilità come copertura per una spinta alla massimizzazione dei profitti.

Ricordatevi il nome Loïc Dachary. Ci torneremo quando arriveremo alle firme. Per prima cosa, seguiamo i 50.000 €.

Ho cliccato sulla cifra di 50.000 € nel post del blog di Dachary. Mi ha portato al [suo rapporto sulla sovvenzione del 3 ottobre 2022](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981). Il rapporto non indica alcuna cifra. Spiega però perché il lavoro si è arenato.

Quindi, da dove è uscito quel numero? Ho seguito i link del report fino all'applicazione. Nel mese di agosto 2021, [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) ha delineato un piano per richiedere 50.000 € a NLnet per la federazione. Diciamo che abbiate un account su un sito e notiate un bug in un progetto ospitato su un altro. L'idea è quella di permettervi di segnalare il bug e partecipare alla discussione usando il vostro account esistente, senza dovervi registrare di nuovo da zero. Il [piano di lavoro preliminare](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) utilizzava lo stesso budget. La [pagina del progetto sul sito di NLnet](https://nlnet.nl/project/Gitea/) conferma la sovvenzione, ma non riporta cifre relative all'importo concesso o erogato.

I destinatari previsti non erano sicuri di poter dedicare loro del tempo. Le offerte di aiuto per includere altri sviluppatori nella sovvenzione sono rimaste senza risposta fino alla sua scadenza. Ecco la parte strana. Gli sviluppatori sono effettivamente riusciti a [far approvare parte del lavoro preparatorio](https://github.com/go-gitea/gitea/pull/19133) come volontari, mentre i compiti specifici coperti dalla sovvenzione sono rimasti intoccati. Questa sovvenzione è scaduta il 1 ottobre 2022.

Vorrei capire perché nessuno abbia dato seguito a quelle offerte di aiuto. Ma supponiamo che la burocrazia sia stata superata e che ogni singola attività sia stata portata a termine. **Chi avrebbe pagato qualcuno l'anno successivo per correggere i bug, revisionare le patch e rispondere alle richieste di supporto?**

Gitea sperava che i contratti di supporto potessero aiutare a coprire quel lavoro. Se ciò avrebbe funzionato era una domanda legittima. Il rapporto dello stesso Dachary documenta problemi nel trovare persone con tempo libero e nel ricevere una risposta. Non fornisce alcuna indicazione sul fatto che qualcuno abbia rifiutato la sovvenzione perché disponeva già di fondi sufficienti. Ci dice ancora meno se gli azionisti stessero nascondendo una logica di profitto.

### Una lettera aperta ai responsabili eletti di Gitea

Torniamo al 27 ottobre. La lettera ha affrontato l'altro interrogativo sollevato dall'annuncio dell'azienda. Cosa sarebbe successo ai domini e al marchio di Gitea?

La [lettera aperta di ottobre 2022](https://gitea-open-letter.coding.social/) si apre con “Dear Gitea Owners” (“Cari proprietari di Gitea”). È indirizzata a [Lunny Xiao, Matti Ranta e Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). In Gitea, “owner” (“proprietario”) era un ruolo di progetto che veniva messo in elezione ogni anno. Quei 3 erano stati eletti per il mandato 2022.

La prima frase inizia con “In the name of the Gitea Community who elected you last year” (“A nome della comunità di Gitea che vi ha eletti l'anno scorso”) e prosegue dando il benvenuto alla creazione di una società a scopo di lucro.

La seconda metà è facile da ignorare se si è ascoltata la versione che presenta la vicenda come una lotta per la commercializzazione di Gitea. Gli autori della lettera erano ben felici che i developer potessero guadagnarsi da vivere. Ciò che li ha sconvolti è stato scoprire, nell'[annuncio della nuova società](https://blog.gitea.com/open-source-sustainment/), che Lunny Xiao aveva già trasferito i domini e i trademark di Gitea ad essa. La lettera presentava 3 richieste.

1. Creare una non profit di proprietà della community di Gitea.
2. Trasferire il marchio e i domini di Gitea a Forgejo.
3. Rinominate l'azienda per evitare confusione con l'organizzazione non profit.

La lettera si è conclusa con un giudizio su quanto fosse stata mal accolta l'annuncio. Il 28 ottobre, [un manutentore di Gitea che si definisce tale](https://news.ycombinator.com/item?id=33374148) ha concordato sul fatto che l'annuncio fosse stato gestito male, definendo la lettera una reazione eccessiva. Gli organizzatori [hanno riportato quella stessa obiezione](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406). Nemmeno lui poteva parlare a nome di ogni manutentore. Il suo commento mostra quanto sia facile accorpare due domande diverse. Eri infelice per l'annuncio? Volevi che l'azienda venisse rinominata?

#### Da quando i domini e il marchio appartenevano alla comunità?

[Secondo Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), ha posseduto personalmente sia `gitea.io` che `gitea.com` fin dall'inizio. Con la crescita del progetto, ha registrato il marchio Gitea per proteggerne il brand.

Al momento della pubblicazione della lettera, Gitea era un popolare progetto open source con oltre 1000 contributori. Gli organizzatori volevano che i domini e il marchio venissero trasferiti a una no-profit che non esisteva ancora. Volevano persino che Gitea Ltd cambiasse nome.

Quando, esattamente, la community è diventata proprietaria di quegli asset? Quando il progetto ha ricevuto il suo primo contributo esterno? Quando è arrivato il primo maintainer? Quando il numero di star su GitHub ha raggiunto una certa cifra?

Ho seguito la prima nota a piè di pagina della lettera fino alle [linee guida per la contribuzione in vigore all'epoca](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Prevedevano effettivamente elezioni annuali e il passaggio di consegne ai nuovi project owner eletti. Non sono riuscito a trovare alcuna clausola che obbligasse Lunny a consegnare, insieme a ciò, i suoi domini e il marchio detenuti personalmente.

Cosa si intendeva con “ownership” (proprietà) in questo contesto? Sono tornato al [primo draft di Lunny](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) del 4 novembre 2016. Gli owner uscenti dovevano cedere il potere ai loro successori. La frase immediatamente successiva diceva che se un owner avesse violato le regole di contribuzione, i contributor avrebbero potuto fare il fork del progetto e andare avanti.

Quindi la prima persona a menzionare un fork in questo documento è stato lo stesso Lunny. [Un revisore ha suggerito](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) di lasciare che gli altri owner revocassero invece lo status dell'owner infedele. [La versione approvata quel giorno](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) conteneva già tale modifica. Un mese dopo, quando Gitea [ha spiegato la propria separazione da Gogs](https://blog.gitea.com/welcome-to-gitea/), le domande che sono sorte riguardavano chi potesse scrivere nel repository e chi decidesse quali contributi accettare.

È stato il [PR #631](https://github.com/go-gitea/gitea/pull/631), approvato il 10 gennaio 2017, che ha [cambiato la formulazione](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) da "cedere il potere" a "rinunciare alla proprietà". È proprio quella la formulazione che i firmatari della lettera hanno trovato nel 2022. Leggendo però fino alla fine della frase, i destinatari risultano essere comunque i nuovi proprietari eletti. La clausola non nomina né i domini né il marchio, e non designa alcuna no-profit che li riceva.

In passato, i progetti open source hanno affidato la gestione dei propri trademark e domini a organizzazioni non profit. Nel 2021, Mozilla ha [trasferito i trademark e gli asset infrastrutturali di Rust alla neo-costituita Rust Foundation](https://rustfoundation.org/media/hello-world/).

Quindi la proposta di costituire un'organizzazione non profit mi è sembrata assolutamente ordinaria.

Mi ha colpito il cambio di verbo. Nella [lettera aperta](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) si chiedeva di trasferire i domini e il marchio («transferred»). In [una bozza del messaggio per diffondere la lettera](https://codeberg.org/forgejo/gitea-open-letter/issues/5), gli organizzatori chiedevano di restituirli («given back»).

**Dare qualcosa alla comunità e restituirglielo sono due cose diverse.**

Una è una proposta su chi debba detenere tali asset da questo momento in poi. L'altra ti lascia l'impressione che la community li possedesse un tempo e che qualcuno glieli abbia sottratti.

Ho esaminato l'[annuncio di lancio di Gitea](https://blog.gitea.com/welcome-to-gitea/), i [verbali delle elezioni](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) e le [linee guida per i contributi](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Non ho ancora trovato alcuna traccia che attesti che la community abbia mai posseduto quei domini o il marchio, né che abbia chiesto a Lunny di gestirli per suo conto.

#### Alla fine Gitea ha risposto o no?

Il 30 ottobre, Lunny e techknowlogick [hanno scritto sul blog ufficiale di Gitea](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) che il trasferimento era avvenuto e che i proprietari del progetto avrebbero continuato a votare sul finanziamento e sulla direzione del progetto. Il loro post affrontava le preoccupazioni della community. Non ha mai menzionato la lettera, gli intermediari o una decisione degli azionisti in merito alle 3 richieste.

La versione riguardante gli intermediari proviene [dall'aggiornamento del 30 ottobre degli organizzatori della lettera](https://gitea-open-letter.coding.social/updates/). **Hanno affermato** che si erano tenuti dei colloqui e che gli azionisti non erano d'accordo con le richieste. Non ho trovato alcuna dichiarazione da parte di Gitea che confermi tale ricostruzione dei fatti.

Nella [dichiarazione finale](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md), gli organizzatori stessi hanno ammesso che si erano tenuti dei colloqui. Eppure, “the shareholders of Gitea Ltd do not agree to the demands” (“gli azionisti di Gitea Ltd non sono d'accordo con le richieste”) era diventato “Gitea Ltd decided to ignore the demands” (“Gitea Ltd ha deciso di ignorare le richieste”). Che gli azionisti rifiutino le richieste è una cosa. Ignorarle è un'altra.

Il post ha risposto a tutte e 3 le richieste punto per punto? No. Tuttavia, Gitea ha affrontato pubblicamente il tema di chi detenesse i domini e il marchio e di chi avrebbe deciso la direzione del progetto. Gli organizzatori hanno persino inserito un link a quel post nella loro dichiarazione finale. **I loro stessi log registrano il disaccordo. La loro dichiarazione finale cita una risposta pubblica. Quali prove avevano che l'azienda "decided to ignore the demands" (avesse deciso di ignorare le richieste)?**

Seguendo il link nella dichiarazione finale si finisce sul blog ufficiale di Gitea. Per firmare la lettera a nome della community di Gitea, tuttavia, è stato necessario uscire dal repository di Gitea e cercare un'organizzazione chiamata SocialCoding su un'altra piattaforma.

## Parte II — Chi parla a nome della comunità di Gitea?

### Perché raccogliere firme su Codeberg per parlare a nome della comunità di Gitea?

Se avessi voluto firmare la lettera, [le istruzioni del 27 ottobre](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) ti avrebbero indirizzato su Codeberg. Ti sarebbe stato chiesto di aggiungere il tuo nome a un file e di aprire una pull request in `SocialCoding/gitea-open-letter`. L'elenco era conservato lì, al di fuori del repository GitHub di Gitea. **Non avresti dovuto dimostrare di aver mai contribuito a Gitea.**

Se avessi seguito Gitea attraverso il suo repository GitHub e il forum ufficiale, come avrei fatto a sapere che un gruppo chiamato SocialCoding stava raccogliendo firme a nome della mia community su un'altra piattaforma?

Un dettaglio nell'[invito in bozza](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) mi ha colpito. L'autore lavorava con il codice di Gitea ogni giorno, ma non aveva un account GitHub. Tenetelo a mente.

Questo spiega perché qualcuno potrebbe avere difficoltà ad aprire una pull request su GitHub. Ma gli organizzatori stavano chiedendo supporto a tutta la community di Gitea. Come avevano intenzione di raggiungere le persone che seguivano il progetto solo su GitHub?

Gli organizzatori hanno provato a contattare i contributori di Gitea. L'[Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) chiedeva alle persone di contattare i contributori recenti prima dell'annuncio pubblico. I candidati erano stati classificati in base ai commit degli ultimi 3 mesi, escludendo persone che l'autore riteneva fossero coinvolte nell'azienda. L'autore ha inoltre suggerito di contattare i partecipanti alle elezioni passate. Il giorno successivo, l'[issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) ha chiesto ai sostenitori di diffondere la voce e di dare visibilità ai post reciproci.

Il piano di comunicazione è stato scritto nell'ottobre 2022 e faceva riferimento a persone che avevano votato nelle "elezioni dell'anno scorso". Quel voto si è svolto nel [dicembre 2021](https://github.com/go-gitea/gitea/issues/17872) e ha scelto i proprietari per il 2022. Il link nel piano, tuttavia, rimanda alle [elezioni del dicembre 2020](https://github.com/go-gitea/gitea/issues/13801). Il "2021" nel titolo si riferisce al mandato.

Quante persone hanno risposto? Nel pomeriggio del 28 ottobre, [un organizzatore ha riferito](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) di aver ricevuto una singola risposta e ha dichiarato che sarebbe stata inviata un'altra serie di email. [Qualcun altro si era offerto di aiutare a contattare i contributori](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). Questo era il rapporto sull'avanzamento dei lavori di una sola persona, e ci dice ben poco sulla risposta complessiva.

L'elenco delle firme ci offre un utile punto di confronto. Quando gli organizzatori hanno [aggiunto "DRAFT"](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea) la sera del 27 ottobre, [c'erano già 6 nomi](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). Nel momento in cui hanno [rimosso quell'intestazione](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6) il giorno successivo, [erano diventati 9](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). Le 3 richieste della lettera sono rimaste le stesse per tutto il tempo.

Gli organizzatori erano liberi di scegliere la sede e di decidere chi invitare per primo. Ma quante persone non hanno mai ricevuto l'invito? La lista ci dice chi ha scelto di firmare. Non può dirci quanti contributori abbiano saputo della lettera, quanti abbiano rifiutato o cosa pensassero gli altri.

### Quanti di quelli che avevano votato hanno firmato la lettera?

La lettera si apre invocando la community che ha eletto i proprietari di Gitea l'anno scorso. I voti sono ancora pubblici.

Chi ha avuto diritto di voto nell'elezione a cui si riferisce la lettera? La [guida ai contributori in vigore all'epoca](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) diceva che tutti i contributori potevano votare. Ma il primo paragrafo dell'[avviso elettorale del dicembre 2021](https://github.com/go-gitea/gitea/issues/17872) diceva che solo i maintainer potevano votare o candidarsi.

Nelle [elezioni di dicembre 2021](https://github.com/go-gitea/gitea/issues/17872), gli elettori hanno espresso le proprie preferenze tramite commenti su GitHub. Ho contato 25 schede prima che [venissero pubblicati i risultati](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847). Un account ha indicato gli stessi 3 candidati il [1 dicembre](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) e il [29 dicembre](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208).

<details>
<summary>Come mai 25 commenti di voto provengono da soli 24 account?</summary>

Ho sommato i voti. Contando tutti i 25 commenti, lunny e zeripath ottengono 23 voti ciascuno e techknowlogick 22, esattamente i totali annunciati da Gitea. Contando ogni account una sola volta, si ottengono 22, 22 e 21. Il quarto posto aveva 3 voti, quindi le stesse 3 persone hanno vinto in entrambi i casi. **Ciò lascia 24 account di voto distinti.**

Confrontando quegli account con [l'elenco dei maintainer di quel periodo](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) è saltata fuori una trappola. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) non è presente. Apro [la PR in cui si è aggiunto](https://github.com/go-gitea/gitea/pull/1229/files) ed eccolo lì, sotto geek1011. Un altro voto è arrivato da [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). Quel nome [era apparso nell'elenco ad aprile 2023](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), eppure qualcuno lo ha salutato con un [“Welcome back!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860). Da quell'elenco, da solo, non riesco a stabilirne lo status il giorno delle elezioni. La stessa cautela va applicata alla lettera. Un nome che non riesco a far corrispondere potrebbe appartenere a qualcuno che ha una storia nel progetto.

</details>

**Dei 24 account che hanno espresso pubblicamente il proprio voto, sono riuscito a collegarne soltanto uno alle firme, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted ha votato per lunny, techknowlogick e zeripath, le 3 persone a cui la lettera si sarebbe poi rivolta.

Dieci mesi dopo, quando la lettera ha iniziato a circolare, [l'elenco dei maintainer](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) contava 52 persone. Sono riuscito a ricondurre due di loro alle firme, [Gusted](https://github.com/go-gitea/gitea/pull/17581) e [noerw](https://github.com/go-gitea/gitea/pull/13997), ovvero il 3.85% del team. Non ho trovato alcun voto di noerw nel thread delle elezioni.

E per quanto riguarda un altro firmatario, qwerty287? Gitea ha approvato [34 dei loro PR](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) in un anno. Ma [entrare nel team dei maintainer](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) comportava la presentazione di una candidatura o un invito, oltre all'assunzione dell'impegno per le code review. Nessun numero di patch approvate ti inserisce automaticamente in quel team. Non sono riuscito a trovare qwerty287 nel roster.

Anche se ogni contributor avesse votato, l'elezione avrebbe comunque deciso solo chi avrebbe gestito Gitea l'anno successivo. Dieci mesi dopo, la lettera chiedeva che i domini e i marchi passassero a una nonprofit. Si potrebbero contare tutti i voti di quell'elezione e non avere comunque idea di quanti contributor sostenessero tale richiesta.

Gli organizzatori, nella loro [bozza di invito](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827), sono stati piuttosto efficaci. Un gruppo di sviluppatori e utenti di Gitea aveva scritto una lettera. Questo concorda con le prove. **“A group of Gitea developers and users wrote this letter” (“Un gruppo di sviluppatori e utenti di Gitea ha scritto questa lettera”) e “we write in the name of the Gitea Community” (“scriviamo a nome della Gitea Community”) sono due affermazioni diverse. La prima ci dice chi l'ha scritta. La seconda richiede una spiegazione su chi li abbia autorizzati a parlare a nome della community.**

### Aver partecipato al 16,34% dei commit basta per parlare a nome di tutti i collaboratori?

L'[archivio del 29 ottobre](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) riporta 44 nomi. La [lista finale](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) ne conta 49. [Gitea ha riferito](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) più di 1.000 contributori all'epoca. Anche se ogni firma provenisse da un contributore diverso, si tratterebbe di **meno del 4,9%** di essi.

C'è un'obiezione legittima da sollevare. E se avessero firmato solo una manciata di maintainer, mentre la maggior parte del lavoro è stata fatta dai firmatari della lettera?

Un semplice conteggio dei nomi tralascia qualcosa di importante. Alcuni di quei nomi appartenevano a persone che scrivevano codice per Gitea settimana dopo settimana. Vorrei sentire cosa ne pensassero del futuro del progetto.

In tutto il gruppo, dodici voci corrispondono ai crediti di autore o coautore nella [storia di Gitea precedente alla lettera](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353). Quella sola cronologia non può dirci chi altro abbia contribuito alla traduzione, ai test o alla discussione. Quei nomi compaiono in 369 dei 9.698 commit non-merge dalla scissione da Gogs, ovvero il 3.80%. Restringendo il campo all'anno precedente la lettera, la quota sul branch principale sale a **302 di 1.848 commit, ovvero il 16.34%**.

Quanto era diffuso quel lavoro tra i firmatari?

| Nell'anno precedente la lettera | Commit | Percentuale su tutti i 1.848 commit |
| --- | ---: | ---: |
| Almeno un firmatario corrispondente | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Almeno uno tra Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) o [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Altri firmatari, senza nessuno di quei tre | 30 | 1.62% |

Gusted è stato accreditato come autore in 198 commit e co-autore in altri 27. Contando ogni commit condiviso una sola volta, **nove su dieci dei 302 commit attribuiti ai firmatari coinvolgevano almeno una di quelle tre persone.**

<details>
<summary>Quanto hanno contribuito i primi nove firmatari? E se contiamo le PR integrate?</summary>

Vi ricordate i nove nomi già presenti sulla lettera quando è scomparsa l'intestazione "DRAFT"? Quei soli nove nomi rappresentavano 255 dei 1.848 commit dell'anno precedente, ovvero il 13.80%. Man mano che la lista passava da nove nomi a 49, il numero di commit che riuscivo a far corrispondere saliva da 255 a 302.

Le ultime 40 voci corrispondevano a 54 commit. Perché il totale è aumentato di soli 47? 7 commit contenevano qualcuno di entrambi i gruppi. Prenda [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). Il suo autore, Gusted, era l'ottavo nella lettera. Un co-autore, Felipe Sologuren, era il quindicesimo. Entrambi hanno contribuito. Il conteggio dei commit avviene una sola volta.

Anche le pull request raccontano una storia simile. Durante quell'anno, GitHub ha registrato [2.112 PR mergiate](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) tra i vari branch di Gitea. [Gusted ne ha aperte 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 ne ha aperte 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) e [noerw ne ha aperte 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). Insieme fanno 304, ovvero il 14.4%. Un backport può avere la propria PR, quindi queste cifre contano qualcosa di diverso rispetto ai commit sul branch principale.

</details>

Se avessi voluto sapere se Gusted sapesse orientarsi nel codebase di Gitea, quei 225 commit sarebbero state prove piuttosto convincenti. Ma quante persone volevano che l'azienda cambiasse nome? **La firma di Gusted mi dice dove si posizionava una singola persona. Potrei leggere tutti i 225 commit e non imparare comunque nulla su quale fosse la posizione di una seconda persona su quella questione.**

Quindi, quando leggo “In the name of the Gitea Community” (“In nome della comunità di Gitea”), ho ancora un dubbio. In che modo aver lavorato sul 16.34% dei commit conferisce ai firmatari il diritto di parlare a nome di tutti i contributori? Alcune delle persone che non hanno firmato potrebbero benissimo essere d'accordo. Altre potrebbero non esserlo. Per scoprirlo, dovremmo chiedere a loro.

Dopo aver contato i commit, sono tornato all'inizio della lista. Vi ricordate quel blogger che diceva che a Gitea avanzassero i soldi?

[La primissima firma](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) è stata quella di Loïc Dachary. È stato lui ad aver scritto anche [la prima bozza](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Poi mi sono imbattuto in un vecchio post sul suo blog intitolato [“Why I deleted my GitHub account”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### Come ha fatto a continuare a contribuire a Gitea dopo aver eliminato il suo account GitHub?

Quel post risaliva al 2018. Forse aveva aperto un altro account? Ho trovato [una sua risposta scritta a Lunny il 14 giugno 2022](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). Diceva che avrebbe potuto perdere gli ultimi sviluppi perché non aveva un account GitHub.

Suonava familiare. La bozza dell'invito su Codeberg ora elenca come autore Ghost, quindi una formula simile non può identificare lo scrittore.

Prendete il profilo Codeberg dello stesso Dachary. Lo [snapshot di marzo 2023](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) e lo [snapshot del 23 agosto 2024](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) mostrano entrambi Loïc Dachary e una data di iscrizione al 15 aprile 2021. Quando ho controllato [lo stesso username](https://codeberg.org/api/v1/users/dachary) nel dicembre 2026, la data di creazione dell'account era il 4 ottobre 2026.

La sua [proposta di gennaio 2024 per modificare le membership del suo team](https://codeberg.org/forgejo/governance/pulls/66) ora elenca Ghost come autore. [Il Git commit](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) riporta ancora il nome di Loïc Dachary. I soli username di oggi non possono dirmi chi abbia scritto l'invito o chi utilizzi ora quell'handle su Codeberg.

Quindi, come ha fatto a inserire del codice in Gitea? Ho trovato [il nome di Dachary nella cronologia Git di Gitea stessa](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Meno di tre settimane dopo la sua risposta a Lunny, Gitea ha effettuato il merge di un commit che aggiungeva dei test per la migrazione dei repository. Nell'ultima riga del messaggio ho trovato `Co-authored-by: Loïc Dachary`.

Sono tornato a consultare la cronologia di Gitea prima della lettera. **12 commit** lo indicavano come co-autore.

<details>
<summary>Quali pull request corrispondono ai 12 crediti di co-autore di Dachary?</summary>

Questi commit del main branch di Gitea riportano Dachary sotto `Co-authored-by` fino al 26 ottobre 2022. Raggruppandoli in base all'account che ha aperto ogni pull request, si nota come il lavoro sia approdato su GitHub.

- 5 aperti da realaravinth, [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Sette aperti da singuliere, [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

Nel caso della PR #18124, il nome di Dachary compare nel campo Signed-off-by, ma non tra i coautori. Quel commit non rientra nei dodici. A una stessa pull request possono contribuire più persone e dal conteggio non si ricava quanto sia stato pagato ciascuno.

</details>

La risposta era proprio lì in [#20121](https://github.com/go-gitea/gitea/pull/20121), la pull request dietro quel commit di luglio. L'account che l'ha aperta era realaravinth. La prima frase dà credito a Dachary presso ForgeFriends, e la successiva rimanda alla modifica originale. Punta all'[istanza GitLab di ForgeFriends](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52.

Sono tornato indietro di qualche mese. In [#18124](https://github.com/go-gitea/gitea/pull/18124), realaravinth afferma esplicitamente di sottoporre la patch per conto di Dachary. Nel [commit approvato](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22), il nome di Dachary appare sotto `Signed-off-by`. Un semplice conteggio dei crediti come co-autore non riuscirebbe nemmeno a rilevare questo dettaglio.

Quindi qualcun altro stava aprendo pull request per lui. Ho cercato realaravinth e mi sono ritrovato di nuovo [davanti alla lista delle firme](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **Il primo nome era Loïc Dachary, che aveva scritto la patch. Il secondo era Aravinth Manivannan, che l'aveva inviata.**

#### Cos'era ForgeFriends?

L'obiettivo di ForgeFriends era permettere a sviluppatori su piattaforme diverse di collaborare allo stesso codice, issue e patch. Sul [forum di Gitea](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406), Dachary ha spiegato come ciò lo abbia portato a lavorare sul formato di migrazione e sul mirroring del progetto di Gitea.

ForgeFriends ha usato Gitea per ospitare il proprio codice? Avevo appena tracciato la patch fino a GitLab. Un [annuncio di un webinar di gennaio](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) spiegava che ForgeFriends utilizzava Gitea come libreria software. L'autore, Arnold Schrijver, è stato il quarto firmatario della lettera. Ha anche effettuato [il commit iniziale al repository della lettera](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

Ho tirato fuori di nuovo [la lista delle firme](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). Diversi dei primi 8 nomi mi sembravano familiari.

- Innanzitutto, Loïc Dachary. Ha scritto codice per ForgeFriends e ha delineato i suoi [piani di sviluppo](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852).
- In secondo luogo, Aravinth Manivannan. [Ha inviato patch a Gitea per conto di Dachary](https://github.com/go-gitea/gitea/pull/18446).
- Quarto, Arnold Schrijver. Lui [ha aiutato a organizzare quel webinar](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Quinto, Anthony Wang. I link nei report di ForgeFriends per [marzo](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) e [giugno](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) mi hanno condotto a [un commit di Gitea per la federazione](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) che porta lo stesso nome. Non potendo collegare direttamente i due account, l'ho escluso dal conteggio.
- Ottavo, Gusted. Ha [valutato una libreria per la federazione](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) ed è emerso nella [discussione di luglio relativa a una nuova richiesta di sovvenzione](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823).

Tutto questo è accaduto prima che Gitea annunciasse la creazione della società. 4 dei primi 8 firmatari erano già stati coinvolti nello sviluppo, negli eventi o nelle discussioni sul finanziamento di ForgeFriends.

**Pensavo di stare controllando le firme su una lettera della community di Gitea. Come ho fatto a finire a leggere quello che sembrava un report mensile di ForgeFriends?**

Ciò che ha finalmente chiarito i rapporti è stata la [strategia di sviluppo di Dachary, pubblicata il 28 agosto](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). Ha dato il merito a realaravinth e singuliere per aver inviato dei patch per lui. E ha descritto ForgeFriends con maggiore precisione come **un fork di lunga data di Gitea**.

La [guida alla manutenzione](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) spiega bene cosa significasse. Ogni volta che ForgeFriends integrava nuovo codice Gitea, doveva riapplicare le proprie modifiche. Secondo il [rapporto del 21 ottobre](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/), accadeva ogni settimana. Fai accettare una patch upstream e avrai una patch in meno da mantenere la settimana successiva.

Vi suona familiare? Nei suoi primi giorni, anche Forgejo [aggiornava ogni settimana il ramo di sviluppo di Gitea](https://gitea-open-letter.coding.social/updates/) nello stesso modo.

Dachary sperava di far confluire la maggior parte delle modifiche in Gitea nel tempo. Tuttavia, ha riscontrato difficoltà nel far accettare i cambiamenti architettonici upstream. Ha quindi modificato i suoi piani, spostando il lavoro sul formato di scambio dati F3 in un pacchetto separato per ridurre le modifiche che Gitea avrebbe dovuto accettare.

La sua valutazione è andata oltre. A suo avviso, anche piccoli passi verso un cambiamento architettonico erano irraggiungibili, a meno che un owner o qualcuno con diritti di merge non scrivesse il codice. Eppure, Gitea aveva già approvato proprio il primo passo da lui citato a marzo. [Le issue importate potevano ora mantenere i loro ID originali](https://github.com/go-gitea/gitea/pull/18446). Il [rapporto degli stessi ForgeFriends](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) affermava che 7 settimane di discussione fossero del tutto normali per una modifica che aggiungeva una tabella al database. Ricordare un ID era molto lontano da una completa sincronizzazione bidirezionale. Dove si sono arenati i passi successivi?

#### Che fine ha fatto quella tabella?

Ho cercato la tabella per nome, `ForeignReference`. Il prossimo posto in cui è riemersa è stata una discussione su un aggiornamento del database.

Il [6 settembre 2022](https://github.com/go-gitea/gitea/issues/21086), un utente ha segnalato che il proprio cluster MySQL richiedeva una primary key per ogni tabella. Un aggiornamento di Gitea si era imbattuto in tabelle prive di tale chiave. Il [26 ottobre](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515), lo stesso utente è tornato per dire che non riusciva ancora ad aggiornare.

Il giorno successivo, [Lunny ha nominato la tabella](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). Era quella aggiunta a marzo per tenere traccia dei numeri delle issue sul sito originale. Tre minuti dopo, [wxiaoguang ha chiesto](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) a cosa servisse la tabella. Se non dipendeva ancora nulla da essa e nessuno sapeva bene come usarla, potevano eliminarla e riportarla quando ne avessero avuto bisogno?

Circa otto ore e mezza dopo, Dachary scrisse [la prima bozza della lettera aperta](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Non so se avesse visto quel commento. Ciò che ho imparato dalle discussioni delle settimane successive è stato capire dove il design abbia iniziato a incontrare problemi.

[wxiaoguang ha fatto un esempio](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). Il sito A invia un issue al sito B, che lo inoltra al sito C. Ogni sito assegna i propri numeri. Ora B chiude. Se l'unica cosa che C possiede è il numero assegnato da B, come fa a trovare l'issue originale su A?

Uno dei suoi commenti successivi non ha retto alla prova dei fatti quando ho controllato il codice. Ha affermato che Gitea [scriveva nella tabella ma non la leggeva mai](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). All'epoca, [caricare i dettagli di un issue](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) [interrogava quella tabella](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Cercare il numero di B non avrebbe comunque indicato a C come riprendere la sincronizzazione con A.

Chi voleva mantenere la tabella?

Il 17 novembre, [Lunny ha spiegato](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965) che il lavoro futuro sulla federazione ne avrebbe avuto bisogno. Il 4 dicembre, [zeripath ha pubblicato una patch](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971) per aggiungere la chiave primaria mancante. Fino al 23 dicembre, [Lunny suggeriva ancora](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721) di approvare prima la fix e di discutere l'eliminazione della tabella in una PR separata.

Poi [un altro test è fallito durante la ricostruzione della tabella](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [l'ha abbandonata quel giorno](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo ha ereditato [lo stesso identico commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Date un un altro sguardo a quei due nomi, Lunny e zeripath.

**La lettera aperta era indirizzata a [tre proprietari di Gitea](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Uno di loro stava spiegando perché la tabella fosse ancora necessaria. Un altro aveva già scritto una fix.**

### Cosa ha significato la nuova società di Gitea per ForgeFriends?

Ero andato alla ricerca di una spiegazione per quei 12 commit. Quando sono tornato al post di Dachary di agosto sulla strategia, l'ho trovato mentre discuteva della società Gitea prima ancora che fosse stata annunciata pubblicamente.

Dachary ha dichiarato di aver inizialmente ipotizzato che Gitea fosse gestita da volontari senza il sostegno di un'azienda. Ha anche scritto che un project owner gli aveva confidato privatamente che alcune persone stavano raccogliendo fondi per fondare una società di servizi basata su Gitea. **Entro agosto, aveva già sentito parlare di piani per una società.** Non ha detto di sapere che i domini e il marchio sarebbero passati di mano insieme ad essa.

Un mese prima, aveva [presentato un progetto separato chiamato Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541) sul forum di Gitea. Aveva invitato i 3 project owner a considerare l'integrazione di Gitea e aveva descritto un piano per dedicare il 25% dei ricavi alle dipendenze, inclusa Gitea. Hostea offriva hosting e servizi. ForgeFriends lavorava alla collaborazione tra le piattaforme.

Quel contesto ha cambiato il mio modo di leggere la lettera. Se il proprio lavoro dipende dal restare al passo con Gitea ogni singola settimana, chi decide quali modifiche vengano accettate upstream diventa una questione di vitale importanza. Ma Dachary si era già scontrato con queste difficoltà prima dell'annuncio. La tempistica rende difficile attribuire la colpa di tutto alla commercializzazione.

#### Chi ha pagato Dachary?

Questo mi ha riportato alla domanda che avevo lasciato in sospeso sotto il suo post del 31 ottobre. Dachary ha affermato di essere stato pagato per il suo lavoro su Gitea fin dall'inizio. Considerata la provenienza di quei patch, mi sono chiesto cosa avrei trovato nei registri dei finanziamenti di ForgeFriends.

La sua [informativa sui finanziamenti del 9 gennaio 2022](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) delinea i suoi piani per l'anno. Voleva lavorare a tempo pieno su ForgeFriends. Il suo datore di lavoro, Easter Eggs, avrebbe potuto coprire circa 6 mesi del suo stipendio. Aveva pianificato di pagare [gli altri 6 mesi di tasca propria](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). Il [report di febbraio](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) del progetto ha descritto questa modalità come un finanziamento indiretto.

Dove ha preso i soldi il suo datore di lavoro? Dachary ha citato il credito d'imposta per la ricerca (CIR) francese e un finanziamento NLnet per [Conservare efficientemente il nostro patrimonio software](https://nlnet.nl/project/SWH-Retrieval/). Parte del lavoro sui formati di scambio dati si è sovrapposta a ForgeFriends. Quel finanziamento era separato dai 50.000 € menzionati nel suo post di ottobre.

Quindi sì, ha contribuito a Gitea. I suoi piani di finanziamento non ci dicono chi abbia pagato per ogni patch. **Anche se il suo datore di lavoro fosse stato felice di pagarlo per quel lavoro, cosa ci dice questo sulla capacità di Gitea di mantenere i maintainer a libro paga?**

## Parte III — Come da una lettera aperta è nato un nuovo progetto

### Perché la pagina ha continuato a cambiare dopo le prime firme?

Seguire il primo nome della lista mi ha riportato alla lettera stessa. Sappiamo chi ha firmato. Quanto di ciò che vediamo oggi sulla pagina era presente quando lo hanno fatto?

Di solito si finisce di scrivere una lettera aperta prima di chiedere alla gente di apporvi la propria firma. Quando la maggior parte delle firme era già stata raccolta, i passaggi più rilevanti di questa pagina non erano ancora stati nemmeno scritti.

Inizierei dallo [snapshot del 29 ottobre](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/). [La pagina oggi](https://gitea-open-letter.coding.social/) si apre con un annuncio che dichiara: "Forgejo è live".

Sono tornato a [l'ultima versione della lettera prima che gli organizzatori aggiungessero la loro decisione di fare un fork](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). Aveva già **47 firme**. Chiedeva ai proprietari di Gitea di istituire una no-profit gestita dalla community, di trasferirvi il marchio e i domini e di rinominare l'azienda. In nessun punto chiedeva a qualcuno di sostenere un fork.

[Il 30 ottobre gli organizzatori hanno scritto una dichiarazione di chiusura separata](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). La lettera era fallita, hanno detto, e l'unica opzione rimasta era fare un fork sotto un nuovo nome. Il giorno successivo hanno [posizionato quella dichiarazione sopra la lettera](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). Il 16 novembre hanno [annunciato il nome Forgejo](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) e [registrato l'accordo di Codeberg di ospitare il progetto](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). Il 15 dicembre hanno [posizionato l'annuncio del lancio sopra la dichiarazione di chiusura](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Persino nella [versione finale](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md), l'invito alla firma chiedeva ancora alle persone di sostenere "questa lettera aperta".

Il [primo rapporto mensile](https://forgejo.org/2022-12-26-monthly-update/) di Forgejo fornisce una data precisa per l'annuncio, il 15 dicembre 2022. I resoconti del [secondo](https://forgejo.org/2024-10-monthly-update/) e del [terzo](https://forgejo.org/2025-10-monthly-report/) anniversario collocano invece l'evento in ottobre e rimandano alla lettera aperta.

**Penso che sia un modo astuto per presentare una lettera aperta.**

Tutte e 3 le richieste sono ancora lì, e le firme sono esattamente dove si trovavano. Ma se si apre la pagina oggi, la prima cosa che si vede è l'annuncio del lancio di Forgejo. Scorrendo verso il basso, si incontra la decisione di effettuare il fork. Solo allora si arriva alla lettera originale e a quei 49 nomi.

Se non avessi analizzato la cronologia di Git, come avrei potuto sapere che 47 di quei nomi erano già presenti prima che qualcuno decidesse di effettuare il fork?

È facile scivolare da un'affermazione all'altra in questo caso. "Queste persone hanno chiesto a Gitea di trasferire i domini e il marchio a una no-profit" può trasformarsi facilmente in "Queste persone hanno sostenuto la nostra decisione di avviare Forgejo".

Le firme supportano la prima affermazione. Cosa supporta la seconda?

Se l'obiettivo era tenere i lettori aggiornati, perché non inserire gli aggiornamenti sotto le firme e firmarli con i nomi degli organizzatori stessi? In questo modo sapremmo a colpo d'occhio chi ha sostenuto cosa.

**Non puoi prenderti la mia firma oggi e decidere cosa altro ci scriverai sopra domani.**

### Com’è diventata un fatto assodato la «presa di controllo»?

Il 15 dicembre, [Forgejo è stato lanciato](https://forgejo.org/2022-12-15-hello-forgejo/) sotto la tutela di Codeberg e.V., che avrebbe detenuto i suoi domini e i marchi. L'annuncio affermava che la lettera era "remained unanswered" ("rimasta senza risposta"). Se gli organizzatori conoscevano la posizione degli azionisti, come dice il loro resoconto di ottobre, perché omettere questo dettaglio? I lettori potrebbero facilmente trarre la conclusione che ci fosse stato un silenzio. Se qualcuno abbia inviato una risposta formale alla lettera è una questione separata.

La [dichiarazione finale](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) va oltre. Afferma che Gitea abbia confermato che l'azienda avesse il “total control” (controllo totale) del progetto. Seguendo la citazione si approda alla risposta di Gitea del 30 ottobre. Il trasferimento ha conferito all'azienda un potere considerevole sul brand. Il post diceva inoltre che i proprietari del progetto avrebbero continuato a votare. Non supporta l'attribuzione di una tale affermazione di controllo totale a Gitea.

La formulazione è cambiata in poche ore. Alle 10:47 CET del 30 ottobre, le [note di lavoro degli organizzatori](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) trattavano il controllo aziendale e il finanziamento tramite venture capital come una contingency da pianificare. Alle 17:02 CET, la conclusione affermava che il controllo era stato confermato. Il [log dello stesso giorno](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) dice che gli azionisti erano in disaccordo. È lo scambio che abbiamo visto in precedenza. Essere in disaccordo con qualcuno, ignorarlo e prendere il controllo di un progetto sono tre affermazioni diverse. Il post non ha stabilito nemmeno l'esistenza di finanziamenti tramite venture capital.

È qui che la scia di citazioni si fa interessante. [Il post di lancio di Codeberg](https://blog.codeberg.org/codeberg-launches-forgejo.html) riconosceva il secondo post di Gitea, ma rimandava alla lettera aperta per sostenere la tesi del takeover. [Il primo report mensile di Forgejo](https://forgejo.org/2022-12-26-monthly-update/) affermava che Gitea Ltd avesse confermato il takeover. Il suo link riporta alle conclusioni degli organizzatori. [Un anno dopo](https://forgejo.org/2023-11-monthly-update/), il takeover era diventato parte integrante della frase d'apertura. La [pagina di confronto](https://forgejo.org/compare-to-gitea/) va oltre, attribuendo le decisioni alla ricerca del profitto senza però identificare una decisione specifica. Seguendo i link fino in fondo, si finisce comunque per approdare alla contestata interpretazione del post del 30 ottobre.

Poi mi sono imbattuto in un altro passaggio in quello stesso rapporto mensile.

Secondo quanto dichiarato da Forgejo, Codeberg finisce per controllare Forgejo. Eppure, ci si aspetta che sia Forgejo a decidere autonomamente come gestire la propria governance.

Un momento.

Quindi Codeberg può avere il controllo ultimo e Forgejo può ancora governare se stesso.

Perché Gitea Ltd non poteva detenere i domini e il marchio mentre i proprietari eletti di Gitea continuavano a votare sulla direzione del progetto?

Ciò che Gitea ha effettivamente confermato in quel post del blog così citato è che i domini e il marchio sono stati trasferiti alla società.

**Quindi, chi ha affermato che l'azienda avesse ora il controllo totale del progetto?**

#### Gitea ha comunque tenuto un'elezione in quel dicembre?

Se l'azienda avesse preso il controllo totale, che fine avrebbe fatto l'elezione annuale?

[Gitea ha pubblicato i risultati il 3 febbraio 2023](https://blog.gitea.com/quarterly-23q1/). Le 3 persone che hanno ricevuto la lettera avevano dominato il sondaggio anche nel dicembre 2022. techknowlogick ha ottenuto 16 voti, Lunny 13 e zeripath 10. Eppure, nel [nuovo organigramma](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491), i primi 2 compaiono sotto la voce nomine aziendali.

La spiegazione si trova nella seconda metà del [conteggio del primo turno](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Oltre a scegliere le persone, gli elettori hanno risposto a due domande. La nuova proposta di governance dovrebbe essere approvata? 18 a favore, uno contro, cinque astensioni. Se ne derivasse l'apertura di seggi eletti, i candidati successivi in lista dovrebbero occuparli? 20 a favore, uno contro, tre astensioni.

I 3 proprietari eletti hanno lasciato il posto a un Technical Oversight Committee di 6 persone. La community ha eletto 3 membri e l'azienda ne ha nominati 3. Lunny e techknowlogick sono passati ai seggi dell'azienda. zeripath ha mantenuto un seggio della community. Il successivo in lista era 6543 con 9 voti. 2 candidati si sono pareggiati a 6 per l'ultimo seggio. [Al ballottaggio](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png), jolheiser ha vinto 12 a 5 con 1 astensione.

Questa volta il voto era segreto. Gitea ha affermato che un osservatore ha aggiunto voti tardivi ai totali del primo turno. Possiamo verificare l'aritmetica nelle tabelle, ma non possiamo ricontare le singole schede come avremmo potuto fare l'anno scorso. Cosa ancora più importante, **quei 18 voti hanno approvato la proposta di governance. Nulla in quel conteggio chiedeva agli elettori di approvare il trasferimento dei domini e del marchio.**

Considerate ora la [pagina di confronto di Forgejo](https://forgejo.org/compare-to-gitea/), la quale afferma che l'azienda controlli il progetto attraverso la proprietà dei domini e del marchio. L'azienda ha certamente ottenuto 3 seggi garantiti. Tuttavia, la [regola di voto di Gitea per la roadmap](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) attribuiva un peso leggermente maggiore ai seggi della community. Secondo tale regola, i 3 voti dell'azienda non avrebbero potuto far approvare una proposta nonostante l'opposizione di tutti e 3 i membri della community. È ciò che la regola implica. Non sono riuscito a trovare una chiamata nominale pubblicata che mostri un voto sulla roadmap diviso 3 a 3 in tal senso. Chi detiene il marchio e chi può approvare una proposta sulla roadmap sono questioni separate.

<details>
<summary>Quando si è verificata la prima parità di voti alle elezioni di Gitea?</summary>

Secondo [l’annuncio di Gitea sulle elezioni del 2026](https://blog.gitea.com/toc-election-2026/), per la prima volta due candidati avevano ottenuto lo stesso numero di voti. Eppure [un precedente rapporto trimestrale](https://blog.gitea.com/quarterly-23q1/) descriveva già un ballottaggio dopo una parità. Una differenza c’è. All’epoca si eleggevano i responsabili del progetto e fu il nuovo statuto a trasformare il voto in una contesa per i seggi del comitato. Nel 2026 si correva per il comitato fin dall’inizio.

Ancora una volta, due candidati avevano ottenuto 6 voti ciascuno. Questa volta è stato uno script a sbloccare la situazione. Nella [sessione postata da delvh](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), TheFox appariva prima di Christopher nell'elenco. TheFox ha vinto. Come ha sottolineato delvh, la regola dell'ordinamento alfabetico è stata aggiunta dopo il sorteggio.

Ho ripetuto l'estrazione con lo stesso seed. L'ordine nello screenshot dà come vincitore TheFox. Se metto ChristopherHX per primo, come richiede [la successiva regola scritta](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198), vince ChristopherHX. [Un secondo screenshot](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) mostra ChristopherHX che accetta il risultato. Leggendo i due record insieme, si capisce perché seguire le istruzioni pubblicate oggi porti a un vincitore diverso.

</details>

### Quando hanno iniziato a pianificare il fork?

La dichiarazione finale ha delineato una sequenza di eventi. Gitea non aveva accettato le richieste, quindi un fork era l'unica opzione rimasta. Quando avevano iniziato a discuterne gli organizzatori?

In [uno dei thread di pianificazione di Forgejo](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949), qualcuno aveva gentilmente elencato le proposte in ordine cronologico. L'introduzione [alla bozza più vecchia](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) afferma che Loïc Dachary ha scritto la maggior parte del piano per il hard fork il **29 ottobre**, prima che Gitea pubblicasse il suo secondo post sul blog. La mattina successiva, [la pagina di stato della lettera aperta](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) indicava ancora che gli organizzatori erano in attesa di una risposta.

Non c'è nulla di insolito nel prevedere un piano di emergenza. Infatti, [l'aggiornamento del 31 ottobre](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5) afferma che avrebbero accantonato la proposta di hard fork del 29. Ciò che hanno [chiesto a Codeberg di ospitare il 3 novembre](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea) era un soft fork che avrebbe continuato a tracciare Gitea.

Ciò che ha attirato la mia attenzione è stato [un documento di pianificazione condiviso](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download) collegato [all'aggiornamento serale del 30 ottobre](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872). Mi stavo chiedendo quanto le esigenze di ForgeFriends fossero state prese in considerazione nella decisione di effettuare il fork. Qualcuno aveva posto una domanda più diretta.

> Qual è il vostro obiettivo con il fork?

Nella [versione salvata alle 23:03 CET](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095), la voce firmata “loic” descrive il desiderio di un progetto attivo con una governance sana, dove poter far progredire la federazione. Aveva mantenuto un fork di Gitea in ForgeFriends per sé e per un manipolo di altre persone, in gran parte perché non poteva usare GitHub. Si è concluso con questa frase.

> Il mio obiettivo è sempre stato quello di spostare lo sviluppo upstream e posso farlo con il fork di Gitea.

Poche righe più sotto, [il piano di gestione del personale](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) prevede che per 2,5 giorni a settimana loic si sposti da ForgeFriends al nuovo fork. Più avanti, la bozza fissava l'integrazione delle funzionalità di federazione per il 3 dicembre. Questo era il piano. Quando sarebbe mai stato possibile usarle concretamente?

### Dove sono finiti il lavoro e i finanziamenti dopo il fork?

Partiamo dal codice. A ottobre, ForgeFriends riportava ancora il proprio sync settimanale con Gitea. Entro il [16 novembre](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/), il team stava discutendo il passaggio a Forgejo. Il report forniva 2 motivazioni. I contributor avrebbero incontrato meno attriti con servizi come GitHub, Crowdin e Discord. E Forgejo dava alla federazione la priorità che ForgeFriends desiderava.

[Il consuntivo di giugno](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) colloca il passaggio nel dicembre 2022.

Il 7 giugno 2023, qualcuno ha chiesto aggiornamenti sul forum francese CHATONS. [Dachary ha risposto](https://forum.chatons.org/t/federation-de-forges/1869/40) che non c'era ancora nulla di utilizzabile. Ha stimato che far decollare Forgejo avesse assorbito circa 9 mesi di lavoro. A suo avviso, il detour ne è valsa la pena. Ha calcolato che, se fossero rimasti con Gitea, molte altre funzionalità avrebbero avuto la priorità sulla federazione. Ora c'era un progetto che ne faceva una priorità, e pensava che questo avrebbe fatto risparmiare anni.

Pensavo di dover scavare nel codice di Forgejo per trovare tracce di ForgeFriends. Poi ho letto il [rapporto di Forgejo di maggio 2024](https://forgejo.org/2024-05-monthly-update/). A quel punto Forgejo ospitava persino il sito web di ForgeFriends. Aveva creato organizzazioni separate per ForgeFriends e F3, assegnando a entrambe delle macchine per eseguire job automatizzati. Il 14 giugno, Forgejo ha [effettuato il merge del primo driver F3](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Questa volta ho controllato i crediti. A gennaio, [Dachary ha scritto](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) che intendeva concentrarsi su F3 e aiutare nell'implementazione del driver per Forgejo. Quando [il driver è arrivato a giugno](https://codeberg.org/forgejo/forgejo/pulls/3590), [il campo Git author](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) riportava Earl Warren.

Dove si trovava il nome di Dachary? Alla seconda riga del [file che gestisce le segnalazioni](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). Tutti i 43 file Go nella [directory del driver](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) riportavano l'avviso di copyright per entrambi gli uomini. Quelle righe non potevano dirmi quanto avesse scritto ciascuno. Dimostravano però quanto fosse facile ignorare un nome guardando solo il campo Git author.

<details>
<summary>Come passava il codice da ForgeFriends a Forgejo e viceversa?</summary>

Che fine ha fatto il repository di ForgeFriends? Entro gennaio 2025, [ForgeFriends aveva un'API per rispecchiare localmente un archivio F3 remoto](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). Il 18 marzo, [Forgejo ha aggiornato gof3 alla versione 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). In [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258), Earl Warren ha dichiarato di aver prelevato la modifica da ForgeFriends, ma di aver escluso l'API di mirroring. Lo riteneva troppo rischioso portarla con sé.

Il commit originale a cui ha fatto riferimento Warren non è più disponibile a quell'indirizzo. Ma guardate l'ordine degli eventi su un branch sopravvissuto di ForgeFriends. Contiene proprio il commit che Forgejo aveva appena effettuato il merge, seguito pochi commit dopo [dall'API di mirroring lato ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac) e poi da [un upgrade dalla versione 3.10.6 alla 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). I progetti hanno condiviso l'upgrade pur prendendo decisioni diverse riguardo al rilascio della feature.

A giugno Warren [ha aggiornato gli strumenti da riga di comando](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) e ha nuovamente citato ForgeFriends come fonte.

</details>

Nel gennaio 2026, uno sviluppatore identificato come limiting-factor stava [lavorando per specchiare le modifiche verso la forge originale in ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). Il 18 agosto, lo stesso nome è apparso nel [commit che rimuove gof3 e il codice correlato da Forgejo](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). La spiegazione è stata lineare. Il codice non era pronto per la produzione. Il lavoro poteva continuare in una pull request separata finché non ci fosse stato un motivo per pubblicarlo.

Questo mi ha riportato alla valutazione di Dachary su Gitea. Persino Forgejo, che ha fatto della federazione una priorità, ha trattenuto parte di questo lavoro prima del rilascio. **Quali modifiche su Gitea si sono bloccate perché il codice richiedeva ulteriore lavoro, e quali si sono bloccate per via di chi le ha scritte?**

#### Altri 50.000 €

Sulla [pagina degli aggiornamenti del 2 dicembre della lettera aperta](https://gitea-open-letter.coding.social/updates/), mi sono imbattuto di nuovo in €50.000. Stesso finanziatore, NLnet. Stesso obiettivo, la federazione. Questa volta i lettori sono stati indirizzati alle feature branch di Forgejo per seguire il lavoro.

Aspetta un momento. La sovvenzione non era scaduta il 1 ottobre? Come ha potuto iniziare proprio a dicembre?

Sono tornato al report sulla sovvenzione di Dachary. L'indizio era in un commento di follow-up. Prima che la prima sovvenzione scadesse, il team aveva richiesto una seconda. Seguendo il link nella sua risposta, ho ottenuto il nuovo numero del progetto, **2022-08-067**.

La [discussione sulla domanda del 28 luglio](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) riguardava ancora l'aggiunta della federazione a Gitea. Dachary ha elencato Gusted, Dodecahedron, 6543 e se stesso. Abbiamo già incontrato Gusted nel thread delle elezioni e nella lettera. [L'avviso del 24 ottobre](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) diceva che il progetto aveva superato la revisione. L'importo era ancora oggetto di discussione. Il giorno successivo Gitea ha annunciato la propria società e Dachary [ha condiviso la notizia dell'accoglimento della domanda](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) sul forum. Due giorni dopo, la lettera aperta ha iniziato a raccogliere firme.

Guardate le date. Il 16 novembre, ForgeFriends stava discutendo pubblicamente un passaggio a Forgejo. Il 30 novembre, il [memorandum of understanding](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) firmato da Dachary per il gruppo che all'epoca si chiamava ancora Gitea. [Il 1 dicembre ha riferito di aver ricevuto il documento controfirmato da NLnet](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). Il giorno successivo, il sito della lettera ha collegato quel lavoro a Forgejo.

Ho cercato il numero del progetto per vedere come un'applicazione a nome di Gitea fosse collegata a Forgejo. [Quando Forgejo ha pubblicato il memorandum](https://codeberg.org/forgejo/sustainability/pulls/50), ha collegato sia la discussione originale sull'applicazione sia la pagina del progetto NLnet. Il memorandum richiedeva la federazione in Gitea. I deliverable potevano includere modifiche mergeate a Gitea, alle sue dipendenze e ai tool di terze parti, o nuovi pacchetti Go. In qualità di firmatario del gruppo, Dachary era responsabile di notificare NLnet di eventuali cambiamenti.

Anche il sito web di NLnet è cambiato. [A settembre 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) indicava ancora Gitea. [Entro febbraio 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) indicava Forgejo. Il [vecchio indirizzo del progetto](https://nlnet.nl/project/Federated-Gitea/) ora reindirizza alla [pagina di Forgejo](https://nlnet.nl/project/Federated-Forgejo/). Non sono riuscito a trovare un emendamento scritto separato che specificasse cosa le parti avessero concordato e quando. Il solo cambio di nome non mi fornisce basi per ipotizzare un uso improprio dei fondi.

#### Che fine hanno fatto gli altri €47,500?

[NLnet riserva i fondi](https://nlnet.nl/entrust/faq/) e paga su richiesta una volta raggiunti i milestone concordati. Secondo il [rapporto di chiusura di Forgejo](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md), sono stati pagati €2,500 per una parte del lavoro sugli strumenti di moderazione. **I restanti €47,500, ovvero il 95%, non sono stati richiesti.** Quei soldi, in primis, non sono mai arrivati a Forgejo. [La spiegazione finale](https://codeberg.org/forgejo/sustainability/pulls/68) afferma che NLnet era libera di utilizzarli per altri progetti. Non ho ancora trovato un dettaglio di dove siano finiti dopo.

Chi ha ricevuto i 2.500 €? Il riassunto non riporta alcun nome, ma rimanda a [la PR che ha permesso agli utenti di bloccare altri account](https://codeberg.org/forgejo/forgejo/pulls/540). Questo mi ha riportato a Gusted, l'ottavo firmatario. Nel gennaio 2024, [Gusted ha scritto](https://codeberg.org/forgejo/sustainability/pulls/34) che la maggior parte del lavoro era volontaria e che NLnet aveva pagato per la funzione di moderazione. [La stessa modifica](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) ne ha indicato l'importo. 2.500 €.

Lasciare 47.500 € sul tavolo significa che Forgejo aveva più soldi di quanti ne sapesse gestire?

Non credo proprio. Una sovvenzione non riscossa ci dice ben poco sulla capacità di un progetto di pagare gli stipendi l'anno prossimo. **Perché, allora, i 50.000 € non utilizzati nel primo round sono stati considerati la prova che i maintainer di Gitea avessero denaro in eccesso?**

<details>
<summary>Perché c'è un'altra richiesta da 50.000 €?</summary>

[Una discussione separata sulle domande](https://codeberg.org/forgejo/sustainability/issues/1) distingue il finanziamento per la federazione, che era già passato in fase di revisione, da una nuova proposta per sostenere lo sviluppo di Forgejo. La scadenza era il 1 dicembre. La domanda revisionata è stata [presentata nuovamente il 25 novembre](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) con il numero 2022-12-035. [Quel progetto ha la sua pagina dedicata](https://nlnet.nl/project/Forgejo/). Il finanziamento che Dachary ha descritto per il suo datore di lavoro, i due round di finanziamenti per la federazione e questa domanda non possono essere sommati come se fossero il suo reddito personale.

</details>

### Anche il post sul blog relativo ai 50.000 € era in programma.

Sono tornato a consultare [la bozza del piano d'azione della sera del 30 ottobre](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093). C'era la struttura di un post sul blog che avevo già letto.

Il primo impegno in agenda, il 31 ottobre, era la pubblicazione di un pezzo sulla sostenibilità passata, presente e futura di Gitea. Uno dei punti discussi era che oltre €50.000 fossero stati raccolti per gli stipendi e finiti sprecati perché non c'era nessuno disponibile. La bozza forniva persino la conclusione. Gitea poteva permettersi del personale a tempo pieno. Ciò che le mancava erano persone disposte a ricoprire quei ruoli.

Il giorno successivo, Dachary ha pubblicato [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Anche [l'aggiornamento di quel giorno](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) conteneva un link al post. Ricordate quei 50.000 € non spesi all'inizio di questo articolo? Il giorno prima della pubblicazione del post, la bozza del piano d'azione degli organizzatori per il fork indicava già quella cifra come prova del fatto che Gitea avesse denaro a sufficienza.

Loïc Dachary ha scritto [la prima bozza della lettera](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) e [la dichiarazione finale](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c) con cui è stato dichiarato che non esisteva alternativa a un fork. Il 2 dicembre, ha [indicato ai lettori i branch di feature di Forgejo](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf) per seguire il lavoro relativo alla sovvenzione di €50,000. Il 15 dicembre, ha [posizionato l'annuncio del lancio di Forgejo sopra la lettera](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[Le regole di NLnet](https://nlnet.nl/entrust/faq/) permettevano la partecipazione delle aziende. Non ho trovato alcuna indicazione che NLnet intendesse ritirare i finanziamenti perché Gitea avesse costituito una società. Per quanto riguarda ciò che Dachary sperasse di ottenere con il fork, lo aveva già messo per iscritto.

Questo mi riporta alla lettera aperta. **Quando gli organizzatori hanno esposto le loro richieste in nome della community di Gitea, per gli interessi di chi stavano parlando?**

## Parte IV — Dopo il lancio di Forgejo

### Per contribuire bisognava cedere i diritti d’autore?

Nel mese di ottobre 2023, un altro disaccordo tra i due progetti è iniziato con un commento in cima a un file sorgente.

Il team di Forgejo ha inviato a Gitea una patch di sicurezza. Tre file della patch si sono aperti con due avvisi di copyright: uno attribuito agli autori di Gitea e uno agli autori di Forgejo. Un maintainer di Gitea, techknowlogick, ha chiesto che la seconda riga venisse rimossa.

Poi ha spiegato il perché. In [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833), ha detto di stare chiedendo una “copyright assignment” (cessione del copyright). Se avessi inviato io quel patch, avrei avuto lo stesso dubbio del contributore. Da quando correggere un bug significa cedere il copyright al proprio codice? Dove era scritta questa regola?

[Il 5 ottobre, techknowlogick ha risposto su Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Ha detto che potrebbe aver usato il termine sbagliato. Cercava di spiegare perché Gitea utilizzi un avviso standard per i nuovi file. Se chiunque modifichi un file aggiungesse una riga, disse, alcuni file potrebbero iniziare con oltre 1000 righe di commenti.

Il 9 ottobre, [il contributore ha confermato](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) che l'autore originale, Gusted, aveva dato il permesso di rimuovere la nota su Forgejo. Il contributore l'ha fatto con protesta. [Il commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) ha apportato la stessa modifica in tutti e 3 i file. È stata rimossa solo la riga contrassegnata dal segno meno.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

Questo ci dice quale nome è rimasto nel file. Per capire se l'autore abbia rinunciato a qualche diritto, dobbiamo sapere cosa abbia accettato l'autore quando ha contribuito al codice.

[La guida di Gitea all'epoca](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) richiedeva una nota di copyright di Gitea sui nuovi file. Il [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) chiedeva ai contributori di confermare di avere il diritto di sottoporre il codice sotto la licenza applicabile. Nessuno dei 2 documenti richiedeva loro di trasferire la proprietà a Gitea.

Solo 18 giorni dopo che il maintainer aveva spiegato cosa intendesse con quella sua sfortunata scelta di parole, Forgejo ha annunciato solennemente nel suo [rapporto mensile](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment) che contribuire codice a Gitea richiedeva ora la cessione del copyright.

Il rapporto è entrato nel dettaglio del perché il contributore abbia rimosso l'avviso di copyright di Forgejo. Non ha detto una parola sulla chiarificazione del maintainer.

Ecco la parte curiosa. Seguendo il link che Forgejo ha inserito sulle parole “require a copyright assignment” (richiedono una cessione del copyright) troverete [la chiarificazione dello stesso maintainer](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428) proprio lì, nella discussione.

**Le parole del maintainer hanno dato ai contributori ottimi motivi per chiedersi se Gitea avesse cambiato la propria policy. Il report di Forgejo ha trattato quella questione come già risolta.** La [pagina di confronto](https://forgejo.org/compare-to-gitea/) ripete l'affermazione. Se questa è la policy di Gitea, quale clausola [nei termini di contribuzione](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) impone agli autori di cedere il proprio copyright?

### Come si è passati da «in via prioritaria» a «solo per i clienti»?

Nella [pagina di confronto di Forgejo](https://forgejo.org/compare-to-gitea/) mi ha colpito un’altra frase.

> Advance notice of security releases is for **customers only**.

Solo i clienti ricevono un preavviso sull’uscita degli aggiornamenti di sicurezza.

Per fortuna anche qui c’era la fonte. Ho aperto [il listino di Gitea archiviato il 24 novembre 2023](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) e ho trovato la voce in questione.

> Priority security bug fix notifications

Notifiche in via prioritaria sulle correzioni dei problemi di sicurezza.

**«Priority», in via prioritaria. «Customers only», solo per i clienti.**

Credo che la differenza si spieghi da sé.

Su GitHub chiunque può leggere [gli avvisi di sicurezza di Gitea](https://github.com/go-gitea/gitea/security/advisories) e [attivare le notifiche per le nuove versioni](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Tre giorni dopo che il listino era stato archiviato, Gitea [ha pubblicato le versioni 1.21.1 e 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) con l’elenco delle correzioni di sicurezza.

E ha anche ringraziato il team di Forgejo.

Naturalmente ricevere una notifica il giorno dell’uscita è diverso dal saperlo in anticipo. Con quanto anticipo venivano avvertiti i clienti paganti? Davvero gli altri non avevano modo di saperlo prima? Nel listino citato da Forgejo non ho trovato risposta a nessuna delle due domande.

### Un pollice in su vale ancora se la proposta cambia?

Vi ricordate la lettera aperta, dove i nomi rimanevano immobili mentre appariva altro testo sopra di essi? Quando Forgejo si è trovata a decidere se effettuare un hard fork, qualcuno ha effettivamente sollevato la questione se tornare dalle persone che avevano già dato il loro consenso. È stato Earl Warren, che [ha scritto la proposta](https://codeberg.org/forgejo/governance/issues/58).

Il 14 gennaio 2024, Warren ha chiesto alle persone di dare un pollice in su alla proposta in caso di accordo e di lasciare un commento in caso di dubbi. [Un contributore di Shields.io](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) ha spiegato che lo stesso codice potrebbe recuperare i dati per i badge sia da Gitea che da Forgejo. Avrebbero finito per mantenere due integrazioni? Il 21 gennaio, Warren [ha aggiunto un impegno a cercare di mantenere le API compatibili](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) e si è confrontato con la persona che aveva sollevato il problema. [Questo ha risposto ai loro dubbi](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

E per quanto riguarda le persone che avevano già dato il loro via libera? [Warren ha detto ad altri 2 sviluppatori](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) che, per ora, solo loro 3 avrebbero dovuto mantenere quell'impegno. Tutti gli altri ne avrebbero tratto beneficio, quindi non vedeva la necessità di chiedere ai sostenitori precedenti di rileggere la proposta. Ha invitato i 2 sviluppatori a dire se fossero in disaccordo.

La [guida ai processi decisionali](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) di Forgejo suggerisce di chiedere a tutti se possono convivere con la proposta rivista. [Specifica fin da subito](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12) che la procedura è opzionale. Fortunatamente, Warren ha registrato le aggiunte in fondo alla proposta. Possiamo allineare quelle date con i [timestamp delle reazioni](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50).

Dei 41 thumbs-up che sono riuscito a vedere, 10 precedevano l'impegno del 21 gennaio. Nel momento in cui Warren [ha aggiunto i piani per tracciare i commit di Gitea il 26 gennaio](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), il conteggio era salito a 14, inclusi quei primi 10. Quei sostenitori iniziali potrebbero molto bene aver letto e approvato ogni singola modifica. **Ma quante persone hanno letto la versione finale e hanno detto di sì? Contare i thumbs-up non lo dirà.**

C'era un altro cambiamento che avreste potuto mancare, anche tornando indietro a rileggere l'intera proposta.

Lo [snapshot del 18 gennaio](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) distingueva la pratica dall'implementazione. Gli sviluppatori avrebbero potuto testare il nuovo workflow a partire dal 14 gennaio. L'accordo sarebbe stato documentato non prima del 14 febbraio. Il merge finale di tutti i feature branch sarebbe avvenuto in attesa del prossimo major release o del 1 marzo, a seconda di quale delle due scadenze si fosse verificata per prima. Lo [snapshot del 9 febbraio](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) indicava ancora lo stesso cronoprogramma.

Scorrete quella stessa pagina. In un [commento del 6 febbraio](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115), Warren ha affermato di aver chiesto nella chat di sviluppo e di non aver ricevuto obiezioni. Considerava l'accordo definitivo. L'implementazione poteva iniziare immediatamente, lasciando la tempistica a chi si sarebbe occupato del lavoro. Quattro giorni dopo, la [PR #2319 ha unito tutte le feature branch](https://codeberg.org/forgejo/forgejo/pulls/2319). Il 1 marzo era ancora a settimane di distanza. Il rilascio principale successivo [è arrivato il 23 aprile](https://forgejo.org/2024-04-release-v7-0/).

**Immaginate di leggere la proposta il 9 febbraio e pensare di avere tempo fino alla settimana successiva per dare la vostra opinione. Il codice è stato mergiato la mattina seguente.**

### Gitea ha accettato solo le correzioni più banali da Forgejo?

Sotto la sezione [“Timing” nella proposta di hard fork](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58), Warren ha sostenuto che c'era ben poco da perdere in termini di cooperazione. Solo i bug fix più banali di Forgejo erano approdati in Gitea, ha scritto. Le feature venivano bloccate, riscritte o rifiutate.

Il suo link di supporto rimandava ai [suoi pull request su Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). L'ho seguito e ho trovato una feature che aveva scritto lui stesso.

Il 10 settembre 2023, Warren ha aperto [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). Il suo esempio mostrava una ricerca per un singolo account di sistema, quello che pubblica per conto di job automatizzati, che restituiva 83 utenti. Il suo obiettivo era permettere alle applicazioni esterne di cercare quell'account direttamente. [La timeline della issue](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) mostra Warren che applica l'etichetta `enhancement/feature` lo stesso giorno. Quattro giorni dopo, Forgejo ha chiuso la issue con [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

Il 13 novembre, Gitea ha effettuato il merge della [PR #28013 di Warren](https://github.com/go-gitea/gitea/pull/28013). Aveva incluso l'ID del commit che aveva cherry-picked da Forgejo. Ho scaricato le patch da [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) e [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) e le ho confrontate. I due siti hanno abbreviato i Git object ID negli header del diff con lunghezze differenti. Le modifiche a entrambi i file, test inclusi, erano identiche. Il 12 dicembre, le [note di rilascio 1.21.2 di Gitea](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) l'hanno elencata sotto "Enhancements".

Si potrebbe ragionevolmente definire anche una bug fix. Tuttavia, entrambi i progetti l'hanno classificata come un enhancement, e Gitea ha accettato la patch invariata e l'ha rilasciata. Il 3 febbraio, Warren [ha ripetuto l'affermazione riguardo ai fix banali](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) in una discussione specifica sulla cooperazione tra i due progetti.

Chi ha cercato il codice è ciò che conta qui. Warren ha portato la patch in Gitea personalmente. Questo esempio non ci dice nulla sul fatto che i maintainer di Gitea abbiano cercato patch in Forgejo. Ma la proposta offriva anche 3 possibili esiti per le feature inviate upstream. **Quale descrive il suo contributo? Stalled, rewritten o rejected?**

### Come ha fatto una correzione congiunta a trasformarsi in 2 pull request?

Qualcuno ha avuto problemi reali nel collaborare con un maintainer di Gitea a causa dei legami con Forgejo? Nella stessa discussione, [algernon ha descritto cosa gli è successo](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Ha affermato di aver trascorso un tempo considerevole a indagare su un problema del database, solo per vedere il proprio lavoro riscritto senza alcun credito perché era sotto contratto con Codeberg.

Git permette di avere due branch i cui nomi differiscono solo per le maiuscole. Alcuni database trattano tali nomi come identici. Il 29 dicembre 2023, il maintainer di Gitea wxiaoguang [ha chiesto se potesse lavorare alla correzione insieme ad algernon](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon ha accettato](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Qualche ora dopo, [ha comunicato a wxiaoguang nella PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) che l'invito era in arrivo e che avrebbe potuto modificare il codice come meglio credeva.

Più tardi quel giorno, la conversazione ha preso una piega diversa su un altro sito. In [una copia archiviata della discussione su Forgejo](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048), la risposta di algernon cita qualcuno che si lamentava del fatto che i propri commenti venissero continuamente eliminati. Se anche questo fosse sparito, lo avrebbe interpretato come un rifiuto di cooperare. algernon gli ha chiesto di lavorare con lui su GitHub per implementare correttamente la correzione per Gitea. Al lato Forgejo ci avrebbe pensato lui.

Il giorno successivo, [wxiaoguang ha scritto su GitHub](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) che il suo commento era stato cancellato di nuovo e che non avrebbe toccato la patch. [In seguito ha spiegato meglio](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431) il suo desiderio di mantenere le distanze da Forgejo, sottolineando di parlare a titolo personale e di non poter parlare a nome della community di Gitea. La citazione superstite non può dirci chi abbia cancellato quali commenti. Il suo stesso account ci dice però che i soli disaccordi tecnici non spiegano perché i due abbiano preso strade diverse.

Il 10 gennaio, algernon ha chiuso lui stesso [#28651](https://github.com/go-gitea/gitea/pull/28651). Poco più di quattro ore dopo, Lunny ha effettuato il merge della [PR #28662 di wxiaoguang](https://github.com/go-gitea/gitea/pull/28662). Il commit di merge non elencava algernon come co-autore. Anche le implementazioni differivano. Per esempio, algernon aveva esplicitamente escluso Microsoft SQL Server dall'ambito del progetto, mentre la seconda proposta lo includeva.

Quindi quale versione ha finito per usare Forgejo? Il 21 gennaio, [algernon ha riportato](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) che la soluzione di Gitea sembrava aver risolto il problema, sebbene avesse ancora riserve sulla copertura dei test. Al giorno del hard fork, i [controlli sulla collation del database di Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) erano identici byte per byte a [quel file che Gitea aveva effettuato il merge](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Due sviluppatori si sono accordati per scrivere insieme una singola fix. Hanno finito per scriverne due. E alla fine entrambi i progetti hanno adottato la stessa.**

### Dov'è finita l'altra risposta?

C'è un altro scambio riguardante i commenti eliminati nella proposta di hard fork. Per seguirlo, servono due schede aperte.

Il 3 febbraio 2024, [CactiChameleon9 ha chiesto a Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) se l'affermazione secondo cui Gitea accetti solo fix banali fosse un'esagerazione. La maggior parte delle pull request chiuse che aveva esaminato sembrava avere spiegazioni ragionevoli. [Warren ha fornito due esempi](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) e ha indirizzato i lettori verso una discussione separata sulla cooperazione tra i progetti.

CactiChameleon9 lo ha seguito lì. Nella [loro risposta nel secondo thread](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741), hanno ammesso di non aver controllato ogni PR. Poi hanno riportato il link a una risposta nel thread originale, affermando che corrispondeva a quanto avevano visto. Una successiva modifica ha segnalato che la risposta era stata moderata. Seguendo quel link si torna alla [proposta archiviata](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756), che presenta un avviso di rimozione proprio dove ci si aspetterebbe di trovare la risposta.

Un altro partecipante, [KN4CK3R, ha riassunto il problema](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Qualcuno ha posto una domanda. Warren ha risposto A, qualcun altro ha risposto B, e poi B è scomparso. [Cyborus ha replicato](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029) che il post era stato rimosso perché l'autore era stato bannato, a prescindere dal contenuto del messaggio. Il giorno successivo, [Codeberg ha segnalato ulteriori rimozioni](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) dovute alla pubblicazione ripetuta dello stesso messaggio in sfida al ban del progetto. Il team di moderazione di Forgejo ha ricevuto una copia.

[Nel secondo thread, Warren ha scritto](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) che un maintainer di Gitea, bannato a fine 2023, aveva postato in entrambi i posti. Per lui, questo era di per sé un segno di quanto la cooperazione fosse andata in pezzi. Ma torniamo alla persona che ha posto la domanda. **Cosa avevano approvato esattamente?** Tra le due schede si possono leggere il loro endorsement e il motivo della rimozione. L'unica cosa che non si può leggere è la risposta che hanno approvato.

### Cosa intendeva Forgejo per «sviluppato in modo indipendente» (developed independently)?

Prima di [annunciare l'hard fork nel febbraio 2024](https://forgejo.org/2024-02-forking-forward/), Forgejo [seguiva il ramo di sviluppo di Gitea ogni settimana](https://gitea-open-letter.coding.social/updates/). Ciò che è cambiato è stato il modo in cui lo faceva. In precedenza, Forgejo riapplicava le proprie modifiche sopra il codice più recente di Gitea. Ora selezionava singole modifiche da importare. Chi ha il diritto di scegliere le patch e chi le ha scritte sono due questioni diverse.

Ecco come Forgejo ha descritto se stessa nella sua [pagina di confronto del 2 dicembre 2024](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> All'inizio del 2024, Forgejo viene sviluppato indipendentemente da Gitea, in quanto "hard-fork".

Scorrete verso il basso nella stessa pagina fino a una domanda su dove inviare una patch. La risposta afferma che i contributori di Forgejo controllano regolarmente Gitea alla ricerca di commit da riportare su.

Con quale frequenza? [Il rapporto di marzo](https://forgejo.org/2024-03-monthly-update/) è stato piuttosto specifico. **Ogni settimana. Due persone si dividevano il lavoro e il team aveva costruito uno strumento per automatizzarne una parte.**

Pensavo che la seconda frase potesse essere stata aggiunta in seguito. [La cronologia del sito](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) mostra che sono state scritte insieme. L'8 febbraio era la data dell'autore. La modifica [è approdata sul main branch del sito il 15 febbraio](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). In [quella versione della pagina](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73), la riga 57 diceva che lo sviluppo era indipendente. La riga 73 diceva che i contributor controllavano regolarmente Gitea per i commit da riportare.

Dieci mesi dopo, [l'11 dicembre](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), un lettore ha citato il post suggerendo di approfondire entrambi i lati della storia. Forgejo era un progetto indipendente e integrava selettivamente le modifiche provenienti da Gitea. [La risposta di quel giorno](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) definiva lo sviluppo indipendente come la libertà di decidere come modificare il codice senza dover chiedere il permesso a nessuno.

Se il punto era “we make our own technical decisions” (“prendiamo le nostre decisioni tecniche in autonomia”), perché il sito diceva “developed independently of Gitea” (“sviluppato indipendentemente da Gitea”)? Per venire a conoscenza del flusso costante di patch provenienti da Gitea, i lettori hanno dovuto arrivare fino alla domanda su dove inviare una pull request.

Due giorni dopo, Forgejo [ha rimosso la frase](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). La [spiegazione della modifica](https://codeberg.org/forgejo/website/pulls/514) attribuisce esplicitamente il merito a [quella discussione](https://codeberg.org/forgejo/discussions/issues/251) e descrive come l'uso dello stesso termine per la governance tecnica e per le dipendenze del codice possa confondere i lettori. Entro il [14 dicembre](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/), la pagina riportava che le codebase avevano iniziato a divergere.

**Sarebbe sbagliato dire che Forgejo non abbia mai rivelato la provenienza delle patch. Ma se entrambe le affermazioni erano presenti sulla pagina fin dall'inizio, perché lasciare che siano i lettori a doverle mettere in relazione? Forgejo ha deciso autonomamente quali cambiamenti prelevare da Gitea ogni settimana.**

<details>
<summary>Perché datare l'hard fork al febbraio 2024?</summary>

Il [secondo resoconto dell'anniversario](https://forgejo.org/2024-10-monthly-update/) colloca il hard fork a marzo 2023, il [terzo](https://forgejo.org/2025-10-monthly-report/) a marzo 2024. Io uso **febbraio 2024** perché [il report di quel mese](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) descriveva il passaggio come completato e anche [le note di rilascio della v7](https://forgejo.org/2024-04-release-v7-0/) lo datano a febbraio.

</details>

### Le stesse otto righe. Perché cambia l’autore?

Per vedere cosa fosse successo a una patch nel suo tragitto da Gitea a Forgejo, ne ho scelta una abbastanza piccola da poter essere controllata a occhio.

Nel marzo 2024, wxiaoguang ha scritto un piccolo helper mentre lavorava a un test per i webhook di Gitea. Si chiama `IfZero`. Restituisce un valore predefinito quando il valore fornito è zero. 8 righe, commento incluso.

```go
// IfZero returns "def" if "v" is a zero value, otherwise "v"
func IfZero[T comparable](v, def T) T {
	var zero T
	if v == zero {
		return def
	}
	return v
}
```

Ecco [il commit originale di Gitea](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Apri [il commit di settembre di Forgejo](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) e troverai quelle stesse 8 righe, fino alla punteggiatura nel commento. Il commit di Gitea ha modificato anche un test. Forgejo ha preso solo la funzione.

Ora guardate i due record di Git.

| | Gitea | Forgejo |
|---|---|---|
| Autore | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

Il messaggio di commit di Forgejo include `43de021…`, l'ID del commit originale di wxiaoguang. È possibile seguirlo a ritroso fino alla fonte. Ma se si contano i contributi per autore e co-autore, come ho fatto all'inizio di questo articolo, **Earl Warren riceve il merito per il commit di Forgejo. La persona che ha scritto tutte le 8 righe non ne riceve alcuno in quel conteggio.**

Questa era la seconda volta che la funzione faceva il suo ingresso in Forgejo. A marzo, [il messaggio di commit del primo port](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) indicava wxiaoguang come autore originale. Quella modifica era stata [rapidamente revertita](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Quando la funzione è tornata a settembre, il messaggio riportava l'ID del commit upstream al posto del nome. La funzione è stata [successivamente rimossa di nuovo](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Portare una patch significa cambiare l'autore?

Git dispone di campi separati per la persona che ha scritto una modifica e per quella che l'ha effettuata nel repository tramite commit. Quando una persona scrive il codice e un'altra lo porta nel progetto, c'è spazio per entrambi i nomi.

Forgejo ha fatto esattamente questo. In [un altro port da Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d), l'autore è Eric Hawicz e il committer è Michael Jerger. Persino il credito come co-autore per wxiaoguang [del commit originale](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) è sopravvissuto.

E le firme digitali? [Il report di Forgejo di dicembre 2024](https://forgejo.org/2024-12-monthly-update/) spiega che la persona che porta un patch può firmare il nuovo commit con la propria chiave. Una firma copre un commit specifico. Non è possibile trasferirla su un commit diverso e aspettarsi che venga verificata. Git può comunque registrare chi ha scritto la funzione separatamente da chi ha firmato il nuovo commit. **Questo spiega il cambio di firma. Lascia però il cambio di autore senza spiegazione.**

<details>
<summary>Altri due adattamenti e un identificativo che rimanda al commit sbagliato</summary>

Altri 2 porting hanno richiesto un maggiore sforzo decisionale. Quando [le modifiche al nome utente riservato](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) sono passate a [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc), il porter ha scartato le modifiche a 1 file di test perché i progetti avevano regole diverse sull'uso dei punti nei nomi utente. Per [le modifiche all'avatar](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f), [il porting di Forgejo](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) ha omesso il refactoring e ha prelevato un test da un altro PR. Entrambi hanno mantenuto l'upstream commit ID. Entrambi sono passati da wxiaoguang nel campo author a Earl Warren. In questi casi il porter ha svolto un lavoro aggiuntivo e le patch differiscono.

E a volte, persino l'hash è sbagliato. [Un fix per il submodule di Forgejo](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) punta al corretto [commit combinato di Gitea](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa), per poi affermare di aver preso solo la prima patch, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e). Quel link ti porta a una modifica relativa al login tramite token, il genitore del commit combinato. La [serie di cinque patch](https://github.com/go-gitea/gitea/pull/32571.patch) inizia effettivamente con [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). È lì che si trova il fix per il submodule.

</details>

Vi ricordate i due avvisi di copyright nel driver F3? Mi era sfuggito il nome di Dachary nel campo Git author, ma sono riuscito a trovarlo semplicemente aprendo il file.

Torniamo a quelle 8 righe. Chi ha individuato una funzione utile e l'ha portata via merita credito. **Perché dovrei dover prendere un commit ID e portarlo in un altro repository solo per scoprire chi l'ha scritta?**

#### Chi si è preso il merito di quei 500 commit?

Ricordate il grant per la federazione che ha erogato solo €2.500? [Il rapporto finale](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) elencava anche una funzionalità che era stata integrata nel codice. Si metteva la stella a un repository su un sito e un altro sito poteva rilevare l'attività. Il link mi ha portato a [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), aperto da Michael Jerger.

Mesi prima, mentre discuteva come suddividere la pull request, Jerger aveva [chiesto come preservare le informazioni sull'autore originale](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

Il 6 giugno 2024, Earl Warren [ha approvato la PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) e l'ha unita al branch di sviluppo. Oltre 500 commit sono approdati tutti insieme. Come [ha spiegato quel giorno](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), aveva scelto l'opzione di merge sbagliata e il risultato rendeva la cronologia difficile da leggere. Ha temporaneamente disabilitato la branch protection, ha riportato il branch alla posizione precedente al merge, ha pushato le modifiche come un unico commit e ha ripristinato la protezione.

Warren stesso aveva [annunciato quelle protezioni quattro mesi prima](https://codeberg.org/forgejo/discussions/issues/119). Aveva anche [aperto una discussione separata](https://codeberg.org/forgejo/discussions/issues/173) per informare le persone del rollback. Ho confrontato la versione approvata con quella finale. Gli hash dell'albero Git coincidevano esattamente. Il codice non era cambiato. Al momento della [chiusura della discussione](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), nessun contributore aveva segnalato di aver subito ripercussioni.

Che fine hanno fatto i nomi su cui Jerger aveva chiesto chiarimenti?

[Il commit rimasto sul branch](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) elenca Earl Warren sia come autore che come committer. Espandendo il messaggio, è ancora possibile leggere 527 voci della cronologia originale. Tolti 21 merge, le restanti 506 voci riportano cinque nomi. Michael Jerger ne conta 253. Il nome di Warren appare in 2 merge.

Applichi il metodo che ho usato all'inizio di questo articolo, contando ogni commit una sola volta per autore o co-autore, e Warren ottiene 1 credito per questa modifica. Gli altri 5 non ne ottengono nessuno. I loro nomi sono nel corpo del messaggio, ma nessuno appare in un trailer `Co-authored-by`. Quando Forgejo in seguito ha [aggiunto i co-autori alle sue statistiche sui contributori](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), quel era il campo che leggeva.

Un dettaglio qui è fondamentale. Warren ha rifatto questo merge manualmente da riga di comando. L' [interfaccia web](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) di Forgejo avrebbe già potuto inserire i nomi dei co-author, sebbene [le impostazioni predefinite](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) coprissero solo 50 commit. Una cronologia così lunga avrebbe comunque richiesto un controllo manuale.

Un anno dopo, mi sono imbattuto negli stessi due nomi in [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) e [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070). Questa volta Jerger era l'autore di tutti e 3 i commit e Warren il committer. Ho controllato gli 8 commit di Gitea esplicitamente contrassegnati come cherry-picked in quei messaggi. Ogni autore originale appariva nella corrispondente lista dei co-author.

Capisco perché qualcuno voglia fare lo squash di più di 500 commit in uno solo. **Ma se nel messaggio c'era spazio per 527 voci della cronologia originale, perché non è stato concesso un credito a ciascuna di quelle 5 persone?**

### L’avviso di licenza scomparso

Un lettore può tracciare una patch attraverso Git. Qualcuno che scarica un archivio sorgente potrebbe non aprire mai il commit log. Quali avvisi di copyright e di licenza viaggiano effettivamente insieme al codice?

C'è un motivo per cui il cambiamento è avvenuto proprio in quel momento. Nel [giugno 2023](https://forgejo.org/2023-06-copyleft/), Forgejo ha dichiarato che ogni singolo file avrebbe mantenuto la propria licenza nel momento in cui l'intero progetto fosse passato a una nuova. [L'accordo adottato a ottobre](https://codeberg.org/forgejo/governance/pulls/24) ha stabilito l'uso di GPLv3 o successiva, con il passaggio effettivo previsto nel momento in cui un contributo lo richieda.

Il 26 luglio 2024, Warren ha inviato [una modifica per pulire le immagini dei container](https://codeberg.org/forgejo/forgejo/pulls/4698). [Ha detto a un reviewer](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755) che era in attesa del cambio di licenza. Se la cosa fosse durata troppo, sarebbe tornato alla MIT. Il 22 agosto, [il cambio di licenza](https://codeberg.org/forgejo/forgejo/pulls/4737) è stato approvato per primo. Il codice di pulizia è arrivato poco più di un minuto dopo.

Nell'agosto 2024, [Forgejo ha annunciato il passaggio alla licenza GPLv3 o successiva](https://forgejo.org/2024-08-gpl/). Le sue stesse [note di rilascio della versione 9](https://forgejo.org/2024-10-release-v9-0/) affermavano che la maggior parte del codice era ancora sotto licenza MIT. Questo rende lecito chiedersi cosa abbia effettivamente ricevuto chi ha scaricato la versione 9.

[La licenza MIT di Gitea](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) consente la modifica e la sublicenza. Stabilisce inoltre che gli avvisi di copyright e di autorizzazione **devono essere inclusi** nelle copie o nelle parti sostanziali del software. Portare avanti tali avvisi è una condizione della licenza.

[Il vecchio file root](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) riportava i nomi degli autori di Forgejo, Gitea e Gogs direttamente sopra i termini MIT. [Il commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) ha sostituito quel file con la GPL. L'[archivio sorgenti di Forgejo 9.0.0](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) contiene ancora **1,119 file Go** che riportano avvisi di copyright Gitea, identici byte per byte ai file presenti agli stessi percorsi in [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz). Di questi, 1,115 dichiarano esplicitamente MIT.

La licenza MIT non specifica che gli avvisi debbano trovarsi necessariamente nel file `LICENSE` nella root del repository. Forgejo avrebbe potuto adottare la GPL e mantenere i notice originali del copyright e della licenza MIT insieme in un file separato, con una nota che spieghi quale codice coprano.

Ho scaricato i rilascio ufficiali del codice sorgente per la [versione 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) e la [versione 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz). Entrambi includono un file che non si ottiene scaricando il tag del repository, `public/assets/licenses.txt`. È il file a cui rimanda il [link Licenses nel footer della pagina](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28). La vecchia nota è stata spostata lì?

Cerca quel file nella versione 9 per “The Gitea Authors” e otterrai tre risultati. Guarda gli heading sopra di essi. Uno è per actions-proto-go, uno per il Gitea SDK e uno per un package in nektos/act. La versione 8 aveva una quarta voce, per il [modulo LFS di Gitea](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

Perché ne è sparito uno? Lo stesso commit che ha cambiato la licenza ha aggiunto `--ignore code.gitea.io/gitea` al [comando che raccoglie le licenze](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) e ha [messo il testo GPL di Forgejo per primo](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren ha spiegato](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) che lo strumento aveva problemi con due progetti che utilizzavano lo stesso nome di pacchetto Go sotto licenze diverse. [Il file della licenza LFS stesso](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) attribuisce ancora i crediti sia a Gitea che ai contributori di LFS. È identico byte per byte in entrambi i rilasci. Ciò che è sparito è la sua voce nell'elenco.

<details>
<summary>Dalla versione 8 alla 17.0.3, in quali archivi dei sorgenti ho cercato l’avviso originale?</summary>

Ho poi cercato l'avviso completo partendo dalla root del repository di Gitea, ignorando spaziature, punteggiatura e maiuscole. Nella versione 8 l'unico match era la `LICENSE` nella root. Nella versione 9 non ho trovato alcun match né nell'archivio del tag né nel rilascio ufficiale della sorgente con la lista generata.

Qualcuno l'ha rimesso? Ho eseguito lo stesso controllo su due release ufficiali pubblicate il 10 dicembre 2026, [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) e [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Nessuna delle due conteneva una copia integra della nota originale. Entrambe le versioni della pagina riportavano “The Gitea Authors” (Gli autori di Gitea) due volte, sotto actions-proto e l'SDK.

</details>

**Quindi, dove si trova esattamente l'informativa della licenza MIT di Gitea?**

C'è un esempio più piccolo in [un test di Gitea](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). Forgejo [ha copiato il test in un file esistente](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc) senza riportare la riga del copyright di Gitea dal file sorgente. Questa volta il credito dell'autore Git è sopravvissuto.

**Forgejo può adottare la GPL per il proprio progetto. Finché distribuisce copie o porzioni sostanziali di Gitea, dovrà comunque includere il copyright originale e le note di licenza MIT.**

C'è meno margine di interpretazione nelle etichette delle licenze. In [un successivo tree di Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4), 62 file Go utilizzano identificatori assenti dalla [lista SPDX](https://spdx.org/licenses/). Sessanta riportano [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), uno riporta [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go) e [uno aggiunge un punto](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). La dicitura standard per la versione 3 o successiva è [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### Come fa una libreria a sparire dalla lista delle licenze?

Nel dicembre 2025, lo sviluppatore di Forgejo Gusted [ha sollevato un quesito pratico](https://codeberg.org/forgejo/discussions/issues/431). Alcuni file in Forgejo erano passati per le mani di sviluppatori di Gogs, Gitea e Forgejo. Ogni lettore deve forse scavare nella cronologia Git per capire quale codice stia leggendo e quale licenza si applichi?

Sei mesi dopo, mentre stava esaminando la licenza di una libreria non correlata, ha scoperto una lacuna nell'elenco generato automaticamente.

Apri la [lista delle dipendenze di Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) insieme al [suo inventario delle licenze Go](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Cerca exif-terminator, una libreria utilizzata per rimuovere i metadati dalle foto degli avatar. Si trova nel primo file ma manca nel secondo. Ho controllato le versioni dalla 13.0.0 alla 13.0.5, dalla 14.0.0 alla 14.0.5 e dalla 15.0.0 alla 15.0.3. **Tutte le 16 release presentavano la stessa omissione.**

<details>
<summary>La libreria mancava negli elenchi delle licenze di 16 versioni. Perché l’avviso non era visibile durante la compilazione?</summary>

[Il comando di build](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) scartava l'output degli errori dello strumento e permetteva al processo di continuare anche in caso di fallimento del comando. Quel comportamento [precedeva il passaggio alla GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). Il 16 giugno 2026, [Gusted ha riattivato l'output](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). Lo strumento ha riconosciuto la libreria e l'ha elencata come proibita. Il giorno successivo, Forgejo [ha effettuato il merge di una modifica che rimuoveva la funzionalità](https://codeberg.org/forgejo/forgejo/pulls/13105). Entro la versione [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod), la libreria era sparita anche dalla lista delle dipendenze.

Ho scompattato anche i rilascio ufficiali del codice sorgente per [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) e [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz). Tutti e 3 contenevano il file della licenza AGPL della libreria stessa. Nessuno ha menzionato la libreria nella pagina delle licenze.

</details>

Uno strumento che segnala una libreria come proibita risolve la questione legale? [La Sezione 13 della GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) permette espressamente di combinare un'opera con codice AGPLv3, subordinatamente ai requisiti di interazione in rete applicabili. **Quello che possiamo verificare è che i lettori non riuscivano a trovare la libreria nella pagina delle licenze, e che la build ha mantenuto l'avviso dello strumento fuori dalla vista degli sviluppatori.**

## Parte V — Lo stesso metro di giudizio

Ciò che ha infastidito gli autori della lettera nel 2022 è stato scoprire cosa fosse successo al nome Gitea solo dopo che il trasferimento era stato completato. Credo che avessero ragione. Vorrei che la stessa cura venisse riservata ai nomi associati al codice. Qualcuno che scarica Forgejo dovrebbe poter aprire un file e vedere il lavoro di chi ha ricevuto e a quali condizioni.

La lettera chiedeva a Gitea di rispettare la community e di spiegare apertamente le decisioni importanti. Vorrei che gli organizzatori ci dicessero chi abbia chiesto loro di parlare a nome della community. Quante persone hanno firmato le dichiarazioni aggiunte sopra i propri nomi?

Dalla lettera aperta all'archivio sorgente, ciò che mi interessa è sapere quale nome accompagni quali parole e quale lavoro. Le persone che firmano una lettera dovrebbero sapere sotto quali nomi appariranno. Le persone che scrivono codice dovrebbero poter trovare i propri nomi accanto ad esso.

**Se nel 2022 era giusto chiederlo a Gitea, perché oggi non dovremmo chiederlo anche a Forgejo?**

---

**Post scriptum**

Ho fatto ampio uso di GPT e di altri strumenti di IA per l’indagine, l’analisi dei materiali, la stesura e la traduzione di questo articolo. Nel corso dell’indagine, questi strumenti hanno individuato e seguito di propria iniziativa buona parte delle piste, trovato riscontri e sollevato molti degli interrogativi che affronto qui.

Se contribuite a Forgejo e dopo aver letto questo articolo intendete correggere qualcosa nel codice, nella documentazione, negli annunci o nella pagina di confronto, leggete prima il vostro [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md).

Soprattutto il primo punto.

> This includes content that you authored but was motivated by a suggestion of AI.

Anche se avete scritto tutto di vostro pugno, se l’idea è nata da un suggerimento dell’IA dovete dichiararlo.

**Non dimenticatelo.**
