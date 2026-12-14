In oktober 2022 maakte Gitea bekend dat het een bedrijf had opgericht. Een paar dagen later begonnen de opstellers van een open brief namens de Gitea-gemeenschap handtekeningen te verzamelen. Twee maanden later ging Forgejo van start. Zo kennen de meeste mensen het verhaal waarschijnlijk. In de jaren daarna beschreef Forgejo in aankondigingen en blogberichten zijn ontstaan als de reactie van de gemeenschap op de commercialisering van Gitea en op wat Forgejo een overname van het project door een bedrijf noemde. De nadruk lag op zeggenschap van de gemeenschap, transparantie, softwarevrijheid en een eigen koers, onafhankelijk van Gitea.

Ik wilde weten wat er bij nader inzien van dat verhaal overeind bleef. Dus pakte ik de open brief, de verkiezingsverslagen, de lijst met ondertekenaars en de aankondigingen van beide projecten erbij. Ook dook ik in hun Git-geschiedenis. Wat ik ontdekte, bleek een heel ander verhaal dan de meeste mensen kennen. Laten we bij het begin beginnen.

## Deel I — Hoe het begon

### Waarom richtte Gitea een bedrijf op?

In het zesde jaar had Gitea al geëxperimenteerd met bounties, donaties en grants. Waar anders zou het een stabiel inkomen kunnen vinden voor de mensen die de software onderhouden?

[Gitea’s aankondiging van 25 oktober 2022](https://blog.gitea.com/open-source-sustainment/) gaf een praktisch voorbeeld. Sommige bedrijven waren bereid te betalen voor ondersteuning, maar hadden interne regels tegen het contracteren van individuen. Een bedrijf zou die contracten kunnen tekenen en maintainers kunnen betalen om het werk te doen. Gitea zei dat ze al aan verschillende maintainers een parttime baan hadden aangeboden en hoopten hen fulltime te kunnen maken.

In dezelfde post stond dat Lunny Xiao de Gitea-domeinen en handelsmerken al had overgedragen aan het nieuwe bedrijf. In de daaropvolgende dagen kwamen er 2 vragen naar boven. Had Gitea een bedrijf nodig om zijn developers te betalen? En zelfs als dat zo was, waarom zou dat bedrijf de naam Gitea moeten krijgen?

### Er bleef € 50.000 liggen. Had Gitea dus geld genoeg?

Op 31 oktober 2022 bood Loïc Dachary een heel andere verklaring aan op [zijn persoonlijke blog](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Hij zei dat hij vanaf het begin betaald was voor zijn werk aan Gitea. Zoals hij het zag, had het project geen enkel probleem om developers te betalen. De core maintainers hadden zoveel geld, betoogde hij, dat ze het zich konden veroorloven om €50.000 te laten vallen. Hij beschuldigde de aandeelhouders ervan duurzaamheid te gebruiken als dekmantel voor een drang om de winsten te maximaliseren.

Onthoud de naam Loïc Dachary. We komen bij hem terug zodra we bij de handtekeningen zijn. Laten we eerst de €50.000 volgen.

Ik klikte op het bedrag van €50.000 in de blogpost van Dachary. Dat bracht me naar [zijn subsidierapport van 3 oktober 2022](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981). Het rapport noemt geen specifiek bedrag. Het legt wel uit waarom het werk tot stilstand kwam.

Dus waar kwam dat bedrag vandaan? Ik volgde de links in het rapport terug naar de applicatie. In augustus 2021 legde [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) een plan uiteen om €50.000 bij NLnet aan te vragen voor federatie. Stel dat je een account hebt op de ene site en een bug vindt in een project dat op een andere site wordt gehost. Het idee is dat je die bug kunt rapporteren en kunt deelnemen aan de discussie met je bestaande account, zonder dat je je opnieuw hoeft te registreren. Het [conceptwerkplan](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) hanteerde hetzelfde budget. De [projectpagina van NLnet](https://nlnet.nl/project/Gitea/) bevestigt de subsidie, maar geeft geen cijfers over het toegekende of uitgekeerde bedrag.

De beoogde ontvangers wisten niet zeker of ze de tijd konden vrijmaken. Aanbiedingen om te helpen andere developers aan de subsidie toe te voegen bleven onbeantwoord tot deze verliep. Hier komt het vreemde gedeelte: developers hebben als vrijwilligers daadwerkelijk [enkele van de voorbereidende taken gemerged](https://github.com/go-gitea/gitea/pull/19133), terwijl de specifieke taken die door de subsidie werden gedekt, ongemoeid bleven. Deze subsidie verliep op 1 oktober 2022.

Ik zou graag willen weten waarom niemand op die hulpverzoeken heeft gereageerd. Maar stel dat de papierwinkel was afgehandeld en elke laatste taak was voltooid. **Wie zou er het volgende jaar iemand betalen om bugs te fixen, patches te reviewen en supportvragen te beantwoorden?**

Gitea hoopte dat ondersteuningscontracten zouden helpen om dat werk te bekostigen. Of dat zou werken, was een terechte vraag. Dachary’s eigen rapport documenteert problemen met het vinden van mensen met vrije tijd en het krijgen van een reactie. Het geeft geen enkele indicatie dat iemand de subsidie heeft afgewezen omdat ze al genoeg geld hadden. Het zegt ons nog minder over de vraag of de aandeelhouders een winstoogmerk verborgen hielden.

### Een open brief aan de gekozen projectleiders van Gitea

Terug naar 27 oktober. De brief behandelde de andere vraag die door de aankondiging van het bedrijf werd opgeroepen. Wat zou er gebeuren met de domeinen en de trademark van Gitea?

De [open brief van oktober 2022](https://gitea-open-letter.coding.social/) begint met “Dear Gitea Owners” (“Beste Gitea-eigenaren”). Hij is gericht aan [Lunny Xiao, Matti Ranta en Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Binnen Gitea was “owner” (“eigenaar”) een projectrol die elk jaar werd uitgeloot via verkiezingen. Deze 3 waren verkozen om in 2022 hun taak te vervullen.

De eerste zin begint met “In the name of the Gitea Community who elected you last year” (“Namens de Gitea Community die jullie vorig jaar heeft gekozen”) en gaat vervolgens over tot het verwelkomen van de oprichting van een commercieel bedrijf.

De tweede helft wordt gemakkelijk over het hoofd gezien als je het verhaal hebt gehoord als een strijd over de commercialisering van Gitea. De mensen die de brief schreven, vonden het prima als de developers een boterham konden verdienen. Wat hen echter dwarszat, was de ontdekking in [de aankondiging van het nieuwe bedrijf](https://blog.gitea.com/open-source-sustainment/) dat Lunny Xiao de Gitea-domeinen en handelsmerken al aan dat bedrijf had overgedragen. De brief bevatte drie eisen.

1. Creëer een non-profit die eigendom is van de Gitea-community.
2. Draag het Gitea-merk en de domeinen over aan het project.
3. Hernoem het bedrijf om verwarring met de non-profit te voorkomen.

De brief sloot af met een oordeel over hoe slecht de aankondiging was ontvangen. Op 28 oktober stemde [een zichzelf omschreven Gitea-maintainer](https://news.ycombinator.com/item?id=33374148) ermee in dat de aankondiging slecht was afgehandeld en noemde de brief een overreactie. De organisatoren hadden [die bezwaren zelf ook vastgelegd](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406). Hij kon ook niet namens elke maintainer spreken. Zijn commentaar laat zien hoe gemakkelijk 2 vragen op één hoop werden gegooid. Was je ontevreden over de aankondiging? Wilde je dat het bedrijf een andere naam kreeg?

#### Sinds wanneer waren de domeinnamen en het merk van de gemeenschap?

[Volgens Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) was hij vanaf het begin persoonlijk eigenaar van zowel `gitea.io` als `gitea.com`. Naarmate het project groeide, registreerde hij het Gitea-merk om de naam te beschermen.

Tegen de tijd dat de brief verscheen, was Gitea al een populair open source-project met meer dan 1000 contributors. De organisatoren wilden de domeinen en het handelsmerk overdragen aan een non-profit die op dat moment nog niet eens bestond. Ze wilden zelfs dat Gitea Ltd zijn naam zou veranderen.

Wanneer, precies, kwam de community in het bezit van die assets? Toen het project de eerste externe bijdrage ontving? Toen de eerste maintainer zich aansloot? Toen het aantal stars op GitHub een bepaald aantal bereikte?

Ik volgde de eerste voetnoot van de brief naar [de toen geldende bijdragersrichtlijnen](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Er werd inderdaad gesproken over jaarlijkse verkiezingen en een overdracht aan de nieuw gekozen projecteigenaren. Ik kon echter geen clausule vinden die Lunny verplichtte om zijn persoonlijk bezette domeinen en handelsmerken daarmee mee over te dragen.

Wat betekende “ownership” (eigenaarschap) hier precies? Ik ben teruggegaan naar [Lunny’s eerste versie](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) van 4 november 2016. De vertrekkende eigenaren moesten de macht overdragen aan hun opvolgers. De zin direct daarna stelde dat als een eigenaar de regels voor bijdragen overtrad, bijdragers het project konden forken en ermee verder konden gaan.

De eerste persoon die in dit document een fork aanstipte, was Lunny zelf. [Een reviewer suggereerde](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) om de andere owners de status van de betreffende owner te laten intrekken. [De versie die die dag werd gemerged](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) bevatte die wijziging al. Een maand later, toen Gitea [de eigen splitsing van Gogs uitlegde](https://blog.gitea.com/welcome-to-gitea/), waren de vragen die dit opriep wie er naar de repository kon schrijven en wie besliste welke bijdragen werden geaccepteerd.

Het was [PR #631](https://github.com/go-gitea/gitea/pull/631), gemerged op 10 januari 2017, die [de bewoording veranderde](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) van het overdragen van de macht naar het opgeven van het eigendom. Dat was de bewoording die de schrijvers van de brief in 2022 aantroffen. Lees echter tot het einde van de zin, en de ontvangers zijn nog steeds de nieuw gekozen eigenaren. De clausule noemt noch de domeinen noch de trademark, en wijst geen non-profit aan om deze te ontvangen.

Open-sourceprojecten hebben eerder non-profitorganisaties de controle over hun handelsmerken en domeinen gegeven. In 2021 [droeg Mozilla de handelsmerken en infrastructuuractiva van Rust over aan de nieuw opgerichte Rust Foundation](https://rustfoundation.org/media/hello-world/).

Dus het voorstel om een non-profit op te richten leek me volkomen gewoon.

Wat me opviel, was de verandering in woordkeuze. In de [open brief](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) werd gevraagd de domeinnamen en het merk over te dragen (‘transferred’). In [een concepttekst om de brief onder de aandacht te brengen](https://codeberg.org/forgejo/gitea-open-letter/issues/5) vroegen de initiatiefnemers om ze terug te geven (‘given back’).

**Iets aan de gemeenschap geven en het aan de gemeenschap teruggeven zijn twee verschillende dingen.**

De ene is een voorstel over wie die assets vanaf nu in beheer moet houden. De andere laat je met de indruk dat de community ze ooit bezat en dat iemand ze heeft afgepakt.

Ik ben de [lancering aankondiging van Gitea](https://blog.gitea.com/welcome-to-gitea/), de [verkiezingsverslagen](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) en de [bijdrage-richtlijnen](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) nagegaan. Ik heb nog steeds geen enkel bewijs gevonden dat de community deze domeinen en het handelsmerk ooit in bezit heeft gehad, of dat er Lunny is gevraagd om deze namens de community te beheren.

#### Heeft Gitea nu gereageerd of niet?

Op 30 oktober [schreven Lunny en techknowlogick op de officiële blog van Gitea](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) dat de overdracht had plaatsgevonden en dat de projecteigenaren zouden blijven stemmen over de financiering en de koers van het project. Hun bericht richtte zich op de zorgen binnen de community. Er werd nergens gesproken over de brief, tussenpersonen of een besluit van de aandeelhouders over de 3 eisen.

Het verslag over de tussenpersonen komt uit [de update van de organisatoren van de brief op 30 oktober](https://gitea-open-letter.coding.social/updates/). **Ze zeiden** dat er discussies hadden plaatsgevonden en dat de aandeelhouders het niet eens waren met de eisen. Ik heb geen verklaring van Gitea gevonden die dat verslag van de gesprekken bevestigt.

In de [slotverklaring](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) erkenden de organisatoren zelf dat er gesprekken hadden plaatsgevonden. Toch was “the shareholders of Gitea Ltd do not agree to the demands” (de aandeelhouders van Gitea Ltd gaan niet akkoord met de eisen) veranderd in “Gitea Ltd decided to ignore the demands” (Gitea Ltd heeft besloten de eisen te negeren). Dat de aandeelhouders de eisen afwijzen is het één. Ze negeren is iets heel anders.

Heeft de post alle 3 de eisen punt voor punt beantwoord? Nee. Maar Gitea heeft publiekelijk aangegeven wie de domeinen en het handelsmerk in handen had en wie de richting van het project zou bepalen. De organisatoren hebben zelfs naar die post gelinkt in hun slotverklaring. **Hun eigen logboeken tonen onenigheid aan. Hun slotverklaring citeert een publieke reactie. Welk bewijs hadden zij dat het bedrijf “decided to ignore the demands” (besloot de eisen te negeren)?**

Volg de link in de slotverklaring en je komt terecht op de officiële blog van Gitea. Om de brief echter namens de Gitea-community te ondertekenen, moest je buiten het eigen repository van Gitea treden en een organisatie genaamd SocialCoding op een ander platform opzoeken.

## Deel II — Wie spreekt er namens de Gitea-gemeenschap?

### Waarom handtekeningen verzamelen op Codeberg om namens de Gitea-gemeenschap te spreken?

Als je je naam aan de brief wilde toevoegen, stuurden [de instructies van 27 oktober](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) je naar Codeberg. Je werd gevraagd je naam toe te voegen aan een bestand en een pull request te openen in `SocialCoding/gitea-open-letter`. De lijst werd daar bijgehouden, buiten het GitHub-repository van Gitea. **Je hoefde niet aan te tonen dat je ooit iets aan Gitea had bijgedragen.**

Als ik Gitea zou volgen via de GitHub-repository en het officiële forum, hoe zou ik dan weten dat een groep genaamd SocialCoding namens mijn community handtekeningen verzamelde op een ander platform?

Eén detail in [de conceptuitnodiging](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) trok mijn aandacht. De schrijver werkte elke dag met Gitea-code, maar had geen GitHub-account. Houd dat in het achterhoofd.

Dat verklaart waarom iemand moeite zou kunnen hebben met het openen van een pull request op GitHub. Maar de organisatoren vroegen om steun vanuit de gehele Gitea-community. Hoe hadden zij van plan om mensen te bereiken die het project alleen op GitHub volgden?

De organisatoren hebben wel geprobeerd contact op te nemen met Gitea-contributors. [Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) vroeg mensen om recente contributors te benaderen vóór de publieke aankondiging. Hierbij werden kandidaten gerangschikt op basis van 3 maanden aan commits, waarbij mensen die de auteur vermoedde dat ze bij het bedrijf betrokken waren, werden overgeslagen. De auteur suggereerde ook om contact op te nemen met eerdere deelnemers aan de verkiezingen. De volgende dag vroeg [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) supporters om het nieuws te verspreiden en elkaars berichten een boost te geven.

Het outreachplan werd geschreven in oktober 2022 en verwees naar mensen die hadden gestemd in "de verkiezingen van vorig jaar". Die stemming vond plaats in [december 2021](https://github.com/go-gitea/gitea/issues/17872) en bepaalde de eigenaren voor 2022. De link in het plan leidt echter naar [de stemming van december 2020](https://github.com/go-gitea/gitea/issues/13801). De "2021" in de titel verwijst naar de ambtstermijn.

Hoeveel mensen hebben er gereageerd? Op de middag van 28 oktober [meldde één organisator](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) het ontvangen van een enkele reactie en zei dat er nog een nieuwe batch e-mails zou worden verstuurd. [Iemand anders had aangeboden te helpen bij het contacteren van bijdragers](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). Dat was de voortgangsrapportage van 1 persoon, en het zegt ons weinig over de algehele respons.

De lijst met handtekeningen biedt ons een nuttig vergelijkingspunt. Toen de organisatoren op de avond van 27 oktober [“DRAFT” toevoegden](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea), [stonden er al zes namen op](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). Tegen de tijd dat ze de volgende dag [die koptekst verwijderden](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6), [waren het er negen](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). De drie eisen in de brief bleven gedurende het hele proces ongewijzigd.

De organisatoren waren vrij om een locatie te kiezen en te bepalen wie als eerste werd uitgenodigd. Maar hoeveel mensen hebben de uitnodiging nooit gezien? De lijst vertelt ons wie ervoor koos om te tekenen. Het kan ons niet vertellen hoeveel contributors van de brief hebben gehoord, hoeveel er weigerden of wat de rest ervan vond.

### Hoeveel mensen die hadden gestemd, ondertekenden de brief?

De brief opent met een beroep op de community die vorig jaar de eigenaren van Gitea heeft gekozen. De stemmen zijn nog steeds openbaar.

Wie mocht er stemmen tijdens de verkiezingen waar de brief naar verwijst? De [toenmalige richtlijnen voor bijdragers](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) stelde dat alle contributors mochten stemmen. Maar de eerste paragraaf van de [aankondiging van de verkiezing van december 2021](https://github.com/go-gitea/gitea/issues/17872) zei dat alleen maintainers mochten stemmen of zich verkiesbaar konden stellen.

In [de verkiezingen van december 2021](https://github.com/go-gitea/gitea/issues/17872) gaven kiezers hun voorkeuren door via GitHub-comments. Ik heb 25 stembiljetten geteld voordat [de resultaten werden gepubliceerd](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847). Eén account noemde dezelfde drie kandidaten op [1 december](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) en [29 december](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208).

<details>
<summary>Waarom zijn er 25 stemreacties van maar 24 accounts?</summary>

Ik heb de stemmen bij elkaar opgeteld. Als je alle 25 reacties telt, kom je uit op 23 stemmen voor lunny en zeripath elk, en 22 voor techknowlogick; precies de totalen die Gitea aankondigde. Als je elk account slechts 1 keer telt, kom je uit op 22, 22 en 21. De vierde plaats had 3 stemmen, dus in beide gevallen hebben dezelfde 3 mensen gewonnen. **Dat laat 24 unieke stemaccounts over.**

Het matchen van die accounts met [de lijst met maintainers op dat moment](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) leverde een valstrik op. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) staat er niet op. Open [de PR waarin hij zichzelf toevoegde](https://github.com/go-gitea/gitea/pull/1229/files) en daar is hij, onder geek1011. Een andere stem kwam van [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). Die naam [verscheen in april 2023 op de lijst](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), maar iemand begroette hem met [“Welcome back!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860). Ik kan zijn status op de verkiezingsdag niet alleen op basis van die lijst vaststellen. Dezelfde voorzichtigheid is geboden bij de brief. Een naam die ik niet kan matchen, zou toe kunnen behoren aan iemand met een geschiedenis in het project.

</details>

**Van de 24 accounts die publiekelijk hun stem uitbrachten, kon ik er slechts één koppelen aan de handtekeningen, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted stemde op lunny, techknowlogick en zeripath, de 3 personen die de brief later zou adresseren.

Tien maanden later, toen de brief rondging, vermeldde [de lijst met maintainers](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) 52 personen. Ik kon er twee koppelen aan handtekeningen, [Gusted](https://github.com/go-gitea/gitea/pull/17581) en [noerw](https://github.com/go-gitea/gitea/pull/13997), oftewel 3.85% van het team. Ik heb geen stem van noerw gevonden in de election thread.

En wat te denken van een andere ondertekenaar, qwerty287? Gitea heeft in een jaar tijd [34 van hun PR's](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) gemerged. Maar [lid worden van het maintainer-team](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) betekende solliciteren of uitgenodigd worden en het oppakken van code reviews. Geen enkel aantal gemergede patches plaatst je automatisch in dat team. Ik kon qwerty287 niet vinden op de lijst.

Zelfs als elke contributor had gestemd, zou de verkiezing nog steeds alleen hebben bepaald wie Gitea het volgende jaar zou runnen. Tien maanden later riep de brief op om de domeinen en handelsmerken onder te brengen bij een non-profit. Je zou elke stem in die verkiezing kunnen tellen en nog steeds geen idee hebben hoeveel contributors die eis steunden.

De organisatoren zetten het vrij treffend in hun [conceptuitnodiging](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827). Een groep Gitea-ontwikkelaars en -gebruikers had een brief geschreven. Dat komt overeen met het bewijs. **“A group of Gitea developers and users wrote this letter” (“Een groep Gitea-ontwikkelaars en -gebruikers schreef deze brief”) en “we write in the name of the Gitea Community” (“we schrijven in naam van de Gitea Community”) zijn twee verschillende claims. De eerste vertelt ons wie het geschreven heeft. De tweede vraagt om een uitleg over wie hen de autoriteit gaf om namens de community te spreken.**

### Spreek je voor alle bijdragers als je aan 16,34% van de commits hebt meegewerkt?

Het [archief van 29 oktober](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) bevat 44 namen. De [definitieve lijst](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) heeft er 49. [Gitea rapporteerde](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) op dat moment meer dan 1.000 contributors. Zelfs als elke handtekening van een andere contributor zou komen, is dat **minder dan 4,9%** van het totaal.

Hier is een terechte tegenwerping. Wat als slechts een handjevol maintainers heeft getekend, terwijl de mensen op de brief het meeste werk hebben verricht?

Een simpel telling schiet tekort. Sommige van die namen behoorden tot mensen die week in, week uit code schreven voor Gitea. Ik zou graag willen horen wat zij dachten over de toekomst van het project.

In de gehele groep komen twaalf vermeldingen overeen met auteur- of co-auteurcredits in de [geschiedenis van Gitea vóór de brief](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353). Die geschiedenis alleen kan ons niet vertellen wie er nog meer hielp met vertaling, testen of discussie. Die namen verschijnen in 369 van de 9.698 non-merge commits sinds de split van Gogs, oftewel 3,80%. Vernauwt men het venster tot het jaar vóór de brief, dan stijgt het aandeel op de main branch naar **302 van de 1.848 commits, oftewel 16,34%**.

Hoe breed was dat werk verspreid onder de ondertekenaars?

| In het jaar voor de brief | Commits | Aandeel van alle 1.848 commits |
| --- | ---: | ---: |
| Minstens één overeenkomende ondertekenaar | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Ten minste één van Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) of [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Andere ondertekenaars, zonder een van deze 3 | 30 | 1.62% |

Gusted stond bij 198 commits als auteur vermeld en bij nog eens 27 als medeauteur. Tellen we elke gezamenlijke commit maar één keer, dan blijkt dat **bij negen op de tien van de 302 commits die we aan de ondertekenaars konden koppelen minstens één van die drie betrokken was.**

<details>
<summary>Wat droegen de eerste negen ondertekenaars bij? En als we samengevoegde PR’s tellen?</summary>

Herinner je je die 9 namen die al op de brief stonden toen de kop "DRAFT" verdween? Alleen die 9 waren al verantwoordelijk voor 255 van de 1.848 commits van het voorgaande jaar, oftewel 13.80%. Naarmate de lijst groeide van 9 namen naar 49, steeg het aantal commits dat ik kon koppelen van 255 naar 302.

De 40 latere entries kwamen overeen met 54 commits. Waarom steeg het totaal met slechts 47? Bij 7 commits was iemand van beide groepen betrokken. Neem [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). De auteur, Gusted, stond op de achtste plaats in de brief. Een co-auteur, Felipe Sologuren, stond op de vijftiende. Beiden hebben bijgedragen. De commit counts slechts één keer.

Pull requests vertellen nagenoeg hetzelfde verhaal. Tijdens dat jaar registreerde GitHub [2,112 gemerged PR's](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) over de branches van Gitea. [Gusted opende er 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 opende er 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) en [noerw opende er 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). Samen is dat 304, oftewel 14.4%. Een backport kan een eigen PR hebben, dus deze cijfers tellen iets anders dan commits op de main branch.

</details>

Als ik wilde weten of Gusted zijn weg wist in de Gitea-codebase, zouden die 225 commits behoorlijk overtuigend bewijs zijn. Maar hoeveel mensen wilden dat het bedrijf van naam veranderde? **Gusted’s handtekening vertelt me waar 1 persoon stond. Ik zou alle 225 commits kunnen lezen en nog steeds niets leren over waar een tweede persoon stond in die kwestie.**

Dus wanneer ik “In the name of the Gitea Community,” (Namens de Gitea-community,) lees, heb ik nog steeds een vraag. Hoe geeft het werken aan 16.34% van de commits (commits) de ondertekenaars het recht om namens alle bijdragers te spreken? Sommige mensen die niet hebben getekend, zouden het er wel eens mee eens kunnen zijn. Anderen kunnen het er juist mee oneens zijn. Om daarachter te komen, zouden we het hen moeten vragen.

Na het tellen van de commits keerde ik terug naar de bovenkant van de lijst. Herinner je je die blogger nog die beweerde dat Gitea geld over had?

[De allereerste handtekening](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) was die van Loïc Dachary. Hij had ook [het eerste concept](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) geschreven. Daarna stuitte ik op een oudere post op zijn blog met de titel [“Why I deleted my GitHub account”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### Hoe bleef hij bijdragen aan Gitea nadat hij zijn GitHub-account had verwijderd?

Die post was uit 2018. Misschien had hij een ander account aangemaakt? Ik vond [een reactie die hij op 14 juni 2022 aan Lunny schreef](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). Hij zei dat hij recente ontwikkelingen misschien had gemist omdat hij geen GitHub-account had.

Dat klonk bekend. Het concept van de uitnodiging op Codeberg vermeldt nu Ghost als auteur, dus een vergelijkbare bewoording kan de schrijver niet meer identificeren.

Neem nu het eigen Codeberg-profiel van Dachary. De [snapshot van maart 2023](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) en de [snapshot van 23 augustus 2024](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) tonen beide Loïc Dachary en een aanmaakdatum van 15 april 2021. Toen ik in december 2026 [dezelfde gebruikersnaam](https://codeberg.org/api/v1/users/dachary) controleerde, was de aanmaakdatum van het account 4 oktober 2026.

Zijn [voorstel van januari 2024 om zijn teamlidmaatschappen te wijzigen](https://codeberg.org/forgejo/governance/pulls/66) vermeldt nu Ghost als auteur. [De Git commit](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) draagt nog steeds de naam van Loïc Dachary. De gebruikersnamen van vandaag alleen kunnen me niet vertellen wie de uitnodiging heeft geschreven of wie die Codeberg-handle nu gebruikt.

Dus hoe kreeg hij code in Gitea? Ik vond [de naam van Dachary in de eigen Git-geschiedenis van Gitea](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Minder dan 3 weken na zijn reactie op Lunny, mergde Gitea een commit die tests toevoegde voor repository-migratie. Op de laatste regel van het bericht vond ik `Co-authored-by: Loïc Dachary`.

Ik ben de geschiedenis van Gitea doorgegaan van vóór de brief. **Twaalf commits** vermelden hem als co-auteur.

<details>
<summary>Welke pull requests komen overeen met de twaalf co-author credits van Dachary?</summary>

Deze commits op de main-branch van Gitea vermelden Dachary tot en met 26 oktober 2022 onder `Co-authored-by`. Door deze te groeperen op basis van het account dat elke pull request heeft geopend, wordt duidelijk hoe het werk op GitHub terechtkwam.

- Vijf geopend door realaravinth, [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Zeven geopend door singuliere, [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

Bij #18124 staat Dachary wel in de regel Signed-off-by, maar niet bij de medeauteurs. Die commit valt dus buiten de twaalf. Aan één pull request kunnen meerdere mensen meewerken. Hoeveel iemand daarvoor betaald kreeg, valt uit die telling niet af te leiden.

</details>

Het antwoord stond gewoon in [#20121](https://github.com/go-gitea/gitea/pull/20121), de pull request achter die commit van juli. Het account dat deze opende was realaravinth. De eerste zin geeft Dachary van ForgeFriends de eer, en de volgende zin linkt naar de oorspronkelijke wijziging. Het verwijst naar [de eigen GitLab-instantie van ForgeFriends](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52.

Ik keek een paar maanden terug. In [#18124](https://github.com/go-gitea/gitea/pull/18124) zegt realaravinth expliciet dat hij de patch namens Dachary indient. In [de gemerged commit](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22) verschijnt de naam van Dachary onder `Signed-off-by`. Alleen een telling van de co-author credits zou die missen.

Dus iemand anders had pull requests voor hem geopend. Ik zocht op realaravinth en kwam mezelf weer terug bij [de lijst met handtekeningen](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **De eerste naam was Loïc Dachary, die de patch had geschreven. De tweede was Aravinth Manivannan, die deze had ingediend.**

#### Wat was ForgeFriends?

ForgeFriends had als doel om developers op verschillende platforms samen te laten werken aan dezelfde code, issues en patches. Op [het forum van Gitea](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406) legde Dachary uit hoe dat ertoe leidde dat hij werkte aan het migratieformaat en projectmirroring van Gitea.

Gebruikte ForgeFriends Gitea om de code te hosten? Ik heb de patch zojuist teruggetraceerd naar GitLab. Een [webinar-aankondiging van januari](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) legde uit dat ForgeFriends Gitea gebruikte als software library. De auteur, Arnold Schrijver, was de vierde ondertekenaar van de brief. Hij deed ook [de eerste commit aan de repository van de brief](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

Ik heb [de lijst met handtekeningen](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) er weer bij gepakt. Een aantal van de eerste 8 namen zag er bekend uit.

- Eerst Loïc Dachary. Hij schreef code voor ForgeFriends en legde de [ontwikkelingsplannen](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852) uiteen.
- Ten tweede, Aravinth Manivannan. Hij [diende patches in voor Gitea namens Dachary](https://github.com/go-gitea/gitea/pull/18446).
- Vierde, Arnold Schrijver. Hij [hielp bij het organiseren van dat webinar](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Ten vijfde, Anthony Wang. Links in de ForgeFriends-rapporten voor [maart](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) en [juni](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) leidden me naar [een Gitea commit voor federatie](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) met dezelfde naam. Ik kon de twee accounts niet direct aan elkaar koppelen, dus heb ik hem buiten de telling gelaten.
- Tende, Gusted. Hij [evalueerde een bibliotheek voor federatie](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) en kwam aan bod in de [discussie van juli over een nieuwe subsidieaanvraag](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823).

Dit alles gebeurde voordat Gitea het bedrijf aankondigde. Vier van de eerste 8 ondertekenaars waren al betrokken bij de ontwikkeling, evenementen of financieringsgesprekken van ForgeFriends.

**Ik dacht dat ik handtekeningen aan het controleren was op een brief van de Gitea-community. Hoe ben ik in hemelsnaam terechtgekomen bij iets wat klonk als een maandrapportage van ForgeFriends?**

Wat de relatie uiteindelijk duidelijk maakte, was [Dachary’s development strategy, gepubliceerd op 28 augustus](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). Hij gaf realaravinth en singuliere de eer voor het indienen van patches voor hem. En hij beschreef ForgeFriends nauwkeuriger als **een langlopende fork van Gitea**.

De [onderhoudsgids](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) liet zien wat dat betekende. Elke keer dat ForgeFriends nieuwe Gitea-code binnenhaalde, moesten ze hun eigen wijzigingen opnieuw toepassen. Volgens het [rapport van 21 oktober](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/) gebeurde dat elke week. Krijg je één patch upstream geaccepteerd, dan heb je volgende week 1 patch minder om te onderhouden.

Klinkt bekend? In de beginfase [haalde Forgejo ook elke week de development branch van Gitea in](https://gitea-open-letter.coding.social/updates/) op precies dezelfde manier.

Dachary had gehoopt om de meeste wijzigingen in de loop van de tijd in Gitea te laten mergen. Maar hij vond het lastig om architecturale wijzigingen upstream geaccepteerd te krijgen. Hij paste zijn plannen aan door het werk aan het F3-data-uitwisselingsformaat naar een apart pakket te verplaatsen, om de hoeveelheid wijzigingen die Gitea zou moeten accepteren te verminderen.

Zijn beoordeling ging nog een stap verder. Volgens hem waren zelfs kleine stappen richting architecturale verandering onbereikbaar, tenzij een owner of iemand met merge-rechten de code schreef. Toch had Gitea de allereerste stap die hij aanhaalde al in maart gemerged. [Geïmporteerde issues konden nu hun originele ID's behouden](https://github.com/go-gitea/gitea/pull/18446). Het [eigen rapport van ForgeFriends](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) stelde dat 7 weken discussie vrij normaal was voor een wijziging die een database-tabel toevoegde. Een ID onthouden was nog een heel eind verwijderd van volledige twee-richtingssynchronisatie. Waar liepen de volgende stappen vast?

#### Wat is er met die tabel gebeurd?

Ik zocht naar de tabel op naam, `ForeignReference`. De volgende plek waar hij opdook, was een discussie over een database-upgrade.

Op [6 september 2022](https://github.com/go-gitea/gitea/issues/21086) meldde een gebruiker dat hun MySQL-cluster vereiste dat elke tabel een primary key had. Een upgrade naar Gitea was vastgelopen op tabellen die die niet hadden. Op [26 oktober](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515) kwam dezelfde gebruiker terug om te zeggen dat ze nog steeds niet konden upgraden.

De volgende dag [noemde Lunny de tabel](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). Het was de tabel die in maart was toegevoegd om de issue-nummers op de originele site bij te houden. Drie minuten later [vroeg wxiaoguang](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) wat de tabel precies deed. Als er nog niets van afhankelijk was en niemand precies wist hoe deze te gebruiken, konden ze hem dan verwijderen en weer terugbrengen wanneer dat nodig was?

Ongeveer acht en een half uur later schreef Dachary [de eerste conceptversie van de open brief](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Ik weet niet of hij die reactie had gezien. Wat ik wel heb geleerd van de discussies in de daaropvolgende weken, was waar het ontwerp tegen problemen aanliep.

[wxiaoguang gaf een voorbeeld](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). Site A stuurt een issue naar site B, die het weer doorstuurt naar site C. Elke site wijst zijn eigen nummers toe. Nu gaat B offline. Als het enige wat C heeft het nummer is dat B heeft toegewezen, hoe vindt het dan het oorspronkelijke issue op A?

Een van zijn latere opmerkingen bleek niet te kloppen toen ik de code controleerde. Hij zei dat Gitea [schreef naar de tabel maar deze nooit las](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). Destijds [het laden van de details van een issue](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) deed [die tabel opvragen](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Het opzoeken van het nummer van B zou C nog steeds niet vertellen hoe het synchroniseren met A hervat moest worden.

Wie wilde de tabel behouden?

Op 17 november [legde Lunny uit](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965) dat toekomstig werk aan federatie dit nodig zou hebben. Op 4 december [postte zeripath een patch](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971) om de ontbrekende primary key toe te voegen. Pas op 23 december [stelde Lunny nog steeds voor](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721) om eerst de fix te mergen en het verwijderen van de tabel in een aparte PR te bespreken.

Toen [mislukte een andere test tijdens het opnieuw opbouwen van de tabel](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [liet het die dag vallen](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo erfde [precies dezelfde commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Kijk nog eens goed naar die twee namen, Lunny en zeripath.

**De open brief was gericht aan [drie Gitea owners](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Een van hen legde uit waarom de tabel nog steeds nodig was. Een ander had al een fix geschreven.**

### Wat betekende het nieuwe bedrijf van Gitea voor ForgeFriends?

Ik was op zoek naar een uitleg voor die 12 commits. Toen ik terugging naar de post van Dachary over de strategie van augustus, kwam ik hem tegen terwijl hij de Gitea-onderneming al besprak voordat deze publiekelijk was aangekondigd.

Dachary zei dat hij er aanvankelijk vanuit ging dat Gitea werd gerund door vrijwilligers zonder bedrijfssteun. Hij schreef ook dat een project owner hem privé had verteld dat mensen fondsen ophaalden om een servicebedrijf op basis van Gitea te starten. **Tegen augustus had hij al gehoord over plannen voor een bedrijf.** Hij zei niet dat hij wist dat de domeinen en het handelsmerk met het bedrijf mee zouden gaan.

Een maand eerder had hij op het Gitea-forum [een apart project genaamd Hostea geïntroduceerd](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541). Hij nodigde de 3 projecteigenaren uit om te overwegen of Gitea zich zou aansluiten en beschreef een plan om 25% van de omzet te reserveren voor dependencies, waaronder Gitea. Hostea bood hosting en services aan. ForgeFriends werkte aan samenwerking tussen platforms.

Die achtergrond veranderde mijn kijk op de brief. Als je eigen werk ervan afhankelijk is om elke week Gitea bij te houden, doet de vraag wie bepaalt welke wijzigingen upstream worden geaccepteerd er enorm toe. Maar Dachary was deze problemen al tegengekomen vóór de aankondiging. De timing maakt het lastig om alles op commercialisering te schuiven.

#### Wie heeft Dachary betaald?

Dat bracht me terug op de vraag die ik open had laten staan bij zijn blogpost van 31 oktober. Dachary zei dat hij vanaf het begin betaald was voor zijn werk aan Gitea. Gezien de herkomst van die patches, vroeg ik me af wat ik zou aantreffen in de financieringsgegevens van ForgeFriends.

Zijn [funding disclosure van 9 januari 2022](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) zet zijn plannen voor het jaar uiteen. Hij wilde fulltime aan ForgeFriends werken. Zijn werkgever, Easter Eggs, kon ongeveer 6 maanden van zijn salaris dekken. Hij was van plan om [de andere 6 maanden zelf te betalen](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). Het [rapport van februari](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) van het project beschreef dit als indirecte financiering.

Waar haalde zijn werkgever het geld vandaan? Dachary verwees naar de Franse belastingvermindering voor onderzoek (CIR) en een NLnet-subsidie voor [het efficiënt opslaan van ons software-erfgoed](https://nlnet.nl/project/SWH-Retrieval/). Een deel van het werk aan gegevensuitwisselingsformaten overlapte met ForgeFriends. Die subsidie stond los van de €50.000 in zijn blogpost van oktober.

Dus ja, hij heeft bijgedragen aan Gitea. Zijn financieringsplannen vertellen ons niet wie voor elke patch heeft betaald. **Zelfs als zijn werkgever er blij mee was om hem voor dat werk te betalen, wat zegt dat dan over het vermogen van Gitea om maintainers op de loonlijst te houden?**

## Deel III — Hoe een open brief tot een nieuw project leidde

### Waarom bleef de pagina veranderen nadat de eerste handtekeningen waren gezet?

De eerste naam op de lijst volgen bracht me terug naar de brief zelf. We weten wie er getekend heeft. Hoeveel van wat we vandaag op de pagina zien, stond er toen al?

Normaal gesproken rond je het schrijven van een open brief af voordat je mensen vraagt om hun naam eronder te zetten. Tegen de tijd dat de meeste handtekeningen binnen waren, waren de meest prominente passages op deze pagina nog niet eens geschreven.

Ik zou beginnen met de [snapshot van 29 oktober](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/). [De pagina van vandaag](https://gitea-open-letter.coding.social/) opent met een aankondiging dat Forgejo live is.

Ik ben teruggegaan naar [de laatste versie van de brief voordat de organisatoren hun besluit om te forken toevoegden](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). Deze had al **47 handtekeningen**. Er werd aan de eigenaren van Gitea gevraagd om een door de community beheerde non-profit op te richten, het handelsmerk en de domeinen daarheen over te dragen en het bedrijf te hernoemen. Nergens werd gevraagd om een fork te steunen.

[Op 30 oktober schreven de organisatoren een aparte slotverklaring](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). De brief was mislukt, zeiden ze, en de enige overgebleven optie was een fork onder een nieuwe naam. De volgende dag [plaatsden ze die verklaring boven de brief](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). Op 16 november [kondigden ze de naam Forgejo aan](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) en [legden ze Codeberg’s instemming vast om het project te hosten](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). Op 15 december [plaatsden ze de aankondiging van de lancering boven de slotverklaring](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Zelfs in [de definitieve versie](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) vroeg de uitnodiging om te tekenen mensen nog steeds om "deze open brief" te steunen.

Het [eerste maandelijkse rapport](https://forgejo.org/2022-12-26-monthly-update/) van Forgejo geeft een exacte datum voor de aankondiging: 15 december 2022. De verslagen van het [tweede](https://forgejo.org/2024-10-monthly-update/) en [derde](https://forgejo.org/2025-10-monthly-report/) jubileum plaatsen deze gebeurtenis beide in oktober en linken naar de open brief.

**Ik denk dat dat een sluwe manier is om een open brief te presenteren.**

Alle 3 eisen staan er nog steeds, en de handtekeningen staan precies waar ze waren. Maar open je de pagina vandaag, dan is het eerste wat je ziet de aankondiging van de lancering van Forgejo. Scroll je naar beneden, dan kom je bij het besluit om te forken. Pas daarna bereik je de oorspronkelijke brief en die 49 namen.

Als ik niet door de Git-geschiedenis was gegaan, hoe had ik dan geweten dat 47 van die namen er al stonden voordat iemand de beslissing om te forken toevoegde?

Het is makkelijk om hier van de ene bewering in de andere te glippen. "Deze mensen vroegen Gitea om de domeinen en het handelsmerk over te dragen aan een non-profit" kan heel eenvoudig veranderen in "Deze mensen steunden onze beslissing om Forgejo te starten."

De handtekeningen ondersteunen de eerste claim. Wat ondersteunt de tweede?

Als de bedoeling was de lezers op de hoogte te houden, waarom zetten de organisatoren de updates dan niet onder de handtekeningen, met hun eigen naam erbij? Dan had je in één oogopslag kunnen zien wie wat onderschreef.

**Je mag mijn handtekening van vandaag niet gebruiken om morgen te bepalen wat er nog meer boven komt te staan.**

### Hoe werd de ‘overname’ een vaststaand feit?

Op 15 december werd [Forgejo gelanceerd](https://forgejo.org/2022-12-15-hello-forgejo/) onder de hoede van Codeberg e.V., die de domeinen en handelsmerken zou beheren. In de aankondiging stond dat de brief “remained unanswered” (onbeantwoord was gebleven). Als de organisatoren de positie van de aandeelhouders kenden, zoals hun verslag van oktober beweert, waarom werd dat dan weggelaten? Lezers zouden gemakkelijk de indruk kunnen krijgen dat er sprake was van stilte. Of iemand een formeel antwoord op de brief heeft gestuurd, is een aparte vraag.

De [slotverklaring](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) gaat nog een stap verder. Er staat dat Gitea bevestigde dat het bedrijf "total control" (volledige controle) over het project had. Volg de citatie en je komt terecht bij de reactie van Gitea van 30 oktober. De overdracht gaf het bedrijf aanzienlijke macht over het merk. In de post stond ook dat de projecteigenaren zouden blijven stemmen. Het ondersteunt niet de bewering dat Gitea een claim van "total control" (volledige controle) heeft gemaakt.

De bewoording veranderde binnen enkele uren. Op 30 oktober om 10:47 CET behandelden de [werknotities van de organisatoren](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) bedrijfsmacht en durfkapitaal als een scenario om rekening mee te houden. Om 17:02 CET concludeerde het verslag dat de controle was bevestigd. Het [logboek van diezelfde dag](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) stelt dat de aandeelhouders het er niet mee eens waren. Dat is de uitwisseling die we eerder zagen. Het oneens zijn met iemand, iemand negeren en de controle over een project overnemen zijn drie verschillende claims. De post stelde ook niets vast over durfkapitaal.

Hier wordt het spoor van citaten interessant. [Het bericht van Codeberg over de lancering](https://blog.codeberg.org/codeberg-launches-forgejo.html) erkende de tweede post van Gitea, maar linkte naar de open brief voor de claim over de overname. [Het eerste maandverslag van Forgejo](https://forgejo.org/2022-12-26-monthly-update/) stelde dat Gitea Ltd de overname had bevestigd. De link daarvan brengt je terug naar de conclusie van de organisatoren. [Een jaar later](https://forgejo.org/2023-11-monthly-update/) was de overname simpelweg onderdeel van de openingszin. De [vergelijkingspagina](https://forgejo.org/compare-to-gitea/) gaat nog een stap verder en schrijft beslissingen toe aan het streven naar winst, zonder daar een specifieke beslissing bij te noemen. Volg de links helemaal terug en je komt nog steeds uit bij de betwiste interpretatie van de post van 30 oktober.

Toen kwam ik een ander tekstfragment tegen in datzelfde maandelijkse rapport.

Volgens de eigen verklaring van Forgejo heeft Codeberg uiteindelijk de controle over Forgejo. Toch wordt van Forgejo verwacht dat het zelf beslist hoe het bestuurd wordt.

Wacht eens even.

Dus Codeberg kan de ultieme controle houden en Forgejo kan nog steeds zichzelf besturen.

Waarom kon Gitea Ltd de domeinen en het handelsmerk niet in bezit houden terwijl de gekozen eigenaren van Gitea bleven stemmen over de koers van het project?

Wat Gitea in die veelgeciteerde blogpost daadwerkelijk bevestigde, was dat de domeinen en het handelsmerk waren overgedragen aan het bedrijf.

**Dus wie zei dat het bedrijf nu de totale controle over het project heeft?**

#### Hield Gitea die december nog een verkiezing?

Als het bedrijf de volledige controle had overgenomen, wat was er dan gebeurd met de jaarlijkse verkiezing?

[Gitea publiceerde de resultaten op 3 februari 2023](https://blog.gitea.com/quarterly-23q1/). De 3 personen die de brief ontvingen, stonden in december 2022 opnieuw bovenaan de peiling. techknowlogick kreeg 16 stemmen, Lunny 13 en zeripath 10. Toch verschijnen de eerste 2 op [het nieuwe rooster](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491) onder de bedrijfsbenoemingen.

De uitleg staat in de onderste helft van de [eerste ronde van de telling](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Naast het kiezen van mensen, beantwoordden de stemmers 2 vragen. Moet het nieuwe governance-voorstel worden aangenomen? 18 voor, 1 tegen, 5 onthoudingen. Als er als gevolg daarvan zetels vrij zouden komen, moeten de eerstvolgende kandidaten op de lijst deze dan innemen? 20 voor, 1 tegen, 3 onthoudingen.

De drie gekozen owners maakten plaats voor een Technical Oversight Committee van 6 personen. De community koos 3 leden en het bedrijf benoemde er 3. Lunny en techknowlogick gingen over naar de zetels van het bedrijf. zeripath behield een communityzetel. De volgende in lijn was 6543 met 9 stemmen. Twee kandidaten eindigden gelijk op 6 stemmen voor de laatste zetel. [In de runoff](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png) won jolheiser met 12 tegen 5, met 1 onthouding.

Deze keer was de stemming geheim. Gitea beweerde dat een waarnemer stemmen aan de totalen van de eerste ronde had toegevoegd. We kunnen de rekenkunde in de tabellen controleren, maar we kunnen de individuele stembiljetten niet opnieuw tellen zoals we dat vorig jaar konden. Belangrijker nog: **die 18 stemmen hadden het governance-voorstel goedgekeurd. Niets in die telling vroeg de kiezers om de overdracht van de domeinen en de handelsmerken goed te keuren.**

Bekijk nu eens de [vergelijkingspagina van Forgejo](https://forgejo.org/compare-to-gitea/), waarop staat dat het bedrijf het project controleert via het eigendom van de domeinen en de trademark. Het bedrijf heeft zeker 3 gegarandeerde zetels bemachtigd. Maar [de stemregel van Gitea voor de roadmap](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) gaf de zetels van de community iets meer gewicht. Onder die regel konden de 3 stemmen van het bedrijf een voorstel niet door de bezwaren van alle 3 de communityleden heen loodsen. Dat is wat de regel impliceert. Ik heb geen gepubliceerde roll call kunnen vinden die een stemming over de roadmap met een 3-3 verdeling in die richting laat zien. Wie de trademark bezit en wie een roadmap-voorstel kan aannemen, zijn gescheiden vragen.

<details>
<summary>Wanneer kregen twee kandidaten bij Gitea voor het eerst evenveel stemmen?</summary>

Volgens [Gitea’s bericht over de verkiezing van 2026](https://blog.gitea.com/toc-election-2026/) hadden twee kandidaten voor het eerst evenveel stemmen gekregen. Toch beschrijft [het eerdere kwartaalverslag](https://blog.gitea.com/quarterly-23q1/) al een extra stemronde na een gelijke uitslag. Er is één verschil. De eerdere verkiezing ging om de projectleiding. Pas door het nieuwe reglement ging de uitslag over zetels in de commissie. In 2026 stelden de kandidaten zich van meet af aan verkiesbaar voor de commissie.

Opnieuw hadden twee kandidaten elk 6 stemmen. Deze keer brak een script de staking aan. In [de sessie die delvh postte](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802) stond TheFox voor Christopher in de lijst. TheFox won. Zoals delvh opmerkte, werd de regel voor alfabetische volgorde pas na de trekking toegevoegd.

Ik heb de trekking met dezelfde seed herhaald. De volgorde in de screenshot geeft TheFox. Zet ChristopherHX vooraan, zoals [de daaropvolgende geschreven regel](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198) vereist, en ChristopherHX wint. [Een tweede screenshot](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) laat zien dat ChristopherHX het resultaat accepteert. Lees de twee records samen en je ziet waarom het volgen van de vandaag gepubliceerde instructies een andere winnaar oplevert.

</details>

### Wanneer zijn ze begonnen met het plannen van de fork?

De slotverklaring gaf een reeks gebeurtenissen weer. Gitea was niet akkoord gegaan met de eisen, dus een fork was de enige resterende optie. Wanneer waren de organisatoren hiover begonnen te discussiëren?

In [een van de planning-threads van Forgejo](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949) had iemand de voorstellen handig op datum gesorteerd. De inleiding van [het vroegste concept](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) stelt dat Loïc Dachary het grootste deel van het hard fork-plan schreef op **29 oktober**, voordat Gitea zijn tweede blogpost publiceerde. De volgende ochtend gaf [de statuspagina van de open brief](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) nog steeds aan dat de organisatoren wachtten op een reactie.

Het is niets ongewoons om een noodplan te hebben. Sterker nog, [de update van 31 oktober](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5) vermeldt dat ze het voorstel voor een hard fork van de 29e opzij zouden zetten. Wat ze [Codeberg op 3 november vroegen om te hosten](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea), was een soft fork die Gitea zou blijven volgen.

Wat mijn aandacht trok, was [een gezamenlijk planningsdocument](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download) dat werd gelinkt in [de avondupdate van 30 oktober](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872). Ik had me al afgevraagd in hoeverre de behoeften van ForgeFriends een rol speelden in de beslissing om te forken. Iemand had een directere vraag gesteld.

> Wat is je doel met de fork?

In [de versie die om 23:03 uur CET is opgeslagen](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095) beschrijft de entry ondertekend door “loic” de wens voor een actief project met een gezonde governance, waarin hij federatie zou kunnen bevorderen. Hij had een Gitea fork onderhouden in ForgeFriends voor zichzelf en een handjevol anderen, grotendeels omdat hij GitHub niet kon gebruiken. Hij sloot af met deze zin.

> "Mijn doel is altijd geweest om de ontwikkeling upstream te verplaatsen en dat kan ik met de Gitea-fork."

Een paar regels lager vermeldt [het personeelsplan](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) dat loic tweeënhalf dag per week zou verschuiven van ForgeFriends naar de nieuwe fork. Verderop in het concept stond het mergen van federatie-features gepland voor 3 december. Dat was het plan. Wanneer zou iemand die dan daadwerkelijk kunnen gebruiken?

### Waar zijn de werkzaamheden en de financiering gebleven na de fork?

Begin bij de code. In oktober rapporteerde ForgeFriends nog over de wekelijkse sync met Gitea. Tegen [16 november](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/) besprak het team een overstap naar Forgejo. Het rapport gaf 2 redenen. Bijdragers zouden minder frictie ervaren met services zoals GitHub, Crowdin en Discord. En Forgejo gaf federatie de prioriteit die ForgeFriends wenste.

[De retrospectieve van die juni](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) dateert de overstap op december 2022.

Op 7 juni 2023 vroeg iemand naar de voortgang van het Franse CHATONS-forum. [Dachary antwoordde](https://forum.chatons.org/t/federation-de-forges/1869/40) dat er nog steeds niets was waar mensen gebruik van konden maken. Hij schatte dat het op gang brengen van Forgejo ongeveer negen maanden aan inspanning had gekost. Naar zijn mening was de omweg het waard. Hij rekende ermee dat als ze bij Gitea waren gebleven, veel andere functies voorrang zouden hebben gekregen boven federatie. Nu was er een project dat dit tot prioriteit maakte, en hij dacht dat dat jaren zou besparen.

Ik dacht dat ik door de code van Forgejo zou moeten spitten om sporen van ForgeFriends te vinden. Toen las ik het [rapport van Forgejo uit mei 2024](https://forgejo.org/2024-05-monthly-update/). Tegen die tijd hostte Forgejo zelfs al de ForgeFriends-website. Er waren aparte organisaties opgezet voor ForgeFriends en F3, waarbij beide machines werden ingezet om geautomatiseerde jobs te draaien. Op 14 juni [mergede Forgejo de eerste F3-driver](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Deze keer heb ik de credits gecontroleerd. In januari [schreef Dachary](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) dat hij van plan was zich op F3 te concentreren en te helpen bij de implementatie van de Forgejo-driver. Toen [de driver in juni werd toegevoegd](https://codeberg.org/forgejo/forgejo/pulls/3590), vermeldde [het Git author field](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) Earl Warren.

Waar stond de naam van Dachary? Op de tweede regel van [het bestand dat issues afhandelt](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). Alle 43 Go-bestanden in [de driver directory](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) bevatten copyrightvermeldingen voor beide mannen. Die regels konden me niet vertellen hoeveel de een of de ander had geschreven. Ze lieten wel zien hoe makkelijk het is om een naam te missen als je alleen naar het Git author-veld kijkt.

<details>
<summary>Hoe ging de code heen en weer tussen ForgeFriends en Forgejo?</summary>

Wat is er gebeurd met de ForgeFriends-repository? Tegen januari 2025 [had ForgeFriends een API om een extern F3-archief lokaal te spiegelen](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). Op 18 maart [upgradede Forgejo gof3 naar 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). In [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258) zei Earl Warren dat hij de wijziging van ForgeFriends had overgenomen, maar de spiegeling-API had weggelaten. Hij vond het te riskant om die mee te nemen.

De oorspronkelijke commit waar Warren naar linkte, is niet meer beschikbaar op dat adres. Maar kijk eens naar de volgorde van gebeurtenissen op een overgebleven ForgeFriends-branch. Deze bevat de exacte commit die Forgejo net had gemerged, gevolgd een paar commits later door [de mirroring API aan de ForgeFriends-kant](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac) en vervolgens [een upgrade van 3.10.6 naar 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). De projecten deelden de upgrade, terwijl ze verschillende beslissingen namen over het releasen van de feature.

In juni [upgradede Warren de command-line tools](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) en gaf ForgeFriends opnieuw de credits als bron.

</details>

In januari 2026 was een developer onder de naam limiting-factor [bezig met het terugspiegelen van wijzigingen naar de originele forge in ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). Op 18 augustus verscheen dezelfde naam in [de commit die gof3 en gerelateerde code uit Forgejo verwijderde](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). De uitleg was rechttoe rechtaan. De code was nog niet klaar voor productie. Het werk kon worden voortgezet in een aparte pull request totdat er een reden was om het te releasen.

Dat bracht me terug naar de beoordeling van Dachary over Gitea. Zelfs Forgejo, dat federatie tot prioriteit had verheven, hield een deel van dit werk achter voor de release. **Welke wijzigingen bij Gitea liepen vertraging op omdat de code meer werk vereiste, en welke liepen vertraging op vanwege wie ze geschreven had?**

#### Nog eens €50.000

Op [de update van 2 december over de open brief](https://gitea-open-letter.coding.social/updates/) stuitte ik opnieuw op die €50.000. Dezelfde financier, NLnet. Hetzelfde doel, federatie. Deze keer werden lezers naar de feature branches van Forgejo gestuurd om het werk te volgen.

Wacht eens even. Was de subsidie niet op 1 oktober verlopen? Hoe zou deze dan pas in december kunnen zijn begonnen?

Ik keek nog eens terug naar het subsidierapport van Dachary. De aanwijzing zat in een vervolgreactie. Voordat de eerste subsidie verliep, had het team al een tweede aangevraagd. Door op de link in zijn antwoord te klikken, vond ik het nieuwe projectnummer: **2022-08-067**.

De [discussie over de aanvraag van 28 juli](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) ging nog steeds over het toevoegen van federatie aan Gitea. Dachary noemde Gusted, Dodecahedron, 6543 en zichzelf. We zijn Gusted al tegengekomen in de verkiezingsdraad en in de brief. [De aankondiging van 24 oktober](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) meldde dat het project de review had doorstaan. Het bedrag was nog onderwerp van discussie. De volgende dag kondigde Gitea haar bedrijf aan en [deelde Dachary het nieuws over de succesvolle aanvraag](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) op het forum. Twee dagen later begon de open brief met het verzamelen van handtekeningen.

Kijk naar de data. Op 16 november was ForgeFriends publiekelijk bezig met een discussie over een overstap naar Forgejo. Op 30 november tekende Dachary het [memorandum of understanding](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) voor de groep die nog Gitea heette. [Op 1 december meldde hij dat hij het tegengetekende document van NLnet had ontvangen](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). De volgende dag linkte de website van de brief dat werk aan Forgejo.

Ik heb het projectnummer opgezocht om te zien hoe een applicatie op naam van Gitea verbonden was met Forgejo. [Toen Forgejo het memorandum publiceerde](https://codeberg.org/forgejo/sustainability/pulls/50), werden zowel de oorspronkelijke discussie over de applicatie als de NLnet-projectpagina gelinkt. Het memorandum riep op tot federatie binnen Gitea. De deliverables konden bestaan uit samengevoegde wijzigingen in Gitea, de dependencies en third-party tools, of nieuwe Go-packages. Als ondertekenaar van de groep was Dachary verantwoordelijk voor het informeren van NLnet over wijzigingen.

Ook de eigen website van NLnet is veranderd. [In september 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) werd er nog naar Gitea verwezen. [Tegen februari 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) stond er Forgejo. Het [oude projectadres](https://nlnet.nl/project/Federated-Gitea/) verwijst nu door naar [de Forgejo-pagina](https://nlnet.nl/project/Federated-Forgejo/). Ik kon geen apart geschreven amendement vinden waarin precies staat wat de partijen hebben afgesproken en wanneer. De naamswijziging alleen geeft me geen grond om misbruik van fondsen te veronderstellen.

#### Wat is er met de andere €47.500 gebleven?

[NLnet reserveert de financiering](https://nlnet.nl/entrust/faq/) en betaalt op aanvraag zodra de afgesproken mijlpalen zijn behaald. Volgens het [eindrapport van Forgejo](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) is er €2.500 betaald voor een deel van het werk aan moderatietools. **De resterende €47.500, oftewel 95%, is niet opgeëist.** Dat geld is in de eerste plaats nooit naar Forgejo gegaan. [De afsluitende toelichting](https://codeberg.org/forgejo/sustainability/pulls/68) stelt dat NLnet vrij was om het aan andere projecten te besteden. Ik heb nog geen uitsplitsing gevonden van waar het daarna naartoe is gegaan.

Wie ontving die €2.500? De samenvatting noemt geen naam, maar linkt naar [de PR waarmee gebruikers andere accounts konden blokkeren](https://codeberg.org/forgejo/forgejo/pulls/540). Dat bracht me terug bij Gusted, de achtste ondertekenaar. In januari 2024 [schreef Gusted](https://codeberg.org/forgejo/sustainability/pulls/34) dat het meeste werk vrijwillig was en dat NLnet had betaald voor de moderatiefunctie. [Dezelfde wijziging](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) gaf er een bedrag aan: €2.500.

Betekent het laten liggen van €47.500 dat Forgejo meer geld had dan het kon uitgeven?

Dat denk ik niet. Een niet-geclaimde subsidie zegt weinig over het vermogen van een project om volgend jaar de salarissen te betalen. **Waarom was die ongebruikte €50.000 in de eerste ronde dan bewijs dat de maintainers van Gitea geld over hadden?**

<details>
<summary>Waarom is er weer een aanvraag van €50.000?</summary>

[Een aparte discussie over de aanvraag](https://codeberg.org/forgejo/sustainability/issues/1) maakt onderscheid tussen de federatie-subsidie, die de review al had doorstaan, en een nieuw voorstel om de ontwikkeling van Forgejo te ondersteunen. 1 december was de deadline. De herziene aanvraag werd [op 25 november ingediend](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) als 2022-12-035. [Dat project heeft een eigen pagina](https://nlnet.nl/project/Forgejo/). De financiering die Dachary beschreef voor zijn werkgever, de twee rondes federatie-financiering en deze aanvraag kunnen niet worden opgeteld als zijn persoonlijke inkomen.

</details>

### De blogpost over €50.000 stond ook in het plan.

Ik ben teruggegaan naar [het concept-actieplan van de avond van 30 oktober](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093). Er stond een opzet in voor een blogpost die ik al eerder had gelezen.

Het eerste item op de agenda, 31 oktober, was het publiceren van een stuk over de duurzaamheid van Gitea in het verleden, heden en de toekomst. Een discussiepunt was dat er meer dan €50.000 was opgehaald voor salarissen en dat dit verloren was gegaan omdat er niemand beschikbaar was. De opzet leverde zelfs de conclusie aan. Gitea kon zich fulltime personeel veroorloven. Wat het miste, waren mensen die bereid waren de banen aan te nemen.

De volgende dag publiceerde Dachary [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). [De update van die dag](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) linkte er ook naar. Herinneren jullie je die ongebruikte €50.000 aan het begin van dit artikel nog? De dag voordat de post verscheen, had het concept-actieplan van de organisatoren voor de fork dit bedrag al vermeld als bewijs dat Gitea genoeg geld had.

Loïc Dachary schreef [het eerste concept van de brief](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) en [de slotverklaring](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c) waarin werd gesteld dat er geen alternatief was voor een fork. Op 2 december [wees hij lezers op de feature branches van Forgejo](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf) om de voortgang van de €50,000 subsidie te volgen. Op 15 december [plaatste hij de aankondiging van de Forgejo-lancering boven de brief](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[De regels van NLnet](https://nlnet.nl/entrust/faq/) lieten bedrijven toe om deel te nemen. Ik heb geen enkele aanwijzing gevonden dat NLnet van plan was de financiering in te trekken omdat Gitea een bedrijf had opgericht. Wat betreft wat Dachary met de fork hoopte te bereiken: dat had hij al op papier gezet.

Dat brengt me terug naar de open brief. **Toen de organisatoren hun eisen stelden in naam van de Gitea-community, voor wiens belangen spraken zij dan?**

## Deel IV — Na de start van Forgejo

### Moest je je auteursrecht overdragen om bij te dragen?

In oktober 2023 begon er weer een meningsverschil tussen de twee projecten met een comment bovenaan een bronbestand.

Het Forgejo-team stuurde Gitea een security fix. Drie bestanden in de patch bevatten twee copyrightvermeldingen: één voor de Gitea-auteurs en één voor de Forgejo-auteurs. Een Gitea-maintainer, techknowlogick, vroeg of die tweede regel eruit kon.

Vervolgens legde hij uit waarom. In [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833) zei hij dat hij vroeg om “copyright assignment” (overdracht van auteursrecht). Als ik die patch had ingestuurd, had ik dezelfde vraag gehad als de contributor. Sinds wanneer betekent het oplossen van een bug dat ik het auteursrecht op mijn code moet overdragen? Waar stond die regel opgeschreven?

[Op 5 oktober reageerde techknowlogick op Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Hij gaf aan dat hij wellicht de verkeerde term had gebruikt. Hij probeerde uit te leggen waarom Gitea een standaardmelding voor nieuwe bestanden gebruikt. Als iedereen die een bestand bewerkte een regel zou toevoegen, zei hij, zouden sommige bestanden kunnen beginnen met meer dan 1000 regels aan commentaar.

Op 9 oktober [bevestigde de contributor](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) dat de oorspronkelijke auteur, Gusted, toestemming had gegeven om de Forgejo-vermelding te verwijderen. De contributor deed dit onder protest. [De commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) voerde dezelfde wijziging door in alle 3 de bestanden. Alleen de regel met het minteken verdween.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

Dat vertelt ons wiens naam in het bestand is gebleven. Om te achterhalen of de auteur rechten heeft weggegeven, moeten we weten waar de auteur mee heeft ingestemd bij het bijdragen van de code.

[Gitea’s guide van die tijd](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) vereiste een Gitea-copyrightvermelding op nieuwe bestanden. De [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) vroeg bijdragers om te bevestigen dat zij het recht hadden om de code onder de toepasselijke licentie in te dienen. Geen van beide documenten vereiste dat zij het eigendom overdroegen aan Gitea.

Slechts 18 dagen nadat de maintainer had uitgelegd wat hij bedoelde met zijn ongelukkige woordkeuze, kondigde Forgejo plechtig aan in zijn [maandelijkse rapport](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment) dat het bijdragen van code aan Gitea voortaan een overdracht van auteursrecht vereist.

Het rapport ging uitgebreid in op de reden waarom de contributor de copyrightvermelding van Forgejo had verwijderd. Er werd geen woord gezegd over de verduidelijking van de maintainer.

Hier komt het vreemde gedeelte. Volg de link die Forgejo heeft geplaatst op de woorden “require a copyright assignment” (vereisen een overdracht van auteursrecht) en je vindt [de eigen verduidelijking van de maintainer](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428) direct daar in de discussie.

**De woorden van de maintainer gaven bijdragers een goede reden om zich af te vragen of Gitea het beleid had gewijzigd. Het rapport van Forgejo behandelde die vraag als afgehandeld.** De [vergelijkingspagina](https://forgejo.org/compare-to-gitea/) herhaalt de bewering. Als dit het beleid van Gitea is, welke clausule in [de bijdragevoorwaarden](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) vereist dan dat auteurs hun auteursrecht overdragen?

### Hoe werd ‘met voorrang’ ineens ‘alleen voor klanten’?

Op [de vergelijkingspagina van Forgejo](https://forgejo.org/compare-to-gitea/) viel mijn oog op nog een zin.

> Advance notice of security releases is for **customers only**.

Alleen klanten krijgen vooraf bericht over het uitkomen van beveiligingsupdates.

Gelukkig stond ook hier een bron bij. Ik opende [de prijspagina van Gitea zoals die op 24 november 2023 was gearchiveerd](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) en vond de bewuste dienst.

> Priority security bug fix notifications

Met voorrang bericht krijgen over opgeloste beveiligingsproblemen.

**‘Priority’ betekent ‘met voorrang’. ‘Customers only’ betekent ‘alleen voor klanten’.**

Het verschil hoef ik vast niet uit te leggen.

Iedereen kan op GitHub [de beveiligingsadviezen van Gitea](https://github.com/go-gitea/gitea/security/advisories) lezen en [meldingen over nieuwe versies aanzetten](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Drie dagen nadat de prijspagina was gearchiveerd, [bracht Gitea de versies 1.21.1 en 1.20.6 uit](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/), met een openbaar overzicht van de beveiligingsproblemen die waren verholpen.

Het team van Forgejo kreeg er zelfs een bedankje bij.

Natuurlijk is een bericht op de dag van de release iets anders dan een vooraankondiging. Hoeveel eerder kregen betalende klanten bericht? Konden anderen er echt op geen enkele manier vooraf van horen? Op de prijspagina waar Forgejo naar verwees, vond ik op geen van beide vragen een antwoord.

### Telt een duimpje omhoog nog als het voorstel verandert?

Herinner je die open brief nog, waarbij de namen op hun plek bleven staan terwijl er steeds meer tekst boven verscheen? Toen Forgejo moest beslissen of er een hard fork zou komen, stelde iemand zelfs de vraag of men niet terug moest naar de mensen die al akkoord waren gegaan. Dat was Earl Warren, die [het voorstel schreef](https://codeberg.org/forgejo/governance/issues/58).

Op 14 januari 2024 vroeg Warren mensen om het voorstel een duimpje omhoog te geven als ze het ermee eens waren, en een reactie achter te laten als ze zorgen hadden. [Een Shields.io-bijdrager](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) legde uit dat dezelfde code data voor badges van zowel Gitea als Forgejo zou kunnen ophalen. Zouden ze uiteindelijk twee integraties moeten onderhouden? Op 21 januari [voegde Warren een toezegging toe om te proberen de API's compatibel te houden](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) en checkte dit bij de persoon die de kwestie had aangesneden. [Dat beantwoordde hun zorg](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

En wat te doen met de mensen die het al een duimpje omhoog hadden gegeven? [Warren vertelde twee andere developers](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) dat, voorlopig, alleen zij 3 de afspraak hoefden na te komen. De rest zou er alleen maar baat bij hebben, dus hij zag geen reden om eerdere supporters te vragen de voorstel opnieuw te lezen. Hij nodigde de 2 developers uit om aan te geven of ze het er niet mee eens waren.

De [besluitvormingsgids](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) van Forgejo suggereert om iedereen te vragen of ze met het herziene voorstel kunnen leven. Er [wordt vooraf vermeld](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12) dat de procedure optioneel is. Gelukkig heeft Warren de toevoegingen onderaan het voorstel gelogd. We kunnen die datums laten overeenkomen met de [tijdstempels van de reacties](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50).

Van de 41 thumbs-up die ik kon zien, gingen er 10 vooraf aan de toezegging van 21 januari. Tegen de tijd dat Warren [plannen toevoegde om Gitea commits te tracken op 26 januari](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), was de teller opgelopen naar 14, inclusief die eerste 10. Die vroege supporters hebben wellicht elke wijziging gelezen en ermee ingestemd. **Maar hoeveel mensen hebben de definitieve versie gelezen en ja gezegd? Het tellen van thumbs-ups vertelt je dat niet.**

Er was nog een andere verandering die je over het hoofd zou kunnen zien, zelfs als je het hele voorstel nog een keer van voor naar achter zou nalezen.

De [snapshot van 18 januari](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) maakte een onderscheid tussen praktijk en implementatie. Ontwikkelaars konden vanaf 14 januari de nieuwe workflow uitproberen. De overeenkomst zou uiterlijk op 14 februari worden vastgelegd. De definitieve merge van alle feature branches zou wachten tot de volgende major release of 1 maart, afhankelijk van wat het eerst kwam. De [snapshot van 9 februari](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) hanteerde nog steeds dezelfde tijdlijn.

Scroll naar beneden op diezelfde pagina. In een [comment van 6 februari](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115) zei Warren dat hij het in de development chat had gevraagd en geen bezwaren had gehoord. Hij beschouwde de overeenkomst als definitief. De implementatie kon direct van start gaan, waarbij de timing werd overgelaten aan de mensen die het werk verrichten. Vier dagen later [werd PR #2319 gemerged met alle feature branches](https://codeberg.org/forgejo/forgejo/pulls/2319). 1 maart was nog weken weg. De volgende grote release [kwam op 23 april uit](https://forgejo.org/2024-04-release-v7-0/).

**Stel je voor dat je het voorstel op 9 februari leest en denkt dat je tot de week daarna hebt om je mening te geven. De code was de volgende ochtend al gemerged.**

### Heeft Gitea alleen de meest triviale fixes van Forgejo geaccepteerd?

Onder [“Timing” in de hard fork-voorstel](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) beargumenteerde Warren dat er weinig samenwerking was om te verliezen. Alleen de meest triviale bugfixes van Forgejo waren in Gitea terechtgekomen, schreef hij. Features liepen vast, werden herschreven of werden afgewezen.

Zijn ondersteunende link leidde naar [zijn eigen pull requests op Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). Ik volgde de link en vond een feature die hij zelf had geschreven.

Op 10 september 2023 opende Warren [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). Zijn voorbeeld toonde een zoekopdracht naar één systeemaccount, degene die namens geautomatiseerde jobs post, die 83 gebruikers teruggaf. Hij wilde dat externe applicaties dat account direct konden opzoeken. [De tijdlijn van de issue](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) laat zien dat Warren diezelfde dag het label `enhancement/feature` toevoegde. Vier dagen later sloot Forgejo de issue met [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

Op 13 november heeft Gitea [PR #28013 van Warren](https://github.com/go-gitea/gitea/pull/28013) gemerged. Hij had de ID van de commit die hij cherry-picked had uit Forgejo toegevoegd. Ik heb de patches van [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) en [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) gedownload en ze vergeleken. De twee sites hadden de Git object-ID's in de diff-headers tot verschillende lengtes afgekort. De wijzigingen in beide bestanden, inclusief de tests, waren identiek. Op 12 december vermeldden [de uitgaveopmerkingen van Gitea 1.21.2](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) dit onder “Enhancements.”

Je zou dat redelijkerwijs ook een bugfix kunnen noemen. Maar beide projecten classificeerden het als een enhancement, en Gitea accepteerde de patch ongewijzigd en leverde deze op. Op 3 februari [herhaalde Warren de bewering over triviale fixes](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) in een discussie die specifiek over de samenwerking tussen de twee projecten ging.

Wie er op zoek ging naar de code is hier de doorslaggevende factor. Warren heeft de patch zelf naar Gitea gebracht. Dit voorbeeld zegt ons niets over de vraag of Gitea-maintainers op zoek gingen naar patches in Forgejo. Maar het voorstel gaf ook drie mogelijke uitkomsten voor features die upstream werden gestuurd. **Welke beschrijft zijn eigen bijdrage? Vastgelopen, herschreven of afgewezen?**

### Hoe werd een gezamenlijke fix twee pull requests?

Heeft er werkelijk iemand problemen gehad met een Gitea-maintainer vanwege banden met Forgejo? In diezelfde discussie [beschreef algernon wat hem overkwam](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Hij zei dat hij een aanzienlijke tijd had besteed aan het onderzoeken van een databaseprobleem, om vervolgens te zien dat zijn werk zonder vermelding werd herschreven omdat hij onder contract stond bij Codeberg.

Git laat je twee branches hebben waarvan de namen alleen in hoofdletters verschillen. Sommige databases behandelen die namen als identiek. Op 29 december 2023 [vroeg](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271) Gitea-maintainer wxiaoguang of hij samen met algernon aan de fix kon werken. [algernon stemde in](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Een paar uur later [vertelde hij wxiaoguang in PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) dat de uitnodiging onderweg was en dat hij de code naar eigen inzicht kon aanpassen.

Later die dag nam het gesprek een wending op een andere site. In [een gearchiveerde kopie van de Forgejo-thread](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048) citeert algernon’s antwoord iemand die klaagt dat hun reacties steeds werden verwijderd. Als deze ook zou verdwijnen, zouden ze dat zien als een weigering om mee te werken. algernon vroeg hen om met hem op GitHub samen te werken om de fix voor Gitea goed te krijgen. Hij zou de Forgejo-kant regelen.

De volgende dag [schreef wxiaoguang op GitHub](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) dat zijn comment weer was verwijderd en dat hij de patch niet aan zou raken. [Later verduidelijkte hij](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431) zijn wens om afstand te houden van Forgejo, waarbij hij benadrukte dat hij voor zichzelf sprak en niet namens de Gitea-community kon spreken. De overgebleven citaten kunnen ons niet vertellen wie welke comments heeft verwijderd. Zijn eigen account vertelt ons wel dat technische meningsverschillen alleen niet verklaren waarom de twee hun eigen weg zijn ingeslagen.

Op 10 januari sloot algernon [#28651](https://github.com/go-gitea/gitea/pull/28651) zelf. Iets meer dan vier uur later mergede Lunny [PR #28662 van wxiaoguang](https://github.com/go-gitea/gitea/pull/28662). De merge commit vermeldde algernon niet als co-auteur. Ook de implementaties verschilden van elkaar. Zo liet algernon Microsoft SQL Server expliciet buiten beschouwing, terwijl het tweede voorstel dit wel omvatte.

Dus welke versie is Forgejo uiteindelijk gaan gebruiken? Op 21 januari [rapporteerde algernon](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) dat de oplossing van Gitea het probleem leek op te lossen, hoewel hij nog steeds twijfels had over de testdekking. Tegen de dag van de hard fork waren de [database collation checks van Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) byte voor byte identiek aan [het bestand dat Gitea had gemerged](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Twee developers spraken af om samen één fix te schrijven. Ze eindigden met het schrijven van er twee. En uiteindelijk gebruikten beide projecten dezelfde.**

### Waar is het andere antwoord gebleven?

Er is nog een uitwisseling over verwijderde reacties in het voorstel voor de hard fork. Om dit te volgen, moet je 2 tabbladen open hebben staan.

Op 3 februari 2024 [vroeg CactiChameleon9 aan Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) of de bewering dat Gitea alleen triviale fixes accepteert een overdrijving was. De meeste gesloten pull requests die zij hadden bekeken, leken namelijk redelijke verklaringen te hebben. [Warren gaf twee voorbeelden](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) en wees lezers op een aparte discussie over de samenwerking tussen de projecten.

CactiChameleon9 volgde hem daar. In [hun reactie in de tweede thread](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741) gaven ze toe dat ze niet elke PR hadden gecontroleerd. Daarna linkten ze terug naar een antwoord in de originele thread en zeiden dat het overeenkwam met wat ze hadden gezien. Een latere bewerking merkte op dat het antwoord was gemodereerd. Volg die link terug en [het gearchiveerde voorstel](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) bevat een verwijderingsbericht op de plek waar je het antwoord zou verwachten.

Een andere deelnemer, [KN4CK3R, vatte het probleem samen](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Iemand stelde een vraag. Warren antwoordde A, iemand anders antwoordde B, en toen verdween B. [Cyborus antwoordde](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029) dat de post was verwijderd omdat de auteur verbannen was, ongeacht wat de inhoud van het bericht ook was. De volgende dag [meldde Codeberg verdere verwijderingen](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) vanwege het herhaaldelijk plaatsen van hetzelfde bericht in strijd met een projectverbod. Het moderatieteam van Forgejo ontving een kopie.

[In de tweede thread schreef Warren](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) dat een Gitea-maintainer die eind 2023 werd verbannen, op beide plekken had gepost. Voor hem was dat op zichzelf al een teken van hoe ernstig de samenwerking was ontspoord. Maar laten we teruggaan naar de persoon die de vraag stelde. **Waar stemden zij precies mee in?** Tussen de twee tabbladen door kun je hun steunbetuiging en de reden voor de verwijdering lezen. Het enige wat je niet kunt lezen, is het antwoord waar zij voor kozen.

### Wat bedoelde Forgejo met ‘onafhankelijk ontwikkeld’ (developed independently)?

Voordat de [hard fork in februari 2024 werd aangekondigd](https://forgejo.org/2024-02-forking-forward/), [volgde Forgejo elke week de development branch van Gitea](https://gitea-open-letter.coding.social/updates/). Wat veranderde, was de manier waarop dat gebeurde. Voorheen paste Forgejo zijn wijzigingen opnieuw toe bovenop de nieuwere Gitea-code. Nu selecteerde het individuele wijzigingen om over te zetten. Wie de patches mag kiezen en wie ze heeft geschreven, zijn twee verschillende vragen.

Zo beschreef Forgejo zichzelf op zijn [vergelijkingspagina van 2 december 2024](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> Sinds begin 2024 wordt Forgejo onafhankelijk van Gitea ontwikkeld, als een "hard-fork".

Scroll naar beneden op diezelfde pagina naar een vraag over waar je een patch moet indienen. Het antwoord luidt dat Forgejo-contributors regelmatig Gitea controleren op commits om deze over te nemen.

Hoe regelmatig? [Het rapport van maart](https://forgejo.org/2024-03-monthly-update/) was vrij specifiek. **Elke week. Twee mensen deelden de taak, en het team had een tool gebouwd om een deel ervan te automatiseren.**

Ik dacht dat de tweede zin later was toegevoegd. [De geschiedenis van de website](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) laat zien dat ze samen zijn geschreven. 8 februari was de author date. De wijziging [landde op de main branch van de website op 15 februari](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). Op [die versie van de pagina](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73) stond op regel 57 dat de ontwikkeling onafhankelijk was. Regel 73 zei dat bijdragers regelmatig Gitea controleerden op commits om deze over te nemen.

Tien maanden later, [op 11 december](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), citeerde een lezer het en stelde voor om beide delen van het verhaal uit te diepen. Forgejo was een onafhankelijk project en het voegde selectief wijzigingen van Gitea samen. [Het antwoord die dag](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) definieerde onafhankelijke ontwikkeling als de vrijheid om zelf te beslissen hoe de code wordt aangepast, zonder iemands toestemming te vragen.

Als het punt was “we make our own technical decisions” (“we maken onze eigen technische beslissingen”), waarom zei de website dan “developed independently of Gitea” (“onafhankelijk van Gitea ontwikkeld”)? Om te leren over de constante stroom aan patches vanuit Gitea, moesten lezers zelfs bij de vraag komen waar men een pull request moet indienen.

Twee dagen later [verwijderde Forgejo de zin](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). De [uitleg voor de bewerking](https://codeberg.org/forgejo/website/pulls/514) verwijst expliciet naar [die discussie](https://codeberg.org/forgejo/discussions/issues/251) en beschrijft hoe het gebruik van dezelfde term voor zowel technisch bestuur als code-dependencies lezers zou kunnen verwarren. Tegen [14 december](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/) gaf de pagina aan dat de codebases waren begonnen te divergeren.

**Het zou onjuist zijn om te zeggen dat Forgejo nooit heeft onthuld waar de patches vandaan kwamen. Maar als beide beweringen vanaf het begin op de pagina stonden, waarom laat je lezers ze dan zelf maar aan elkaar koppelen? Forgejo besliste zelf welke wijzigingen het elke week van Gitea zou overnemen.**

<details>
<summary>Waarom de hard fork dateren op februari 2024?</summary>

Het [tweede jubileumverslag](https://forgejo.org/2024-10-monthly-update/) plaatst de hard fork in maart 2023, de [derde](https://forgejo.org/2025-10-monthly-report/) in maart 2024. Ik gebruik **februari 2024** omdat [het rapport van die maand](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) de overstap als voltooid omschreef en [de v7 release notes](https://forgejo.org/2024-04-release-v7-0/) deze ook dateren op februari.

</details>

### Dezelfde acht regels. Waarom een andere auteur?

Om te zien wat er met een patch gebeurde op de weg van Gitea naar Forgejo, heb ik er eentje uitgekozen die klein genoeg was om met het blote oog te controleren.

In maart 2024 schreef wxiaoguang een kleine helper terwijl hij werkte aan een webhook-test voor Gitea. Het heet `IfZero`. Het geeft een standaardwaarde terug wanneer de opgegeven waarde nul is. Acht regels, inclusief het commentaar.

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

Hier is [de originele Gitea commit](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Open [Forgejo's september commit](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) en je vindt precies diezelfde acht regels, tot aan de interpunctie in de comment toe. De Gitea commit veranderde ook een test. Forgejo nam alleen de functie over.

Bekijk nu de twee Git-records.

| | Gitea | Forgejo |
|---|---|---|
| Auteur | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

De Forgejo commit-message bevat `43de021…`, de ID van de oorspronkelijke commit van wxiaoguang. Je kunt deze terugvinden naar de bron. Maar als je bijdragen telt per auteur en co-auteur, zoals ik aan het begin van dit artikel deed, dan krijgt **Earl Warren de eer voor de Forgejo commit. De persoon die alle 8 regels heeft geschreven, krijgt in die telling helemaal niets.**

Dit was de tweede keer dat de functie in Forgejo terechtkwam. In maart noemde [de commit-message van de eerste port](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) wxiaoguang als de oorspronkelijke auteur. Die wijziging werd [snel teruggedraaid](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Toen de functie in september terugkeerde, vermeldde de message de upstream commit ID in plaats van de naam. De functie werd [later opnieuw verwijderd](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Betekent het porteren van een patch dat de auteur verandert?

Git heeft aparte velden voor de persoon die een wijziging heeft geschreven en de persoon die deze naar de repository heeft gecommit. Wanneer de ene persoon de code schrijft en een ander deze porteert, is er ruimte voor beide namen.

Forgejo heeft precies dat gedaan. In [een andere port van Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d) is Eric Hawicz de auteur en Michael Jerger de committer. Zelfs de co-author credit voor wxiaoguang uit [de originele commit](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) heeft het overleefd.

En hoe zit het met digitale handtekeningen? [Het maandverslag van Forgejo van december 2024](https://forgejo.org/2024-12-monthly-update/) legt uit dat de persoon die een patch port, de nieuwe commit kan ondertekenen met de eigen sleutel. Een handtekening dekt een specifieke commit. Je kunt deze niet meenemen naar een andere commit en verwachten dat deze geverifieerd wordt. Git kan nog steeds apart registreren wie de functie heeft geschreven en wie de nieuwe commit heeft ondertekend. **Dat verklaart de verandering van handtekening. Het laat de verandering van auteur onverklaard.**

<details>
<summary>Nog twee overgenomen patches en een verwijzing naar de verkeerde commit</summary>

Twee andere ports vereisten meer oordeelsvermogen. Toen [de wijziging van de gereserveerde gebruikersnaam](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) naar [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc) kwam, liet de porter de wijzigingen in één testbestand vallen omdat de projecten verschillende regels hadden voor punten in gebruikersnamen. Voor [de avatar-wijzigingen](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f) liet [de Forgejo port](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) de refactoring achterwege en pakte een test op uit een andere PR. Beiden behielden de upstream commit ID. Beiden gingen van wxiaoguang in het auteurveld naar Earl Warren. In deze gevallen heeft de porter extra werk verricht en verschillen de patches.

En soms is zelfs de hash fout. [Een Forgejo submodule fix](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) linkt naar de juiste [gecombineerde Gitea commit](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa), maar beweert dat alleen de eerste patch, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e), is gebruikt. Die link brengt je naar een wijziging over het inloggen met een token, de parent van de gecombineerde commit. De [serie van vijf patches](https://github.com/go-gitea/gitea/pull/32571.patch) begint eigenlijk bij [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). Daar zit de submodule fix.

</details>

Weet je nog die 2 copyright-vermeldingen in de F3-driver? Ik had de naam van Dachary gemist in het Git author-veld, maar ik kon hem gewoon vinden door het bestand te openen.

Terug naar die 8 regels. De persoon die een nuttige functie heeft uitgekozen en meegenomen heeft, verdient erkenning. **Waarom zou ik een commit ID naar een ander repository moeten meenemen om erachter te komen wie het geschreven heeft?**

#### Wie kreeg de eer voor die 500 commits?

Herinner je je die federatie-subsidie nog die slechts €2.500 uitkeerde? [Het eindrapport](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) vermeldde ook een feature die in de code was opgenomen. Een repository op de ene site sterren en een andere site kan die activiteit oppikken. De link bracht me naar [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), geopend door Michael Jerger.

Maanden eerder, tijdens een discussie over hoe de pull request opgesplitst moest worden, had Jerger [gevraagd hoe de oorspronkelijke auteursinformatie behouden kon blijven](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

Op 6 juni 2024 [keurde Earl Warren de PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) goed en mergde deze in de development branch. Meer dan 500 commits landden in één keer. Zoals hij [die dag uitlegde](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), had hij de verkeerde merge-optie gekozen en maakte het resultaat de geschiedenis moeilijk leesbaar. Hij schakelde tijdelijk de branch protection uit, zette de branch terug naar de positie van vóór de merge, pushte de wijzigingen als 1 commit en herstelde de protection.

Warren zelf had [die beschermingen vier maanden eerder aangekondigd](https://codeberg.org/forgejo/discussions/issues/119). Hij heeft ook [een aparte discussie geopend](https://codeberg.org/forgejo/discussions/issues/173) om mensen op de hoogte te stellen van de rollback. Ik heb de goedgekeurde versie vergeleken met de definitieve versie. De Git tree hashes kwamen exact overeen. De code was niet veranderd. Tegen de tijd dat [de discussie sloot](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), had geen enkele contributor gemeld dat hij was getroffen.

Wat is er gebeurd met de namen waar Jerger naar had gevraagd?

[De commit die op de branch bleef staan](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) vermeldt Earl Warren zowel als auteur als committer. Als je de message uitklapt, kun je nog steeds 527 entries uit de originele geschiedenis lezen. Als je 21 merges weglaat, bevatten de resterende 506 entries vijf namen. Michael Jerger is verantwoordelijk voor 253 van die entries. De naam van Warren verschijnt bij twee merges.

Pas de methode toe die ik aan het begin van dit artikel heb gebruikt, waarbij elke commit één keer per auteur of co-auteur wordt geteld, en Warren krijgt 1 credit voor deze wijziging. De andere 5 krijgen er geen. Hun namen staan in de body van het bericht, maar geen van hen verschijnt in een `Co-authored-by` trailer. Toen Forgejo later [co-auteurs toevoegde aan de statistieken van de bijdragers](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), was dat het veld dat werd uitgelezen.

Eén detail is hier van belang. Warren heeft deze merge handmatig opnieuw gedaan via de command line. De [webinterface](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) van Forgejo had co-auteur namen al kunnen invullen, al besloegen [de standaardinstellingen](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) slechts 50 commits. Een geschiedenis van deze lengte had alsnog een handmatige controle vereist.

Een jaar later kwam ik dezelfde twee namen tegen in [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) en [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070). Deze keer was Jerger de auteur van alle 3 commits en Warren de committer. Ik heb de 8 Gitea commits gecontroleerd die in die berichten expliciet als cherry-picked waren gemarkeerd. Elke oorspronkelijke auteur stond in de bijbehorende co-author lijst.

Ik kan begrijpen waarom iemand meer dan 500 commits in één zou willen squashen. **Maar als er in het bericht ruimte was voor 527 vermeldingen uit de oorspronkelijke geschiedenis, waarom was er dan geen erkenning voor elk van die 5 mensen?**

### De verdwenen licentietekst

Een lezer kan een patch volgen via Git. Iemand die een bronarchief downloadt, opent misschien nooit het commitlog. Welke auteursrecht- en vergunningsvermeldingen gaan er nu eigenlijk daadwerkelijk mee met de code?

Er is een reden waarom de verandering op dat specifieke moment plaatsvond. In [juni 2023](https://forgejo.org/2023-06-copyleft/) gaf Forgejo aan dat elk bestand zijn eigen licentie zou behouden wanneer het project als geheel zou overstappen. [De in oktober aangenomen overeenkomst](https://codeberg.org/forgejo/governance/pulls/24) besloot voor GPLv3 of later, waarbij de overstap zou plaatsvinden zodra een bijdrage daarom vroeg.

Op 26 juli 2024 diende Warren [een wijziging in om container images op te schonen](https://codeberg.org/forgejo/forgejo/pulls/4698) in. [Hij vertelde een reviewer](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755) dat het wachtte op de licentiewijziging. Als dat te lang zou duren, zou hij terugschakelen naar MIT. Op 22 augustus ging [de licentiewijziging](https://codeberg.org/forgejo/forgejo/pulls/4737) eerst door. De cleanup-code volgde iets meer dan 1 minuut later.

In augustus 2024 [kondigde Forgejo de overstap naar GPLv3 of later aan](https://forgejo.org/2024-08-gpl/). De eigen [release notes van versie 9](https://forgejo.org/2024-10-release-v9-0/) stelden dat de meeste code nog steeds onder de MIT-licentie viel. Dat roept de vraag op wat iemand die versie 9 heeft gedownload, nu eigenlijk heeft ontvangen.

[De MIT-licentie van Gitea](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) staat modificatie en sublicentiëring toe. Er staat ook in dat de copyright- en toestemmingsvermeldingen **moeten worden opgenomen** in kopieën of substantiële delen van de software. Het doorgeven van die vermeldingen is een voorwaarde van de licentie.

[Het oude rootbestand](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) plaatste de namen van de Forgejo-, Gitea- en Gogs-auteurs direct boven de MIT-voorwaarden. [Commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) verving dat bestand door de GPL. Het [Forgejo 9.0.0 bronarchief](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) bevat nog steeds **1.119 Go-bestanden** met Gitea-copyrightvermeldingen die byte-voor-byte identiek zijn aan bestanden op dezelfde paden in [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz). Daarvan vermelden er 1.115 expliciet MIT.

De MIT-licentie zegt niet dat de mededelingen in het `LICENSE`-bestand in de root van de repository moeten staan. Forgejo had de GPL kunnen adopteren en de oorspronkelijke copyright- en MIT-vermeldingen samen in een apart bestand kunnen bewaren, met een toelichting die uitlegt welke code ze dekken.

Ik heb de officiële source releases voor [versie 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) en [versie 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz) gedownload. Beide bevatten een bestand dat je niet krijgt als je de repository tag downloadt, `public/assets/licenses.txt`. Dat is de plek waar de [link naar de licenties in de footer van de pagina](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28) je naartoe leidt. Is de oude melding daarheen verplaatst?

Zoek in dat bestand in versie 9 naar “The Gitea Authors” en je krijgt drie hits. Kijk naar de koppen erboven. Eén is voor actions-proto-go, één voor de Gitea SDK en één voor een package in nektos/act. Versie 8 had een vierde vermelding, voor [de LFS-module van Gitea](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

Waarom verdween er één? Dezelfde commit die de licentie wijzigde, voegde `--ignore code.gitea.io/gitea` toe aan [het commando dat licenties verzamelt](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) en [zette de GPL-tekst van Forgejo vooraan](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren legde uit](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) dat het hulpmiddel problemen ondervond met twee projecten die dezelfde Go-pakketnaam gebruikten onder verschillende licenties. [Het LFS-licentiebestand zelf](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) vermeldt nog steeds zowel Gitea als de LFS-bijdragers. Het is byte voor byte identiek in beide releases. Wat verdween, was de vermelding ervan in de lijst.

<details>
<summary>Van versie 8 tot 17.0.3 – in welke broncodearchieven zocht ik de oorspronkelijke licentietekst?</summary>

Vervolgens zocht ik naar de volledige melding vanaf de root van de Gitea-repository, waarbij ik spaties, interpunctie en hoofdletters negeerde. In versie 8 was de enige match de root `LICENSE`. In versie 9 vond ik geen enkele match in noch het tag-archief, noch in de officiële source release met de gegenereerde lijst.

Heeft iemand het teruggezet? Ik heb dezelfde controle uitgevoerd op twee officiële source releases die op 10 december 2026 zijn gepubliceerd, [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) en [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Geen van beide bevatte een intacte kopie van de oorspronkelijke mededeling. In beide versies van de pagina werd “The Gitea Authors” (“De Gitea-auteurs”) twee keer vermeld, onder actions-proto en de SDK.

</details>

**Dus waar is de eigen MIT-licentievermelding van Gitea precies te vinden?**

Er is een kleiner voorbeeld te vinden in [een Gitea-test](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). Forgejo [kopieerde de test naar een bestaand bestand](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc) zonder de Gitea-copyrightregel uit het bronbestand over te nemen. Deze keer bleef de Git-auteurscredit wel behouden.

**Forgejo kan de GPL adopteren voor het eigen project. Zolang er kopieën of substantiële delen van Gitea worden gedistribueerd, moet er nog steeds voorzien worden in de originele copyright- en MIT-licentieberichten.**

De licentie-labels laten minder ruimte voor interpretatie. In [een latere Forgejo-tree](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4) gebruiken 62 Go-bestanden identifiers die niet in de [SPDX-lijst](https://spdx.org/licenses/) voorkomen. Zestig zeggen [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), één zegt [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go), en [één voegt een punt toe](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). De standaardspelling voor versie 3 of later is [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### Hoe verdwijnt een library uit de licentielijst?

In december 2025 stelde Forgejo-ontwikkelaar Gusted [een praktische vraag](https://codeberg.org/forgejo/discussions/issues/431). Sommige bestanden in Forgejo waren door de handen van Gogs-, Gitea- en Forgejo-ontwikkelaars gegaan. Moet elke lezer door de Git-historie moeten graven om te achterhalen wiens code hij aan het lezen was en welke licentie van toepassing was?

Zes maanden later, terwijl hij onderzoek deed naar de licentie van een ongerelateerde library, ontdekte hij een gat in de automatisch gegenereerde lijst.

Open de [dependency list voor Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) naast [de Go license inventory](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Zoek naar exif-terminator, een library die wordt gebruikt om metadata uit avatarfoto's te strippen. Het staat in het eerste bestand en ontbreekt in het tweede. Ik heb 13.0.0 tot en met 13.0.5 gecontroleerd, 14.0.0 tot en met 14.0.5 en 15.0.0 tot en met 15.0.3. **Alle 16 releases vertoonden dezelfde omissie.**

<details>
<summary>De bibliotheek ontbrak in 16 licentielijsten. Waarom was de waarschuwing tijdens de build niet te zien?</summary>

[Het build-commando](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) negeerde de foutoutput van de tool en liet de build doorgaan, zelfs als het commando faalde. Dat gedrag [ging vooraf aan de overstap naar de GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). Op 16 juni 2026 [zette Gusted de output weer aan](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). De tool herkende de library en markeerde deze als verboden. De volgende dag [mergede Forgejo een wijziging om de feature te verwijderen](https://codeberg.org/forgejo/forgejo/pulls/13105). Tegen [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod) was de library ook uit de dependency list verdwenen.

Ik heb ook de officiële source releases voor [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) en [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz) uitgepakt. Alle 3 bevatten het eigen AGPL-licentiebestand van de library. Geen enkele noemde de library op de licentiepagina.

</details>

Lost een tool die een library als verboden markeert de juridische kwestie? [Sectie 13 van GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) staat het combineren van een werk met AGPLv3-code uitdrukkelijk toe, mits voldaan wordt aan de toepasselijke vereisten voor netwerkinteractie. **Wat we kunnen verifiëren is dat lezers de library niet op de licentiepagina konden vinden, en dat de build de waarschuwing van de tool buiten het zicht van de developers hield.**

## Deel V — Met dezelfde maat meten

Wat de schrijvers van de brief in 2022 dwarszat, was dat ze pas ontdekten wat er met de naam Gitea was gebeurd nadat de overdracht al voltooid was. Ik denk dat ze een punt hadden. Ik zou graag zien dat er met evenveel zorg wordt omgegaan met de namen die aan de code zijn gekoppeld. Iemand die Forgejo downloadt, zou een bestand moeten kunnen openen om te zien van wie het werk is dat zij hebben ontvangen en onder welke voorwaarden.

De brief vroeg Gitea om de community te respecteren en belangrijke beslissingen openlijk toe te lichten. Ik zou graag van de organisatoren horen wie hen heeft gevraagd om namens de community te spreken. Hoeveel mensen hebben de verklaringen ondertekend die boven hun namen staan?

Van de open brief tot het bronarchief: waar het mij om gaat, is wiens naam gekoppeld is aan wiens woorden en werk. Mensen die een brief ondertekenen, zouden moeten weten onder wiens naam hun naam verschijnt. Mensen die code schrijven, zouden hun naam ernaast moeten kunnen vinden.

**Als we dat in 2022 van Gitea mochten vragen, waarom zouden we dat dan vandaag niet van Forgejo mogen vragen?**

---

**Naschrift**

Voor het onderzoek, de analyse, het schrijven en het vertalen van dit artikel heb ik uitgebreid gebruikgemaakt van GPT en andere AI-hulpmiddelen. Die hulpmiddelen hebben zelf een groot deel van de sporen in dit artikel ontdekt en nagetrokken. Daarbij hebben ze bewijsmateriaal gevonden en veel van de vragen opgeworpen die ik hier bespreek.

Werk je mee aan Forgejo en wil je naar aanleiding van dit artikel iets aanpassen aan de code, de documentatie, de aankondigingen of de vergelijkingspagina? Lees dan eerst jullie eigen [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md).

Vooral het eerste punt.

> This includes content that you authored but was motivated by a suggestion of AI.

Ook als je alles zelf hebt geschreven, moet je het melden als een suggestie van AI je op het idee bracht.

**Niet vergeten.**
