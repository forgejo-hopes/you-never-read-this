Im Oktober 2022 gab Gitea die Gründung einer Firma bekannt. Ein paar Tage später sammelten die Verfasser eines offenen Briefs im Namen der Gitea-Community Unterschriften. Zwei Monate später ging Forgejo an den Start. So kennen die meisten wohl die Geschichte. In den folgenden Jahren schilderte Forgejo in Ankündigungen und Blogbeiträgen die eigene Gründung als Reaktion der Community auf die Kommerzialisierung von Gitea und die aus seiner Sicht erfolgte Übernahme des Projekts durch eine Firma. Immer wieder ging es darum, dass die Community das Sagen haben sollte, um Transparenz, freie Software und eine von Gitea unabhängige Entwicklung.

Ich wollte wissen, was davon einer genaueren Prüfung standhält. Also habe ich mir den offenen Brief, die Wahlprotokolle, die Unterschriftenliste, die Ankündigungen beider Projekte und ihre Git-Historien vorgenommen. Dabei kam eine ganz andere Geschichte zum Vorschein als die, die die meisten kennen. Fangen wir von vorne an.

## Teil I — Wie alles anfing

### Warum hat Gitea eine Firma gegründet?

Nach seinem sechsten Jahr hatte Gitea bereits Bounties, Spenden und Grants ausprobiert. Wo sonst könnte es noch ein stetiges Einkommen für die Menschen finden, die die Software warten?

[Giteas Ankündigung vom 25. Oktober 2022](https://blog.gitea.com/open-source-sustainment/) lieferte ein praktisches Beispiel. Einige Unternehmen waren bereit, für Support zu bezahlen, hatten aber interne Regeln gegen Verträge mit Einzelpersonen. Ein Unternehmen könnte diese Verträge unterzeichnen und Maintainer dafür bezahlen, die Arbeit zu erledigen. Gitea gab an, bereits mehreren Maintainern Teilzeitstellen angeboten zu haben, und hoffte, diese in Vollzeitstellen umzuwandeln.

Im selben Post hieß es, Lunny Xiao habe die Gitea-Domains und Marken bereits auf die neue Firma übertragen. In den folgenden Tagen kamen zwei Fragen auf. Brauchte Gitea eine Firma, um seine Entwickler zu bezahlen? Und selbst wenn dem so wäre, warum sollte die Firma den Namen Gitea bekommen?

### 50.000 € nicht abgerufen – hatte Gitea also Geld im Überfluss?

Am 31. Oktober 2022 lieferte Loïc Dachary auf [seinem persönlichen Blog](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/) eine ganz andere Erklärung. Er sagte, er sei von Anfang an für seine Arbeit an Gitea bezahlt worden. So wie er es sah, habe das Projekt keine Schwierigkeiten gehabt, Entwickler zu bezahlen. Die Core Maintainer hätten so viel Geld, argumentierte er, dass sie es sich leisten könnten, auf 50.000 € zu verzichten. Er warf den Anteilseignern vor, Nachhaltigkeit als Deckmantel für das Bestreben zu nutzen, die Gewinne zu maximieren.

Merken Sie sich den Namen Loïc Dachary. Wir werden auf ihn zurückkommen, wenn wir bei den Unterschriften sind. Zuerst folgen wir den 50.000 €.

Ich habe auf die Zahl von 50.000 € in Dacharys Blogpost geklickt. Das hat mich zu [seinem Förderbericht vom 3. Oktober 2022](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981) geführt. Der Bericht nennt keine Summe. Er erklärt jedoch, warum die Arbeit ins Stocken geriet.

Also, woher kam die Zahl nun? Ich bin den Links im Bericht zurück zur Anwendung gefolgt. Im August 2021 legte [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) einen Plan dar, um 50.000 € von NLnet für das Thema Federation zu beantragen. Angenommen, man hat ein Konto auf einer Seite und entdeckt einen Bug in einem Projekt, das auf einer anderen Seite gehostet wird. Die Idee ist, dass man den Bug melden und an der Diskussion teilnehmen kann, indem man sein bestehendes Konto nutzt, ohne sich jedes Mal neu registrieren zu müssen. Der [Entwurf des Arbeitsplans](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) sah dasselbe Budget vor. Die [Projektseite von NLnet](https://nlnet.nl/project/Gitea/) bestätigt die Förderung, macht aber keine Angaben zur Höhe des gewährten oder ausgezahlten Betrags.

Die eigentlichen Empfänger waren sich nicht sicher, ob sie die nötige Zeit erübrigen könnten. Angebote, dabei zu helfen, weitere Entwickler für den Grant zu gewinnen, blieben unbeantwortet, bis er abgelaufen war. Das Kuriose daran: Entwickler konnten als Freiwillige tatsächlich [einige der Vorarbeiten mergen](https://github.com/go-gitea/gitea/pull/19133), während die spezifischen Aufgaben, die durch den Grant abgedeckt werden sollten, unberührt blieben. Dieser Grant lief am 1. Oktober 2022 ab.

Ich wüsste gerne, warum niemand auf diese Hilfsangebote reagiert hat. Aber nehmen wir einmal an, der Papierkram wäre durchgegangen und jede einzelne Aufgabe wäre erledigt worden. **Wer würde im nächsten Jahr jemanden dafür bezahlen, Bugs zu fixen, Patches zu reviewen und Support-Anfragen zu beantworten?**

Gitea hatte gehofft, dass Support-Verträge dabei helfen würden, diese Arbeit zu finanzieren. Ob das funktionieren würde, war eine berechtigte Frage. Dacharys eigener Bericht dokumentiert Probleme dabei, Leute mit freien Kapazitäten zu finden und eine Rückmeldung zu erhalten. Er gibt keinen Hinweis darauf, dass jemand den Grant abgelehnt hat, weil er bereits genug Geld hatte. Er sagt uns noch weniger darüber aus, ob die Anteilseigner ein Gewinnstreben verbargen.

### Ein offener Brief an die gewählte Projektleitung von Gitea

Zurück zum 27. Oktober. Der Brief griff die andere Frage auf, die durch die Unternehmensankündigung aufgeworfen wurde: Was würde mit den Domains und der Marke von Gitea geschehen?

Der [offene Brief vom Oktober 2022](https://gitea-open-letter.coding.social/) beginnt mit „Dear Gitea Owners“ („Liebe Gitea-Eigentümer“). Er richtet sich an [Lunny Xiao, Matti Ranta und Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Bei Gitea war „owner“ („Eigentümer“) eine Projektrolle, die jedes Jahr zur Wahl stand. Diese 3 waren für das Jahr 2022 gewählt worden.

Der erste Satz beginnt mit „In the name of the Gitea Community who elected you last year“ („Im Namen der Gitea-Community, die Sie letztes Jahr gewählt hat“) und fährt fort, die Gründung eines gewinnorientierten Unternehmens zu begrüßen.

Wenn man die Geschichte nur als Streit um die Kommerzialisierung von Gitea kennt, übersieht man die zweite Hälfte des Satzes leicht. Die Verfasser des Briefes hatten nichts dagegen, dass die Entwickler von ihrer Arbeit leben konnten. Was sie ärgerte, war, dass sie erst [bei der Ankündigung der Firmengründung](https://blog.gitea.com/open-source-sustainment/) erfuhren, dass Lunny Xiao die Domains und Marken von Gitea bereits auf die Firma übertragen hatte. Sie stellten drei Forderungen.

1. Gründet eine gemeinnützige Organisation, die der Gitea-Community gehört.
2. Übertragen Sie die Gitea-Marke und die Domains an sie.
3. Benennen Sie das Unternehmen um, um Verwechslungen mit der gemeinnützigen Organisation zu vermeiden.

Der Brief schloss mit einem Urteil darüber ab, wie schlecht die Ankündigung aufgenommen worden war. Am 28. Oktober stimmte [ein selbst bezeichneter Gitea-Maintainer](https://news.ycombinator.com/item?id=33374148) zu, dass die Ankündigung schlecht gehandhabt worden war, und bezeichnete den Brief als eine Überreaktion. Die Organisatoren [hielten diesen Einwand selbst fest](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406). Er konnte auch nicht für jeden Maintainer sprechen. Sein Kommentar zeigt, wie leicht zwei Fragen in einen Topf geworfen wurden. Warst du unzufrieden mit der Ankündigung? Wolltest du, dass das Unternehmen umbenannt wird?

#### Seit wann gehören die Domains und die Marke der Community?

[Laut Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) gehörten ihm sowohl `gitea.io` als auch `gitea.com` von Anfang an persönlich. Mit dem Wachstum des Projekts registrierte er die Gitea-Marke, um die Brand zu schützen.

Als der Brief erschien, war Gitea bereits ein populäres Open-Source-Projekt mit über tausend Contributoren. Die Organisatoren wollten die Domains und die Marke auf eine gemeinnützige Organisation übertragen, die zu diesem Zeitpunkt noch gar nicht existierte. Sie wollten sogar, dass die Gitea Ltd ihren Namen ändert.

Wann genau hat die Community diese Assets übernommen? Als das Projekt seinen ersten externen Beitrag erhielt? Als der erste Maintainer dazukam? Als die Anzahl der Stars auf GitHub eine bestimmte Zahl erreichte?

Ich bin der ersten Fußnote des Briefes gefolgt, die zu den [damals geltenden Contribution Guidelines](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) führt. Dort wurde tatsächlich eine jährliche Wahl und eine Übergabe an die neu gewählten Project Owner gefordert. Eine Klausel, die Lunny dazu verpflichtet, seine im Privatbesitz befindlichen Domains und Marken zusammen damit zu übergeben, konnte ich jedoch nicht finden.

Was bedeutete „ownership“ (Eigentümerschaft) hier eigentlich? Ich bin zu [Lunnys erstem Entwurf](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) vom 4. November 2016 zurückgegangen. Die scheidenden Besitzer mussten die Macht an ihre Nachfolger übergeben. Der direkt darauf folgende Satz besagte, dass die Mitwirkenden das Projekt „fork“ (forken) und weitermachen könnten, falls ein Besitzer gegen die Beitragsregeln verstieß.

Der Erste, der in diesem Dokument einen Fork ansprach, war Lunny selbst. [Ein Reviewer schlug vor](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612), stattdessen den anderen Ownern zu erlauben, den Status des betreffenden Owners zu widerrufen. [Die an jenem Tag gemergte Version](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) enthielt diese Änderung bereits. Als Gitea einen Monat später [seine eigene Abspaltung von Gogs erklärte](https://blog.gitea.com/welcome-to-gitea/), lauteten die aufgeworfenen Fragen, wer in das Repository schreiben darf und wer darüber entscheidet, welche Beiträge akzeptiert werden.

Es war [PR #631](https://github.com/go-gitea/gitea/pull/631), der am 10. Januar 2017 gemergt wurde, welcher [die Formulierung änderte](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) von der Übergabe der Macht hin zum Verzicht auf das Eigentum. Das war genau die Formulierung, die die Unterzeichner des Briefes im Jahr 2022 vorfanden. Liest man den Satz jedoch zu Ende, sind die Empfänger immer noch die neu gewählten Owner. Die Klausel nennt weder die Domains noch die Marke und benennt keine Non-Profit-Organisation, die diese erhalten soll.

Open-Source-Projekte haben schon früher Non-Profit-Organisationen mit der Verwaltung ihrer Marken und Domains betraut. Im Jahr 2021 [übertrug Mozilla die Marken und Infrastruktur-Assets von Rust an die neu gegründete Rust Foundation](https://rustfoundation.org/media/hello-world/).

Der Vorschlag, eine gemeinnützige Organisation zu gründen, erschien mir daher vollkommen gewöhnlich.

Was mich stutzig machte, war die Wortwahl. Im [offenen Brief](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) sollten die Domains und die Marke übertragen werden („transferred“). In einem [Textentwurf, der für den Brief werben sollte](https://codeberg.org/forgejo/gitea-open-letter/issues/5), hieß es auf einmal, man solle sie zurückgeben („given back“).

**Der Community etwas zu geben und ihr etwas zurückzugeben sind zwei verschiedene Dinge.**

Das eine ist ein Vorschlag darüber, wer diese Assets von nun an halten sollte. Das andere hinterlässt den Eindruck, dass die Community sie einst besaß und sie ihr jemand weggenommen hat.

Ich bin die [Launch-Ankündigung von Gitea](https://blog.gitea.com/welcome-to-gitea/), die [Wahlnachweise](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) und die [Contribution Guidelines](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) durchgegangen. Ich habe immer noch keinen Beleg dafür gefunden, dass die Community jemals im Besitz dieser Domains und der Marke war oder Lunny gebeten hat, diese in ihrem Namen zu halten.

#### Hat Gitea nun geantwortet oder nicht?

Am 30. Oktober [schrieben Lunny und techknowlogick auf dem offiziellen Blog von Gitea](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), dass der Transfer stattgefunden habe und die Projektinhaber weiterhin über die Finanzierung und die Projektausrichtung abstimmen würden. Ihr Post ging auf die Bedenken der Community ein. Er erwähnte weder den Brief, noch Vermittler oder eine Entscheidung der Anteilseigner zu den 3 Forderungen.

Die Schilderung der Vermittler stammt aus dem [Update der Brief-Organisatoren vom 30. Oktober](https://gitea-open-letter.coding.social/updates/). **Sie sagten**, es hätten Diskussionen stattgefunden und die Anteilseigner seien mit den Forderungen nicht einverstanden gewesen. Ich konnte keine Stellungnahme von Gitea finden, die diesen Bericht über die Gespräche bestätigt.

In der [Schlusserklärung](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) räumten die Organisatoren selbst ein, dass Gespräche stattgefunden hätten. Dennoch wurde aus „the shareholders of Gitea Ltd do not agree to the demands“ (die Anteilseigner von Gitea Ltd stimmen den Forderungen nicht zu) das „Gitea Ltd decided to ignore the demands“ (Gitea Ltd hat beschlossen, die Forderungen zu ignorieren). Dass die Anteilseigner die Forderungen ablehnen, ist das eine. Sie zu ignorieren, ist etwas ganz anderes.

Hat der Post alle 3 Forderungen Punkt für Punkt beantwortet? Nein. Aber Gitea hat öffentlich dargelegt, wer die Domains und die Marke hielt und wer die Richtung des Projekts bestimmen würde. Die Organisatoren haben sogar in ihrem Schlussstatement auf diesen Post verlinkt. **Ihre eigenen Log-Einträge belegen Unstimmigkeiten. Ihr Schlussstatement zitiert eine öffentliche Antwort. Welche Beweise hatten sie dafür, dass das Unternehmen „decided to ignore the demands“ (beschloss, die Forderungen zu ignorieren)?**

Folgt man dem Link im Schlusssatz, landet man auf dem offiziellen Blog von Gitea. Um den Brief jedoch im Namen der Gitea-Community zu unterzeichnen, musste man das eigene Repository von Gitea verlassen und auf einer anderen Plattform eine Organisation namens SocialCoding finden.

## Teil II — Wer spricht für die Gitea-Community?

### Warum sammelt man auf Codeberg Unterschriften, wenn man für die Gitea-Community spricht?

Wenn man seinen Namen unter den Brief setzen wollte, führten einen [die Anweisungen vom 27. Oktober](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) zu Codeberg. Man wurde gebeten, seinen Namen in einer Datei hinzuzufügen und einen Pull Request in `SocialCoding/gitea-open-letter` zu eröffnen. Die Liste wurde dort geführt, außerhalb von Giteas GitHub-Repository. **Man musste nicht nachweisen, dass man jemals zu Gitea beigetragen hatte.**

Wenn ich Gitea über sein GitHub-Repository und das offizielle Forum verfolgt hätte, wie hätte ich dann erfahren können, dass eine Gruppe namens SocialCoding auf einer anderen Plattform Unterschriften im Namen meiner Community sammelt?

Ein Detail in [der Entwurfs-Einladung](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) ist mir ins Auge gefallen. Der Verfasser arbeitete jeden Tag mit Gitea-Code, besaß aber kein GitHub-Konto. Behalten Sie das im Hinterkopf.

Das erklärt, warum jemand Schwierigkeiten haben könnte, einen Pull Request auf GitHub zu eröffnen. Aber die Organisatoren forderten Unterstützung aus der gesamten Gitea-Community. Wie hatten sie vor, Menschen zu erreichen, die dem Projekt nur auf GitHub folgten?

Die Organisatoren haben tatsächlich versucht, Gitea-Mitwirkende zu erreichen. In [Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) wurde dazu aufgerufen, vor der öffentlichen Bekanntgabe Kontakt zu Personen aufzunehmen, die in den letzten drei Monaten Commits beigesteuert hatten; dabei wurden jene ausgeschlossen, von denen der Autor glaubte, dass sie mit dem Unternehmen verbunden seien. Der Autor schlug zudem vor, ehemalige Teilnehmer der Wahlen zu kontaktieren. Am nächsten Tag wurde in [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) die Unterstützung gebeten, die Nachricht zu verbreiten und die Posts der jeweils anderen zu pushen.

Der Outreach-Plan wurde im Oktober 2022 verfasst und bezog sich auf Personen, die bei der „Wahl im letzten Jahr“ abgestimmt hatten. Diese Wahl fand im [Dezember 2021](https://github.com/go-gitea/gitea/issues/17872) statt und bestimmte die Owner für 2022. Der Link im Plan führt jedoch zur [Wahl im Dezember 2020](https://github.com/go-gitea/gitea/issues/13801). Die Angabe „2021“ im Titel bezieht sich auf die Amtszeit.

Wie viele Leute haben geantwortet? Am Nachmittag des 28. Oktober [berichtete ein Organisator](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168), nur eine einzige Antwort erhalten zu haben, und sagte, dass eine weitere Ladung E-Mails verschickt werden würde. [Jemand anderes hatte angeboten, bei der Kontaktaufnahme mit den Contributoren zu helfen](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). Das war der Fortschrittsbericht einer einzelnen Person, und er verrät uns wenig über die Gesamtreaktion.

Die Unterschriftenliste bietet uns einen nützlichen Vergleichspunkt. Als die Organisatoren am Abend des 27. Oktober [„DRAFT“ hinzufügten](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea), [standen bereits sechs Namen dort](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). Bis sie am nächsten Tag [diese Überschrift entfernten](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6), [waren es neun](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). Die drei Forderungen des Briefes blieben über den gesamten Zeitraum unverändert.

Die Organisatoren standen es frei, einen Veranstaltungsort zu wählen und zu entscheiden, wen sie zuerst einladen. Aber wie viele Menschen haben die Einladung nie gesehen? Die Liste verrät uns, wer sich zum Unterschreiben entschieden hat. Sie kann uns nicht sagen, wie viele Contributor von dem Brief gehört haben, wie viele abgelehnt haben oder wie der Rest sich gefühlt hat.

### Wie viele der damaligen Wähler haben den Brief unterschrieben?

Der Brief beginnt mit dem Verweis auf die Community, die im Vorjahr die Owner von Gitea gewählt hat. Die Abstimmungsergebnisse sind nach wie vor öffentlich.

Wer durfte bei der Wahl, auf die sich der Brief bezieht, eigentlich wählen? Der [zum damaligen Zeitpunkt gültige Contributor Guide](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) besagte, dass alle Contributor wählen dürften. Aber im ersten Absatz der [Wahlbekanntmachung vom Dezember 2021](https://github.com/go-gitea/gitea/issues/17872) hieß es, dass nur Maintainer wählen oder für die Wahl kandidieren dürften.

Bei [der Wahl im Dezember 2021](https://github.com/go-gitea/gitea/issues/17872) gaben die Wähler ihre Stimmen in GitHub-Kommentaren ab. Ich habe 25 Stimmzettel gezählt, bevor [die Ergebnisse veröffentlicht wurden](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847). Ein Account listete am [1. Dezember](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) und am [29. Dezember](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208) dieselben drei Kandidaten auf.

<details>
<summary>Warum stammen 25 Abstimmungskommentare von nur 24 Konten?</summary>

Ich habe die Stimmen zusammengezählt. Zählt man alle 25 Kommentare, kommen lunny und zeripath jeweils auf 23 Stimmen und techknowlogick auf 22 – exakt die Gesamtzahlen, die Gitea bekannt gegeben hat. Zählt man jedes Konto nur einmal, ergeben sich 22, 22 und 21. Der vierte Platz hatte drei Stimmen, sodass in beiden Fällen dieselben drei Personen gewonnen haben. **Das lässt auf 24 unterschiedliche Abstimmungs-Accounts schließen.**

Der Abgleich dieser Accounts mit [der Maintainer-Liste zum damaligen Zeitpunkt](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) führte in eine Falle. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) steht nicht darauf. Öffnet man [den PR, in dem er sich selbst hinzugefügt hat](https://github.com/go-gitea/gitea/pull/1229/files), findet man ihn unter geek1011. Eine weitere Stimme kam von [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). Dieser Name [tauchte im April 2023 in der Liste auf](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), und doch begrüßte ihn jemand mit [„Welcome back!“](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860). Allein aus dieser Liste lässt sich sein Status am Wahltag nicht zweifelsfrei feststellen. Dieselbe Vorsicht gilt für den Brief. Ein Name, den ich nicht zuordnen kann, könnte zu jemandem gehören, der bereits eine Historie im Projekt hat.

</details>

**Von den 24 Accounts, die öffentlich ihre Stimme abgegeben haben, konnte ich nur einen einzigen den Unterschriften zuordnen, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted stimmte für lunny, techknowlogick und zeripath – die drei Personen, an die sich der Brief später richten sollte.

Zehn Monate später, als der Brief kursierte, führte [die Liste der Maintainer](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) 52 Personen auf. Ich konnte zwei davon den Unterschriften zuordnen, [Gusted](https://github.com/go-gitea/gitea/pull/17581) und [noerw](https://github.com/go-gitea/gitea/pull/13997), was 3,85 % des Teams entspricht. Ich konnte im Election-Thread keine Stimme von noerw finden.

Was ist mit einem weiteren Unterzeichner, qwerty287? Gitea hat [34 ihrer PRs](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) in einem Jahr gemergt. Aber [dem Maintainer-Team beizutreten](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) bedeutete, sich zu bewerben oder eingeladen zu werden und Code-Reviews zu übernehmen. Keine Anzahl an gemergten Patches macht einen automatisch zu einem Teil dieses Teams. Ich konnte qwerty287 nicht auf der Liste finden.

Selbst wenn jeder Contributor abgestimmt hätte, hätte die Wahl lediglich darüber entschieden, wer Gitea im darauffolgenden Jahr leitet. Zehn Monate später forderte der Brief, dass die Domains und Marken an eine Non-Profit-Organisation übertragen werden sollten. Man könnte jede einzelne Stimme dieser Wahl zählen und wüsste immer noch nicht, wie viele Contributor diese Forderung tatsächlich unterstützen.

Die Organisatoren haben es in ihrem [Entwurf der Einladung](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) recht treffend formuliert. Eine Gruppe von Gitea-Entwicklern und -Nutzern hatte einen Brief verfasst. Das passt zu den vorliegenden Belegen. **„A group of Gitea developers and users wrote this letter“ („Eine Gruppe von Gitea-Entwicklern und -Nutzern hat diesen Brief geschrieben“) und „we write in the name of the Gitea Community“ („wir schreiben im Namen der Gitea-Community“) sind zwei verschiedene Behauptungen. Die erste sagt uns, wer ihn geschrieben hat. Die zweite fordert eine Erklärung darüber, wer sie dazu autorisiert hat, für die Community zu sprechen.**

### Wer an 16,34 % der Commits beteiligt war, spricht für alle Mitwirkenden?

Das [Archiv vom 29. Oktober](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) weist 44 Namen auf. Die [finale Liste](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) umfasst 49. [Gitea meldete](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) zu diesem Zeitpunkt mehr als 1.000 Mitwirkende. Selbst wenn jede Unterschrift von einem anderen Mitwirkenden stammte, wären das **weniger als 4,9 %** von ihnen.

Hier liegt ein berechtigter Einwand vor. Was, wenn nur eine Handvoll Maintainer unterschrieben hat, aber die Personen im Brief die meiste Arbeit geleistet haben?

Eine bloße Zählung übersieht etwas Wesentliches. Einige dieser Namen gehörten zu Menschen, die Woche für Woche Code für Gitea geschrieben haben. Ich würde gerne hören, was sie über die Zukunft des Projekts denken.

In der gesamten Gruppe stimmen zwölf Einträge mit den Autoren- oder Co-Autoren-Credits in [Giteas Geschichte vor dem Brief](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353) überein. Diese Historie allein kann uns nicht sagen, wer sonst noch bei der Übersetzung, dem Testen oder der Diskussion geholfen hat. Diese Namen tauchen in 369 von 9.698 Non-Merge-Commits seit dem Split von Gogs auf, also 3,80 %. Verengt man das Zeitfenster auf das Jahr vor dem Brief, steigt der Anteil auf dem Main-Branch auf **302 von 1.848 Commits, oder 16,34 %**.

Wie weit war diese Arbeit unter den Unterzeichnern verteilt?

| Im Jahr vor dem Brief | Commits | Anteil an allen 1.848 Commits |
| --- | ---: | ---: |
| Mindestens ein übereinstimmender Unterzeichner | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Mindestens einer von Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) oder [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Andere Unterzeichner, ohne diese drei | 30 | 1.62% |

Gusted wurde als Autor bei 198 Commits und als Co-Autor bei weiteren 27 Commits aufgeführt. Zählt man jeden gemeinsamen Commit nur einmal, waren **neun von zehn der 302 den Unterzeichnern zugeschriebenen Commits an mindestens einer dieser drei Personen beteiligt.**

<details>
<summary>Wie viel trugen die ersten neun Unterzeichner bei? Was ergibt die Zählung der angenommenen PRs?</summary>

Erinnert ihr euch an die neun Namen, die bereits auf dem Brief standen, als die Überschrift „DRAFT“ verschwand? Allein diese neun Namen machten 255 der 1.848 Commits des Vorjahres aus, also 13,80 %. Als die Liste von neun auf 49 Namen anwuchs, stieg die Anzahl der Commits, die ich zuordnen konnte, von 255 auf 302.

Die 40 späteren Einträge entsprachen 54 Commits. Warum stieg die Gesamtzahl nur um 47? Sieben Commits hatten jeweils jemanden aus jeder Gruppe als Autor. Nehmen wir [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). Der Autor, Gusted, stand an achter Stelle im Brief. Ein Co-Autor, Felipe Sologuren, war der fünfzehnte. Beide haben beigetragen. Die Commit-Zahlen werden nur einmal gezählt.

Pull Requests erzählen eine ganz ähnliche Geschichte. In diesem Jahr verzeichnete GitHub [2.112 gemergte PRs](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) über die Branches von Gitea hinweg. [Gusted eröffnete 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 eröffnete 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) und [noerw eröffnete 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). Zusammen sind das 304, oder 14,4 %. Ein Backport kann seinen eigenen PR haben, daher zählen diese Zahlen etwas anderes als Commits auf dem Main-Branch.

</details>

Wenn ich wissen wollte, ob Gusted sich im Gitea-Codebase auskannte, wären diese 225 Commits ein ziemlich überzeugender Beweis. Aber wie viele Leute wollten eigentlich, dass das Unternehmen seinen Namen ändert? **Gusteds Unterschrift verrät mir, wo eine einzelne Person stand. Ich könnte alle 225 Commits lesen und würde immer noch nichts darüber erfahren, wo eine zweite Person zu dieser Frage stand.**

Wenn ich also „In the name of the Gitea Community,“ (Im Namen der Gitea-Community,) lese, bleibt mir eine Frage offen. Wie berechtigt es die Unterzeichner, an nur 16.34% der Commits beteiligt gewesen zu sein, für alle Mitwirkenden zu sprechen? Einige der Personen, die nicht unterzeichnet haben, hätten womöglich zugestimmt. Andere hätten vielleicht widersprochen. Um das herauszufinden, müssten wir sie fragen.

Nachdem ich die Commits gezählt hatte, kehrte ich an den Anfang der Liste zurück. Erinnert ihr euch an den Blogger, der behauptete, Gitea hätte Geld übrig?

[Die allererste Unterschrift](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) stammte von Loïc Dachary. Er hatte auch [den ersten Entwurf](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) verfasst. Dann stieß ich auf einen älteren Post in seinem Blog mit dem Titel [„Why I deleted my GitHub account“](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### Wie konnte er weiterhin zu Gitea beitragen, nachdem er sein GitHub-Konto gelöscht hatte?

Dieser Post war von 2018. Vielleicht hatte er ein anderes Konto eröffnet? Ich fand [eine Antwort, die er am 14. Juni 2022 an Lunny schrieb](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). Er sagte, er habe die jüngsten Entwicklungen eventuell verpasst, weil er kein GitHub-Konto besitze.

Das kam mir bekannt vor. Der Entwurf der Einladung auf Codeberg führt seinen Autor nun als Ghost auf, sodass eine ähnliche Formulierung den Verfasser nicht mehr identifizieren kann.

Nehmen wir Dacharys eigenes Codeberg-Profil. Der [Snapshot vom März 2023](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) und der [Snapshot vom 23. August 2024](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) zeigen beide Loïc Dachary und ein Beitrittsdatum vom 15. April 2021. Als ich [denselben Benutzernamen](https://codeberg.org/api/v1/users/dachary) im Dezember 2026 überprüfte, war das Erstellungsdatum des Kontos der 4. Oktober 2026.

Sein [Vorschlag vom Januar 2024 zur Änderung seiner Teammitgliedschaften](https://codeberg.org/forgejo/governance/pulls/66) führt nun Ghost als Autor auf. [Der Git-Commit](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) trägt immer noch den Namen von Loïc Dachary. Allein die heutigen Benutzernamen können mir nicht verraten, wer die Einladung geschrieben hat oder wer diesen Codeberg-Handle jetzt nutzt.

Wie also hat er Code in Gitea bekommen? Ich habe [Dacharys Namen in der eigenen Git-Historie von Gitea](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d) gefunden.

Weniger als drei Wochen nach seiner Antwort an Lunny mergte Gitea einen Commit, der Tests für die Repository-Migration hinzufügt. In der letzten Zeile der Nachricht fand ich `Co-authored-by: Loïc Dachary`.

Ich bin die Gitea-Historie vor dem Brief noch einmal durchgegangen. **Zwölf Commits** führten ihn als Co-Autor auf.

<details>
<summary>Welche Pull Requests entsprechen Dacharys zwölf Co-Author-Credits?</summary>

Diese Gitea-Commits im Main-Branch führen Dachary bis zum 26. Oktober 2022 unter `Co-authored-by` auf. Gruppiert man sie nach dem Account, der den jeweiligen Pull Request eröffnet hat, wird deutlich, wie die Arbeit auf GitHub landete.

- Fünf von realaravinth eröffnet: [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Sieben von singuliere eröffnet: [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

Bei #18124 steht Dacharys Name im Sign-off, aber nicht in der Liste der Co-Autoren. Dieser Commit zählt deshalb nicht zu den zwölf. An einem Pull Request können mehrere Leute mitarbeiten. Wer dafür wie viel Geld bekommen hat, verrät die Zahl nicht.

</details>

Die Antwort stand direkt in [#20121](https://github.com/go-gitea/gitea/pull/20121), dem Pull Request hinter diesem Commit im Juli. Das Konto, das ihn eröffnet hatte, war realaravinth. Der erste Satz nennt Dachary von ForgeFriends als Urheber, und der nächste verlinkt auf die ursprüngliche Änderung. Er verweist auf die [eigene GitLab-Instanz von ForgeFriends](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), Merge Request 52.

Ich bin ein paar Monate zurückgegangen. In [#18124](https://github.com/go-gitea/gitea/pull/18124) sagt realaravinth explizit, dass er den Patch im Namen von Dachary einreicht. Im [merged commit](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22) erscheint Dacharys Name unter `Signed-off-by`. Eine bloße Zählung der Co-Author-Credits würde diesen Fall übersehen.

Jemand anderes hatte also Pull Requests für ihn geöffnet. Ich suchte nach realaravinth und landete wieder bei [der Liste der Unterschriften](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **Der erste Name war Loïc Dachary, der den Patch geschrieben hatte. Der zweite war Aravinth Manivannan, der ihn eingereicht hatte.**

#### Was war ForgeFriends?

ForgeFriends zielte darauf ab, Entwicklern auf verschiedenen Plattformen die Zusammenarbeit am selben Code, an Issues und an Patches zu ermöglichen. Im [Gitea-Forum](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406) erklärte Dachary, wie ihn dies dazu veranlasste, am Migrationsformat und am Project Mirroring von Gitea zu arbeiten.

Hat ForgeFriends Gitea zum Hosten seines Codes genutzt? Ich habe den Patch gerade zurück zu GitLab verfolgt. Eine [Webinar-Ankündigung vom Januar](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) erklärte, dass ForgeFriends Gitea als Softwarebibliothek verwendete. Der Autor, Arnold Schrijver, war der vierte Unterzeichner des Briefes. Er erstellte zudem [den initialen Commit für das Repository des Briefes](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

Ich habe mir [die Liste der Unterzeichner](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) noch einmal angesehen. Mehrere der ersten acht Namen kamen mir bekannt vor.

- Zuerst Loïc Dachary. Er hat Code für ForgeFriends geschrieben und dessen [Entwicklungspläne](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852) entworfen.
- Zweitens: Aravinth Manivannan. Er [reichte im Namen von Dachary Patches für Gitea ein](https://github.com/go-gitea/gitea/pull/18446).
- Viertens, Arnold Schrijver. Er [half dabei, dieses Webinar zu organisieren](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Fünftens, Anthony Wang. Die Links in den ForgeFriends-Berichten für [März](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) und [Juni](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) führten mich zu [einem Gitea-Commit für Federation](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666), der denselben Namen trägt. Da ich die beiden Accounts nicht direkt miteinander verknüpfen konnte, habe ich ihn bei der Zählung außen vor gelassen.
- Achtens, Gusted. Er [evaluierte eine Library für Federation](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) und tauchte in der [Diskussion über einen neuen Grant-Antrag im Juli](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) auf.

All das geschah, bevor Gitea die Gründung des Unternehmens ankündigte. Vier der ersten acht Unterzeichner waren bereits an der Entwicklung, an Events oder an Finanzierungsgesprächen von ForgeFriends beteiligt.

**Ich dachte, ich überprüfe gerade die Unterschriften unter einem Brief der Gitea-Community. Wie bin ich dann bloß dazu gekommen, etwas zu lesen, das wie ein Monatsbericht von ForgeFriends klingt?**

Was die Beziehung schließlich klärte, war [Dacharys Entwicklungsstrategie, die am 28. August veröffentlicht wurde](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). Er dankte realaravinth und singuliere dafür, dass sie Patches für ihn eingereicht hatten. Und er beschrieb ForgeFriends präziser als **einen langjährigen Fork von Gitea**.

Der [Wartungsleitfaden](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) zeigt, was das bedeutete. Jedes Mal, wenn ForgeFriends neuen Gitea-Code einspielte, mussten die eigenen Änderungen erneut angewendet werden. Laut dem [Bericht vom 21. Oktober](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/) geschah dies jede Woche. Akzeptiert man einen Patch upstream, hat man eine Woche später einen Patch weniger zu warten.

Kommt Ihnen das bekannt vor? In seinen Anfangstagen hat Forgejo ebenfalls [jede Woche den Entwicklungszweig von Gitea nachgezogen](https://gitea-open-letter.coding.social/updates/).

Dachary hatte gehofft, die meisten Änderungen im Laufe der Zeit in Gitea zu mergen. Es erwies sich jedoch als schwierig, architektonische Änderungen upstream akzeptiert zu bekommen. Er passte seine Pläne an und verlagerte die Arbeit am F3-Datenaustauschformat in ein separates Paket, um die Anzahl der Änderungen zu reduzieren, die Gitea akzeptieren müsste.

Seine Einschätzung ging noch weiter. Seiner Ansicht nach waren selbst kleine Schritte in Richtung einer architektonischen Änderung unerreichbar, es sei denn, ein Owner oder jemand mit Merge-Rechten schrieb den Code selbst. Dabei hatte Gitea den allerersten von ihm angeführten Schritt bereits im März gemergt. [Importierte Issues konnten nun ihre ursprünglichen IDs behalten](https://github.com/go-gitea/gitea/pull/18446). Der [eigene Bericht von ForgeFriends](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) besagte, dass sieben Wochen Diskussion für eine Änderung, die eine Datenbanktabelle hinzufügte, durchaus normal seien. Das Beibehalten einer ID war noch weit von einer vollständigen Zwei-Wege-Synchronisation entfernt. Wo stockten die nächsten Schritte?

#### Was ist mit dieser Tabelle passiert?

Ich habe nach der Tabelle mit dem Namen `ForeignReference` gesucht. Der nächste Ort, an dem sie auftauchte, war eine Diskussion über ein Datenbank-Upgrade.

Am [6. September 2022](https://github.com/go-gitea/gitea/issues/21086) meldete ein Nutzer, dass sein MySQL-Cluster verlangte, dass jede Tabelle einen Primary Key besitzt. Ein Upgrade auf Gitea war auf Tabellen ohne einen solchen gestoßen. Am [26. Oktober](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515) meldete sich derselbe Nutzer zurück, um zu sagen, dass er immer noch nicht upgraden konnte.

Am nächsten Tag [benannte Lunny die Tabelle](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). Es war diejenige, die im März hinzugefügt worden war, um die Issue-Nummern auf der ursprünglichen Seite zu verfolgen. Drei Minuten später [fragte wxiaoguang](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430), wozu die Tabelle gut sei. Wenn noch nichts von ihr abhänge und niemand so recht wisse, wie man sie zu nutzen habe, könne man sie dann nicht einfach löschen und erst dann wieder einführen, wenn man sie tatsächlich brauche?

Etwa acht und eine halbe Stunden später schrieb Dachary [den ersten Entwurf des offenen Briefes](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Ich weiß nicht, ob er diesen Kommentar gesehen hatte. Was ich jedoch aus den darauffolgenden Wochen der Diskussion lernte, war, an welchen Stellen das Design auf Probleme stieß.

[wxiaoguang gab ein Beispiel](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). Seite A sendet ein Issue an Seite B, welche dieses an Seite C weiterleitet. Jede Seite vergibt ihre eigenen Nummern. Nun fährt B herunter. Wenn C nur die von B zugewiesene Nummer hat, wie findet es dann das ursprüngliche Issue auf A?

Einer seiner späteren Kommentare hielt einer Überprüfung des Codes nicht stand. Er behauptete, Gitea [schreibe in die Tabelle, lese sie aber nie wieder aus](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). Zum damaligen Zeitpunkt [führte das Laden der Details eines Issues](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) eine [Abfrage dieser Tabelle aus](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Das Nachschlagen von B’s Nummer würde C immer noch nicht verraten, wie die Synchronisierung mit A fortgesetzt werden kann.

Wer wollte die Tabelle behalten?

Am 17. November [erklärte Lunny](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965), dass künftige Arbeiten an der Federation dies erfordern würden. Am 4. Dezember [postete zeripath einen Patch](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971), um den fehlenden Primary Key hinzuzufügen. Noch am 23. Dezember [schlug Lunny vor](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721), den Fix zuerst zu mergen und die Diskussion über das Löschen der Tabelle in einem separaten PR zu führen.

Dann [schlug ein weiterer Test beim Neuaufbau der Tabelle fehl](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [ließ ihn an jenem Tag fallen](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo übernahm [exakt denselben Commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Werfen Sie noch einmal einen Blick auf diese beiden Namen, Lunny und zeripath.

**Der offene Brief richtete sich an [drei Gitea-Owner](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Einer von ihnen erklärte, warum die Tabelle immer noch benötigt wurde. Ein anderer hatte bereits einen Fix geschrieben.**

### Was bedeutete die neue Firma von Gitea für ForgeFriends?

Ich war auf der Suche nach einer Erklärung für diese 12 Commits. Als ich zu Dacharys Strategie-Post vom August zurückkehrte, fand ich ihn dabei, wie er über die Gitea-Firma diskutierte, noch bevor diese öffentlich angekündigt worden war.

Dachary sagte, er sei ursprünglich davon ausgegangen, dass Gitea von Freiwilligen ohne unternehmerische Unterstützung betrieben werde. Er schrieb zudem, dass ein Project Owner ihm privat mitgeteilt habe, dass Leute Gelder einsammelten, um ein Service-Unternehmen auf Basis von Gitea zu gründen. **Bis August hatte er bereits von Plänen für ein Unternehmen gehört.** Er sagte nicht, dass er wisse, dass die Domains und die Marke damit einhergehen würden.

Einen Monat zuvor hatte er im Gitea-Forum ein [separates Projekt namens Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541) vorgestellt. Er lud die drei Project Owner ein, über einen Beitritt von Gitea nachzudenken, und skizzierte einen Plan, 25% der Einnahmen für Abhängigkeiten, einschließlich Gitea, bereitzustellen. Hostea bot Hosting und Services an. ForgeFriends arbeitete an der Kollaboration über verschiedene Plattformen hinweg.

Dieser Hintergrund hat meine Sicht auf den Brief verändert. Wenn die eigene Arbeit davon abhängt, jede Woche mit Gitea Schritt zu halten, ist die Frage, wer entscheidet, welche Änderungen upstream akzeptiert werden, von enormer Bedeutung. Aber Dachary war bereits vor der Ankündigung auf diese Schwierigkeiten gestoßen. Das Timing macht es schwierig, alles allein auf die Kommerzialisierung zu schieben.

#### Wer hat Dachary bezahlt?

Das brachte mich zurück zu der Frage, die ich über seinem Blogpost vom 31. Oktober offen gelassen hatte. Dachary sagte, er sei von Anfang an für seine Arbeit an Gitea bezahlt worden. In Anbetracht dessen, woher diese Patches stammten, fragte ich mich, was ich in den Finanzierungsunterlagen von ForgeFriends finden würde.

Seine [Finanzierungsoffenlegung vom 9. Januar 2022](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) legt seine Pläne für das Jahr dar. Er wollte Vollzeit an ForgeFriends arbeiten. Sein Arbeitgeber, Easter Eggs, konnte etwa sechs Monate seines Gehalts abdecken. Er plante, [die anderen sechs Monate selbst zu bezahlen](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). Der [Bericht vom Februar](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) des Projekts beschrieb dies als indirekte Finanzierung.

Woher hatte sein Arbeitgeber das Geld? Dachary verwies auf Frankreichs Steuergutschrift für Forschung (CIR) und einen NLnet-Grant für [das effiziente Speichern unseres Software-Erbes](https://nlnet.nl/project/SWH-Retrieval/). Ein Teil der Arbeit an Datenaustauschformaten überschnitt sich mit ForgeFriends. Dieser Grant war separat von den 50.000 €, die er in seinem Blogpost im Oktober erwähnte.

Also ja, er hat zu Gitea beigetragen. Seine Finanzierungspläne verraten uns nicht, wer für welchen Patch bezahlt hat. **Selbst wenn sein Arbeitgeber bereit war, ihn für diese Arbeit zu bezahlen, was sagt uns das schon über die Fähigkeit von Gitea aus, Maintainer auf der Gehaltsliste zu halten?**

## Teil III — Wie aus einem offenen Brief ein neues Projekt wurde

### Warum änderte sich die Seite weiter, nachdem die ersten Unterschriften darunterstanden?

Der Blick auf den ersten Namen in der Liste führte mich zurück zum eigentlichen Brief. Wir wissen, wer unterschrieben hat. Doch wie viel von dem, was wir heute auf der Seite sehen, war zum damaligen Zeitpunkt bereits vorhanden?

Normalerweise schreibt man einen offenen Brief fertig, bevor man die Leute bittet, ihren Namen darunter zu setzen. Als die meisten Unterschriften bereits vorlagen, waren die prominentesten Passagen auf dieser Seite noch nicht einmal geschrieben worden.

Ich würde mit dem [Snapshot vom 29. Oktober](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/) beginnen. [Die heutige Seite](https://gitea-open-letter.coding.social/) beginnt mit einer Ankündigung, dass Forgejo live ist.

Ich bin zu [der letzten Version des Briefes zurückgekehrt, bevor die Organisatoren ihre Entscheidung zum Fork hinzufügten](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). Sie hatte bereits **47 Unterschriften**. Darin wurden die Eigentümer von Gitea aufgefordert, eine gemeindeeigene Non-Profit-Organisation zu gründen, die Marke sowie die Domains dorthin zu übertragen und das Unternehmen umzubenennen. An keiner Stelle wurde jemand dazu aufgefordert, einen Fork zu unterstützen.

[Am 30. Oktober verfassten die Organisatoren eine separate Abschlusserklärung](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). Der Brief sei gescheitert, sagten sie, und die einzige verbleibende Option sei ein Fork unter einem neuen Namen. Am nächsten Tag [setzten sie diese Erklärung über den Brief](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). Am 16. November [kündigten sie den Namen Forgejo an](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) und [hielten Codebergs Zustimmung zur Hostung des Projekts fest](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). Am 15. Dezember [setzten sie die Launch-Ankündigung über die Abschlusserklärung](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Selbst in [der finalen Version](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) bat die Einladung zum Unterzeichnen die Leute noch immer darum, „diesen offenen Brief“ zu unterstützen.

Forgejos [erster Monatsbericht](https://forgejo.org/2022-12-26-monthly-update/) nennt ein präzises Datum für die Ankündigung: den 15. Dezember 2022. Die Berichte zum [zweiten](https://forgejo.org/2024-10-monthly-update/) und [dritten](https://forgejo.org/2025-10-monthly-report/) Jubiläum datieren sie beide auf Oktober und verlinken auf den offenen Brief.

**Ich halte das für eine gerissene Art, ein offenes Schreiben zu präsentieren.**

Alle 3 Forderungen sind nach wie vor da, und die Unterschriften befinden sich genau dort, wo sie vorher waren. Aber wenn man die Seite heute öffnet, ist das Erste, was man sieht, die Ankündigung zum Start von Forgejo. Scrollt man weiter nach unten, stößt man auf die Entscheidung zum Fork. Erst dann gelangt man zum ursprünglichen Brief und jenen 49 Namen.

Wenn ich nicht durch die Git-Historie gegangen wäre, wie hätte ich dann wissen sollen, dass 47 dieser Namen bereits vorhanden waren, bevor irgendjemand die Entscheidung zum Fork traf?

Hier gleitet man leicht von einer Behauptung zur nächsten. „Diese Leute haben Gitea gebeten, die Domains und die Marke an eine Non-Profit-Organisation zu übertragen“ lässt sich nämlich mühelos in „Diese Leute haben unsere Entscheidung, Forgejo zu starten, unterstützt“ verwandeln.

Die Unterschriften stützen die erste Behauptung. Was stützt die zweite?

Wenn es das Ziel gewesen wäre, die Leser auf dem Laufenden zu halten, warum wurden die Updates dann nicht unter den Unterschriften platziert und mit den Namen der Organisatoren selbst versehen? Dann wüssten wir auf einen Blick, wer hinter was steht.

**„Du darfst heute nicht meine Unterschrift nehmen und morgen entscheiden, was sonst noch darüber steht.“**

### Wie wurde die „Übernahme“ zur ausgemachten Sache?

Am 15. Dezember [wurde Forgejo](https://forgejo.org/2022-12-15-hello-forgejo/) unter der Schirmherrschaft von Codeberg e.V. gestartet, der die Domains und Marken halten sollte. In der Ankündigung hieß es, der Brief sei „remained unanswered“ (unbeantwortet geblieben). Wenn die Organisatoren die Position der Anteilseigner kannten, wie ihr Bericht vom Oktober besagt, warum wurde das dann verschwiegen? Leser könnten leicht zu dem Schluss kommen, es habe Schweigen geherrscht. Ob jemand eine formelle Antwort auf den Brief gesendet hat, ist eine separate Frage.

Das [Schlusswort](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) geht noch weiter. Es besagt, Gitea habe bestätigt, dass das Unternehmen die „total control“ (totale Kontrolle) über das Projekt habe. Folgt man der Zitierung, landet man bei der Antwort von Gitea vom 30. Oktober. Der Transfer gab dem Unternehmen erhebliche Macht über die Marke. Im Post hieß es zudem, dass die Projektbesitzer weiterhin stimmberechtigt bleiben würden. Dies stützt nicht die Zuschreibung einer Behauptung der „total control“ (totalen Kontrolle) an Gitea.

Die Wortwahl verschob sich innerhalb weniger Stunden. Am 30. Oktober um 10:47 Uhr MEZ behandelten die [Arbeitsnotizen der Organisatoren](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) die Kontrolle durch Unternehmen und Venture-Funding als ein Szenario, auf das man sich vorbereiten müsse. Bis 17:02 Uhr MEZ hieß es in der Schlussfolgerung, die Kontrolle sei bestätigt worden. Das [Logbuch desselben Tages](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) besagt hingegen, dass die Aktionäre uneins waren. Das ist derselbe Austausch, den wir bereits zuvor gesehen haben. Jemandem zu widersprechen, ihn zu ignorieren und die Kontrolle über ein Projekt zu übernehmen, sind drei verschiedene Behauptungen. Der Post hat auch die Existenz von Venture-Funding nicht belegt.

Hier wird die Spur der Zitate interessant. [Codebergs Launch-Post](https://blog.codeberg.org/codeberg-launches-forgejo.html) räumte Giteas zweiten Post ein, verlinkte jedoch für die Übernahmebehauptung auf den offenen Brief. [Forgejos erster Monatsbericht](https://forgejo.org/2022-12-26-monthly-update/) besagte, dass Gitea Ltd die Übernahme bestätigt habe. Sein Link führt zurück zum Fazit der Organisatoren. [Ein Jahr später](https://forgejo.org/2023-11-monthly-update/) war die Übernahme einfach Teil des ersten Satzes. Die [Vergleichsseite](https://forgejo.org/compare-to-gitea/) geht noch weiter und schreibt Entscheidungen dem Streben nach Profit zu, ohne dort eine konkrete Entscheidung zu benennen. Folgt man den Links bis ganz zurück, landet man immer noch bei der umstrittenen Interpretation des Posts vom 30. Oktober.

Dann stieß ich in demselben Monatsbericht auf eine weitere Passage.

Laut Forgejos eigener Darstellung kontrolliert Codeberg letztlich Forgejo. Dennoch wird von Forgejo erwartet, dass es selbst darüber entscheidet, wie es regiert wird.

Moment mal.

Somit kann Codeberg die ultimative Kontrolle behalten, während Forgejo weiterhin selbstbestimmt bleibt.

Warum konnte Gitea Ltd die Domains und Markenrechte nicht halten, während die gewählten Owner von Gitea weiterhin über die Richtung des Projekts abstimmten?

Was Gitea in diesem vielzitierten Blogpost tatsächlich bestätigt hat, war, dass die Domains und die Marke auf das Unternehmen übertragen wurden.

**Wer hat also behauptet, dass das Unternehmen nun die totale Kontrolle über das Projekt habe?**

#### Fand bei Gitea in jenem Dezember noch eine Wahl statt?

Wenn das Unternehmen die volle Kontrolle übernommen hätte, was wäre dann aus der jährlichen Wahl geworden?

[Gitea veröffentlichte die Ergebnisse am 3. Februar 2023](https://blog.gitea.com/quarterly-23q1/). Die drei Personen, die den Brief erhielten, hatten die Umfrage im Dezember 2022 erneut angeführt. techknowlogick erhielt 16 Stimmen, Lunny 13 und zeripath 10. Auf [der neuen Liste](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491) erscheinen die ersten beiden jedoch unter den Unternehmensernennungen.

Die Erklärung findet sich in der unteren Hälfte der [ersten Auszählung](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Neben der Wahl von Personen beantworteten die Wähler zwei Fragen. Soll der neue Governance-Vorschlag angenommen werden? 18 dafür, einer dagegen, fünf Enthaltungen. Sollten infolgedessen gewählte Sitze frei werden, sollen die nächsten Kandidaten auf der Liste diese besetzen? 20 dafür, einer dagegen, drei Enthaltungen.

Die drei gewählten Owner machten Platz für ein sechsköpfiges Technical Oversight Committee. Die Community wählte drei Mitglieder, das Unternehmen ernannte drei. Lunny und techknowlogick wechselten auf die Plätze des Unternehmens. zeripath behielt einen Community-Sitz. Als Nächster an der Reihe war 6543 mit neun Stimmen. Bei dem letzten Sitz gab es ein Unentschieden zwischen zwei Kandidaten mit jeweils sechs Stimmen. [In der Stichwahl](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png) gewann jolheiser mit 12 zu 5 Stimmen bei einer Enthaltung.

Diesmal erfolgte die Wahl geheim. Gitea gab an, dass ein Beobachter der ersten Runde nachträglich Stimmen hinzugefügt habe. Wir können die Arithmetik in den Tabellen überprüfen, aber wir können die einzelnen Stimmzettel nicht so nachzählen, wie es im Vorjahr möglich war. Was noch wichtiger ist: **Diese 18 Stimmen haben den Governance-Vorschlag verabschiedet. In dieser Abrechnung gab es nichts, womit die Wähler dazu aufgefordert worden wären, die Übertragung der Domains und Markenrechte zu genehmigen.**

Betrachten wir nun die [Vergleichsseite von Forgejo](https://forgejo.org/compare-to-gitea/), auf der behauptet wird, das Unternehmen kontrolliere das Projekt durch den Besitz der Domains und der Marke. Das Unternehmen hat sich sicherlich drei garantierte Sitze gesichert. Aber die [Abstimmungsregel von Gitea für die Roadmap](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) verlieh den Community-Sitzen etwas mehr Gewicht. Nach dieser Regel hätten die drei Stimmen des Unternehmens einen Vorschlag nicht gegen den Widerstand aller drei Community-Mitglieder durchsetzen können. Das ist es, was die Regel impliziert. Ich konnte keine veröffentlichte Namensliste finden, die eine Roadmap-Abstimmung in einem solchen 3-zu-3-Verhältnis belegt. Wer die Marke hält und wer einen Roadmap-Vorschlag verabschieden kann, sind zwei verschiedene Fragen.

<details>
<summary>Wann gab es bei einer Gitea-Wahl zum ersten Mal Stimmengleichheit?</summary>

Laut [Giteas Bekanntgabe des Wahlergebnisses 2026](https://blog.gitea.com/toc-election-2026/) hatten zum ersten Mal zwei Kandidaten gleich viele Stimmen bekommen. Im [früheren Quartalsbericht](https://blog.gitea.com/quarterly-23q1/) ist allerdings schon von einer Stichwahl nach einem Gleichstand die Rede. Einen Unterschied gab es. Bei der früheren Wahl ging es zunächst um die Projektleitung. Erst durch die neue Satzung wurde daraus eine Wahl um die Sitze im Ausschuss. 2026 kandidierten die Bewerber von Anfang an für den Ausschuss.

Wieder einmal hatten zwei Kandidaten jeweils 6 Stimmen. Diesmal knackte ein Skript die Gleichheit. In [der Session, die delvh gepostet hat](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), stand TheFox in der Liste vor Christopher. TheFox gewann. Wie delvh anmerkte, wurde die Regel zur alphabetischen Sortierung erst nach der Auslosung hinzugefügt.

Ich habe die Auslosung mit demselben Seed wiederholt. Die Reihenfolge im Screenshot ergibt TheFox. Setzt man ChristopherHX an die erste Stelle, wie es [die nachfolgende schriftliche Regel](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198) erfordert, gewinnt ChristopherHX. [Ein zweiter Screenshot](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) zeigt, wie ChristopherHX das Ergebnis akzeptiert. Liest man die beiden Datensätze zusammen, erkennt man, warum das Befolgen der heute veröffentlichten Anweisungen zu einem anderen Gewinner führt.

</details>

### Wann haben sie mit der Planung des Forks begonnen?

Das Schlussstatement lieferte eine Abfolge von Ereignissen. Da Gitea den Forderungen nicht zugestimmt hatte, blieb als einzige Option nur noch ein Fork. Wann hatten die Organisatoren damit begonnen, darüber zu diskutieren?

In [einem der Planungs-Threads von Forgejo](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949) hatte jemand hilfsbereiterweise die Vorschläge nach Datum aufgelistet. Die Einleitung [des frühesten Entwurfs](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) besagt, dass Loïc Dachary den Großteil des Hard-Fork-Plans am **29. Oktober** verfasst habe, noch bevor Gitea seinen zweiten Blogpost veröffentlichte. Am nächsten Morgen gab [die Statusseite des offenen Briefes](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) immer noch an, dass die Organisatoren auf eine Antwort warteten.

Es ist nichts Ungewöhnliches, einen Notfallplan zu haben. Tatsächlich besagt [das Update vom 31. Oktober](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5), dass sie den Hard-Fork-Vorschlag vom 29. beiseitelegen würden. Was sie [Codeberg am 3. November zur Bereitstellung baten](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea), war ein Soft-Fork, der Gitea weiterhin tracken würde.

Was meine Aufmerksamkeit erregte, war [ein gemeinsames Planungsdokument](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download), das aus [dem Abend-Update vom 30. Oktober](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872) verlinkt war. Ich hatte mich gefragt, wie sehr die Bedürfnisse von ForgeFriends in der Entscheidung zum Fork berücksichtigt wurden. Jemand anderes hatte eine direktere Frage gestellt.

> Was ist Ihr Ziel mit dem Fork?

In [der um 23:03 Uhr MEZ gespeicherten Version](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095) beschreibt der Eintrag von „loic“, dass er sich ein aktives Projekt mit einer gesunden Governance wünscht, in dem er die Föderation vorantreiben könnte. Er hatte einen Gitea-Fork innerhalb von ForgeFriends für sich selbst und eine Handvoll anderer gepflegt, größtenteils weil er GitHub nicht nutzen konnte. Er schloss mit diesem Satz ab.

> „Mein Ziel war es schon immer, die Entwicklung upstream zu verlagern, und das kann ich mit dem Gitea-Fork tun.“

Ein paar Zeilen weiter führt [der Personalplan](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) auf, dass loic zwei volle und einen halben Tag pro Woche von ForgeFriends zum neuen Fork wechseln würde. Weiter unten sah der Entwurf vor, die Implementierung von Federation-Features für den 3. Dezember einzuplanen. Das war der Plan. Wann wäre denn tatsächlich jemand in der Lage, sie zu nutzen?

### Wohin gingen die Arbeit und die Gelder nach dem Fork?

Fangen wir mit dem Code an. Im Oktober berichtete ForgeFriends noch über seinen wöchentlichen Sync mit Gitea. Bis zum [16. November](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/) diskutierte das Team bereits einen Wechsel zu Forgejo. Der Bericht nannte zwei Gründe: Contributoren würden weniger Reibungsverluste bei Diensten wie GitHub, Crowdin und Discord haben, und Forgejo räumte der Föderation die Priorität ein, die ForgeFriends anstrebte.

[Der folgende Rückblick vom Juni](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) datiert den Wechsel auf Dezember 2022.

Am 7. Juni 2023 fragte jemand nach dem Fortschritt des französischen CHATONS-Forums. [Dachary antwortete](https://forum.chatons.org/t/federation-de-forges/1869/40), dass es noch nichts gäbe, was die Leute nutzen könnten. Er schätzte, dass der Aufbau von Forgejo etwa neun Monate an Arbeit gebunden habe. Seiner Ansicht nach war der Umweg es wert. Er rechnete damit, dass bei einem Verbleib bei Gitea viele andere Features Vorrang vor der Föderation gehabt hätten. Jetzt gäbe es ein Projekt, das dies priorisierte, und er glaubte, dass dies Jahre sparen würde.

Ich dachte schon, ich müsste den Code von Forgejo durchforsten, um Spuren von ForgeFriends zu finden. Dann las ich den [Bericht von Forgejo vom Mai 2024](https://forgejo.org/2024-05-monthly-update/). Zu diesem Zeitpunkt hostete Forgejo bereits die ForgeFriends-Website. Es wurden separate Organisationen für ForgeFriends und F3 eingerichtet und beiden Maschinen Instanzen zum Ausführen automatisierter Jobs zugewiesen. Am 14. Juni [mergte Forgejo den ersten F3-Driver](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Diesmal habe ich die Credits überprüft. Im Januar [schrieb Dachary](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78), dass er plane, sich auf F3 zu konzentrieren und bei der Implementierung des Forgejo-Treibers zu helfen. Als [der Treiber im Juni landete](https://codeberg.org/forgejo/forgejo/pulls/3590), [lautete das Git-Author-Feld](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) Earl Warren.

Wo stand Dacharys Name? In der zweiten Zeile [der Datei, die Issues verwaltet](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). Alle 43 Go-Dateien im [Driver-Verzeichnis](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) trugen Copyright-Vermerke für beide Männer. Diese Zeilen konnten mir nicht sagen, wie viel der jeweils andere geschrieben hatte. Sie zeigten jedoch, wie leicht es war, einen Namen zu übersehen, wenn man nur das Git-Author-Feld betrachtet.

<details>
<summary>Wie wanderte Code zwischen ForgeFriends und Forgejo hin und her?</summary>

Was ist mit dem ForgeFriends-Repository passiert? Bis Januar 2025 [hatte ForgeFriends eine API, um ein entferntes F3-Archiv lokal zu spiegeln](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). Am 18. März [hat Forgejo gof3 auf 3.10.6 aktualisiert](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). In [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258) sagte Earl Warren, er habe die Änderung von ForgeFriends übernommen, aber die Mirroring-API weggelassen. Er hielt es für zu riskant, diese mit zu übernehmen.

Der ursprüngliche Commit, auf den Warren verlinkt hat, ist unter dieser Adresse nicht mehr verfügbar. Aber schauen Sie sich die Abfolge der Ereignisse in einem überlebenden ForgeFriends-Branch an. Er enthält genau den Commit, den Forgejo gerade gemergt hatte, gefolgt einige Commits später von [der Mirroring-API auf der ForgeFriends-Seite](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac) und dann [einem Upgrade von 3.10.6 auf 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). Die Projekte teilten sich das Upgrade, trafen aber unterschiedliche Entscheidungen bezüglich des Feature-Rollouts.

Im Juni [aktualisierte Warren die Command-Line-Tools](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) und nannte ForgeFriends erneut als Quelle.

</details>

Im Januar 2026 arbeitete ein Entwickler namens limiting-factor [daran, Änderungen zurück an die ursprüngliche Forge zu spiegeln in ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). Am 18. August tauchte derselbe Name [bei dem Commit auf, der gof3 und den zugehörigen Code aus Forgejo entfernte](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). Die Erklärung war simpel: Der Code war noch nicht produktionsreif. Die Arbeit konnte in einem separaten Pull Request fortgesetzt werden, bis es einen Grund gab, ihn zu veröffentlichen.

Das brachte mich zurück zu Dacharys Einschätzung von Gitea. Selbst Forgejo, das der Föderation Priorität einräumte, hielt einen Teil dieser Arbeit vor dem Release zurück. **Welche Änderungen bei Gitea stockten, weil der Code mehr Arbeit erforderte, und welche stockten, weil es darauf ankam, wer ihn geschrieben hatte?**

#### Noch einmal 50.000 €

Auf [der Seite mit den Updates vom 2. Dezember zum offenen Brief](https://gitea-open-letter.coding.social/updates/) bin ich erneut auf die 50.000 € gestoßen. Derselbe Geldgeber, NLnet. Dasselbe Ziel, Föderation. Diesmal wurden die Leser auf die Feature-Branches von Forgejo verwiesen, um die Arbeit zu verfolgen.

Warten Sie mal kurz. War der Grant nicht bereits am 1. Oktober abgelaufen? Wie konnte er dann erst im Dezember begonnen haben?

Ich bin noch einmal zu Dacharys Grant-Bericht zurückgegangen. Der entscheidende Hinweis lag in einem Follow-up-Kommentar. Bevor der erste Grant abgelaufen war, hatte das Team bereits einen zweiten beantragt. Dem Link in seiner Antwort zu folgen, lieferte mir die neue Projektnummer, **2022-08-067**.

Bei der [Diskussion zum Antrag vom 28. Juli](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) ging es immer noch darum, Gitea um Federation zu erweitern. Dachary nannte Gusted, Dodecahedron, 6543 und sich selbst. Gusted sind uns bereits im Wahlthread und im Brief begegnet. In der [Bekanntmachung vom 24. Oktober](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) hieß es, das Projekt habe die Prüfung bestanden. Über die Höhe war noch nicht entschieden. Am nächsten Tag kündigte Gitea sein Unternehmen an, und Dachary [teilte die Nachricht über den erfolgreichen Antrag](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) im Forum. Zwei Tage später begann das offene Schreiben, Unterschriften zu sammeln.

Schauen Sie sich die Daten an. Am 16. November diskutierte ForgeFriends öffentlich über einen Wechsel zu Forgejo. Am 30. November unterzeichnete Dachary das [Memorandum of Understanding](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) für die Gruppe, die noch als Gitea bezeichnet wurde. [Am 1. Dezember berichtete er, das gegengezeichnete Dokument von NLnet erhalten zu haben](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). Am nächsten Tag verlinkte die Website des Briefes diese Arbeit mit Forgejo.

Ich habe die Projektnummer nachgeschlagen, um zu sehen, wie eine Anwendung im Namen von Gitea mit Forgejo verknüpft war. [Als Forgejo das Memorandum veröffentlichte](https://codeberg.org/forgejo/sustainability/pulls/50), verlinkte es sowohl die ursprüngliche Diskussion zur Anwendung als auch die NLnet-Projektseite. Das Memorandum forderte die Federation in Gitea. Zu den Deliverables könnten zusammengeführte Änderungen an Gitea, dessen Abhängigkeiten und Drittanbieter-Tools oder neue Go-Packages gehören. Als Unterzeichner der Gruppe war Dachary dafür verantwortlich, NLnet über Änderungen zu informieren.

Auch die eigene Website von NLnet hat sich geändert. [Im September 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) wurde dort noch Gitea genannt. [Bis Februar 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) wurde Forgejo aufgeführt. Die [alte Projektadresse](https://nlnet.nl/project/Federated-Gitea/) leitet nun auf [die Forgejo-Seite](https://nlnet.nl/project/Federated-Forgejo/) weiter. Ich konnte keine separate schriftliche Ergänzung finden, in der genau festgelegt ist, was die Parteien wann vereinbart haben. Allein die Namensänderung gibt mir keine Grundlage, eine Zweckentfremdung von Mitteln zu behaupten.

#### Was ist mit den restlichen 47.500 € passiert?

[NLnet stellt die Mittel bereit](https://nlnet.nl/entrust/faq/) und zahlt auf Anfrage, sobald vereinbarte Meilensteine erreicht sind. Laut [Forgejos Abschlussbericht](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) wurden 2.500 € für einen Teil der Arbeit an Moderations-Tools gezahlt. **Die restlichen 47.500 €, also 95 %, blieben unbeansprucht.** Dieses Geld ist ursprünglich gar nicht erst bei Forgejo angekommen. [In der abschließenden Erläuterung](https://codeberg.org/forgejo/sustainability/pulls/68) heißt es, NLnet stehe es frei, die Mittel für andere Projekte zu verwenden. Eine Aufschlüsselung, wohin das Geld als Nächstes geflossen ist, habe ich bisher nicht gefunden.

Wer hat die 2.500 € erhalten? Die Zusammenfassung nennt keinen Namen, verlinkt aber auf [den PR, der es Nutzern ermöglichte, andere Accounts zu blockieren](https://codeberg.org/forgejo/forgejo/pulls/540). Das führte mich zurück zu Gusted, dem achten Unterzeichner. Im Januar 2024 [schrieb Gusted](https://codeberg.org/forgejo/sustainability/pulls/34), dass der Großteil der Arbeit ehrenamtlich sei und NLnet die Moderationsfunktion bezahlt habe. [Dieselbe Änderung](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) bezifferte den Betrag: 2.500 €.

Bedeutet das Liegenlassen von 47.500 €, dass Forgejo mehr Geld hatte, als es verarbeiten konnte?

Ich glaube nicht. Ein nicht beanspruchter Zuschuss sagt wenig über die Fähigkeit eines Projekts aus, die Gehälter des nächsten Jahres zu zahlen. **Warum war dann die ungenutzte Summe von 50.000 € in der ersten Runde der Beweis dafür, dass die Maintainer von Gitea Geld übrig hatten?**

<details>
<summary>Warum gibt es schon wieder einen Antrag über 50.000 €?</summary>

[Eine separate Antragsdiskussion](https://codeberg.org/forgejo/sustainability/issues/1) unterscheidet den Federation-Grant, der bereits das Review durchlaufen hatte, von einem neuen Vorschlag zur Unterstützung der Forgejo-Entwicklung. Der 1. Dezember war die Deadline. Der überarbeitete Antrag wurde [am 25. November](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) als 2022-12-035 neu eingereicht. [Dieses Projekt hat seine eigene Seite](https://nlnet.nl/project/Forgejo/). Die von Dachary beschriebene Finanzierung für seinen Arbeitgeber, die zwei Runden der Federation-Förderung und dieser Antrag lassen sich nicht zu seinem persönlichen Einkommen aufaddieren.

</details>

### Der Blogpost über die 50.000 € war ebenfalls geplant.

Ich bin zum [Entwurf des Aktionsplans vom Abend des 30. Oktobers](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093) zurückgekehrt. Dort gab es einen Entwurf für einen Blogpost, den ich bereits gelesen hatte.

Der erste Punkt im Kalender, der 31. Oktober, war die Veröffentlichung eines Beitrags über die Nachhaltigkeit von Gitea in Vergangenheit, Gegenwart und Zukunft. Ein Diskussionspunkt war, dass mehr als 50.000 € für Gehälter gesammelt worden waren und nun verschwendet sind, weil niemand verfügbar war. Die Gliederung lieferte sogar schon das Fazit: Gitea könnte sich Vollzeitkräfte leisten. Was es an Menschen mangelte, die bereit waren, diese Jobs zu übernehmen.

Am nächsten Tag veröffentlichte Dachary [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Das [Update jenes Tages](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) verlinkte ebenfalls auf den Post. Erinnert ihr euch an die ungenutzten 50.000 €, die zu Beginn dieses Artikels erwähnt wurden? Am Tag vor Erscheinen des Posts führte der Entwurf des Aktionsplans der Organisatoren für den Fork diese Summe bereits als Beweis dafür auf, dass Gitea über genügend Geld verfüge.

Loïc Dachary schrieb [den ersten Entwurf des Briefes](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) sowie [das Abschlusserklärungen](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c), in der erklärt wurde, dass es keine Alternative zu einem Fork gebe. Am 2. Dezember [verwies er die Leser auf die Feature-Branches von Forgejo](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf), um die Arbeit am 50.000 € hohen Grant zu verfolgen. Am 15. Dezember [platzierte er die Ankündigung zum Forgejo-Launch über den Brief](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[Die Regeln von NLnet](https://nlnet.nl/entrust/faq/) erlaubten es Unternehmen, teilzunehmen. Ich konnte keine Anzeichen dafür finden, dass NLnet plante, die Förderung zurückzuziehen, nur weil Gitea eine Firma gegründet hatte. Was Dachary mit dem Fork erreichen wollte, hatte er bereits schriftlich fixiert.

Das bringt mich zurück zum offenen Brief. **Als die Organisatoren ihre Forderungen im Namen der Gitea-Community stellten, für wessen Interessen sprachen sie eigentlich?**

## Teil IV — Nach dem Start von Forgejo

### Musste man für einen Beitrag seine Urheberrechte abtreten?

Bereits im Oktober 2023 begann eine weitere Unstimmigkeit zwischen den beiden Projekten mit einem Kommentar am Anfang einer Quelldatei.

Das Forgejo-Team schickte Gitea einen Security-Fix. Drei Dateien im Patch öffneten sich mit zwei Copyright-Vermerken – einer für die Gitea-Autoren und einer für die Forgejo-Autoren. Ein Gitea-Maintainer, techknowlogick, forderte, dass die zweite Zeile entfernt wird.

Dann erklärte er das Warum. In [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833) sagte er, er fordere eine „copyright assignment“ (Urheberrechtsübertragung). Hätte ich diesen Patch eingereicht, hätte ich dieselbe Frage gestellt wie der Contributor. Seit wann bedeutet das Beheben eines Bugs, dass man das Urheberrecht an seinem Code abtritt? Wo war diese Regel jemals niedergeschrieben?

[Am 5. Oktober antwortete techknowlogick auf Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Er gab an, möglicherweise den falschen Begriff verwendet zu haben. Er versuchte zu erklären, warum Gitea einen Standardhinweis für neue Dateien nutzt. Wenn jeder, der eine Datei bearbeitet, eine Zeile hinzufügt, könnten manche Dateien laut seiner Aussage mit über 1000 Zeilen Kommentaren beginnen.

Am 9. Oktober [bestätigte der Contributor](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102), dass der ursprüngliche Autor, Gusted, die Erlaubnis erteilt hatte, den Forgejo-Hinweis zu entfernen. Der Contributor tat dies unter Protest. [Der Commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) nahm dieselbe Änderung in allen 3 Dateien vor. Nur die mit einem Minuszeichen markierte Zeile wurde entfernt.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

Das verrät uns nur, wessen Name in der Datei stehen blieb. Um herauszufinden, ob der Autor Rechte abgetreten hat, müssen wir wissen, worauf er sich bei der Beigabe des Codes geeinigt hat.

[Giteas damaliger Leitfaden](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) verlangte einen Gitea-Copyright-Vermerk in neuen Dateien. Die [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) forderte von den Contributoren zu bestätigen, dass sie das Recht besaßen, den Code unter der jeweils geltenden Lizenz einzureichen. Keines der beiden Dokumente verlangte von ihnen, das Eigentum an den Inhalten auf Gitea zu übertragen.

Nur 18 Tage nachdem der Maintainer erklärt hatte, was er mit seiner unglücklichen Wortwahl gemeint hatte, verkündete Forgejo feierlich in seinem [Monatsbericht](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment), dass das Beisteuern von Code zu Gitea nun eine Copyright-Übertragung erfordere.

Der Bericht ging detailliert darauf ein, warum der Contributor den Copyright-Vermerk von Forgejo entfernt hatte. Über die Klarstellung des Maintainers wurde kein Wort verloren.

Hier ist der kuriose Teil: Folgt man dem Link, den Forgejo hinter den Worten „require a copyright assignment“ (eine Urheberrechtsübertragung erfordern) hinterlegt hat, findet man direkt dort in der Diskussion [die eigene Klarstellung des Maintainers](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428).

**Die Worte des Maintainers gaben den Contributoren guten Grund zu der Frage, ob Gitea seine Policy geändert hatte. Der Bericht von Forgejo behandelte diese Frage als erledigt.** Die [Vergleichsseite](https://forgejo.org/compare-to-gitea/) wiederholt diese Behauptung. Wenn dies die Gitea-Policy ist, welche Klausel in den [Contribution Terms](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) verpflichtet Autoren dazu, ihr Urheberrecht abzutreten?

### Wie wurde aus „bevorzugt“ plötzlich „nur für Kunden“?

Auf [Forgejos Vergleichsseite](https://forgejo.org/compare-to-gitea/) fiel mir noch ein Satz auf.

> Advance notice of security releases is for **customers only**.

Nur Kunden werden vorab über Sicherheitsupdates informiert.

Zum Glück gab es auch dafür eine Quelle. Auf der [am 24. November 2023 archivierten Preisseite von Gitea](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) fand ich die entsprechende Leistung.

> Priority security bug fix notifications

Bevorzugte Benachrichtigung über sicherheitsrelevante Fehlerbehebungen.

**„Priority“ heißt „bevorzugt“. „Customers only“ heißt „nur für Kunden“.**

Den Unterschied muss ich wohl kaum erklären.

[Giteas Sicherheitshinweise](https://github.com/go-gitea/gitea/security/advisories) kann jeder auf GitHub lesen und dort auch [Benachrichtigungen über neue Versionen abonnieren](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Drei Tage nach der Archivierung der Preisseite [veröffentlichte Gitea die Versionen 1.21.1 und 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) samt einer Liste der Sicherheitskorrekturen.

Das Team von Forgejo bekam sogar ein Dankeschön.

Natürlich ist eine Benachrichtigung am Erscheinungstag etwas anderes als eine Vorankündigung. Wie viel früher erfuhren zahlende Kunden davon? Hatten alle anderen tatsächlich keine Möglichkeit, vorab davon zu erfahren? Auf der von Forgejo verlinkten Preisseite fand ich auf beide Fragen keine Antwort.

### Gilt ein Daumen hoch noch, wenn sich der Vorschlag ändert?

Erinnern Sie sich an den offenen Brief, bei dem die Namen unverändert blieben, während darüber immer mehr Text erschien? Als Forgejo vor der Entscheidung stand, ob man einen Hard Fork vollziehen sollte, warf tatsächlich jemand die Frage auf, ob man nicht zu den Leuten zurückkehren sollte, die bereits zugestimmt hatten. Es war Earl Warren, der den [Vorschlag verfasste](https://codeberg.org/forgejo/governance/issues/58).

Am 14. Januar 2024 bat Warren die Leute, dem Vorschlag ein Daumen-hoch zu geben, wenn sie zustimmten, und einen Kommentar zu hinterlassen, falls sie Bedenken hatten. [Ein Shields.io-Mitwirkender](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) erklärte, dass derselbe Code Daten für Badges sowohl von Gitea als auch von Forgejo abrufen könnte. Würden sie am Ende zwei Integrationen warten müssen? Am 21. Januar [fügte Warren ein Commitment hinzu, die APIs kompatibel zu halten](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) und Rücksprache mit der Person, die das Problem aufgeworfen hatte. [Das beantwortete deren Bedenken](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

Was ist mit den Leuten, die bereits ihr Einverständnis gegeben hatten? [Warren sagte zwei anderen Entwicklern](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972), dass vorerst nur sie drei dieses Versprechen einlösen müssten. Alle anderen würden davon profitieren, weshalb er keinen Grund sah, die früheren Unterstützer zu bitten, den Vorschlag erneut zu lesen. Er lud die beiden Entwickler ein, mitzuteilen, falls sie nicht einverstanden seien.

Forgejos [Leitfaden für Entscheidungsprozesse](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) schlägt vor, alle zu fragen, ob sie mit dem überarbeiteten Vorschlag leben können. Er [stellt von vornherein klar](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12), dass das Verfahren optional ist. Glücklicherweise hat Warren die Ergänzungen am Ende des Vorschlags protokolliert. Wir können diese Daten mit den [Zeitstempeln der Reaktionen](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50) abgleichen.

Von den 41 Thumbs-up, die ich sehen konnte, gingen 10 dem Commitment vom 21. Januar voraus. Zu dem Zeitpunkt, als Warren [Pläne hinzufügte, um Gitea-Commits am 26. Januar zu tracken](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), war der Zähler inklusive jener ersten 10 bereits auf 14 gestiegen. Diese frühen Unterstützer haben vielleicht jede einzelne Änderung gelesen und befürwortet. **Aber wie viele Leute haben die finale Version gelesen und mit Ja geantwortet? Das Zählen von Thumbs-up wird Ihnen diese Frage nicht beantworten.**

Es gab noch eine weitere Änderung, die man leicht übersehen könnte, selbst wenn man den gesamten Vorschlag noch einmal von vorne durchliest.

Der [Snapshot vom 18. Januar](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) unterschied zwischen Praxis und Implementierung. Entwickler konnten den neuen Workflow ab dem 14. Januar ausprobieren. Die Vereinbarung sollte frühestens am 14. Februar dokumentiert werden. Der finale Merge aller Feature-Branches sollte bis zum nächsten Major-Release oder bis zum 1. März warten, je nachdem, was zuerst eintritt. Der [Snapshot vom 9. Februar](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) gab weiterhin denselben Zeitplan an.

Scrollen Sie auf derselben Seite weiter nach unten. In einem [Kommentar vom 6. Februar](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115) sagte Warren, er habe im Entwickler-Chat nachgefragt und keine Einwände gehört. Er betrachtete die Vereinbarung als endgültig. Die Implementierung könne sofort beginnen, wobei der Zeitpunkt denjenigen überlassen bleibe, die die Arbeit verrichten. Vier Tage später [wurden per PR #2319 alle Feature-Branches gemergt](https://codeberg.org/forgejo/forgejo/pulls/2319). Der 1. März war noch Wochen entfernt. Das nächste Major-Release [erschien am 23. April](https://forgejo.org/2024-04-release-v7-0/).

**Stellen Sie sich vor, Sie lesen den Vorschlag am 9. Februar und denken, Sie hätten bis zur darauffolgenden Woche Zeit, um sich dazu zu äußern. Der Code wurde bereits am nächsten Morgen gemergt.**

### Hat Gitea nur die trivialsten Fixes von Forgejo akzeptiert?

Unter [„Timing“ im Hard-Fork-Vorschlag](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) argumentierte Warren, dass es kaum Kooperation zu verlieren gäbe. Nur die trivialsten Bugfixes von Forgejo seien in Gitea eingeflossen, schrieb er. Features wurden gestoppt, neu geschrieben oder abgelehnt.

Sein unterstützender Link führte zu [seinen eigenen Pull Requests auf Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). Ich folgte ihm und fand ein Feature, das er selbst geschrieben hatte.

Am 10. September 2023 eröffnete Warren [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). Sein Beispiel zeigte eine Suche nach einem Systemaccount – demjenigen, der im Namen automatisierter Jobs postet –, die 83 Benutzer zurückgab. Er wollte, dass externe Anwendungen diesen Account direkt abfragen können. [Die Timeline des Issues](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) zeigt, dass Warren noch am selben Tag das Label `enhancement/feature` hinzufügte. Vier Tage später schloss Forgejo das Issue mit [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

Am 13. November hat Gitea [Warrens PR #28013](https://github.com/go-gitea/gitea/pull/28013) gemerged. Er hatte die ID des Commits angegeben, den er von Forgejo cherry-picked hatte. Ich habe die Patches von [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) und [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) heruntergeladen und sie verglichen. Die beiden Seiten haben die Git-Object-IDs in den Diff-Headern auf unterschiedliche Längen abgekürzt. Die Änderungen an beiden Dateien, inklusive der Tests, waren identisch. Am 12. Dezember wurden sie in den [Versionshinweisen zu Gitea 1.21.2](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) unter „Enhancements“ aufgeführt.

Man könnte das vernünftigerweise auch als Bugfix bezeichnen. Aber beide Projekte klassifizierten es als Enhancement, und Gitea nahm den Patch unverändert an und lieferte ihn aus. Am 3. Februar [wiederholte Warren die Behauptung über triviale Fixes](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) in einer Diskussion, die sich spezifisch um die Zusammenarbeit zwischen den beiden Projekten drehte.

Wer nach dem Code gesucht hat, ist hier entscheidend. Warren hat den Patch selbst zu Gitea gebracht. Dieses Beispiel sagt uns nichts darüber aus, ob Gitea-Maintainer nach Patches in Forgejo gesucht haben. Aber der Vorschlag nannte auch drei mögliche Ausgänge für Features, die upstream geschickt wurden. **Welcher beschreibt seinen eigenen Beitrag? Gestoppt, umgeschrieben oder abgelehnt?**

### Wie wurde aus einem gemeinsamen Fix eigentlich zwei Pull Requests?

Hatte tatsächlich jemand Probleme bei der Zusammenarbeit mit einem Gitea-Maintainer aufgrund von Verbindungen zu Forgejo? In derselben Diskussion [beschrieb algernon, was ihm passiert ist](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Er sagte, er habe beträchtliche Zeit mit der Recherche eines Datenbankproblems verbracht, nur um dann zu sehen, wie seine Arbeit ohne Nennung ohne Credit umgeschrieben wurde, weil er einen Vertrag mit Codeberg hatte.

Git erlaubt es Ihnen, zwei Branches zu haben, deren Namen sich nur in der Groß- und Kleinschreibung unterscheiden. Einige Datenbanken behandeln diese Namen als identisch. Am 29. Dezember 2023 [fragte Gitea-Maintainer wxiaoguang, ob er gemeinsam mit algernon an dem Fix arbeiten könne](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon stimmte zu](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Ein paar Stunden später [sagte er wxiaoguang im PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509), dass die Einladung unterwegs sei und er den Code nach eigenem Ermessen bearbeiten könne.

Später am selben Tag nahm das Gespräch auf einer anderen Seite eine Wendung. In [einer archivierten Kopie des Forgejo-Threads](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048) zitiert algernon’s Antwort jemanden, der sich darüber beschwert, dass seine Kommentare ständig gelöscht wurden. Sollte auch dieser verschwinden, würde er das als Verweigerung der Zusammenarbeit werten. algernon bat die Person, mit ihm auf GitHub zusammenzuarbeiten, um den Fix für Gitea richtig aufzusetzen. Er würde sich um die Forgejo-Seite kümmern.

Am nächsten Tag [schrieb wxiaoguang auf GitHub](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756), dass sein Kommentar erneut gelöscht worden sei und er den Patch nicht anfassen werde. [Später legte er dar](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431), dass er Distanz zu Forgejo wahren wolle, wobei er betonte, dass er nur für sich selbst spreche und nicht für die Gitea-Community sprechen könne. Das verbliebene Zitat lässt uns nicht wissen, wer welche Kommentare gelöscht hat. Sein eigener Account lässt jedoch darauf schließen, dass rein technische Meinungsverschiedenheiten nicht erklären, warum die beiden getrennte Wege einschlugen.

Am 10. Januar schloss algernon [#28651](https://github.com/go-gitea/gitea/pull/28651) selbst. Nur etwas mehr als vier Stunden später mergte Lunny [wxiaoguangs PR #28662](https://github.com/go-gitea/gitea/pull/28662). Der Merge-Commit führte algernon nicht als Co-Autor auf. Auch die Implementierungen unterschieden sich: So schloss algernon Microsoft SQL Server explizit vom Scope aus, während der zweite Vorschlag diesen abdeckte.

Welche Version hat Forgejo also letztendlich verwendet? Am 21. Januar [berichtete algernon zurück](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079), dass die Lösung von Gitea das Problem scheinbar behoben hatte, obwohl er hinsichtlich der Testabdeckung noch Vorbehalte äußerte. Bis zum Tag des Hard Forks waren [Forgejos Datenbank-Collation-Checks](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) Byte für Byte identisch mit [der Datei, die Gitea gemergt hatte](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Zwei Entwickler vereinbarten, gemeinsam an einem Fix zu arbeiten. Am Ende schrieben sie zwei. Und beide Projekte haben letztlich denselben verwendet.**

### Wo ist die andere Antwort geblieben?

Es gibt noch einen weiteren Austausch über gelöschte Kommentare im Hard-Fork-Vorschlag. Um diesem zu folgen, müssen Sie zwei Tabs geöffnet haben.

Am 3. Februar 2024 [fragte CactiChameleon9 Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575), ob die Behauptung, Gitea würde nur triviale Fixes akzeptieren, eine Übertreibung sei. Die meisten der von ihm untersuchten geschlossenen Pull Requests schienen plausible Erklärungen zu haben. [Warren nannte zwei Beispiele](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) und verwies die Leser auf eine separate Diskussion über die Zusammenarbeit zwischen den Projekten.

CactiChameleon9 folgte ihm dort. In [ihrer Antwort im zweiten Thread](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741) räumten sie ein, dass sie nicht jeden PR geprüft hatten. Dann verlinkten sie zurück auf eine Antwort im ursprünglichen Thread und sagten, dies entspreche dem, was sie gesehen hätten. Eine spätere Bearbeitung merkte an, dass die Antwort moderiert worden war. Folgt man diesem Link zurück, findet man im [archivierten Vorschlag](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) dort, wo man die Antwort erwartet hätte, einen Löschhinweis.

Ein weiterer Teilnehmer, [KN4CK3R, fasste das Problem zusammen](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Jemand stellte eine Frage. Warren antwortete mit A, jemand anderes antwortete mit B, und dann verschwand B. [Cyborus entgegnete](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029), dass der Post gelöscht wurde, weil sein Autor gesperrt worden war, ungeachtet dessen, was in der Nachricht stand. Am nächsten Tag [berichtete Codeberg über weitere Löschungen](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549), da dieselbe Nachricht wiederholt entgegen eines Projekt-Bans gepostet worden war. Das Forgejo-Moderationsteam erhielt eine Kopie.

[Im zweiten Thread schrieb Warren](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771), dass ein Ende 2023 gesperrter Gitea-Maintainer in beiden Threads gepostet habe. Für ihn war das an sich schon ein Zeichen dafür, wie sehr die Zusammenarbeit zerbrochen sei. Aber gehen wir zurück zu der Person, die die Frage gestellt hat. **Wobei stimmten sie zu?** Zwischen den beiden Tabs kann man ihre Befürwortung und den Grund für die Entfernung lesen. Das eine, was man nicht lesen kann, ist die Antwort, die sie befürwortet haben.

### Was verstand Forgejo unter „unabhängig entwickelt“ (developed independently)?

Bevor Forgejo im [Februar 2024 den Hard Fork ankündigte](https://forgejo.org/2024-02-forking-forward/), [folgte es jede Woche dem Entwicklungszweig von Gitea](https://gitea-open-letter.coding.social/updates/). Was sich änderte, war die Art und Weise, wie es das tat. Zuvor wendete Forgejo seine Änderungen auf den neueren Gitea-Code an. Jetzt wählte es einzelne Änderungen aus, um sie zu übernehmen. Wer die Patches auswählt und wer sie geschrieben hat, sind zwei verschiedene Fragen.

So beschrieb sich Forgejo auf seiner [Vergleichsseite vom 2. Dezember 2024](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> Stand Anfang 2024 wird Forgejo unabhängig von Gitea als „Hard-Fork“ entwickelt.

Scrollen Sie auf derselben Seite nach unten zu einer Frage darüber, wo man einen Patch einreichen sollte. Die Antwort lautet, dass Forgejo-Mitwirkende regelmäßig Gitea nach Commits durchsuchen, um diese zu übernehmen.

Wie regelmäßig? [Der Bericht vom März](https://forgejo.org/2024-03-monthly-update/) war ziemlich spezifisch. **Jede Woche. Zwei Personen teilten sich die Aufgabe, und das Team hatte ein Tool gebaut, um einen Teil davon zu automatisieren.**

Ich dachte, der zweite Satz sei erst später hinzugefügt worden. [Die Website-Historie](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) zeigt, dass beide zusammen geschrieben wurden. Der 8. Februar war das Autoren-Datum. Die Änderung [wurde am 15. Februar in den Main-Branch der Website gemergt](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). In [dieser Version der Seite](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73) besagte Zeile 57, dass die Entwicklung unabhängig sei. Zeile 73 besagte, dass Mitwirkende regelmäßig Gitea nach Commits durchsuchten, um diese zu übernehmen.

Zehn Monate später, [am 11. Dezember](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), zitierte ein Leser dies und schlug vor, beide Teile der Geschichte genauer zu erläutern. Forgejo war ein unabhängiges Projekt und übernahm selektiv Änderungen von Gitea. [Die Antwort an jenem Tag](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) definierte unabhängige Entwicklung als die Freiheit, darüber zu entscheiden, wie der Code geändert wird, ohne jemanden um Erlaubnis fragen zu müssen.

Wenn der Punkt „we make our own technical decisions“ („wir treffen unsere eigenen technischen Entscheidungen“) gewesen wäre, warum hieß es dann auf der Website „developed independently of Gitea“ („unabhängig von Gitea entwickelt“)? Um etwas über den stetigen Fluss an Patches von Gitea zu erfahren, mussten Leser erst bis zu der Frage gelangen, wo man einen Pull Request einreichen sollte.

Zwei Tage später [entfernte Forgejo den Satz](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). Die [Erläuterung für die Änderung](https://codeberg.org/forgejo/website/pulls/514) führt dies explizit auf [diese Diskussion](https://codeberg.org/forgejo/discussions/issues/251) zurück und beschreibt, dass die Verwendung desselben Begriffs sowohl für die technische Governance als auch für Code-Abhängigkeiten die Leser verwirren könnte. Bis zum [14. Dezember](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/) hieß es auf der Seite, dass die Codebases begonnen hätten, zu divergieren.

**Es wäre falsch zu behaupten, Forgejo hätte nie offengelegt, woher die Patches stammten. Aber wenn beide Aussagen von Anfang an auf der Seite standen, warum lässt man die Leser dann die Schlussfolgerung selbst ziehen? Forgejo hat für sich selbst entschieden, welche Änderungen jede Woche von Gitea übernommen werden.**

<details>
<summary>Warum wird der Hard Fork auf Februar 2024 datiert?</summary>

Der [Bericht zum zweiten Jubiläum](https://forgejo.org/2024-10-monthly-update/) datiert den Hard Fork auf März 2023, den [dritten](https://forgejo.org/2025-10-monthly-report/) auf März 2024. Ich verwende **Februar 2024**, weil [der Bericht für diesen Monat](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) den Wechsel als abgeschlossen beschrieb und auch [die v7 Release Notes](https://forgejo.org/2024-04-release-v7-0/) ihn auf Februar datieren.

</details>

### Dieselben acht Zeilen. Warum steht da ein anderer Autor?

Um zu sehen, was mit einem Patch auf seinem Weg von Gitea zu Forgejo passiert ist, habe ich mir einen ausgesucht, der klein genug war, um ihn mit bloßem Auge zu prüfen.

Im März 2024 schrieb wxiaoguang einen kleinen Helfer, während er an einem Webhook-Test für Gitea arbeitete. Er heißt `IfZero`. Er gibt einen Standardwert zurück, wenn der übergebene Wert null ist. Acht Zeilen, inklusive des Kommentars.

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

Hier ist [der ursprüngliche Gitea-Commit](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Öffnet [Forgejos September-Commit](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) und ihr werdet genau dieselben acht Zeilen finden, bis hin zur Interpunktion im Kommentar. Der Gitea-Commit hat zudem einen Test geändert. Forgejo hat nur die Funktion übernommen.

Betrachten wir nun die beiden Git-Records.

| | Gitea | Forgejo |
|---|---|---|
| Autor | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

Die Forgejo-Commit-Nachricht enthält `43de021…`, die ID von wxiaoguang’s ursprünglichem Commit. Man kann ihm bis zur Quelle folgen. Aber zählt man die Beiträge nach Autor und Co-Autor, so wie ich es zu Beginn dieses Artikels getan habe, dann **bekommt Earl Warren den Credit für den Forgejo-Commit. Die Person, die alle 8 Zeilen geschrieben hat, geht in dieser Zählung leer aus.**

Dies war das zweite Mal, dass die Funktion ihren Weg in Forgejo fand. Im März nannte [die Commit-Nachricht des ersten Ports](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) wxiaoguang als ursprünglichen Autor. Diese Änderung wurde [schnell wieder rückgängig gemacht](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Als die Funktion im September zurückkehrte, gab die Nachricht anstelle des Namens die Upstream-Commit-ID an. Die Funktion wurde [später erneut entfernt](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Bedeutet das Portieren eines Patches, den Autor zu ändern?

Git verfügt über getrennte Felder für die Person, die eine Änderung geschrieben hat, und die Person, die sie in das Repository committet. Wenn eine Person den Code schreibt und eine andere ihn portet, ist Platz für beide Namen.

Forgejo hat genau das getan. In [einem anderen Port von Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d) ist Eric Hawicz der Autor und Michael Jerger der Committer. Sogar die Co-Author-Nennung für wxiaoguang aus [dem ursprünglichen Commit](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) hat überlebt.

Und was ist mit digitalen Signaturen? [Forgejos Bericht vom Dezember 2024](https://forgejo.org/2024-12-monthly-update/) erklärt, dass die Person, die einen Patch portet, den neuen Commit mit ihrem eigenen Key signieren kann. Eine Signatur deckt einen ganz bestimmten Commit ab. Man kann sie nicht einfach auf einen anderen Commit übertragen und erwarten, dass sie verifiziert wird. Git kann weiterhin separat erfassen, wer die Funktion geschrieben hat und wer den neuen Commit signiert hat. **Das erklärt den Wechsel der Signatur. Es lässt den Wechsel des Authors jedoch ungeklärt.**

<details>
<summary>Zwei weitere Portierungen und eine falsche Commit-ID</summary>

Zwei weitere Ports erforderten mehr Urteilsvermögen. Als [die Änderung des reservierten Benutzernamens](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) zu [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc) kam, verworf der Porter die Änderungen an einer Testdatei, da die Projekte unterschiedliche Regeln für Punkte in Benutzernamen hatten. Bei [den Avatar-Änderungen](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f) ließ [der Forgejo-Port](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) das Refactoring weg und übernahm stattdessen einen Test aus einem anderen PR. Beide behielten die Upstream-Commit-ID bei. In beiden Fällen änderte sich das Feld author von wxiaoguang zu Earl Warren. In diesen Fällen leistete der Porter zusätzliche Arbeit, und die Patches unterscheiden sich.

Und manchmal ist sogar der Hash falsch. [Ein Forgejo-Submodule-Fix](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) verlinkt auf den korrekten [kombinierten Gitea-Commit](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa), behauptet dann aber, es sei nur der erste Patch, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e), genommen worden. Dieser Link führt zu einer Änderung bezüglich des Logins via Token, dem Parent des kombinierten Commits. Die [Fünf-Patch-Serie](https://github.com/go-gitea/gitea/pull/32571.patch) beginnt tatsächlich mit [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). Dort liegt der Submodule-Fix.

</details>

Erinnern Sie sich an die zwei Copyright-Vermerke im F3-Treiber? Ich hatte Dacharys Namen im Git-Author-Feld übersehen, konnte ihn aber ganz einfach finden, indem ich die Datei öffnete.

Zurück zu diesen acht Zeilen. Die Person, die eine nützliche Funktion herausgepickt und sie rübergebracht hat, verdient Anerkennung. **Warum muss ich eine Commit-ID in ein anderes Repository übertragen, nur um herauszufinden, wer sie geschrieben hat?**

#### Wer hat die Anerkennung für diese 500 Commits erhalten?

Erinnert ihr euch an den Federation-Grant, der gerade mal 2.500 € ausgezahlt hat? [Im Abschlussbericht](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) wurde auch ein Feature aufgeführt, das es bereits in den Code geschafft hatte. Ein Repository auf einer Seite mit einem Stern versehen, und eine andere Seite könnte diese Aktivität übernehmen. Der Link führte mich zu [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), eröffnet von Michael Jerger.

Monate zuvor, als man darüber diskutierte, wie man den Pull Request aufteilen könnte, hatte Jerger [gefragt, wie man die ursprünglichen Informationen zur Urheberschaft bewahren kann](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

Am 6. Juni 2024 [genehmigte Earl Warren den PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) und mergte ihn in den Development-Branch. Mehr als 500 Commits landeten auf einmal. Wie er [an jenem Tag erklärte](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), hatte er die falsche Merge-Option gewählt, was das Ergebnis dazu führte, dass die Historie schwer lesbar war. Er deaktivierte vorübergehend den Branch-Protection, setzte den Branch auf den Stand vor dem Merge zurück, pushte die Änderungen als einen einzigen Commit und stellte den Schutz wieder her.

Warren selbst hatte [diese Schutzmaßnahmen bereits vier Monate zuvor angekündigt](https://codeberg.org/forgejo/discussions/issues/119). Er [eröffnete zudem eine separate Diskussion](https://codeberg.org/forgejo/discussions/issues/173), um die Leute über den Rollback zu informieren. Ich habe die genehmigte Version mit der finalen verglichen. Die Git-Tree-Hashes stimmten exakt überein. Der Code hatte sich nicht verändert. Bis [die Diskussion geschlossen wurde](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), hatte kein Contributor gemeldet, betroffen zu sein.

Was ist aus den Namen geworden, nach denen Jerger gefragt hatte?

[Der Commit, der auf dem Branch blieb](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) führt Earl Warren sowohl als Autor als auch als Committer auf. Erweitert man die Nachricht, lassen sich immer noch 527 Einträge aus der ursprünglichen Historie lesen. Abgesehen von 21 Merges tragen die verbleibenden 506 Einträge fünf Namen. Michael Jerger ist für 253 davon verantwortlich. Warrens Name erscheint in zwei Merges.

Wenden Sie die Methode an, die ich zu Beginn dieses Artikels verwendet habe – wobei jeder Commit pro Autor oder Co-Autor nur einmal gezählt wird –, und Warren erhält für diese Änderung 1 Credit. Die anderen 5 erhalten keinen. Ihre Namen stehen im Text der Nachricht, aber keiner erscheint in einem `Co-authored-by`-Trailer. Als Forgejo später [Co-Autoren zu seinen Mitwirkenden-Statistiken hinzufügte](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), lautete der Inhalt dieses Feldes.

Ein Detail ist hier entscheidend: Warren hat diesen Merge manuell über die Kommandozeile durchgeführt. Das [Webinterface](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) von Forgejo hätte Co-Author-Namen bereits automatisch ergänzen können, obwohl [die Standardeinstellungen](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) nur 50 Commits abdeckten. Eine Historie dieser Länge hätte ohnehin eine manuelle Prüfung erfordert.

Ein Jahr später stieß ich in [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) und [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070) auf dieselben zwei Namen. Diesmal war Jerger der Autor aller 3 Commits und Warren der Committer. Ich habe die 8 Gitea-Commits überprüft, die in diesen Nachrichten explizit als cherry-picked markiert waren. Jeder ursprüngliche Autor tauchte in der entsprechenden Co-Author-Liste auf.

Ich kann verstehen, warum jemand mehr als 500 Commits zu einem einzigen squashen möchte. **Aber wenn in der Nachricht Platz für 527 Einträge aus der ursprünglichen Historie war, warum gab es dann keinen Kreditrahmen für jede dieser 5 Personen?**

### Der verschwundene Lizenzhinweis

Ein Leser kann einen Patch durch Git nachverfolgen. Jemand, der ein Quellcode-Archiv herunterlädt, wird das Commit-Log vielleicht nie öffnen. Welche Urheberrechts- und Berechtigungshinweise wandern tatsächlich mit dem Code mit?

Es gibt einen Grund, warum der Wechsel zu diesem Zeitpunkt stattfand. Im [Juni 2023](https://forgejo.org/2023-06-copyleft/) erklärte Forgejo, dass jede Datei ihre eigene Lizenz behalten würde, wenn das Projekt als Ganzes umstellt. [Die im Oktober verabschiedete Vereinbarung](https://codeberg.org/forgejo/governance/pulls/24) einigte sich auf GPLv3 oder neuer, wobei der Wechsel erfolgen sollte, sobald ein Beitrag dies erfordert.

Am 26. Juli 2024 reichte Warren [eine Änderung zur Bereinigung von Container-Images](https://codeberg.org/forgejo/forgejo/pulls/4698) ein. [Er sagte einem Reviewer](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755), dass er auf die Lizenzänderung warte. Sollte dies zu lange dauern, würde er zur MIT-Lizenz zurückkehren. Am 22. August ging [die Lizenzänderung](https://codeberg.org/forgejo/forgejo/pulls/4737) zuerst ein. Der Bereinigungscode folgte etwas mehr als eine Minute später.

Im August 2024 [kündigte Forgejo den Wechsel zu GPLv3 oder neuer an](https://forgejo.org/2024-08-gpl/). In den eigenen [Release Notes zur Version 9](https://forgejo.org/2024-10-release-v9-0/) hieß es, dass der Großteil des Codes noch unter der MIT-Lizenz stünde. Das wirft die Frage auf, was jemand, der Version 9 heruntergeladen hat, tatsächlich erhalten hat.

[Die MIT-Lizenz von Gitea](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) erlaubt Modifikationen und die Unterlizenzierung. Sie besagt zudem, dass die Urheberrechts- und Berechtigungshinweise in Kopien oder wesentlichen Teilen der Software **enthalten sein müssen**. Diese Hinweise beizubehalten, ist eine Bedingung der Lizenz.

[Die alte Root-Datei](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) platzierte die Namen der Forgejo-, Gitea- und Gogs-Autoren direkt über den MIT-Bedingungen. [Commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) ersetzte diese Datei durch die GPL. Das [Forgejo 9.0.0 Quellarchiv](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) enthält immer noch **1.119 Go-Dateien**, die Gitea-Copyright-Vermerke tragen und byteidentisch mit Dateien an denselben Pfaden in [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz) sind. Davon besagen 1.115 explizit MIT.

Die MIT-Lizenz besagt nicht, dass die Hinweise zwingend in der `LICENSE`-Datei im Root-Verzeichnis des Repositories stehen müssen. Forgejo hätte die GPL übernehmen und die ursprünglichen Copyright- sowie MIT-Hinweise zusammen in einer separaten Datei aufbewahren können, ergänzt um eine Anmerkung, welcher Code jeweils abgedeckt ist.

Ich habe die offiziellen Source-Releases für [Version 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) und [Version 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz) heruntergeladen. Beide enthalten eine Datei, die man nicht erhält, wenn man lediglich das Repository-Tag herunterlädt: `public/assets/licenses.txt`. Das ist genau der Ort, zu dem der [Link zu den Lizenzen im Seitenfuß](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28) führt. Wurde der alte Hinweis dorthin verschoben?

Suchen Sie in dieser Datei in Version 9 nach „The Gitea Authors“ und Sie erhalten drei Treffer. Schauen Sie sich die Überschriften darüber an. Eine bezieht sich auf actions-proto-go, eine auf das Gitea SDK und eine auf ein Package in nektos/act. Version 8 hatte einen vierten Eintrag für das [LFS-Modul von Gitea](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

Warum ist eines verschwunden? Derselbe Commit, der die Lizenz änderte, fügte `--ignore code.gitea.io/gitea` zu [dem Befehl hinzu, der Lizenzen sammelt](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597), und [setzte den GPL-Text von Forgejo an die erste Stelle](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren erklärte](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780), dass das Tool Probleme mit zwei Projekten hatte, die denselben Go-Package-Namen unter unterschiedlichen Lizenzen verwendeten. [Die LFS-Lizenzdatei selbst](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) nennt immer noch sowohl Gitea als auch die LFS-Mitwirkenden. Sie ist in beiden Releases byteidentisch. Verschwunden war lediglich ihr Eintrag in der Liste.

<details>
<summary>Von Version 8 bis 17.0.3 – in welchen Quellarchiven habe ich nach dem ursprünglichen Hinweis gesucht?</summary>

Anschließend suchte ich ausgehend vom Root-Verzeichnis des Gitea-Repositories nach dem vollständigen Hinweis, wobei ich Leerzeichen, Interpunktion und Groß-/Kleinschreibung ignorierte. In Version 8 war der einzige Treffer die Root-`LICENSE`. In Version 9 fand ich weder im Tag-Archiv noch im offiziellen Source-Release mit der generierten Liste einen Treffer.

Hat das jemand wieder eingesetzt? Ich habe dieselbe Prüfung bei zwei offiziellen Source-Releases durchgeführt, die am 10. Dezember 2026 veröffentlicht wurden, [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) und [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Keines der beiden enthielt eine intakte Kopie des ursprünglichen Hinweises. In beiden Versionen der Seite wurde „The Gitea Authors“ (Die Gitea-Autoren) zweimal aufgeführt, einmal unter actions-proto und einmal unter dem SDK.

</details>

**Wo genau befindet sich also der eigene MIT-Lizenzhinweis von Gitea?**

Ein kleineres Beispiel findet sich in [einem Gitea-Test](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). Forgejo [kopierte den Test in eine bestehende Datei](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc), ohne die Gitea-Copyright-Zeile aus der Quelldatei zu übernehmen. Diesmal blieb die Git-Autorenangabe erhalten.

**Forgejo kann die GPL für das eigene Projekt übernehmen. Solange es Kopien oder wesentliche Teile von Gitea verbreitet, muss es weiterhin die ursprünglichen Copyright- und MIT-Lizenzhinweise enthalten.**

Bei den Lizenzbezeichnungen gibt es weniger Spielraum für Interpretationen. In [einem späteren Forgejo-Tree](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4) verwenden 62 Go-Dateien Identifikatoren, die nicht in der [SPDX-Liste](https://spdx.org/licenses/) enthalten sind. 60 sagen [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), eine sagt [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go) und [eine fügt einen Punkt hinzu](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). Die Standard-Schreibweise für Version 3 oder neuer lautet [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### Wie verschwindet eine Library aus der Lizenzliste?

Im Dezember 2025 [warf der Forgejo-Entwickler Gusted eine praktische Frage auf](https://codeberg.org/forgejo/discussions/issues/431). Einige Dateien in Forgejo waren durch die Hände von Gogs-, Gitea- und Forgejo-Entwicklern gegangen. Sollte jeder Leser erst mühsam die Git-Historie durchforsten müssen, um herauszufinden, wessen Code er gerade liest und welche Lizenz dabei galt?

Sechs Monate später entdeckte er, während er die Lizenz einer nicht verwandten Library untersuchte, eine Lücke in der automatisch generierten Liste.

Öffnen Sie die [Abhängigkeitsliste für Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) zusammen mit dem [Go-Lizenzverzeichnis](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Suchen Sie nach exif-terminator, einer Library, die dazu dient, Metadaten aus Avatar-Fotos zu entfernen. Sie findet sich in der ersten Datei, fehlt aber in der zweiten. Ich habe die Versionen 13.0.0 bis 13.0.5, 14.0.0 bis 14.0.5 und 15.0.0 bis 15.0.3 überprüft. **Alle 16 Releases wiesen dieselbe Auslassung auf.**

<details>
<summary>In 16 Versionen fehlte die Bibliothek in der Lizenzliste. Warum blieb die Warnung beim Build unsichtbar?</summary>

[Der Build-Befehl](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) verworf die Fehlerausgabe des Tools und ließ den Build fortfahren, selbst wenn der Befehl fehlschlug. Dieses Verhalten [datierte vor dem Wechsel zur GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). Am 16. Juni 2026 [schaltete Gusted die Ausgabe wieder ein](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). Das Tool erkannte die Library und listete sie als verboten auf. Am nächsten Tag [mergte Forgejo eine Änderung, die das Feature entfernte](https://codeberg.org/forgejo/forgejo/pulls/13105). Ab [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod) war die Library auch aus der Dependency-Liste verschwunden.

Ich habe mir auch die offiziellen Source-Releases für [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) und [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz) vorgenommen. Alle drei enthielten die hauseigene AGPL-Lizenzdatei der Library. Auf der Lizenzseite wurde die Library jedoch nirgends namentlich erwähnt.

</details>

Klärung die rechtliche Frage, wenn ein Tool eine Library als verboten markiert? [Abschnitt 13 der GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) erlaubt ausdrücklich die Kombination eines Werks mit AGPLv3-Code, vorbehaltlich der geltenden Anforderungen an die Netzwerkinteraktion. **Was wir verifizieren können, ist, dass die Leser die Library auf der Lizenzseite nicht finden konnten und der Build die Warnung des Tools außerhalb des Sichtfelds der Entwickler hielt.**

## Teil V — Mit demselben Maß messen

Was die Unterzeichner des Briefes im Jahr 2022 störte, war die Erkenntnis, was mit dem Namen Gitea geschehen war, erst nachdem der Transfer bereits abgeschlossen war. Ich denke, sie hatten einen Punkt. Ich würde mir die gleiche Sorgfalt bei den Namen wünschen, die mit dem Code verknüpft sind. Jemand, der Forgejo herunterlädt, sollte in der Lage sein, eine Datei zu öffnen und zu sehen, wessen Arbeit er zu welchen Bedingungen erhalten hat.

In dem Brief wurde Gitea aufgefordert, die Community zu respektieren und wichtige Entscheidungen offen zu erklären. Ich würde den Organisatoren gerne sagen, wer sie eigentlich darum gebeten hat, für die Community zu sprechen. Wie viele Personen haben die Erklärungen unterzeichnet, die über ihren Namen stehen?

Vom offenen Brief bis hin zum Quellarchiv ist mir vor allem wichtig, wessen Name mit wessen Worten und Arbeit verknüpft ist. Menschen, die einen Brief unterzeichnen, sollten wissen, unter welchen Namen sie erscheinen werden. Menschen, die Code schreiben, sollten in der Lage sein, ihre Namen direkt daneben zu finden.

**Wenn wir das 2022 von Gitea verlangen konnten, warum sollten wir heute nicht dasselbe von Forgejo verlangen?**

---

**Nachtrag**

Für die Recherche, die Auswertung des Materials, das Schreiben und die Übersetzung dieses Artikels habe ich intensiv mit GPT und anderen KI-Werkzeugen gearbeitet. Einen beträchtlichen Teil der hier beschriebenen Spuren haben diese Werkzeuge selbst aufgedeckt und weiterverfolgt. Dabei haben sie Belege gefunden und viele der Fragen aufgeworfen, denen ich hier nachgehe.

Falls ihr bei Forgejo mitarbeitet und wegen der hier angesprochenen Punkte Code, Dokumentation, Ankündigungen oder die Vergleichsseite ändern wollt, lest bitte zuerst euer eigenes [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md).

Vor allem Punkt eins.

> This includes content that you authored but was motivated by a suggestion of AI.

Selbst wenn ihr alles eigenhändig geschrieben habt, müsst ihr offenlegen, wenn der Anstoß dazu von einer KI kam.

**Nicht vergessen.**
