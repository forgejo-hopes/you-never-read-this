W październiku 2022 roku Gitea ogłosiła powstanie spółki. Kilka dni później zaczęto zbierać podpisy pod listem otwartym w imieniu społeczności Gitei. Dwa miesiące później ruszył projekt Forgejo. Tak tę historię zna zapewne większość z nas. W kolejnych latach w komunikatach i na blogu Forgejo przedstawiało swoje powstanie jako reakcję społeczności na komercjalizację Gitei i na to, co określało jako przejęcie kontroli nad projektem przez spółkę. Podkreślało rolę społeczności w zarządzaniu projektem, przejrzystość, wolność oprogramowania i niezależny od Gitei kierunek rozwoju.

Chciałem sprawdzić, ile z tego da się potwierdzić. Wróciłem więc do listu otwartego, protokołów wyborów, listy sygnatariuszy, komunikatów obu projektów i historii ich repozytoriów Git. Okazało się, że w rzeczywistości sprawy miały się zupełnie inaczej, niż sądzi większość z nas. Zacznijmy od początku.

## Część I — Jak to się zaczęło

### Dlaczego w projekcie Gitea powstała spółka?

W szóstym roku działalności Gitea próbowała już nagród (bounties), darowizn i grantów. Skąd indziej mogłaby znaleźć stały dochód dla osób utrzymujących to oprogramowanie?

[Ogłoszenie Gitea z 25 października 2022 r.](https://blog.gitea.com/open-source-sustainment/) dostarczyło praktycznego przykładu. Niektóre firmy były skłonne płacić za wsparcie, ale miały wewnętrzne regulacje zabraniające zawierania kontraktów z osobami prywatnymi. Firma mogłaby podpisać takie umowy i płacić maintainerom za wykonywaną pracę. Gitea stwierdziło, że zaproponowało już kilku maintainerom pracę na pół etatu i ma nadzieję przekształcić te etaty w pełny wymiar godzin.

W tym samym wpisie napisano, że Lunny Xiao przekazał już domeny i znaki towarowe Gitea nowej firmie. W ciągu kolejnych kilku dni pojawiły się 2 pytania. Czy Gitea potrzebuje firmy, aby płacić swoim deweloperom? I nawet jeśli tak, to dlaczego firma miałaby przejąć nazwę Gitea?

### Czy niewykorzystane 50 000 euro świadczy o tym, że Gitea miała pieniędzy pod dostatkiem?

31 października 2022 roku Loïc Dachary przedstawił zupełnie inne wyjaśnienie na [swoim osobistym blogu](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Stwierdził, że od samego początku otrzymywał wynagrodzenie za swoją pracę przy Gitea. Według jego oceny projekt nie miał żadnych problemów z opłacaniem deweloperów. Twierdził wręcz, że główni maintainerzy mieli aż tyle pieniędzy, iż mogli pozwolić sobie na rezygnację z 50 000 €. Oskarżył akcjonariuszy o wykorzystywanie kwestii zrównoważonego rozwoju jako przykrywki dla dążenia do maksymalizacji zysków.

Zapamiętajcie imię Loïc Dachary. Wrócimy do niego, gdy przejdziemy do podpisów. Najpierw prześledźmy te 50 000 €.

Kliknąłem w kwotę 50 000 €, która pojawiła się w poście na blogu Dachary. Przeniosło mnie to do [jego raportu z grantu z dnia 3 października 2022 r.](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981). Raport nie podaje żadnej kwoty. Wyjaśnia jednak, dlaczego prace utknęły w miejscu.

Więc skąd wzięła się ta kwota? Prześledziłem linki w raporcie, które prowadziły z powrotem do aplikacji. W sierpniu 2021 roku [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) szczegółowo opisywał plan ubiegania się o 50 000 € od NLnet na cele związane z federacją. Załóżmy, że masz konto na jednej witrynie i zauważasz błąd w projekcie hostowanym na innej. Pomysł polega na tym, aby umożliwić Ci zgłoszenie błędu i dołączenie do dyskusji przy użyciu istniejącego już konta, bez konieczności ponownego zakładania profilu. [Draft work plan](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) zakładał ten sam budżet. [Strona projektu w serwisie NLnet](https://nlnet.nl/project/Gitea/) potwierdza przyznanie grantu, ale nie podaje żadnych danych dotyczących kwoty przyznanej ani wypłaconej.

Adresaci nie byli pewni, czy znajdą na to czas. Propozycje pomocy przy dopisywaniu kolejnych deweloperów do grantu pozostały bez odpowiedzi aż do jego wygaśnięcia. Tu pojawia się dziwny wątek. Deweloperzy faktycznie [zdołali zmerdżować część prac przygotowawczych](https://github.com/go-gitea/gitea/pull/19133) jako wolontariusze, podczas gdy konkretne zadania objęte grantem pozostały nietknięte. Grant ten wygasł 1 października 2022 roku.

Chciałbym wiedzieć, dlaczego nikt nie odpowiedział na te oferty pomocy. Ale załóżmy, że formalności zostały dopełnione, a każde, nawet najdrobniejsze zadanie, zostało wykonane. **Kto w kolejnym roku zapłaciłby komuś za naprawianie błędów, przeglądanie patchy i odpowiadanie na zgłoszenia wsparcia?**

Gitea miała nadzieję, że kontrakty wsparciowe pomogą pokryć tę pracę. To, czy to by wypaliło, było zasadnym pytaniem. Własny raport Dachary dokumentuje problemy ze znalezieniem osób z wolnym czasem oraz z uzyskaniem odpowiedzi. Nie daje on żadnej wskazówki, czy ktokolwiek zrezygnował z grantu, ponieważ miał już wystarczająco dużo pieniędzy. Mówi nam jeszcze mniej o tym, czy akcjonariusze ukrywali chęć zysku.

### List otwarty do wybranych w głosowaniu władz projektu Gitea

Wracając do 27 października. List poruszył drugie pytanie, które pojawiło się w ogłoszeniu firmy. Co stanie się z domenami i znakiem towarowym Gitea?

[Otwarty list z października 2022 roku](https://gitea-open-letter.coding.social/) zaczyna się od słów „Dear Gitea Owners” („Drodzy Właściciele Gitea”). Jest on skierowany do [Lunny Xiao, Matti Ranta i Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). W Gitea „owner” („właściciel”) był rolą projektową, która podlegała wyborom co roku. Ta trójka została wybrana, aby sprawować tę funkcję w 2022 roku.

Pierwsze zdanie zaczyna się od słów „In the name of the Gitea Community who elected you last year” (W imieniu społeczności Gitea, która wybrała was w zeszłym roku) i przechodzi do powitania powołania firmy nastawionej na zysk.

Drugą połowę łatwo przeoczyć, jeśli słyszeliście tę historię jako opowieść o walce o komercjalizację Gitea. Autorzy listu byli w pełni pogodzeni z tym, że deweloperzy chcą zarabiać na życie. Tym, co ich uderzyło, było odkrycie w [ogłoszeniu nowej firmy](https://blog.gitea.com/open-source-sustainment/), że Lunny Xiao zdążył już przenieść domeny i znaki towarowe Gitea na jej rzecz. List zawierał 3 żądania.

1. Stwórz organizację non-profit należącą do społeczności Gitea.
2. Przenieść znak towarowy i domeny Gitea do niej.
3. Zmień nazwę firmy, aby uniknąć mylenia jej z organizacją non-profit.

List zakończono oceną tego, jak fatalnie przyjęto ogłoszenie. 28 października [samozwańczy maintainer Gitea](https://news.ycombinator.com/item?id=33374148) przyznał, że ogłoszenie zostało źle przeprowadzone, i nazwał list nadreakcją. Organizatorzy sami [odnotowali ten sprzeciw](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406). Nie mógł on jednak wypowiadać się w imieniu wszystkich maintainerów. Jego komentarz pokazuje, jak łatwo połączono ze sobą 2 pytania. Czy byłeś niezadowolony z ogłoszenia? Czy chciałeś zmiany nazwy firmy?

#### Od kiedy domeny i znak towarowy należały do społeczności?

[Według Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) od samego początku osobiście posiadał zarówno `gitea.io`, jak i `gitea.com`. W miarę rozwoju projektu zarejestrował znak towarowy Gitea, aby chronić markę.

Zanim list się ukazał, Gitea była popularnym projektem open source z ponad tysiącem kontrybutorów. Organizatorzy chcieli, aby domeny i znaki towarowe zostały przekazane fundacji non-profit, która jeszcze nie istniała. Chcieli nawet, aby Gitea Ltd zmieniła swoją nazwę.

Kiedy dokładnie społeczność stała się właścicielem tych zasobów? Kiedy projekt otrzymał swój pierwszy zewnętrzny contribution? Kiedy dołączył pierwszy maintainer? Kiedy liczba gwiazdek na GitHub osiągnęła określoną wartość?

Prześledziłem pierwszy przypis w liście, prowadzący do [wytycznych dotyczących kontrybucji obowiązujących w tamtym czasie](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Faktycznie przewidywały one coroczne wybory i przekazanie obowiązków nowo wybranym właścicielom projektu. Nie znalazłem jednak żadnego zapisu wymagającego od Lunny, aby wraz z tym przekazał swoje prywatne domeny oraz znaki towarowe.

Co oznaczało tutaj „ownership” (własność)? Wróciłem do [pierwszego szkicu Lunny’ego](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) z 4 listopada 2016 roku. Odchodzący właściciele musieli przekazać władzę swoim następcom. W następnym zdaniu napisano, że jeśli właściciel złamie zasady kontrybucji, kontrybutorzy mogą zrobić fork (fork) projektu i kontynuować prace.

Zatem pierwszą osobą, która wspomniała o forku w tym dokumencie, był sam Lunny. [Recenzent zasugerował](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612), aby pozostali właściciele odebrali status sprawcy. [Wersja scalona tego dnia](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) zawierała już tę zmianę. Miesiąc później, gdy Gitea [wyjaśniła własne odejście od Gogs](https://blog.gitea.com/welcome-to-gitea/), pytania, jakie to wzbudziło, dotyczyły tego, kto może pisać do repozytorium i kto decyduje o tym, które kontrybucje przyjąć.

To właśnie [PR #631](https://github.com/go-gitea/gitea/pull/631), scalony 10 stycznia 2017 roku, [zmienił sformułowanie](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) z przekazania władzy na zrzeczenie się własności. Taką właśnie treść autorzy listu znaleźli w 2022 roku. Jeśli jednak doczyta się zdanie do końca, okaże się, że odbiorcami są wciąż nowo wybrani właściciele. Klauzula nie wymienia ani domen, ani znaku towarowego, i nie wskazuje żadnej organizacji non-profit, która miałaby je przejąć.

Projekty open source bywały już w sytuacjach, gdy nad ich znakami towarowymi i domenami obejmowały kontrolę organizacje non-profit. W 2021 roku Mozilla [przekazała znaki towarowe i zasoby infrastrukturalne Rust nowo powstałej Rust Foundation](https://rustfoundation.org/media/hello-world/).

Więc propozycja powołania organizacji non-profit wydała mi się zupełnie zwyczajna.

Zastanowiła mnie zmiana sformułowania. W [liście otwartym](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) była mowa o przekazaniu domen i znaku towarowego („transferred”). W [projekcie apelu o podpisanie listu](https://codeberg.org/forgejo/gitea-open-letter/issues/5) organizatorzy domagali się już ich zwrotu („given back”).

**Przekazać coś społeczności a zwrócić jej to, co do niej należało, to dwie różne rzeczy.**

Jeden to propozycja dotycząca tego, kto powinien od teraz zarządzać tymi zasobami. Drugi pozostawia wrażenie, że społeczność kiedyś je posiadała, a ktoś im je po prostu odebrał.

Przejrzałem [ogłoszenie o starcie Gitea](https://blog.gitea.com/welcome-to-gitea/), [dokumentację wyborczą](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) oraz [wytyczne dotyczące współtworzenia](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Wciąż nie znalazłem żadnej informacji o tym, by społeczność kiedykolwiek posiadała te domeny i znak towarowy, ani by prosiła Lunny o ich trzymanie w jej imieniu.

#### Czy Gitea w końcu odpowiedziała?

30 października Lunny i techknowlogick [napisali na oficjalnym blogu Gitea](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), że transfer został dokonany, a właściciele projektu będą nadal głosować w sprawach finansowania i kierunku rozwoju. Ich wpis odnosił się do obaw społeczności. Nigdy jednak nie wspomniano w nim o liście, pośrednikach ani o decyzji akcjonariuszy dotyczącej 3 żądań.

Relacja o pośrednikach pochodzi z [aktualizacji organizatorów listu z 30 października](https://gitea-open-letter.coding.social/updates/). **Twierdzili oni**, że doszło do dyskusji, a akcjonariusze nie zgodzili się z żądaniami. Nie znalazłem żadnego oświadczenia ze strony Gitea, które potwierdzałoby taką wersję tych rozmów.

W [oświadczeniu końcowym](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) sami organizatorzy przyznali, że doszło do rozmów. Jednakże sformułowanie „the shareholders of Gitea Ltd do not agree to the demands” (akcjonariusze Gitea Ltd nie zgadzają się na żądania) zmieniło się w „Gitea Ltd decided to ignore the demands” (Gitea Ltd zdecydowała się zignorować żądania). To, że akcjonariusze odrzucają żądania, to jedno. Zignorowanie ich to drugie.

Czy wpis odpowiedział na wszystkie 3 żądania punkt po punkcie? Nie. Ale Gitea publicznie wyjaśniło, kto posiada domeny i znak towarowy oraz kto będzie decydował o kierunku projektu. Organizatorzy nawet podlinkowali ten wpis w swoim oświadczeniu końcowym. **Ich własne logi rejestrują niezgodę. Ich oświadczenie końcowe powołuje się na publiczną odpowiedź. Jakie mieli dowody na to, że firma „decided to ignore the demands” (postanowiła zignorować żądania)?**

Klikając w link w zakończeniu, traficie na oficjalnego bloga Gitea. Aby jednak podpisać list w imieniu społeczności Gitea, trzeba było wyjść poza własne repozytorium Gitea i odnaleźć organizację o nazwie SocialCoding na innej platformie.

## Część II — Kto przemawia w imieniu społeczności Gitei?

### Dlaczego podpisy w imieniu społeczności Gitei zbierano na Codebergu?

Gdybyś chciał podpisać się pod tym listem, [instrukcje z 27 października](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) przekierowałyby Cię do Codeberg. Proszono Cię o dopisanie swojego nazwiska do pliku i otwarcie pull requesta w `SocialCoding/gitea-open-letter`. Lista była tam utrzymywana, poza repozytorium Gitea na GitHubie. **Nie musiałeś wykazywać, że kiedykolwiek przyczyniłeś się do rozwoju Gitea.**

Gdybym śledził Gitea przez jej repozytorium na GitHubie i oficjalne forum, to skąd miałbym wiedzieć, że grupa o nazwie SocialCoding zbiera podpisy w imieniu mojej społeczności na innej platformie?

Jeden szczegół w [projekcie zaproszenia](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) przykuł moją uwagę. Autor pracował codziennie z kodem Gitea, ale nie posiadał konta na GitHubie. Miejcie to na uwadze.

To wyjaśnia, dlaczego jedna osoba mogła mieć problem z otwarciem pull requesta na GitHubie. Jednak organizatorzy prosili o wsparcie całą społeczność Gitea. Jak zamierzali dotrzeć do ludzi, którzy śledzili projekt wyłącznie na GitHubie?

Organizatorzy próbowali skontaktować się z kontrybutorami Gitea. [Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) prosił, aby przed publicznym ogłoszeniem skontaktować się z osobami, które ostatnio dokonywały commitów. Kandydaci zostali uszeregowani według liczby commitów z ostatnich 3 miesięcy, co wykluczyło osoby, które zdaniem autora były zaangażowane w firmę. Autor zasugerował również kontakt z dawnymi uczestnikami wyborów. Następnego dnia, [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) prosił zwolenników o szerzenie informacji i wzajemne wspieranie swoich postów.

Plan działań komunikacyjnych został spisany w październiku 2022 roku i odnosił się do osób, które brały udział w „zeszłorocznych wyborach”. To głosowanie odbyło się w [grudniu 2021](https://github.com/go-gitea/gitea/issues/17872) i służyło wyłonieniu właścicieli na rok 2022. Link zawarty w planie prowadzi jednak do [głosowania z grudnia 2020](https://github.com/go-gitea/gitea/issues/13801). „2021” w jego tytule odnosi się do kadencji.

Ile osób odpisało? Po południu 28 października [jeden z organizatorów zameldował](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) otrzymanie pojedynczej odpowiedzi i zapowiedział wysyłkę kolejnej partii e-maili. [Ktoś inny zaoferował pomoc w kontaktowaniu się z kontrybutorami](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). To był raport z postępów jednej osoby, który niewiele mówi nam o ogólnym odzewie.

Lista podpisów stanowi przydatny punkt odniesienia. Kiedy organizatorzy [dodali dopisek „DRAFT”](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea) wieczorem 27 października, [znajdowało się tam już 6 nazwisk](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). Do czasu, gdy następnego dnia [usunęli ten nagłówek](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6), [było ich 9](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). Trzy postulaty zawarte w liście nie uległy zmianie przez cały ten czas.

Organizatorzy mieli pełną swobodę w wyborze miejsca i decydowaniu o tym, kogo zaprosić w pierwszej kolejności. Ale ilu ludzi nigdy nie zobaczyło zaproszenia? Lista mówi nam jedynie o tych, którzy zdecydowali się podpisać. Nie powie nam jednak, ilu kontrybutorów w ogóle dowiedziało się o liście, ilu odmówiło lub co czuli pozostali.

### Ile osób, które wzięły udział w głosowaniu, podpisało list?

List otwiera przywołanie społeczności, która rok wcześniej wybrała właścicieli Gitea. Wyniki głosowania wciąż są publiczne.

Kto mógł głosować w wyborach, o których wspomina list? [Przewodnik dla kontrybutorów obowiązujący w tamtym czasie](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) mówił, że wszyscy kontrybutorzy mogą głosować. Jednak pierwszy akapit [ogłoszenia wyborczego z grudnia 2021 roku](https://github.com/go-gitea/gitea/issues/17872) stwierdzał, że tylko maintainerzy mogą głosować lub kandydować w wyborach.

W [grudniu 2021 roku podczas wyborów](https://github.com/go-gitea/gitea/issues/17872) wyborcy wskazywali swoje wybory w komentarzach na GitHubie. Przed [opublikowaniem wyników](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847) policzyłem 25 kart do głosowania. Jeden użytkownik wymienił tych samych 3 kandydatów [1 grudnia](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) oraz [29 grudnia](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208).

<details>
<summary>Skąd 25 komentarzy z głosami, skoro głosowano z 24 kont?</summary>

Zsumowałem głosy. Licząc wszystkie 25 komentarzy, lunny i zeripath otrzymali po 23 głosy, a techknowlogick 22 – czyli dokładnie takie same wyniki, jakie ogłosiła Gitea. Licząc każdy profil tylko raz, otrzymujemy 22, 22 i 21. Czwarta lokata miała 3 głosy, więc niezależnie od sposobu liczenia wygrały te same 3 osoby. **To oznacza, że mamy 24 unikalne konta głosujące.**

Zestawienie tych kont z [listą maintainerów z tamtego okresu](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) ujawniło pułapkę. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) nie widnieje na niej. Otwórzcie [PR, w którym dodał się do listy](https://github.com/go-gitea/gitea/pull/1229/files), a znajdziecie go pod nickiem geek1011. Kolejny głos oddał [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). To nazwisko [pojawiło się w rejestrze w kwietniu 2023](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), a mimo to ktoś przywitał go słowami [„Welcome back!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860). Na podstawie samej tej listy nie jestem w stanie ustalić jego statusu w dniu wyborów. Tę samą ostrożność należy zachować wobec listu. Nazwisko, którego nie potrafię dopasować, może należeć do kogoś, kto ma długą historię w projekcie.

</details>

**Z 24 kont, które publicznie oddały głos, potrafiłem dopasować do podpisów tylko jedno, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted zagłosował na lunny, techknowlogick i zeripath – te 3 osoby, do których list miał się później zwrócić.

Dziesięć miesięcy później, gdy list zaczął krążyć, [lista maintainerów](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) obejmowała 52 osoby. Byłem w stanie przypisać dwie z nich do podpisów, [Gusted](https://github.com/go-gitea/gitea/pull/17581) oraz [noerw](https://github.com/go-gitea/gitea/pull/13997), co stanowi 3.85% zespołu. W wątku wyborczym nie znalazłem żadnego głosu od noerw.

A co z kolejnym sygnatariuszem, qwerty287? Gitea zaakceptowała [34 ich PR-y](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) w ciągu roku. Ale [dołączenie do zespołu maintainerów](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) wymagało złożenia aplikacji lub otrzymania zaproszenia oraz przejęcia odpowiedzialności za code review. Żadna liczba zmergowanych patchy nie wprowadza cię do tego zespołu automatycznie. Nie udało mi się znaleźć qwerty287 na liście.

Nawet gdyby zagłosował każdy kontrybutor, wybory i tak rozstrzygnęłyby jedynie o tym, kto będzie zarządzał Gitea w kolejnym roku. Dziesięć miesięcy później list wezwał do przekazania domen i znaków towarowych organizacji non-profit. Można by policzyć każdy głos w tamtych wyborach i wciąż nie mieć pojęcia, ilu kontrybutorów poparło to żądanie.

Organizatorzy w swoim [projekcie zaproszenia](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) ujęli to całkiem trafnie. Grupa deweloperów i użytkowników Gitea napisała list. To pasuje do dowodów. **„A group of Gitea developers and users wrote this letter” („Grupa deweloperów i użytkowników Gitea napisała ten list”) oraz „we write in the name of the Gitea Community” („piszemy w imieniu społeczności Gitea”) to dwie różne tezy. Pierwsza mówi nam, kto go napisał. Druga domaga się wyjaśnienia, kto upoważnił ich do przemawiania w imieniu społeczności.**

### Czy udział w 16,34% commitów uprawnia do wypowiadania się w imieniu wszystkich współtwórców?

[Archiwum z 29 października](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) zawiera 44 nazwiska. [Ostateczna lista](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) ma ich 49. [Gitea raportowała](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) wówczas ponad 1,000 kontrybutorów. Nawet jeśli każdy podpis należałby do innego kontrybutora, to stanowi to **mniej niż 4.9%** tej grupy.

Tu pojawia się zasadny zarzut. A co, jeśli tylko garstka maintainerów podpisała list, ale to osoby wymienione w piśmie wykonały większość pracy?

Samo liczenie głosów pomija coś istotnego. Niektóre z tych nazwisk należały do osób, które tydzień w tydzień pisały kod dla Gitea. Chciałbym usłyszeć, co one myślą o przyszłości projektu.

W całej grupie 12 wpisów pasuje do autorstwa lub współautorstwa w [historii Gitea sprzed listu](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353). Sama ta historia nie może nam powiedzieć, kto jeszcze pomagał przy tłumaczeniu, testowaniu czy dyskusji. Te nazwiska pojawiają się w 369 z 9 698 commitów typu non-merge od czasu rozwidlenia z Gogs, czyli w 3.80%. Jeśli zawęzimy okno do roku poprzedzającego list, udział na głównym branchu wzrasta do **302 z 1,848 commitów, czyli 16.34%**.

Jak szeroko to przedsięwzięcie rozłożyło się wśród sygnatariuszy?

| W roku poprzedzającym list | Commity | Udział w sumie 1,848 commitów |
| --- | ---: | ---: |
| Przynajmniej jeden pasujący sygnatariusz | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Przynajmniej jeden z użytkowników: Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) lub [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Pozostali sygnatariusze, bez żadnego z tych trzech | 30 | 1.62% |

Gusted został wymieniony jako autor w 198 commitach, a jako współautor w kolejnych 27. Licząc każdy wspólny commit tylko raz, **dziewięć na dziesięć z 302 commitów przypisanych sygnatariuszom angażowało przynajmniej jedną z tych 3 osób.**

<details>
<summary>Jaki był wkład pierwszych dziewięciu sygnatariuszy? A jeśli policzyć scalone PR-y?</summary>

Pamiętacie te 9 nazwisk, które widniały na liście, gdy zniknął nagłówek „DRAFT”? Samo tych 9 osób odpowiadało za 255 z 1 848 commitów z poprzedniego roku, czyli za 13,80%. Gdy lista urosła z 9 do 49 nazwisk, liczba commitów, które udało mi się dopasować, wzrosła ze 255 do 302.

40 późniejszych wpisów odpowiadało 54 commitom. Dlaczego łączna liczba wzrosła tylko o 47? W 7 commitach wystąpili przedstawiciele obu grup. Weźmy [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). Jego autor, Gusted, był ósmą osobą na liście listu otwartego. Współautor, Felipe Sologuren, był piętnasty. Obaj dołożyli swoją cegiełkę. Commity liczą się tylko raz.

Pull requesty opowiadają niemal tę samą historię. W ciągu tamtego roku GitHub odnotował [2,112 scalonych PR-ów](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) w gałęziach Gitea. [Gusted otworzył 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 otworzył 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287), a [noerw otworzył 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). Razem daje to 304, czyli 14.4%. Backport może mieć własny PR, więc te liczby liczą co innego niż commity na głównej gałęzi.

</details>

Gdybym chciał wiedzieć, czy Gusted zna się na kodzie źródłowym Gitea, te 225 commitów byłoby dość przekonującym dowodem. Ale ilu ludzi chciało, żeby firma zmieniła nazwę? **Podpis Gusted mówi mi tylko, jakie zdanie miała ta 1 osoba. Mógłbym przeanalizować wszystkie 225 commitów i nadal nie dowiedzieć się niczego o tym, jakie zdanie na ten temat miała 2 osoba.**

Więc kiedy czytam „In the name of the Gitea Community” („W imieniu społeczności Gitea”), wciąż mam pytanie. Jak praca nad 16.34% commitów daje sygnatariuszom prawo do mówienia w imieniu wszystkich kontrybutorów? Niektórzy z osób, które nie podpisały listu, mogli się z nim wręcz zgadzać. Inni mogli się nie zgadzać. Aby to sprawdzić, musielibyśmy ich po prostu zapytać.

Po przeliczeniu commitów wróciłem na górę listy. Pamiętacie blogera, który twierdził, że Gitea ma nadmiar gotówki?

[Pierwszym podpisem](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) był podpis Loïc Dachary’ego. To on napisał również [pierwszy szkic](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Potem natknąłem się na starszy wpis na jego blogu zatytułowany [„Dlaczego usunąłem swoje konto na GitHubie”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### Jak on kontynuował wkład w Gitea po usunięciu swojego konta na GitHubie?

Ten post pochodził z 2018 roku. Może założył inne konto? Znalazłem [odpowiedź, którą napisał do Lunny 14 czerwca 2022](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). Stwierdził, że mógł przeoczyć ostatnie wydarzenia, ponieważ nie posiada konta na GitHubie.

To brzmiało znajomo. Projekt zaproszenia na Codeberg figuruje teraz jako napisany przez Ghost, więc podobna fraza nie pozwoli zidentyfikować autora.

Weźmy pod uwagę profil Dachary na Codeberg. [Migawka z marca 2023](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) oraz [migawka z 23 sierpnia 2024](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) pokazują Loïc Dachary i datę dołączenia 15 kwietnia 2021. Kiedy w grudniu 2026 sprawdziłem [tę samą nazwę użytkownika](https://codeberg.org/api/v1/users/dachary), data utworzenia konta brzmiała 4 października 2026.

Jego [styczeń 2024 proposal to change his team memberships](https://codeberg.org/forgejo/governance/pulls/66) figuruje teraz jako napisany przez Ghost. [Commit w repozytorium Git](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) wciąż nosi nazwisko Loïc Dachary’ego. Same dzisiejsze nazwy użytkownika nie są w stanie powiedzieć mi, kto napisał zaproszenie lub kto obecnie używa tego handle na Codeberg.

Więc jak on wprowadził kod do Gitea? Znalazłem [nazwisko Dachary w historii Git samej Gitea](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Niecałe 3 tygodnie po swojej odpowiedzi do Lunny, Gitea zmergowała commit dodający testy dla migracji repozytoriów. W ostatniej linii wiadomości znalazłem `Co-authored-by: Loïc Dachary`.

Przejrzałem historię Gitea sprzed listu. **12 commitów** wymieniało go jako współautora.

<details>
<summary>Które pull requesty odpowiadają 12 kredytom współautorstwa Dachary’ego?</summary>

Te commity w głównym branchu Gitea wymieniały Dachary jako `Co-authored-by` aż do 26 października 2022 roku. Pogrupowanie ich według kont, z których otwierano każdy pull request, pokazuje, w jaki sposób ta praca trafiła na GitHub.

- Pięć otwartych przez realaravinth, [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Siedem otwartych przez singuliere, [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

W przypadku #18124 nazwisko Dachary’ego widnieje w polu Signed-off-by, ale nie ma go na liście współautorów. Ten commit nie wchodzi więc w skład wspomnianej dwunastki. Nad jednym pull requestem może pracować kilka osób, a z liczby commitów nie dowiemy się, kto ile zarobił.

</details>

Odpowiedź znajdowała się tuż przed oczami w [#20121](https://github.com/go-gitea/gitea/pull/20121), czyli pull requeście stojącym za tym lipcowym commitem. Konto, które go otworzyło, to realaravinth. Pierwsze zdanie przypisuje zasługi Dachary z ForgeFriends, a kolejne linkuje do oryginalnej zmiany. Wskazuje ono na [własną instancję GitLab ForgeFriends](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52.

Cofnąłem się o kilka miesięcy. W [#18124](https://github.com/go-gitea/gitea/pull/18124) realaravinth wyraźnie zaznacza, że przesyła patcha w imieniu Dachary’ego. W [scalonym commicie](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22) nazwisko Dachary’ego pojawia się pod `Signed-off-by`. Gdyby liczyć same autorstwa współtwórców, to by umknęło.

Więc ktoś inny otwierał dla niego pull requesty. Wyszukałem realaravinth i znów wylądowałem na [liście podpisów](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **Pierwszym nazwiskiem był Loïc Dachary, który napisał patcha. Drugim był Aravinth Manivannan, który go przesłał.**

#### Czym był ForgeFriends?

ForgeFriends miało umożliwić deweloperom korzystającym z różnych platform wspólną pracę nad tym samym kodem, zgłoszeniami i poprawkami. Na [forum Gitea](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406) Dachary wyjaśnił, jak doprowadziło go to do pracy nad formatem migracji oraz lustrzanym odbiciem projektów w Gitea.

Czy ForgeFriends używało Gitea do hostowania swojego kodu? Właśnie prześledziłem ścieżkę patcha aż do GitLab. [Ogłoszenie o webinarze ze stycznia](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) wyjaśniało, że ForgeFriends używało Gitea jako biblioteki oprogramowania. Autor, Arnold Schrijver, był 4. sygnatariuszem listu. Dokonał on również [pierwszego commita w repozytorium listu](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

Ponownie przejrzałem [listę podpisów](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). Kilka z pierwszych 8 nazw brzmiało znajomo.

- Po pierwsze, Loïc Dachary. Pisał kod dla ForgeFriends i nakreślił jego [plany rozwoju](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852).
- Po drugie, Aravinth Manivannan. On [przesyłał patche do Gitea w imieniu Dachary’ego](https://github.com/go-gitea/gitea/pull/18446).
- Po czwarte, Arnold Schrijver. On [pomógł zorganizować to webinarium](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Po piąte, Anthony Wang. Linki w raportach ForgeFriends za [marzec](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) i [czerwiec](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) doprowadziły mnie do [commita w Gitea dotyczącego federacji](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) o tej samej nazwie. Nie byłem w stanie bezpośrednio powiązać tych 2 kont, więc pominąłem go w zestawieniu.
- Ósmym jest Gusted. On [ocenił bibliotekę do federacji](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) i pojawił się w [lipcowej dyskusji na temat nowego wniosku o grant](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823).

Wszystko to wydarzyło się, zanim Gitea ogłosiła powstanie firmy. 4 z pierwszych 8 sygnatariuszy było już zaangażowanych w rozwój, wydarzenia lub dyskusje dotyczące finansowania ForgeFriends.

**Myślałem, że sprawdzam podpisy pod listem od społeczności Gitea. Jak to się stało, że skończyłem na lekturze czegoś, co brzmiało jak miesięczny raport ForgeFriends?**

To, co ostatecznie wyjaśniło te relacje, to [strategia rozwoju Dachary, opublikowana 28 sierpnia](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). Przyznał on, że realaravinth i singuliere przesyłali mu patche. Opisał ForgeFriends bardziej precyzyjnie jako **długofalowy fork Gitea**.

[Przewodnik dotyczący utrzymania](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) pokazuje, co to oznaczało w praktyce. Za każdym razem, gdy ForgeFriends zaciągało nowy kod Gitea, musiało ponownie nakładać własne zmiany. Według [raportu z 21 października](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/), działo się to co tydzień. Zaakceptuj jeden patch upstream, a będziesz mieć o jeden patch mniej do utrzymania w przyszłym tygodniu.

Brzmi znajomo? W swoich początkach Forgejo również [co tydzień doganiało gałąź development Gitea](https://gitea-open-letter.coding.social/updates/) w ten sam sposób.

Dachary miał nadzieję, że z czasem większość zmian zostanie scalona z Gitea. Okazało się jednak, że zaakceptowanie zmian architektonicznych upstream jest trudne. Zmienił więc plany, przenosząc prace nad formatem wymiany danych F3 do osobnego pakietu, aby ograniczyć liczbę zmian, które Gitea musiałaby przyjąć.

Jego ocena poszła o krok dalej. W jego mniemaniu nawet małe kroki w stronę zmian architektonicznych były nieosiągalne, chyba że kod napisałby właściciel lub ktoś z uprawnieniami do merge'owania. Tymczasem Gitea zmerdżowała ten pierwszy krok, który przytoczył, jeszcze w marcu. [Importowane issue mogły teraz zachować swoje oryginalne ID](https://github.com/go-gitea/gitea/pull/18446). [Własny raport ForgeFriends](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) wskazywał, że 7 tygodni dyskusji to całkiem normalna kwestia przy zmianie, która dodawała tabelę w bazie danych. Zapamiętanie ID to jednak daleka droga od pełnej, dwukierunkowej synchronizacji. Gdzie zatem utknęły kolejne kroki?

#### Co się stało z tą tabelą?

Szukałem tabeli po nazwie `ForeignReference`. Kolejnym miejscem, w którym się pojawiła, była dyskusja na temat aktualizacji bazy danych.

[6 września 2022](https://github.com/go-gitea/gitea/issues/21086) roku użytkownik zgłosił, że jego klaster MySQL wymaga posiadania klucza głównego w każdej tabeli. Aktualizacja Gitea napotkała na tabele, których ten klucz nie posiadały. [26 października](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515) ten sam użytkownik powrócił z informacją, że nadal nie może przeprowadzić aktualizacji.

Następnego dnia [Lunny nazwał tabelę](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). Była to ta dodana w marcu, aby śledzić numery issue na oryginalnej stronie. Trzy minuty później [wxiaoguang zapytał](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430), do czego służy ta tabela. Skoro nic jeszcze od niej nie zależało i nikt nie wiedział dokładnie, jak jej używać, to czy można by ją usunąć i przywrócić, gdy będzie potrzebna?

Około 8 i pół godziny później Dachary napisał [pierwszy szkic listu otwartego](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Nie wiem, czy widział tamten komentarz. To, czego dowiedziałem się z dyskusji toczącej się przez kolejne kilka tygodni, to miejsca, w których projekt napotkał problemy projektowe.

[wxiaoguang podał przykład](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). Witryna A wysyła issue do witryny B, która przekazuje go dalej do witryny C. Każda witryna nadaje własne numery. Teraz B zostaje wyłączona. Jeśli jedyne, co posiada C, to numer nadany przez B, to w jaki sposób ma odnaleźć oryginalny issue na A?

Jeden z jego późniejszych komentarzy nie obronił się, gdy sprawdziłem kod. Stwierdził, że Gitea [zapisała dane do tabeli, ale nigdy ich nie odczytała](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). W tamtym czasie [ładowanie szczegółów issue](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) [wykonywało zapytanie do tej tabeli](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Wyszukanie numeru B wciąż nie powiedziało by C, jak wznowić synchronizację z A.

Kto chciał zachować tabelę?

17 listopada [Lunny wyjaśnił](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965), że przyszłe prace nad federacją będą tego wymagały. 4 grudnia [zeripath opublikował patcha](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971), aby dodać brakujący klucz główny. Jeszcze 23 grudnia [Lunny sugerował](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721), aby najpierw zmergowali poprawkę, a kwestię usunięcia tabeli omówili w osobnym PR.

Następnie [kolejny test nie przeszedł podczas przebudowywania tabeli](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [porzuciła go tego dnia](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo przejęło [dokładnie ten sam commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Przyjrzyjcie się jeszcze raz tym dwóm nazwom: Lunny i zeripath.

**List otwarty został skierowany do [trzech właścicieli Gitea](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Jeden z nich wyjaśniał, dlaczego tabela wciąż jest potrzebna. Inny zdążył już napisać poprawkę.**

### Co oznaczało powstanie nowej firmy Gitea dla ForgeFriends?

Szukałem wyjaśnienia tych 12 commitów. Kiedy wróciłem do posta Dachary’ego o strategii z sierpnia, znalazłem go dyskutującego o firmie Gitea, zanim jeszcze została ona publicznie ogłoszona.

Dachary wspomniał, że początkowo zakładał, iż Gitea jest prowadzona przez wolontariuszy bez wsparcia ze strony jakiejkolwiek firmy. Napisał również, że jeden z właścicieli projektu przekazał mu poufnie, iż ludzie zbierają fundusze na założenie firmy usługowej opartej na Gitea. **Do sierpnia słyszał już o planach powołania firmy.** Nie stwierdził jednak, że wie, iż domeny i znaki towarowe przejdą na jej własność.

Miesiąc wcześniej [przedstawił na forum Gitea osobny projekt o nazwie Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541). Zaprosił 3 właścicieli projektu do rozważenia dołączenia Gitea i opisał plan przeznaczania 25% przychodów na zależności, w tym Gitea. Hostea oferowała hosting i usługi. ForgeFriends pracowali nad współpracą między platformami.

Ten kontekst zmienił sposób, w jaki czytam ten list. Jeśli twoja własna praca zależy od trzymania ręki na pulsie Gitea co tydzień, to kwestia tego, kto decyduje o akceptacji zmian upstream, ma ogromne znaczenie. Dachary napotkał jednak te trudności jeszcze przed ogłoszeniem. Moment, w którym to nastąpiło, utrudnia przypisanie wszystkiego komercjalizacji.

#### Kto zapłacił Dachary?

To przywróciło mnie do pytania, które zawiesiłem nad jego wpisem z 31 października. Dachary stwierdził, że od samego początku otrzymywał wynagrodzenie za swoją pracę przy Gitea. Biorąc pod uwagę pochodzenie tych patchy, zastanawiałem się, co znajdę w dokumentacji finansowej ForgeFriends.

Jego [ujawnienie informacji o finansowaniu z 9 stycznia 2022](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) nakreśla jego plany na ten rok. Chciał pracować na pełny etat nad ForgeFriends. Jego pracodawca, Easter Eggs, mógł pokryć około 6 miesięcy jego pensji. Planował [opłacić pozostałe 6 miesięcy samodzielnie](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). [Lutowy raport](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) projektu określił to jako finansowanie pośrednie.

Skąd jego pracodawca wziął pieniądze? Dachary przywołał francuską ulgę podatkową na badania i rozwój (CIR) oraz grant od NLnet na [Storing Efficiently Our Software Heritage](https://nlnet.nl/project/SWH-Retrieval/). Część prac nad formatami wymiany danych pokrywała się z ForgeFriends. Ten grant był oddzielny od 50 000 €, o których wspominał w swoim październikowym wpisie na blogu.

Zatem tak, on przyczynił się do rozwoju Gitea. Jego plany finansowania nie mówią nam, kto zapłacił za każdy konkretny patch. **Nawet jeśli jego pracodawca chętnie płacił mu za tę pracę, to co to nam mówi o zdolności Gitea do utrzymywania maintainerów na liście płac?**

## Część III — Jak z listu otwartego zrodził się nowy projekt

### Dlaczego strona nadal się zmieniała, gdy widniały już na niej podpisy?

Podążenie za pierwszym nazwiskiem na liście skierowało mnie z powrotem do samego listu. Wiemy, kto podpisał. Ile z tego, co widzimy dziś na stronie, było tam w momencie ich podpisywania?

Zazwyczaj najpierw kończy się pisać list otwarty, a dopiero potem prosi się ludzi o podpisanie się pod nim. W momencie, gdy zebrano większość podpisów, najważniejsze fragmenty na tej stronie nie były jeszcze nawet napisane.

Zacząłbym od [migawki z 29 października](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/). [Dzisiejsza strona](https://gitea-open-letter.coding.social/) otwiera się ogłoszeniem, że Forgejo jest już live.

Wróciłem do [ostatniej wersji listu sprzed dodania przez organizatorów decyzji o forku](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). Miała ona już **47 podpisów**. Wzywała właścicieli Gitea do założenia non-profit zarządzanego przez społeczność, przekazania mu znaków towarowych oraz domen i zmiany nazwy firmy. Nigdzie nie proszono nikogo o poparcie forka.

[30 października organizatorzy opublikowali osobne oświadczenie końcowe](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). Stwierdzili, że list zakończył się niepowodzeniem, a jedyną pozostałą opcją jest fork pod nową nazwą. Następnego dnia [umieścili to oświadczenie nad listem](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). 16 listopada [ogłosili nazwę Forgejo](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) i [odnotowali zgodę Codeberg na hostowanie projektu](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). 15 grudnia [umieścili ogłoszenie o starcie powyżej oświadczenia końcowego](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Nawet w [ostatniej wersji](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) prośba o podpisanie listu wciąż brzmiała tak, jakby zachęcała ludzi do wsparcia „tego otwartego listu”.

[Pierwszy miesięczny raport](https://forgejo.org/2022-12-26-monthly-update/) Forgejo podaje precyzyjną datę ogłoszenia: 15 grudnia 2022. Relacje z [drugiej](https://forgejo.org/2024-10-monthly-update/) i [trzeciej](https://forgejo.org/2025-10-monthly-report/) rocznicy wskazują oba razy na październik i linkują do listu otwartego.

**Myślę, że to przebiegły sposób na zaprezentowanie listu otwartego.**

Wszystkie 3 postulaty wciąż tam są, a podpisy znajdują się dokładnie w tym samym miejscu co wcześniej. Jednak jeśli otworzycie stronę dzisiaj, pierwszą rzeczą, jaką zobaczycie, jest ogłoszenie o uruchomieniu Forgejo. Przewijając niżej, traficie na decyzję o forknięciu projektu. Dopiero potem docieracie do oryginalnego listu i tych 49 nazwisk.

Gdybym nie przejrzał historii Gita, skąd miałbym wiedzieć, że 47 tych nazw widniało tam już zanim ktokolwiek dodał decyzję o forku?

Łatwo tu o prześlizgnięcie się z jednego twierdzenia w drugie. Stwierdzenie „Ci ludzie poprosili Gitea o przekazanie domen i znaku towarowego organizacji non-profit” może z łatwością zmienić się w „Ci ludzie poparli naszą decyzję o rozpoczęciu prac nad Forgejo”.

Podpisy potwierdzają pierwsze twierdzenie. Co potwierdza drugie?

Gdyby celem było trzymanie czytelników na bieżąco, to dlaczego nie umieszczono aktualizacji pod podpisami i nie podpisano ich własnymi nazwiskami organizatorów? Wtedy od razu wiedzielibyśmy, kto stoi za czym.

**Nie masz prawa zabrać mojego podpisu dzisiaj, by jutro decydować o tym, co jeszcze zostanie pod nim dopisane.**

### Jak „przejęcie kontroli” stało się powszechnie uznanym faktem?

15 grudnia [Forgejo wystartowało](https://forgejo.org/2022-12-15-hello-forgejo/) pod opieką Codeberg e.V., który ma zarządzać domenami i znakami towarowymi. W ogłoszeniu powiedziano, że list „remained unanswered” (pozostał bez odpowiedzi). Jeśli organizatorzy znali stanowisko udziałowców, o czym świadczy ich październikowe sprawozdanie, to dlaczego o tym nie wspomnieli? Czytelnicy mogą łatwo odnieść wrażenie, że zapadła cisza. To, czy ktokolwiek wysłał na list formalną odpowiedź, jest osobnym pytaniem.

[Oświadczenie końcowe](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) idzie jeszcze dalej. Twierdzi ono, że Gitea potwierdziła, iż firma miała „total control” (pełną kontrolę) nad projektem. Idąc za cytatem, trafiamy na odpowiedź Gitea z 30 października. Przekazanie to dało firmie znaczącą władzę nad marką. W poście powiedziano również, że właściciele projektu zachowają prawo do głosowania. Nie stanowi to jednak dowodu na przypisanie Gitea twierdzenia o „total control” (pełnej kontroli).

Sformułowania zmieniły się w ciągu zaledwie kilku godzin. 30 października o 10:47 CET [notatki robocze organizatorów](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) traktowały kontrolę korporacyjną i finansowanie venture capital jako ewentualność, na którą należy się przygotować. Do 17:02 CET w konkluzji stwierdzono, że kontrola została potwierdzona. [Log z tego samego dnia](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) mówi natomiast, że akcjonariusze nie doszli do porozumienia. To jest ta sama wymiana zdań, którą widzieliśmy wcześniej. Brak zgody z kimś, ignorowanie go i przejęcie kontroli nad projektem to trzy różne twierdzenia. Post nie potwierdził również finansowania venture capital.

I tu ścieżka cytowań robi się ciekawa. [Wpis powitalny Codeberg](https://blog.codeberg.org/codeberg-launches-forgejo.html) odniósł się do drugiego posta Gitea, ale w kwestii roszczenia dotyczącego przejęcia linkował do listu otwartego. [Pierwszy raport miesięczny Forgejo](https://forgejo.org/2022-12-26-monthly-update/) stwierdzał, że Gitea Ltd potwierdziła przejęcie. Jego link prowadzi z powrotem do konkluzji organizatorów. [Rok później](https://forgejo.org/2023-11-monthly-update/) przejęcie stało się po prostu częścią pierwszego zdania. [Strona z porównaniem](https://forgejo.org/compare-to-gitea/) idzie o krok dalej, przypisując decyzje dążeniu do zysku, nie wskazując przy tym żadnej konkretnej decyzji. Jeśli prześledzicie linki aż do samego początku, i tak wylądujecie przy spornej interpretacji posta z 30 października.

Potem natknąłem się na kolejny fragment w tym samym miesięcznym raporcie.

Według własnych zapewnień Forgejo, to Codeberg ostatecznie kontroluje Forgejo. Mimo to oczekuje się, że Forgejo samo zdecyduje o tym, jak będzie zarządzane.

Chwileczkę.

Zatem Codeberg może sprawować ostateczną kontrolę, a Forgejo wciąż może rządzić się samo.

Dlaczego Gitea Ltd nie mogło trzymać domen i znaków towarowych, podczas gdy wybrani właściciele Gitea nadal głosowali nad kierunkiem rozwoju projektu?

To, co Gitea faktycznie potwierdziła w tym tak szeroko cytowanym wpisie na blogu, to fakt, że domeny oraz znak towarowy zostały przekazane spółce.

**Więc kto powiedział, że firma przejęła teraz całkowitą kontrolę nad projektem?**

#### Czy Gitea przeprowadziła jeszcze w tym grudniu wybory?

Gdyby firma przejęła pełną kontrolę, co stałoby się z corocznymi wyborami?

[Gitea opublikowała wyniki 3 lutego 2023](https://blog.gitea.com/quarterly-23q1/). Trzy osoby, które otrzymały list, ponownie zajęły najwyższe miejsca w głosowaniu w grudniu 2022. techknowlogick zdobył 16 głosów, Lunny 13, a zeripath 10. Mimo to na [nowej liście](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491) dwie pierwsze osoby widnieją jako nominacje korporacyjne.

Wyjaśnienie znajduje się w dolnej części [wyników pierwszej tury](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Oprócz wyboru osób, głosujący odpowiedzieli na 2 pytania. Czy nowy projekt zarządzania powinien zostać przyjęty? 18 głosów za, jeden przeciw, 5 wstrzymujących się. Jeśli w wyniku tego zwolniłyby się mandaty, czy kolejni kandydaci powinni je objąć? 20 głosów za, jeden przeciw, 3 wstrzymujących się.

Trzech wybranych właścicieli ustąpiło miejsca sześcioosobowemu Technical Oversight Committee. Społeczność wybrała 3 członków, a firma mianowała pozostałych 3. Lunny i techknowlogick przeszli na miejsca firmowe. zeripath zachowałła miejsce społecznościowe. Kolejnym w kolejce był 6543 z 9 głosami. Dwóch kandydatów zremisowało z wynikiem 6 głosów w walce o ostatnie miejsce. [W drugiej turze](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png) jolheiser wygrał 12 do 5 przy 1 wstrzymującym się.

Tym razem głosowanie było tajne. Gitea twierdzi, że obserwator dopisał głosy do wyników pierwszej tury. Możemy sprawdzić arytmetykę w tabelach, ale nie możemy przeliczyć poszczególnych kart do głosowania tak, jak mieliśmy na to możliwość rok wcześniej. Co ważniejsze, **te 18 głosów zatwierdziło propozycję zmian w zarządzaniu. W żadnym z tych głosów wyborcy nie byli proszeni o zatwierdzenie przeniesienia domen i znaków towarowych.**

Przyjrzyjmy się teraz [stronie z porównaniem Forgejo](https://forgejo.org/compare-to-gitea/), która twierdzi, że firma kontroluje projekt poprzez posiadanie domen i znaku towarowego. Firma z pewnością uzyskała 3 gwarantowane miejsca. Jednak [zasada głosowania Gitea nad roadmapą](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) nadawała miejscom społeczności nieco większą wagę. Zgodnie z tą zasadą, 3 głosy firmy nie mogłyby przeforsować propozycji wbrew sprzeciwowi wszystkich 3 członków społeczności. Tak przynajmniej wynika z tej zasady. Nie udało mi się znaleźć opublikowanego protokołu głosowania, który pokazywałby podział głosów nad roadmapą na 3 do 3 w ten sposób. To, kto posiada znak towarowy, a to, kto może przyjąć propozycję roadmapy, to osobne pytania.

<details>
<summary>Kiedy w wyborach w projekcie Gitea po raz pierwszy padł remis?</summary>

[Ogłoszenie wyników wyborów Gitea na rok 2026](https://blog.gitea.com/toc-election-2026/) nazywa to pierwszą sytuacją, w której dwóch kandydatów uzyskało remis. Tymczasem [poprzedni raport kwartalny](https://blog.gitea.com/quarterly-23q1/) wspomina o dogrywce po remisie. Istnieje tu jednak istotna różnica. Wcześniejsze wybory służyły wyłonieniu właścicieli, natomiast nowy statut przekształcił ten wynik w rywalizację o miejsca w komitecie. W 2026 roku kandydaci od samego początku ubiegali się o mandaty w komitecie.

Po raz kolejny dwaj kandydaci zdobyli po 6 głosów. Tym razem remis rozstrzygnął skrypt. W [sesji udostępnionej przez delvh](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), TheFox znalazł się przed Christopherem na liście. TheFox wygrał. Jak zauważył delvh, zasada sortowania alfabetycznego została dodana już po losowaniu.

Powtórzyłem losowanie z tym samym ziarnem. Kolejność na zrzucie ekranu wskazuje na TheFox. Jeśli postawi się ChristopherHX na pierwszym miejscu, zgodnie z [następną zapisaną regułą](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198), to ChristopherHX wygrywa. [Drugi zrzut ekranu](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) pokazuje, jak ChristopherHX akceptuje ten wynik. Czytając oba wpisy razem, można zrozumieć, dlaczego stosowanie opublikowanych dziś instrukcji daje innego zwycięzcę.

</details>

### Kiedy zaczęli planować fork?

Oświadczające się zakończenie przedstawiło ciąg zdarzeń. Gitea nie zgodziła się na żądania, więc fork był jedyną pozostałą opcją. Kiedy organizatorzy zaczęli o tym dyskutować?

W [jednym z wątków planistycznych Forgejo](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949) ktoś uprzejmie wypisał propozycje według dat. Wstęp do [najwcześniejszego szkicu](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) mówi, że Loïc Dachary napisał większość planu hard forka **29 października**, zanim Gitea opublikowała swój drugi wpis na blogu. Następnego ranka na [stronie statusu listu otwartego](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) wciąż widniała informacja, że organizatorzy czekają na odpowiedź.

Posiadanie planu awaryjnego nie jest niczym nadzwyczajnym. W rzeczywistości [aktualizacja z 31 października](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5) mówi o tym, że odłożyli propozycję hard forka z 29 października. To, o co [poprosili Codeberg 3 listopada](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea), to soft fork, który miałby nadal śledzić Gitea.

Moją uwagę zwrócił [wspólny dokument planistyczny](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download), do którego link znajdował się w [wieczornym wpisie z 30 października](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872). Zastanawiałem się, w jakim stopniu potrzeby ForgeFriends wpłynęły na decyzję o forknięciu projektu. Ktoś zadał jednak bardziej bezpośrednie pytanie.

> Jaki jest twój cel związany z forkiem?

W [wersji zapisanej o 23:03 CET](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095) wpis podpisany przez „loic” opisuje chęć pracy nad aktywnym projektem o zdrowych strukturach zarządzania, w którym mógłby rozwijać federację. Utrzymywał on forka Gitea w ForgeFriends dla siebie i garstki innych osób, w dużej mierze dlatego, że nie mógł korzystać z GitHub. Zakończył to tym zdaniem.

> „Moim celem zawsze było przeniesienie rozwoju do upstreamu i mogę to zrobić za pomocą forka Gitea”.

Kilka linijek niżej [plan zatrudnienia](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) przewiduje, że przez 2,5 dnia w tygodniu loic miałby przechodzić z ForgeFriends do nowego forka. Dalej, w projekcie, wpisano wdrożenie funkcji federacji do kalendarza na 3 grudnia. Tak zakładał plan. Kiedy ktokolwiek faktycznie będzie mógł z nich skorzystać?

### Gdzie podziały się prace i finansowanie po forku?

Zacznijmy od kodu. W październiku ForgeFriends wciąż raportowało o swoich cotygodniowych synchronizacjach z Gitea. Do [16 listopada](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/) zespół dyskutował już o przejściu na Forgejo. W raporcie podano 2 powody. Kontrybutorzy mieliby napotykać mniejszy opór ze strony usług takich jak GitHub, Crowdin i Discord. No i Forgejo nadawało federacji taki priorytet, jakiego oczekiwało ForgeFriends.

[Czerwcowe podsumowanie](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) datuje ten ruch na grudzień 2022.

7 czerwca 2023 roku ktoś zapytał o postępy w pracach nad francuskim forum CHATONS. [Dachary odpowiedział](https://forum.chatons.org/t/federation-de-forges/1869/40), że wciąż nie ma niczego, czego ludzie mogliby używać. Oszacował, że rozkręcenie Forgejo pochłonęło około 9 miesięcy pracy. Jego zdaniem ten objazd był tego wart. Uznał, że gdyby zostali przy Gitea, mnóstwo innych funkcji zyskałoby priorytet nad federacją. Teraz mieli projekt, który uczynił z niej priorytet, i uważał, że zaoszczędzi to lata pracy.

Myślałem, że będę musiał przekopać się przez kod Forgejo, żeby znaleźć jakiekolwiek ślady ForgeFriends. Potem przeczytałem [raport Forgejo z maja 2024](https://forgejo.org/2024-05-monthly-update/). Do tego czasu Forgejo hostowało już nawet stronę ForgeFriends. Stworzono osobne organizacje dla ForgeFriends i F3, a obu maszynom przydzielono zadania do automatycznej obsługi. 14 czerwca Forgejo [scaliło pierwszy sterownik F3](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Tym razem sprawdziłem przypisy. W styczniu [Dachary napisał](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78), że planuje skupić się na F3 i pomóc we wdrożeniu drivera Forgejo. Kiedy [driver trafił do kodu w czerwcu](https://codeberg.org/forgejo/forgejo/pulls/3590), w [polu Git author](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) widniało nazwisko Earl Warren.

Gdzie znajdowało się nazwisko Dachary’ego? W drugiej linii [pliku obsługującego issues](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). Wszystkie 43 pliki Go [w katalogu driver](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) zawierały noty o prawach autorskich obu panów. Te linie nie mogły mi powiedzieć, ile dokładnie każdy z nich napisał. Pokazały jednak, jak łatwo przeoczyć nazwisko, patrząc wyłącznie na pole Git author.

<details>
<summary>Jak kod wędrował między ForgeFriends a Forgejo?</summary>

Co stało się z repozytorium ForgeFriends? Do stycznia 2025 ForgeFriends [posiadało API do lokalnego mirrorowania zdalnego archiwum F3](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). 18 marca [Forgejo zaktualizowało gof3 do wersji 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). W [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258) Earl Warren stwierdził, że przejął zmianę z ForgeFriends, ale pominął API do mirrorowania. Uznał, że przeniesienie go jest zbyt ryzykowne.

Oryginalny commit, do którego linkował Warren, nie jest już dostępny pod tym adresem. Ale spójrzcie na chronologię zdarzeń na zachowanej gałęzi ForgeFriends. Zawiera ona dokładnie ten commit, który Forgejo właśnie zmergowało, a kilka commitów później następuje [mirroring API po stronie ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac), a następnie [upgrade z 3.10.6 do 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). Projekty współdzielą upgrade, podejmując jednocześnie odmienne decyzje dotyczące wdrażania tej funkcjonalności.

W czerwcu Warren [zaktualizował narzędzia wiersza poleceń](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) i ponownie wskazał ForgeFriends jako źródło.

</details>

W styczniu 2026 roku developer o nicku limiting-factor [pracował nad lustrzanym przesyłaniem zmian z powrotem do oryginalnego forge w ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). 18 sierpnia to samo nazwisko pojawiło się [w commicie usuwającym gof3 i powiązany kod z Forgejo](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). Wyjaśnienie było proste. Kod nie był gotowy na produkcję. Prace mogły toczyć się w osobnym pull requeście, dopóki nie pojawił się powód, by go wdrożyć.

To przywołało mi na myśl ocenę Gitea autorstwa Dachary’ego. Nawet Forgejo, które uczyniło federację priorytetem, wstrzymało część tych prac przed wydaniem. **Które zmiany w Gitea utknęły, ponieważ kod wymagał więcej pracy, a które utknęły przez to, kto je napisał?**

#### Kolejne 50 000 €

Na [stronie z aktualizacjami z 2 grudnia dotyczącymi listu otwartego](https://gitea-open-letter.coding.social/updates/) ponownie natknąłem się na 50 000 €. Ten sam fundator, NLnet. Ten sam cel, federacja. Tym razem czytelników skierowano do gałęzi funkcjonalnych (feature branches) Forgejo, aby mogli śledzić postępy prac.

Zaraz, zaraz. Czyż termin ważności grantu nie upłynął 1 października? Jak to możliwe, że zaczął się dopiero w grudniu?

Wróciłem do raportu z grantu Dachary’ego. Wskazówka kryła się w komentarzu uzupełniającym. Zanim wygasł pierwszy grant, zespół złożył wniosek o drugi. Kliknięcie w link w jego odpowiedzi pozwoliło mi poznać nowy numer projektu: **2022-08-067**.

[Dyskusja o wniosku z 28 lipca](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) wciąż dotyczyła dodania federacji do Gitea. Dachary wymienił Gusted, Dodecahedron, 6543 oraz samego siebie. Z Gusted spotkaliśmy się już wcześniej w wątku wyborczym oraz w liście. [Zawiadomienie z 24 października](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) informowało, że projekt przeszedł przegląd. Kwota wciąż pozostawała przedmiotem dyskusji. Następnego dnia Gitea ogłosiła powstanie swojej spółki, a Dachary [podzielił się wiadomością o sukcesie wniosku](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) na forum. Dwa dni później otwarty list rozpoczął zbieranie podpisów.

Spójrzcie na daty. 16 listopada ForgeFriends publicznie dyskutowało o przejściu na Forgejo. 30 listopada Dachary podpisał [memorandum of understanding](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) w imieniu grupy wciąż nazywającej się Gitea. [1 grudnia poinformował, że otrzymał podpisany dokument od NLnet](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). Następnego dnia strona listu powiązała tę działalność z Forgejo.

Sprawdziłem numer projektu, aby zobaczyć, jak aplikacja zarejestrowana na Gitea łączy się z Forgejo. [Kiedy Forgejo opublikowało memorandum](https://codeberg.org/forgejo/sustainability/pulls/50), zawiązano w nim linki zarówno do oryginalnej dyskusji o aplikacji, jak i do strony projektu NLnet. Memorandum wzywało do wprowadzenia federacji w Gitea. Efekty prac mogły obejmować scalone zmiany w Gitea, jego zależnościach i narzędziach zewnętrznych, lub nowe pakiety Go. Jako sygnatariusz grupy, Dachary był odpowiedzialny za powiadamianie NLnet o zmianach.

Strona internetowa NLnet również uległa zmianie. [We wrześniu 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) wciąż widniała tam nazwa Gitea. [Do lutego 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) widniała już Forgejo. [Stary adres projektu](https://nlnet.nl/project/Federated-Gitea/) przekierowuje teraz na [stronę Forgejo](https://nlnet.nl/project/Federated-Forgejo/). Nie udało mi się znaleźć żadnego osobnego, pisemnego aneksu, który precyzyjnie określałby, na co i kiedy strony się umówiły. Sama zmiana nazwy nie daje mi podstaw, by zarzucić nadużycie funduszy.

#### Co stało się z pozostałymi 47 500 €?

[NLnet rezerwuje fundusze](https://nlnet.nl/entrust/faq/) i dokonuje płatności na żądanie, gdy zostaną osiągnięte uzgodnione kamienie milowe. Zgodnie z [raportem końcowym Forgejo](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md), wypłacono 2,500 € za część prac nad narzędziami do moderacji. **Pozostałe 47,500 €, czyli 95%, pozostało bezzasadnie nieodebrane.** Te pieniądze i tak nigdy nie trafiły do Forgejo. [Wyjaśnienie końcowe](https://codeberg.org/forgejo/sustainability/pulls/68) mówi, że NLnet mogło swobodnie przeznaczyć je na inne projekty. Nie znalazłem jednak zestawienia, na co dokładnie zostały wydane dalej.

Kto otrzymał te 2 500 €? W podsumowaniu nie ma nazwiska, ale znajduje się tam link do [PR-a, który pozwolił użytkownikom blokować inne konta](https://codeberg.org/forgejo/forgejo/pulls/540). To doprowadziło mnie z powrotem do Gusted, ósmego sygnatariusza. W styczniu 2024 [Gusted napisał](https://codeberg.org/forgejo/sustainability/pulls/34), że większość pracy miała charakter wolontariacki, a NLnet zapłaciło za funkcję moderacji. [Ta sama zmiana](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) podała konkretną kwotę. 2 500 €.

Czy pozostawienie 47 500 € na stole oznacza, że Forgejo miało więcej pieniędzy, niż wiedziało, co z nimi zrobić?

Nie sądzę. Niespożyty grant mówi nam niewiele o zdolności projektu do wypłacenia pensji w przyszłym roku. **Dlaczego więc niewykorzystane 50 000 € w pierwszej rundzie miało być dowodem na to, że maintainerzy Gitea mają nadwyżki finansowe?**

<details>
<summary>Dlaczego pojawił się kolejny wniosek o 50 000 €?</summary>

[Osobna dyskusja dotycząca wniosku](https://codeberg.org/forgejo/sustainability/issues/1) odróżnia grant na federację, który przeszedł już proces przeglądu, od nowego projektu wsparcia rozwoju Forgejo. Termin upływał 1 grudnia. Poprawiony wniosek został [złożony ponownie 25 listopada](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) jako 2022-12-035. [Ten projekt ma własną stronę](https://nlnet.nl/project/Forgejo/). Finansowania, które Dachary opisał w kontekście swojego pracodawcy, dwóch rund finansowania federacji oraz tego wniosku, nie można sumować jako jego osobistego dochodu.

</details>

### Wpis na blogu o 50 000 € również był w planach.

Wróciłem do [projektu planu działania z wieczora 30 października](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093). Znajdował się tam szkic wpisu na bloga, który już wcześniej czytałem.

Pierwszy punkt w kalendarzu, 31 października, zakładał publikację tekstu o przeszłej, obecnej i przyszłej stabilności Gitea. Jednym z poruszanych tematów był fakt, że zebrano ponad €50,000 na wynagrodzenia, które poszły na marne, ponieważ nikt nie był dostępny. Szkic zawierał nawet konkluzję. Gitea mogła pozwolić sobie na pełnoetatowych pracowników. Brakowało jedynie ludzi chętnych do podjęcia tych prac.

Następnego dnia Dachary opublikował [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). [Tamtejsza aktualizacja](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) również linkowała do tego wpisu. Pamiętacie te niewydatkowane 50,000 € wspomniane na początku tego artykułu? Dzień przed publikacją posta, projektowany plan działania organizatorów dotyczący forka już wymieniał tę kwotę jako dowód na to, że Gitea ma wystarczająco dużo pieniędzy.

Loïc Dachary napisał [pierwszy szkic listu](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) oraz [oświadczenie końcowe](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c), w którym stwierdził, że nie ma alternatywy dla forka. 2 grudnia [odprawił czytelników do gałęzi funkcjonalnych Forgejo](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf), aby mogli śledzić postępy prac nad grantem w wysokości 50 000 €. 15 grudnia [umieścił ogłoszenie o premierze Forgejo powyżej listu](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[Zasady NLnet](https://nlnet.nl/entrust/faq/) pozwalały firmom na uczestnictwo. Nie znalazłem żadnych przesłanek wskazujących na to, by NLnet planowało wycofać finansowanie z powodu utworzenia spółki przez Gitea. Jeśli zaś chodzi o to, co Dachary chciał osiągnąć poprzez fork, to już wcześniej ujął to w formie pisemnej.

To sprowadza mnie z powrotem do otwartego listu. **Kiedy organizatorzy wysuwali swoje żądania w imieniu społeczności Gitea, czyich interesów w rzeczywistości bronili?**

## Część IV — Po uruchomieniu Forgejo

### Czy warunkiem wniesienia wkładu w projekt było przeniesienie praw autorskich?

W październiku 2023 roku kolejny spór między tymi 2 projektami rozpoczął się od komentarza na górze jednego z plików źródłowych.

Zespół Forgejo przesłał Gitea poprawkę bezpieczeństwa. W patchu trzy pliki otwierały się z dwoma notami o prawach autorskich: jedna przypisywała autorstwo twórcom Gitea, a druga twórcom Forgejo. Maintainer Gitea, techknowlogick, poprosił o usunięcie tej drugiej linii.

Następnie wyjaśnił dlaczego. W [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833) stwierdził, że prosi o „copyright assignment” (przeniesienie autorskich praw majątkowych). Gdybym to ja wysłał ten patch, miałbym dokładnie to samo pytanie, co wspomniany kontrybutor. Od kiedy naprawianie błędu oznaczało zrzeczenie się praw autorskich do własnego kodu? Gdzie to zostało spisane?

[5 października techknowlogick odpowiedział na Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Stwierdził, że mógł użyć niewłaściwego terminu. Próbował wyjaśnić, dlaczego Gitea stosuje standardowe powiadomienie dla nowych plików. Jeśli każdy, kto edytował plik, dodawałby jedną linię, to – jak twierdził – niektóre pliki mogłyby zaczynać się od ponad 1000 linii komentarzy.

9 października [kontrybutor potwierdził](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102), że oryginalny autor, Gusted, wyraził zgodę na usunięcie notki Forgejo. Kontrybutor zrobił to pod protestem. [Commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) wprowadził tę samą zmianę we wszystkich 3 plikach. Zniknęła tylko linia oznaczona znakiem minus.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

To mówi nam jedynie o tym, czyje nazwisko pozostało w pliku. Aby dowiedzieć się, czy autor zrzekł się jakichkolwiek praw, musimy wiedzieć, na co zgodził się autor w momencie przesyłania kodu.

[Ówczesny przewodnik Gitea](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) wymagał umieszczenia noty o prawach autorskich Gitea w nowych plikach. [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) prosił kontrybutorów o potwierdzenie, że mają prawo do przesłania kodu na obowiązującej licencji. Żaden z tych dokumentów nie wymagał od nich przeniesienia własności na Gitea.

Zaledwie 18 dni po tym, jak maintainer wyjaśnił, co miał na myśli, używając tego niefortunnego doboru słów, Forgejo uroczyście ogłosiło w swoim [miesięcznym raporcie](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment), że przesyłanie kodu do Gitea wymaga teraz przeniesienia autorskich praw majątkowych.

Raport szczegółowo wyjaśniał, dlaczego kontrybutor usunął notę o prawach autorskich Forgejo. Nie wspomniał jednak ani słowem o wyjaśnieniach maintainera.

Tu pojawia się ciekawy wątek. Jeśli klikniecie w link, który Forgejo podpięło pod frazę „require a copyright assignment” (wymagają przeniesienia praw autorskich), znajdziecie [własne wyjaśnienie maintainera](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428) znajdujące się bezpośrednio w tej dyskusji.

**Słowa maintainera dały kontrybutorom dobry powód, by zapytać, czy Gitea zmieniła swoją politykę. Raport Forgejo potraktował to pytanie jako rozstrzygnięte.** [Strona porównawcza](https://forgejo.org/compare-to-gitea/) powtarza to twierdzenie. Jeśli jest to polityka Gitea, to który punkt w [warunkach kontrybucji](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) wymaga od autorów przeniesienia autorskich praw majątkowych?

### Jak z „w pierwszej kolejności” zrobiło się „tylko dla klientów”?

Na [stronie Forgejo z porównaniem projektów](https://forgejo.org/compare-to-gitea/) moją uwagę zwróciło jeszcze jedno zdanie.

> Advance notice of security releases is for **customers only**.

Tylko klienci są z wyprzedzeniem powiadamiani o wydaniach z poprawkami bezpieczeństwa.

Na szczęście i tym razem podano źródło. W [cenniku Gitei zarchiwizowanym 24 listopada 2023 roku](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) odnalazłem usługę, o której mowa.

> Priority security bug fix notifications

Priorytetowe powiadomienia o poprawkach bezpieczeństwa.

**„Priority” to „w pierwszej kolejności”. „Customers only” to „tylko dla klientów”.**

Chyba nie muszę tłumaczyć różnicy.

Każdy może przeczytać na GitHubie [komunikaty Gitei dotyczące bezpieczeństwa](https://github.com/go-gitea/gitea/security/advisories) i [włączyć powiadomienia o nowych wydaniach](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Trzy dni po zarchiwizowaniu cennika Gitea [wydała wersje 1.21.1 i 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) i opublikowała listę poprawek bezpieczeństwa.

Przy okazji podziękowała zespołowi Forgejo.

Oczywiście czym innym jest powiadomienie w dniu premiery, a czym innym wcześniejsza zapowiedź. Z jakim wyprzedzeniem informowano płacących klientów? Czy pozostali naprawdę nie mieli żadnej możliwości dowiedzieć się wcześniej? W cenniku, na który powołuje się Forgejo, nie znalazłem odpowiedzi na żadne z tych pytań.

### Czy kciuk w górę wciąż oznacza poparcie po zmianie treści propozycji?

Pamiętacie ten list otwarty, w którym nazwiska pozostawały na miejscu, podczas gdy nad nimi przybywało kolejne fragmenty tekstu? Kiedy Forgejo stawało przed decyzją o wykonaniu hard forka, ktoś faktycznie postawił pytanie, czy nie warto wrócić do osób, które już wcześniej wyraziły zgodę. Był to Earl Warren, który [napisał tę propozycję](https://codeberg.org/forgejo/governance/issues/58).

14 stycznia 2024 roku Warren poprosił ludzi o polubienie propozycji, jeśli się z nią zgadzają, oraz o pozostawienie komentarza, jeśli mają zastrzeżenia. [Contributor Shields.io](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) wyjaśnił, że ten sam kod mógłby pobierać dane do badge z zarówno Gitea, jak i Forgejo. Czy skończy się to utrzymywaniem 2 integracji? 21 stycznia Warren [dodał zobowiązanie do próby zachowania kompatybilności API](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) i skonsultował to z osobą, która zgłosiła problem. [To rozwiało ich obawy](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

A co z ludźmi, którzy już wcześniej wyrazili aprobatę? [Warren powiedział dwóm innym deweloperom](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972), że na ten moment tylko ta trójka będzie musiała wywiązać się z tego zobowiązania. Wszyscy inni mieli na tym zyskać, więc nie widział potrzeby, by prosić wcześniejszych zwolenników o ponowne przeczytanie propozycji. Zaprosił tych 2 deweloperów do zgłoszenia ewentualnego sprzeciwu.

[Przewodnik po podejmowaniu decyzji](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) Forgejo sugeruje, aby zapytać wszystkich, czy są w stanie zaakceptować poprawioną propozycję. [Wyraźnie zaznacza](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12), że procedura ta jest opcjonalna. Na szczęście Warren odnotował uzupełnienia na dole propozycji. Możemy zestawić te daty z [znacznikami czasu reakcji](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50).

Z 41 widocznych polubień, 10 pojawiło się przed deklaracją z 21 stycznia. W momencie, gdy Warren [dodał plany śledzenia commitów Gitea 26 stycznia](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), liczba ta wzrosła do 14, wliczając w to tych pierwszych 10. Ci wczesni zwolennicy mogli przeczytać i zaakceptować każdą zmianę. **Ale ilu ludzi przeczytało ostateczną wersję i powiedziało „tak”? Liczenie polubień ci tego nie powie.**

Istniała jeszcze jedna zmiana, którą można było przeoczyć, nawet gdyby wrócić i przeczytać całą propozycję jeszcze raz.

[Migawka z 18 stycznia](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) odróżniała praktykę od implementacji. Deweloperzy mogli testować nowy workflow już od 14 stycznia. Umowa miałaby zostać udokumentowana najwcześniej 14 lutego. Ostateczny merge wszystkich branchy funkcjonalnych miał nastąpić dopiero przy kolejnym major release lub 1 marca – zależnie od tego, co nastąpi wcześniej. [Migawka z 9 lutego](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) wciąż podawała ten sam harmonogram.

Zjedźcie niżej na tę samą stronę. W [komentarzu z 6 lutego](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115) Warren wspomniał, że pytał na czacie deweloperskim i nie usłyszał żadnych sprzeciwów. Uznał porozumienie za ostateczne. Implementacja mogła ruszyć natychmiast, a kwestię terminów pozostawiono osobom wykonującym pracę. Cztery dni później [PR #2319 połączył wszystkie gałęzie funkcjonalne](https://codeberg.org/forgejo/forgejo/pulls/2319). Do 1 marca pozostały jeszcze tygodnie. Kolejny duży release [został wydany 23 kwietnia](https://forgejo.org/2024-04-release-v7-0/).

**Wyobraźcie sobie, że czytacie propozycję 9 lutego i myślicie, że macie czas do następnego tygodnia, żeby się wypowiedzieć. Kod został zmergowany następnego ranka.**

### Czy Gitea akceptowała od Forgejo tylko najbardziej trywialne poprawki?

W sekcji [„Timing” w propozycji hard forka](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) Warren argumentował, że nie ma czego tracić w kwestii współpracy. Napisał, że do Gitea trafiły jedynie najbardziej trywialne poprawki błędów z Forgejo. Funkcje utykały, były przepisywane lub odrzucane.

Link potwierdzający prowadził do [jego własnych pull requestów w Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). Kliknąłem i znalazłem funkcjonalność, którą napisał sam.

10 września 2023 roku Warren otworzył [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). Jego przykład pokazywał wyszukiwanie jednego konta systemowego – takiego, które publikuje w imieniu zautomatyzowanych zadań – zwracające 83 użytkowników. Chciał, aby zewnętrzne aplikacje mogły wyszukiwać to konto bezpośrednio. [Oś czasu zgłoszenia](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) pokazuje, że Warren tego samego dnia nadał etykietę `enhancement/feature`. Cztery dni później Forgejo zamknęło issue za pomocą [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

13 listopada Gitea zmergowało [PR #28013 Warrena](https://github.com/go-gitea/gitea/pull/28013). Dołączył on ID commita, który został cherry-picknięty z Forgejo. Pobrałem patche z [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) oraz [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) i porównałem je. Obie strony skróciły Git object ID w nagłówkach diffa do innej długości. Zmiany w obu plikach, wliczając testy, były identyczne. 12 grudnia [notatki z wydania Gitea 1.21.2](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) wymieniły to w sekcji „Enhancements”.

Można by to całkiem słusznie nazwać poprawką błędu. Oba projekty sklasyfikowały to jednak jako ulepszenie, a Gitea przyjęła patcha bez żadnych zmian i wypuściła go w wersji produkcyjnej. 3 lutego Warren [powtórzył twierdzenie o trywialnych poprawkach](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) w dyskusji dotyczącej konkretnie współpracy między tymi 2 projektami.

To, kto szukał kodu, ma tutaj znaczenie. Warren sam dostarczył patcha do Gitea. Ten przykład nic nam nie mówi o tym, czy maintainerzy Gitea szukali patchy w Forgejo. Propozycja przewidywała jednak 3 możliwe scenariusze dla funkcji wysyłanych upstream. **Który z nich opisuje jego własny wkład? Wstrzymany, przepisany czy odrzucony?**

### Jak wspólna poprawka zmieniła się w 2 pull requesty?

Czy ktokolwiek faktycznie miał problemy we współpracy z maintainerem Gitea ze względu na powiązania z Forgejo? W tej samej dyskusji [algernon opisał to, co go spotkało](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Stwierdził, że poświęcił mnóstwo czasu na badanie problemu z bazą danych, tylko po to, by zobaczyć, jak jego praca została przepisana bez podania autorstwa, ponieważ był na kontrakcie z Codeberg.

Git pozwala na posiadanie 2 branchy, których nazwy różnią się jedynie wielkością liter. Niektóre bazy danych traktują te nazwy jako identyczne. 29 grudnia 2023 roku maintainer Gitea, wxiaoguang, [zapytał, czy mógłby pracować nad poprawką wspólnie z algernon](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon zgodził się](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Kilka godzin później [powiedział wxiaoguang w PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509), że zaproszenie jest w drodze i może on edytować kod według własnego uznania.

Później tego samego dnia rozmowa nabrała innego obrotu na innej stronie. W [archiwalnej kopii wątku Forgejo](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048) odpowiedź algernon cytuje kogoś, kto skarży się, że jego komentarze są stale usuwane. Gdyby i ten zniknął, uznałby to za odmowę współpracy. algernon poprosił tę osobę o współpracę na GitHubie, aby właściwie przygotować poprawkę dla Gitea. On sam zajmie się stroną Forgejo.

Następnego dnia [wxiaoguang napisał na GitHubie](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756), że jego komentarz został ponownie usunięty i że nie będzie dotykał tego patcha. [Później doprecyzował](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431), że chce zachować dystans wobec Forgejo, podkreślając, że wypowiada się w swoim imieniu i nie może mówić w imieniu społeczności Gitea. Pozostały cytat nie pozwala nam stwierdzić, kto usunął które komentarze. Jego własny wpis mówi nam jednak, że same różnice techniczne nie wyjaśniają, dlaczego te dwie strony poszły swoimi drogami.

10 stycznia algernon sam zamknął [#28651](https://github.com/go-gitea/gitea/pull/28651). Niecałe 4 godziny później Lunny zmergował [PR #28662 autorstwa wxiaoguang](https://github.com/go-gitea/gitea/pull/28662). Commit merge’ujący nie wymieniał algernon jako współautora. Implementacje różniły się również od siebie. Na przykład algernon wyraźnie wyłączył Microsoft SQL Server z zakresu prac. Druga propozycja go obejmowała.

Więc z której wersji ostatecznie skorzystało Forgejo? 21 stycznia [algernon zameldował](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079), że rozwiązanie Gitea zdawało się rozwiązywać problem, choć wciąż miał zastrzeżenia co do pokrycia testami. W dniu hard forka [sprawdzenia collatemu bazy danych Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) były bajt po bajcie identyczne z [plikiem, który Gitea zmergowała](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Dwóch deweloperów umówiło się, że wspólnie napiszą 1 poprawkę. Skończyło się na tym, że napisali 2. I oba projekty ostatecznie wdrożyły tę samą.**

### Gdzie podziała się ta druga odpowiedź?

W propozycji hard forka pojawiła się kolejna wymiana zdań dotycząca usuniętych komentarzy. Żeby ją śledzić, musicie mieć otwarte 2 karty.

3 lutego 2024 roku [CactiChameleon9 zapytał Warrena](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575), czy twierdzenie, że Gitea akceptuje jedynie trywialne poprawki, jest przesadzone. Większość przeanalizowanych przez nich zamkniętych pull requestów wydawała się posiadać sensowne uzasadnienia. [Warren podał dwa przykłady](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) i skierował czytelników do osobnej dyskusji na temat współpracy między projektami.

CactiChameleon9 podążył za nim w tamto miejsce. W [swojej odpowiedzi w drugim wątku](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741) przyznał, że nie sprawdził każdego PR. Następnie podlinkował odpowiedź z oryginalnego wątku, twierdząc, że zgadza się z tym, co widział. Późniejsza edycja zaznaczyła, że odpowiedź została poddana moderacji. Jeśli podążysz za tym linkiem z powrotem, [archiwalny projekt](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) zawiera powiadomienie o usunięciu w miejscu, gdzie spodziewałbyś się znaleźć tę odpowiedź.

Inny uczestnik, [KN4CK3R, podsumował problem](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Ktoś zadał pytanie. Warren odpowiedział A, ktoś inny odpowiedział B, a potem B zniknął. [Cyborus odpisał](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029), że post został usunięty, ponieważ jego autor otrzymał bana, niezależnie od tego, co było w wiadomości. Następnego dnia [Codeberg zaraportował kolejne usunięcia](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) za wielokrotne publikowanie tej samej wiadomości wbrew zakazowi nałożonemu na projekt. Zespół moderacji Forgejo otrzymał kopię.

[W drugim wątku Warren napisał](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771), że utracający dostęp do projektu maintainer Gitea, zbanowany pod koniec 2023 roku, publikował w obu miejscach. Dla niego samo to było sygnałem, jak bardzo załamała się współpraca. Ale wróćmy do osoby, która zadała pytanie. **Z czym oni się właściwie zgodzili?** Między dwiema zakładkami możecie przeczytać ich poparcie oraz powód usunięcia. Jedyną rzeczą, której nie możecie przeczytać, jest odpowiedź, którą poparli.

### Co dla Forgejo oznaczało „rozwijane niezależnie” (developed independently)?

Zanim [ogłoszono hard fork w lutym 2024](https://forgejo.org/2024-02-forking-forward/), Forgejo [co tydzień śledziło gałąź deweloperską Gitea](https://gitea-open-letter.coding.social/updates/). Zmienił się jedynie sposób, w jaki to robiło. Wcześniej Forgejo nakładało swoje zmiany na nowszy kod Gitea. Teraz wybierało poszczególne zmiany, aby je przenieść. To, kto decyduje o patchach, oraz to, kto je napisał, to dwa różne pytania.

Oto jak Forgejo opisało samo siebie na swojej [stronie porównawczej z 2 grudnia 2024](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> Na początku 2024 roku Forgejo jest rozwijane niezależnie od Gitea, jako „hard-fork”.

Przewiń tę samą stronę w dół do pytania o to, gdzie należy przesyłać poprawki. Odpowiedź brzmi, że kontrybutorzy Forgejo regularnie sprawdzają Gitea pod kątem commitów, aby je przenieść.

Jak regularnie? [Raport marcowy](https://forgejo.org/2024-03-monthly-update/) był dość konkretny. **Co tydzień. Dwie osoby dzieliły się tym zadaniem, a zespół zbudował narzędzie, aby zautomatyzować jego część.**

Myślałem, że drugie zdanie mogło zostać dodane później. [Historia strony](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) pokazuje, że oba zostały napisane jednocześnie. Datą autora był 8 lutego. Zmiana [wylądowała w głównym branchu strony 15 lutego](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). Na [tamtej wersji strony](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73), linia 57 mówiła, że rozwój był niezależny. Linia 73 mówiła, że kontrybutorzy regularnie sprawdzali Gitea pod kątem commitów, aby je przenieść.

Dziesięć miesięcy później, [11 grudnia](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), jeden z czytelników przytoczył te słowa i zasugerował, by przedstawić obie części tej historii. Forgejo było niezależnym projektem, który selektywnie scalał zmiany z Gitea. [Odpowiedź z tamtego dnia](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) definiowała niezależny rozwój jako bycie wolnym w decydowaniu o tym, jak zmieniać kod, bez proszenia kogokolwiek o pozwolenie.

Gdyby sednem sprawy było „we make our own technical decisions” („sami podejmujemy własne decyzje techniczne”), dlaczego na stronie napisano „developed independently of Gitea” („rozwijane niezależnie od Gitea”)? Aby dowiedzieć się o stałym przepływie łatek z Gitea, czytelnicy musieli dotrzeć aż do pytania o to, gdzie należy przesyłać pull request.

Dwa dni później Forgejo [usunęło to zdanie](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). [Wyjaśnienie tej edycji](https://codeberg.org/forgejo/website/pulls/514) wprost odwołuje się do [tamtej dyskusji](https://codeberg.org/forgejo/discussions/issues/251) i opisuje, jak użycie tego samego słowa w kontekście zarządzania technicznego oraz zależności kodu mogłoby wprowadzić czytelników w błąd. Do [14 grudnia](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/) na stronie widniała informacja, że bazy kodu zaczęły się rozchodzić.

**Błędnym byłoby stwierdzenie, że Forgejo nigdy nie ujawniało, skąd pochodzą poprawki. Ale jeśli oba te zdania znajdowały się na stronie od samego początku, to po co zmuszać czytelników do samodzielnego łączenia faktów? Forgejo samo decydowało, które zmiany z Gitea przyjmuje w każdym tygodniu.**

<details>
<summary>Dlaczego datujemy hard fork na luty 2024?</summary>

[Drugie podsumowanie roczne](https://forgejo.org/2024-10-monthly-update/) datuje hard fork na marzec 2023, [trzecie](https://forgejo.org/2025-10-monthly-report/) na marzec 2024. Ja używam daty **luty 2024**, ponieważ [raport z tego miesiąca](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) opisywał przejście jako zakończone, a [notatki z wydania v7](https://forgejo.org/2024-04-release-v7-0/) również datują je na luty.

</details>

### Te same osiem wierszy. Skąd inny autor?

Aby sprawdzić, co stało się z patchem na drodze z Gitea do Forgejo, wybrałem jeden na tyle mały, by móc go zweryfikować gołym okiem.

W marcu 2024 roku wxiaoguang napisał małą funkcję pomocniczą podczas pracy nad testem webhooków dla Gitea. Nazywa się ona `IfZero`. Zwraca wartość domyślną, gdy dostarczona wartość wynosi zero. 8 linii, wliczając komentarz.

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

Oto [oryginalny commit Gitea](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Otwórzcie [wrześniowy commit Forgejo](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8), a znajdziecie te same 8 linii, z zachowaniem identycznej interpunkcji w komentarzu. Commit w Gitea zmienił również test. Forgejo pobrało samą funkcję.

A teraz spójrzmy na te 2 rekordy Git.

| | Gitea | Forgejo |
|---|---|---|
| Autor | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

Wiadomość commitu Forgejo zawiera `43de021…`, czyli ID oryginalnego commita wxiaoguang. Można go prześledzić aż do źródła. Jeśli jednak policzy się wkłady autora i współautora, tak jak zrobiłem to na początku tego artykułu, to **Earl Warren otrzymuje kredyt za commit Forgejo. Osoba, która napisała wszystkie 8 linii, w takim zestawieniu nie otrzymuje nic.**

To był drugi raz, kiedy ta funkcja trafiła do Forgejo. W marcu [wiadomość commitu z pierwszego portu](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) wskazywała wxiaoguang jako oryginalnego autora. Ta zmiana została [szybko wycofana](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Gdy funkcja powróciła we wrześniu, w wiadomości zamiast nazwiska podano upstream commit ID. Funkcja została [później ponownie usunięta](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Czy portowanie patcha oznacza zmianę autora?

Git posiada oddzielne pola dla osoby, która napisała daną zmianę, oraz dla osoby, która zatwierdziła ją w repozytorium. Gdy 1 osoba pisze kod, a inna go portuje, robi się miejsce na oba te nazwiska.

Forgejo zrobiło dokładnie to samo. W [innym porcie z Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d) autorem jest Eric Hawicz, a committerem Michael Jerger. Przetrwało nawet oznaczenie współautora dla wxiaoguang z [oryginalnego commita](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915).

A co z podpisami cyfrowymi? [Raport Forgejo z grudnia 2024](https://forgejo.org/2024-12-monthly-update/) wyjaśnia, że osoba portująca patch może podpisać nowy commit własnym kluczem. Podpis obejmuje konkretny commit. Nie można go przenieść na inny commit i oczekiwać, że przejdzie weryfikację. Git wciąż może osobno rejestrować, kto napisał funkcję, a osobno to, kto podpisał nowy commit. **To wyjaśnia zmianę podpisu. Pozostawia jednak zmianę autora bez wyjaśnienia.**

<details>
<summary>Jeszcze dwa przykłady przenoszenia kodu i identyfikator wskazujący niewłaściwy commit</summary>

Dwa inne porty wymagały większego osądu. Kiedy [zmiana zarezerwowanego użytkownika](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) trafiła do [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc), porter odrzucił zmiany w jednym pliku testowym, ponieważ projekty miały różne zasady dotyczące kropek w nazwach użytkowników. W przypadku [zmian awatara](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f), [port Forgejo](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) pominął refaktoryzację i pobrał test z innego PR. W obu przypadkach zachowano upstream commit ID. W obu przypadkach pole autora zmieniło się z wxiaoguang na Earl Warren. W tych sytuacjach porter wykonał dodatkową pracę i patche się różnią.

A czasem nawet hash jest błędny. [Poprawka submodulea w Forgejo](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) linkuje do właściwego [połączonego commita Gitea](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa), a potem twierdzi, że pobrano tylko pierwszy patch, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e). Ten link prowadzi do zmiany dotyczącej logowania za pomocą tokena, będącej rodzicem połączonego commita. [Seria pięciu patchy](https://github.com/go-gitea/gitea/pull/32571.patch) zaczyna się faktycznie od [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). To właśnie tam znajduje się poprawka submodulea.

</details>

Pamiętacie te 2 powiadomienia o prawach autorskich w sterowniku F3? Przeoczyłem nazwisko Dachary w polu Git author, ale mogłem je znaleźć po prostu otwierając plik.

Wracając do tych 8 linii. Osoba, która wyłuskała przydatną funkcję i przeniosła ją dalej, zasługuje na uznanie. **Dlaczego miałbym musieć brać ID commita do innego repozytorium, żeby dowiedzieć się, kto go napisał?**

#### Kto zgarnął zasługi za te 500 commitów?

Pamiętacie grant na federację, który wypłacono w wysokości zaledwie 2 500 €? [Raport końcowy](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) wymieniał również funkcję, która trafiła do kodu. Gwiazdkujesz repozytorium na jednej stronie, a inna strona może wykryć tę aktywność. Link zaprowadził mnie do [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), otwartego przez Michael Jerger.

Kilka miesięcy wcześniej, podczas dyskusji o tym, jak rozdzielić pull request, Jerger [zapytał, jak zachować informacje o oryginalnym autorstwie](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

6 czerwca 2024 roku Earl Warren [zatwierdził PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) i połączył go z gałęzią development. Na raz wpadło ponad 500 commitów. Jak [wyjaśnił tamtego dnia](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), wybrał niewłaściwą opcję merge'owania, przez co historia stała się nieczytelna. Tymczasowo wyłączył branch protection, cofnął gałąź do stanu sprzed merge'a, wypchnął zmiany jako jeden commit i przywrócił ochronę.

Warren sam [ogłosił te zabezpieczenia cztery miesiące wcześniej](https://codeberg.org/forgejo/discussions/issues/119). [Otworzył również osobną dyskusję](https://codeberg.org/forgejo/discussions/issues/173), aby poinformować ludzi o rollbacku. Porównałem zatwierdzoną wersję z tą finalną. Hashe w drzewie Gita zgadzały się co do joty. Kod nie uległ zmianie. Do momentu, gdy [dyskusja została zamknięta](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), żaden contributor nie zgłosił, aby został dotknięty tymi zmianami.

Co stało się z nazwami, o które pytał Jerger?

[Commit, który pozostał na branchu](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) wymienia Earla Warrena zarówno jako autora, jak i committera. Po rozwinięciu wiadomości wciąż można odczytać 527 wpisów z oryginalnej historii. Odejmując 21 merge'y, pozostałe 506 wpisów zawiera 5 nazwisk. Michael Jerger odpowiada za 253 z nich. Nazwisko Warrena pojawia się przy 2 merge'ach.

Zastosuj metodę, której użyłem na początku tego artykułu – licząc każdy commit raz na autora lub współautora – i Warren otrzymuje 1 punkt za tę zmianę. Pozostała 5 osób nie otrzymuje nic. Ich nazwiska znajdują się w treści wiadomości, ale żadne nie pojawia się w trailerze `Co-authored-by`. Kiedy Forgejo [dodało później współautorów do statystyk kontrybutorów](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), to właśnie to pole zostało odczytane.

Jeden szczegół ma tutaj znaczenie. Warren wykonał ten merge ręcznie w linii komend. [Interfejs webowy](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) Forgejo potrafił już uzupełniać imiona współautorów, choć [domyślne ustawienia](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) obejmowały tylko 50 commitów. Tak długa historia i tak wymagałaby ręcznego sprawdzenia.

Rok później natknąłem się na te same 2 nazwiska w [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) i [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070). Tym razem Jerger był autorem wszystkich 3 commitów, a Warren committerem. Sprawdziłem 8 commitów Gitea, które w tych wiadomościach zostały wyraźnie oznaczone jako cherry-picked. Każdy oryginalny autor pojawił się na odpowiadającej mu liście co-authorów.

Rozumiem, dlaczego ktoś mógłby chcieć zrobić squash ponad 500 commitów w jeden. **Ale skoro w wiadomości starczyło miejsca na 527 wpisów z oryginalnej historii, to dlaczego nie znalazło się tam ani jednej wzmianki o zasługach każdej z tych 5 osób?**

### Zaginiona informacja o licencji

Czytelnik może prześledzić poprawkę w Git. Ktoś, kto pobiera archiwum źródłowe, może nigdy nie otworzyć logu commitów. Które powiadomienia o prawach autorskich i licencjach faktycznie podróżują wraz z kodem?

Istnieje powód, dla którego ta zmiana nastąpiła właśnie wtedy. W [czerwcu 2023](https://forgejo.org/2023-06-copyleft/) Forgejo ogłosiło, że każdy plik zachowa własną licencję w momencie, gdy cały projekt przejdzie na nową. [Umowa przyjęta w październiku](https://codeberg.org/forgejo/governance/pulls/24) ustaliła standard GPLv3 lub nowszy, przy czym przejście ma nastąpić wtedy, gdy będzie tego wymagała konkretna kontrybucja.

26 lipca 2024 r. Warren przesłał [zmianę mającą na celu uporządkowanie obrazów kontenerów](https://codeberg.org/forgejo/forgejo/pulls/4698). [Powiedział recenzentowi](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755), że czeka na zmianę licencji. Jeśli to miałoby trwać zbyt długo, wróci do MIT. 22 sierpnia [zmiana licencji](https://codeberg.org/forgejo/forgejo/pulls/4737) weszła jako pierwsza. Kod porządkujący pojawił się nieco ponad minutę później.

W sierpniu 2024 r. [Forgejo ogłosiło przejście na licencję GPLv3 lub nowszą](https://forgejo.org/2024-08-gpl/). W ich własnych [notatkach z wydania wersji 9](https://forgejo.org/2024-10-release-v9-0/) napisano, że większość kodu wciąż była na licencji MIT. To sprawia, że warto zapytać, co tak naprawdę otrzymała osoba, która pobrała wersję 9.

[Licencja MIT projektu Gitea](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) pozwala na modyfikację i sublicencjonowanie. Zawiera ona również zapis, że informacje o prawach autorskich oraz zastrzeżenia dotyczące udzielonych licencji **muszą zostać dołączone** do kopii lub istotnych części oprogramowania. Zachowanie tych informacji jest warunkiem koniecznym licencji.

[Stary plik root](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) umieszczał nazwiska autorów Forgejo, Gitea i Gogs bezpośrednio nad zapisami licencji MIT. [Commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) zastąpił ten plik licencją GPL. [Archiwum źródłowe Forgejo 9.0.0](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) wciąż zawiera **1,119 plików Go** ze wzmiankami o prawach autorskich Gitea, które są identyczne bajt po bajcie z plikami pod tymi samymi ścieżkami w [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz). 1,115 z nich wprost wskazuje na MIT.

Licencja MIT nie mówi, że powiadomienia muszą znajdować się w pliku `LICENSE` w głównym katalogu repozytorium. Forgejo mógłby przyjąć GPL i zachować oryginalne noty o prawach autorskich oraz zezwoleniach MIT razem w osobnym pliku, wraz z adnotacją wyjaśniającą, jakiego kodu dotyczą.

Pobrałem oficjalne wydania źródeł dla [wersji 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) i [wersji 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz). Oba zawierają plik, którego nie otrzymacie, pobierając tag repozytorium: `public/assets/licenses.txt`. To właśnie tam kieruje [link Licenses w stopce strony](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28). Czy stare powiadomienie zostało przeniesione w to miejsce?

Wyszukaj w tym pliku w wersji 9 frazę „The Gitea Authors” (Autorzy Gitea), a otrzymasz 3 trafienia. Spójrz na nagłówki nad nimi. Jeden dotyczy actions-proto-go, drugi Gitea SDK, a trzeci pakietu w nektos/act. W wersji 8 znajdował się czwarty wpis, dotyczący [modułu LFS projektu Gitea](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

Dlaczego jeden z nich zniknął? Ten sam commit, który zmienił licencję, dodał `--ignore code.gitea.io/gitea` do [polecenia zbierającego licencje](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) i [ustawił tekst GPL Forgejo na pierwszym miejscu](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren wyjaśnił](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780), że narzędzie miało problem z 2 projektami używającymi tej samej nazwy pakietu Go pod różnymi licencjami. [Sam plik licencji LFS](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) wciąż przypisuje autorstwo zarówno Gitea, jak i kontrybutorom LFS. W obu wydaniach jest on identyczny bajt po bajcie. Zniknął jedynie jego wpis na liście.

<details>
<summary>Od wersji 8 do 17.0.3 — w których archiwach kodu szukałem pierwotnej informacji o licencji?</summary>

Następnie przeszukałem główny katalog repozytorium Gitea w poszukiwaniu pełnej treści powiadomienia, ignorując spacje, interpunkcję oraz wielkość liter. W wersji 8 jedynym dopasowaniem był plik `LICENSE` w katalogu głównym. W wersji 9 nie znalazłem żadnego dopasowania ani w archiwum tagów, ani w oficjalnym wydaniu źródłowym z wygenerowaną listą.

Czy ktoś to przywrócił? Przeprowadziłem ten sam test na dwóch oficjalnych wydaniach źródłowych opublikowanych 10 grudnia 2026 r., [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) oraz [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Żadne z nich nie zawierało nienaruszonej kopii oryginalnego powiadomienia. W obu wersjach strony fraza „The Gitea Authors” (Autorzy Gitea) pojawiła się dwukrotnie: w sekcji actions-proto oraz SDK.

</details>

**Więc gdzie dokładnie znajduje się własna notka o licencji MIT w Gitea?**

Mniejszy przykład znajdziemy w [teście Gitea](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). Forgejo [skopiowało test do istniejącego pliku](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc), nie przenosząc przy tym linii o prawach autorskich Gitea z pliku źródłowego. Tym razem autorstwo w Git przetrwało.

**Forgejo może przyjąć licencję GPL dla własnego projektu. Dopóki dystrybuuje kopie lub istotne części Gitea, wciąż musi dołączać oryginalne noty o prawach autorskich oraz zezwolenia MIT.**

W oznaczeniach licencji jest mniej pola do interpretacji. W [późniejszym drzewie Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4) 62 pliki Go używają identyfikatorów nieobecnych na [liście SPDX](https://spdx.org/licenses/). 60 wskazuje [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), jeden mówi [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go), a [jeden dodaje kropkę](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). Standardowy zapis dla wersji 3 lub nowszej to [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### Jak to możliwe, że biblioteka znika z listy licencji?

W grudniu 2025 roku deweloper Forgejo, Gusted, [postawił praktyczne pytanie](https://codeberg.org/forgejo/discussions/issues/431). Niektóre pliki w Forgejo przechodziły przez ręce deweloperów Gogs, Gitea i Forgejo. Czy każdy czytelnik powinien musieć przekopywać się przez historię Git, aby ustalić, czyj kod właśnie czyta i jaka licencja miała do niego zastosowanie?

Pół roku później, podczas sprawdzania licencji niezwiązanej z tematem biblioteki, odkrył lukę w automatycznie generowanej liście.

Otwórz [listę zależności dla Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) obok [jego zestawienia licencji Go](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Wyszukaj exif-terminator, bibliotekę służącą do usuwania metadanych ze zdjęć awatarów. Znajduje się w pierwszym pliku, a brakuje jej w drugim. Sprawdziłem wersje od 13.0.0 do 13.0.5, od 14.0.0 do 14.0.5 oraz od 15.0.0 do 15.0.3. **We wszystkich 16 wydaniach wystąpiło to samo przeoczenie.**

<details>
<summary>Biblioteki brakowało na listach licencji w 16 wersjach. Dlaczego podczas budowania nie było widać ostrzeżenia?</summary>

[Komenda budowania](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) odrzucała błędy narzędzia i pozwalała na kontynuację procesu, nawet jeśli komenda zakończyła się niepowodzeniem. Takie zachowanie [miało miejsce jeszcze przed przejściem na GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). 16 czerwca 2026 roku [Gusted ponownie włączył wyświetlanie błędów](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). Narzędzie rozpoznało bibliotekę i wpisało ją na listę zabronionych. Następnego dnia Forgejo [scaliło zmianę usuwającą tę funkcję](https://codeberg.org/forgejo/forgejo/pulls/13105). W wersji [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod) biblioteki nie było już nawet na liście zależności.

Rozpakowałem również oficjalne wydania źródeł dla [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) i [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz). We wszystkich 3 przypadkach dołączono plik licencji AGPL należący do samej biblioteki. Żaden z nich nie wymienia nazwy biblioteki na stronie licencji.

</details>

Czy narzędzie flagujące bibliotekę jako zabronioną rozstrzyga kwestię prawną? [Sekcja 13 GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) wyraźnie zezwala na łączenie utworu z kodem AGPLv3, pod warunkiem spełnienia odpowiednich wymagań dotyczących interakcji sieciowej. **To, co możemy zweryfikować, to fakt, że czytelnicy nie mogli znaleźć tej biblioteki na stronie licencji, a proces budowania sprawił, że ostrzeżenie narzędzia pozostało poza zasięgiem wzroku deweloperów.**

## Część V — Jedna miara dla obu stron

To, co zirytowało autorów listu w 2022 roku, to fakt, że dowiedzieli się o tym, co stało się z nazwą Gitea, dopiero po sfinalizowaniu transferu. Myślę, że mieli rację. Chciałbym, aby taką samą staranność okazywano nazwom przypisanym do kodu. Ktoś, kto pobiera Forgejo, powinien móc otworzyć plik i zobaczyć, czyją pracę otrzymał i na jakich warunkach.

List wzywał Gitea do szanowania społeczności i otwartego wyjaśniania ważnych decyzji. Chciałbym, aby organizatorzy powiedzieli nam, kto poprosił ich o mówienie w imieniu społeczności. Ilu ludzi podpisało się pod oświadczeniami dodanymi powyżej ich nazwisk?

Od listu otwartego po archiwum źródłowe – dla mnie liczy się to, czyje nazwisko widnieje przy czyich słowach i pracy. Ludzie podpisujący list powinni wiedzieć, pod czyim nazwiskiem się pod nimi podpisują. Ludzie piszący kod powinni mieć możliwość znalezienia swoich nazwisk obok niego.

**Skoro w 2022 roku mieliśmy prawo wymagać tego od Gitei, dlaczego dziś nie mielibyśmy wymagać tego samego od Forgejo?**

---

**Dopisek**

Podczas zbierania i analizy materiałów, pisania oraz tłumaczenia tego artykułu w dużym stopniu korzystałem z GPT i innych narzędzi AI. Narzędzia te samodzielnie wykryły i zbadały znaczną część opisanych tu tropów, znalazły dowody i postawiły wiele pytań, które omawiam w artykule.

Jeśli współtworzycie Forgejo i po lekturze tego tekstu zamierzacie coś poprawić w kodzie, dokumentacji, ogłoszeniach lub na stronie porównującej projekty, przeczytajcie najpierw własne zasady korzystania z AI, czyli [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md).

Zwłaszcza punkt pierwszy.

> This includes content that you authored but was motivated by a suggestion of AI.

Nawet jeśli sami napisaliście każde słowo, ale pomysł podsunęła wam AI, musicie o tym poinformować.

**Nie zapomnijcie.**
