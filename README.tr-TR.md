Ekim 2022’de Gitea bir şirket kurduğunu duyurdu. Birkaç gün sonra Gitea topluluğu adına yazılan bir açık mektup için imza toplanmaya başladı. İki ay sonra Forgejo hayata geçti. Çoğu kişinin bildiği hikâye herhalde bu. Forgejo, sonraki yıllarda yayımladığı duyurularda ve blog yazılarında, doğuşunu topluluğun Gitea’nın ticarileşmesine ve kendi ifadesiyle bir şirketin projenin kontrolünü ele geçirmesine verdiği tepkiyle açıkladı. Projenin topluluk tarafından yönetilmesini, şeffaflığı, yazılım özgürlüğünü ve Gitea’dan bağımsız bir gelişim çizgisini vurguladı.

Bu anlatının ne kadarının doğrulanabildiğini merak ettim. Açık mektubu, seçim kayıtlarını, imza listesini ve her iki projenin duyurularını yeniden okudum. Git geçmişlerini de inceledim. Araştırdıkça, gerçekte yaşananların çoğu kişinin bildiği hikâyeden bambaşka olduğunu gördüm. En baştan başlayalım.

## I. Bölüm — Her şey nasıl başladı?

### Gitea neden şirket kurdu?

Altıncı yılına girerken Gitea; ödül avcılığı, bağışlar ve hibeler yöntemlerini denemişti. Yazılımı sürdüren kişiler için başka nerede düzenli bir gelir kaynağı bulabilirdi?

[Gitea’nın 25 Ekim 2022 tarihli duyurusu](https://blog.gitea.com/open-source-sustainment/) pratik bir örnek sundu. Bazı işletmeler destek için ödeme yapmaya razıydı ancak bireylerle sözleşme yapmaya karşı iç kuralları vardı. Bir şirket bu sözleşmeleri imzalayabilir ve işi yapmaları için maintainer'lara ödeme yapabilirdi. Gitea, halihazırda birkaç maintainer'a yarı zamanlı iş teklif ettiğini ve onları tam zamanlı yapmayı umduğunu belirtti.

Aynı yazı, Lunny Xiao'nun Gitea alan adlarını ve ticari markalarını yeni şirkete çoktan devrettiğini belirtiyordu. Takip eden birkaç gün içinde iki soru ortaya çıktı. Gitea'nın geliştiricilerine ödeme yapabilmesi için bir şirkete ihtiyacı var mıydı? Ve olsa bile, Gitea ismini neden şirket alsın ki?

### 50.000 avroyu talep etmemesi Gitea’nın parasının bol olduğu anlamına mı geliyor?

31 Ekim 2022'de Loïc Dachary, [kişisel blogunda](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/) çok daha farklı bir açıklama sundu. Gitea üzerindeki çalışmaları için en başından beri ödeme aldığını söyledi. Kendi bakış açısına göre, projenin geliştiricilere ödeme yapmakta hiçbir sorunu yoktu. Çekirdek bakımcıların o kadar çok parası olduğunu savundu ki, 50.000 €'dan vazgeçebilecek durumdaydılar. Hissedarları, sürdürülebilirliği kârı maksimize etme çabası için bir kılıf olarak kullanmakla suçladı.

Loïc Dachary ismini unutmayın. İmzalar kısmına geldiğimizde ona tekrar döneceğiz. Önce, şu 50.000 €'nun izini sürelim.

Dachary’nin blog yazısındaki 50.000 € rakamına tıkladım. Beni [3 Ekim 2022 tarihli hibe raporuna](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981) yönlendirdi. Raporda herhangi bir tutar belirtilmemiş. Çalışmaların neden duraksadığını ise açıklıyor.

Peki bu rakam nereden çıktı? Raporun bağlantılarını takip ederek uygulamaya kadar gittim. Ağustos 2021'de, [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) federasyon için NLnet'ten 50.000 € talep etmeye yönelik bir plan detaylandırmıştı. Diyelim ki bir sitede hesabınız var ve başka bir sitede barındırılan bir projede hata fark ettiniz. Buradaki fikir, her seferinde yeniden kayıt olmak zorunda kalmadan, mevcut hesabınızı kullanarak hatayı bildirmenize ve tartışmaya katılmanıza olanak tanımaktır. [Taslak çalışma planı](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) aynı bütçeyi kullanıyordu. [NLnet'in proje sayfası](https://nlnet.nl/project/Gitea/) hibeyi doğruluyor ancak tahsis edilen veya ödenen tutara dair herhangi bir rakam vermiyor.

Hedef alıcılar vakit ayırıp ayıramayacaklarından emin değillerdi. Hibeye başka geliştiriciler ekleme teklifleri, hibe süresi dolana kadar yanıtsız kaldı. Tuhaf olan kısım ise şu: Gönüllüler aslında [bazı temel işlerin birleştirilmesini sağladı](https://github.com/go-gitea/gitea/pull/19133), ancak hibeyle kapsanan spesifik görevlere hiç dokunulmadı. Bu hibe 1 Ekim 2022 tarihinde sona erdi.

Bu yardım tekliflerine neden kimsenin cevap vermediğini bilmek isterdim. Ama diyelim ki evrak işleri halloldu ve her bir görev eksiksiz tamamlandı. **Bir sonraki yıl hataları gidermek, yamaları incelemek ve destek taleplerini yanıtlamak için birine ödemeyi kim yapacaktı?**

Gitea, destek sözleşmelerinin bu işin maliyetini karşılamaya yardımcı olacağını umuyordu. Bunun işe yarayıp yaramayacağı ise makul bir soruydu. Dachary’nin kendi raporu, vakti olan insan bulma ve yanıt alma konusundaki sorunları belgeliyor. Hiç kimsenin, zaten yeterli parası olduğu için hibeyi geri çevirdiğine dair hiçbir belirti sunmuyor. Hissedarların bir kâr amacı güdüp gütmediği konusunda ise bize çok daha az şey söylüyor.

### Gitea’nın seçimle göreve gelen proje yöneticilerine açık mektup

27 Ekim'e geri dönelim. Mektup, şirketin duyurusunda ortaya atılan diğer soruyu da ele alıyordu: Gitea'nın alan adlarına ve ticari markasına ne olacaktı?

[Ekim 2022 açık mektubu](https://gitea-open-letter.coding.social/) “Dear Gitea Owners” (“Sevgili Gitea Sahipleri”) ifadesiyle başlıyor. Mektup [Lunny Xiao, Matti Ranta ve Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) kişilerine hitaben yazılmış. Gitea'da “owner” (“sahip”), her yıl seçimle belirlenen bir proje rolüydü. Bu 3 kişi, 2022 yılında görev yapmak üzere seçilmişti.

İlk cümle “In the name of the Gitea Community who elected you last year” (“Geçen yıl sizi seçen Gitea Topluluğu adına”) ifadesiyle başlıyor ve kâr amacı güden bir şirketin kurulmasını memnuniyetle karşıladığını belirtiyor.

Eğer hikâye Gitea'nın ticarileştirilmesi üzerine çıkan bir kavga olarak anlatıldıysa, ikinci yarısını gözden kaçırmak kolaydır. Mektubu yazan kişiler, geliştiricilerin geçimini sağlamasından oldukça memnundu. Onları asıl üzen şey, [yeni şirketin duyurusunda](https://blog.gitea.com/open-source-sustainment/) Lunny Xiao'nun Gitea alan adlarını ve ticari markalarını çoktan bu şirkete devrettiğini öğrenmek oldu. Mektup üç talepte bulundu.

1. Gitea topluluğu tarafından sahiplenilen bir kâr amacı gütmeyen kuruluş oluşturun.
2. Gitea ticari markasını ve alan adlarını ona devredin.
3. Karışıklığı önlemek için şirket ismini değiştirin.

Mektup, duyurunun ne kadar kötü karşılandığına dair bir yargıyla sona eriyordu. 28 Ekim'de, [kendisini Gitea maintainer'ı olarak tanımlayan biri](https://news.ycombinator.com/item?id=33374148), duyurunun kötü yönetildiği konusunda hemfikir oldu ve mektubu bir aşırı tepki olarak nitelendirdi. Organizatörler [bu itirazı bizzat kayda geçirdiler](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406). Adam her maintainer adına konuşamazdı da. Yorumu, iki sorunun ne kadar kolay birbirine karıştırıldığını gösteriyor: Duyurudan memnuniyetsiz miydiniz? Şirketin adı değiştirilsin mi istiyordunuz?

#### Alan adları ve marka ne zaman topluluğun malı oldu?

[Lunny'e göre](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), en başından beri hem `gitea.io` hem de `gitea.com` adreslerinin şahsi sahibiydi. Proje büyüdükçe, markasını korumak amacıyla Gitea ticari markasını tescil ettirdi.

Mektup ortaya çıktığında, Gitea binin üzerinde katkıda bulunana sahip popüler bir açık kaynak projesiydi. Organizatörler alan adlarının ve ticari markanın henüz var olmayan bir kâr amacı gütmeyen kuruluşa devredilmesini istiyorlardı. Hatta Gitea Ltd'nin ismini değiştirmesini bile talep ediyorlardı.

Topluluk bu varlıklara tam olarak ne zaman sahip oldu? Proje ilk dış katkıyı aldığında mı? İlk maintainer katıldığında mı? GitHub'daki yıldız sayısı belirli bir sayıya ulaştığında mı?

Mektubun ilk dipnotunu takip ederek [o dönem yürürlükte olan katkı yönergelerine](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) göz attım. Yıllık seçimler yapılması ve yeni seçilen proje sahiplerine bir devir teslim süreci işletilmesi çağrısında bulunmuşlardı. Ancak Lunny'nin şahsen sahip olduğu alan adlarını ve ticari markayı da bununla birlikte devretmesini gerektiren bir madde bulamadım.

Burada “ownership” (sahiplik) ne anlama geliyordu? [Lunny’nin ilk taslağı](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) metnine 4 Kasım 2016 tarihine geri döndüm. Görevden ayrılan sahipler, gücü haleflerine devretmek zorundaydı. Hemen bir sonraki cümle, eğer bir sahip katkı kurallarını ihlal ederse, katkıda bulunanların projeyi fork'layabileceğini (fork) ve devam edebileceğini söylüyordu.

Bu belgede bir fork konusunu ilk açan kişi Lunny'nin kendisiydi. [Bir incelemeci](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612), bunun yerine diğer sahiplerin kusurlu sahibin statüsünü iptal etmesini önermişti. [O gün birleştirilen sürüm](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) bu değişikliği zaten içeriyordu. Bir ay sonra, Gitea [Gogs'tan ayrılışını açıkladığında](https://blog.gitea.com/welcome-to-gitea/), ortaya çıkan sorular şunlardı: depoya kim yazabilirdi ve hangi katkıların kabul edileceğine kim karar verirdi?

[PR #631](https://github.com/go-gitea/gitea/pull/631) ile 10 Ocak 2017'de birleştirilen o [ifade değişikliği](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5), "gücü devretmek" yerine "sahipliği bırakmak" şeklinde bir kullanım getirmişti. Mektubu yazanların 2022'de karşılaştığı ifade tam olarak buydu. Yine de cümlenin sonuna kadar okursanız, alıcıların hâlâ yeni seçilen sahipler olduğunu görürsünüz. Madde ne alan adlarını ne de ticari markayı ismen belirtiyor ve bunları devralacak herhangi bir kâr amacı gütmeyen kuruluş tayin etmiyor.

Açık kaynak projeleri, daha önce ticari markalarının ve alan adlarının yönetimini kâr amacı gütmeyen kuruluşlara devretmişti. 2021 yılında Mozilla, [Rust’ın ticari markalarını ve altyapı varlıklarını yeni kurulan Rust Foundation’a devretti](https://rustfoundation.org/media/hello-world/).

Kâr amacı gütmeyen bir kuruluş kurma önerisi bana son derece sıradan göründü.

Dikkatimi çeken, kullanılan fiilin değişmesiydi. [Açık mektupta](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) alan adlarının ve markanın devredilmesi (“transferred”) isteniyordu. [Mektubu duyurmak için hazırlanan taslakta](https://codeberg.org/forgejo/gitea-open-letter/issues/5) ise düzenleyenler bunların geri verilmesini (“given back”) istiyordu.

**Bir şeyi topluluğa vermekle geri vermek aynı şey değil.**

Biri bu varlıkların bundan sonra kimde olması gerektiğine dair bir öneri; diğeri ise topluluğun bu varlıklara bir zamanlar sahip olduğu ve birinin onları elinden aldığı izlenimini bırakıyor.

[Gitea’ın lansman duyurusuna](https://blog.gitea.com/welcome-to-gitea/), [seçim kayıtlarına](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) ve [katkı yönergelerine](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) göz attım. Topluluğun bu alan adlarına veya ticari markaya hiçbir zaman sahip olduğuna ya da Lunny'den bunları kendi adına tutmasını istediğine dair hâlâ bir kayıt bulamadım.

#### Peki Gitea yanıt verdi mi?

30 Ekim'de Lunny ve techknowlogick [Gitea’nın resmi blogunda yazarak](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) devrin gerçekleştiğini ve proje sahiplerinin finansman ile proje yönü konusunda oylama yapmaya devam edeceğini belirttiler. Yazıları topluluğun endişelerine değiniyordu. Ancak mektuptan, aracılardan veya hissedarların üç talep üzerindeki kararından hiç bahsetmediler.

Aracıların anlatımı [mektup organizatörlerinin 30 Ekim güncellemesinden](https://gitea-open-letter.coding.social/updates/) geliyor. **Şöyle dediler:** görüşmeler yapılmış ve hissedarlar taleplere katılmamış. Gitea'dan bu görüşme anlatımını doğrulayan herhangi bir açıklama bulamadım.

[Kapanış bildirisinde](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) organizatörlerin kendileri de görüşmelerin yapıldığını kabul etti. Yine de “the shareholders of Gitea Ltd do not agree to the demands” (“Gitea Ltd hissedarları talepleri kabul etmiyor”) ifadesi “Gitea Ltd decided to ignore the demands” (“Gitea Ltd talepleri görmezden gelmeye karar verdi”) halini almıştı. Hissedarların talepleri reddetmesi başka bir şeydir. Onları görmezden gelmesi ise bambaşka.

Yazı üç talebin tamamına madde madde yanıt verdi mi? Hayır. Ancak Gitea; alan adlarını ve ticari markayı kimin elinde bulundurduğunu ve projenin yönüne kimin karar vereceğini kamuoyuna açıkladı. Organizatörler, kapanış beyanlarında bu yazıya bile bağlantı verdiler. **Kendi log kayıtları bir anlaşmazlığı gösteriyor. Kapanış beyanları ise kamuya açık bir yanıta atıfta bulunuyor. Şirketin “decided to ignore the demands” (talepleri görmezden gelmeye karar verdiğine) dair ellerinde ne gibi bir kanıt vardı?**

Kapanış ifadesindeki bağlantıyı takip ettiğinizde Gitea’nın resmi bloguna ulaşıyorsunuz. Ancak mektubu Gitea topluluğu adına imzalamak için Gitea’nın kendi deposunun dışına çıkıp başka bir platformda SocialCoding adlı bir organizasyon bulmanız gerekiyordu.

## II. Bölüm — Gitea topluluğu adına kim konuşuyor?

### Gitea topluluğu adına konuşmak için neden Codeberg’de imza toplandı?

Eğer isminizi mektuba eklemek isteseydiniz, [27 Ekim'deki talimatlar](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) sizi Codeberg'e yönlendirirdi. Sizden bir dosyaya isminizi eklemeniz ve `SocialCoding/gitea-open-letter` deposunda bir pull request açmanız istenirdi. Liste, Gitea'nın GitHub deposunun dışında, orada tutuluyordu. **Daha önce Gitea'ya herhangi bir katkıda bulunduğunuzu göstermek zorunda değildiniz.**

Gitea'yı GitHub deposu ve resmi forumu üzerinden takip ediyor olsaydım, SocialCoding adlı bir grubun başka bir platformda topluluğum adına imza topladığını nasıl bilebilirdim?

[Taslak davette](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) bir detay gözüme çarptı. Yazar her gün Gitea koduyla çalışıyordu ama bir GitHub hesabı yoktu. Bunu aklınızda bulundurun.

Bu durum, bir kişinin GitHub üzerinde neden bir pull request açmakta zorlanabileceğini açıklıyor. Ancak organizatörler Gitea topluluğu genelinde destek istiyorlardı. Projeyi sadece GitHub üzerinden takip eden insanlara nasıl ulaşmayı planladılar?

Organizatörler Gitea katkıcılarına ulaşmaya çalıştılar. [Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7), kamuoyuna duyuru yapılmadan önce insanların son dönem katkıcılarıyla iletişime geçmesini istedi. Adayları son 3 aylık commit sayılarına göre sıralayarak, yazarın şirketle bağlantılı olduğuna inandığı kişileri kapsam dışı bıraktı. Yazar ayrıca geçmiş seçim katılımcılarıyla da iletişime geçilmesini önerdi. Ertesi gün, [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19), destekçilerden haberi yaymalarını ve birbirlerinin paylaşımlarını öne çıkarmalarını istedi.

Erişim planı Ekim 2022'de yazılmıştı ve "geçen yılki seçimlerde" oy kullanan kişilere atıfta bulunuyordu. Söz konusu oylama [Aralık 2021](https://github.com/go-gitea/gitea/issues/17872) tarihinde gerçekleşmiş ve 2022 yılı sahiplerini belirlemişti. Ancak plandaki bağlantı, [Aralık 2020 oylamasına](https://github.com/go-gitea/gitea/issues/13801) yönlendiriyor. Başlığındaki "2021" ifadesi ise görev süresini temsil ediyor.

Kaç kişi geri dönüş yaptı? 28 Ekim öğleden sonra, [bir organizatör](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) tek bir yanıt aldığını bildirdi ve başka bir e-posta grubunun daha gönderileceğini söyledi. [Bir başkası ise katkıda bulunanlarla iletişime geçmek için yardım teklif etmişti](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). Bu, bir kişinin ilerleme raporuydu ve genel tepki hakkında bize çok az şey söylüyor.

İmza listesi bize kullanışlı bir karşılaştırma noktası sunuyor. Organizatörler 27 Ekim akşamı [“DRAFT” ibaresini eklediğinde](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea), [altı isim halihazırda oradaydı](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). Ertesi gün [bu başlığı kaldırdıklarında](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6) ise [sayı dokuza çıkmıştı](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). Mektuptaki 3 talep ise süreç boyunca aynı kaldı.

Organizasyon ekibi bir mekan seçmekte ve ilk olarak kimi davet edeceğine karar vermekte özgürdü. Peki ama kaç kişi daveti hiç görmedi? Liste bize kimlerin imzalamayı seçtiğini söylüyor. Kaç katkıda bulunucunun mektuptan haberdar olduğunu, kaçının reddettiğini veya geri kalanların ne hissettiğini ise söyleyemez.

### Oy kullananlardan kaçı mektubu imzaladı?

Mektup, bir önceki yıl Gitea sahiplerini seçen topluluğa atıfta bulunarak başlıyor. Oylar hâlâ kamuya açık.

Mektubun atıfta bulunduğu seçimde kimler oy kullanabildi? [O dönem yürürlükte olan katkıda bulunucu kılavuzu](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) tüm katkıda bulunanların oy kullanabileceğini söylüyordu. Ancak [Aralık 2021 seçim duyurusunun](https://github.com/go-gitea/gitea/issues/17872) ilk paragrafı, yalnızca maintainer'ların oy kullanabileceğini veya seçime girebileceğini belirtiyordu.

[Aralık 2021 seçimlerinde](https://github.com/go-gitea/gitea/issues/17872), seçmenler tercihlerini GitHub yorumlarında belirttiler. [Sonuçlar yayınlanmadan](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847) önce 25 oy saydım. Bir hesap, [1 Aralık](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) ve [29 Aralık](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208) tarihlerinde aynı 3 adayı listeledi.

<details>
<summary>25 oy yorumu neden sadece 24 hesaptan geliyor?</summary>

Oyları topladım. 25 yorumun tamamını saydığımda lunny ve zeripath 23'er oy, techknowlogick ise 22 oy alıyor; yani tam olarak Gitea'nın açıkladığı toplamlar. Her hesabı bir kez saydığımda ise sonuçlar 22, 22 ve 21 çıkıyor. Dördüncü sırada 3 oy vardı, dolayısıyla her iki durumda da aynı 3 kişi kazandı. **Bu da geriye 24 farklı oylama hesabı bırakıyor.**

Bu hesapları [o dönemki bakımcı listesiyle](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) karşılaştırmak bir tuzağa çarptı. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) listede yok. [Kendisini eklediği PR'ı](https://github.com/go-gitea/gitea/pull/1229/files) açın, işte orada, geek1011 olarak duruyor. Bir oy daha [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068) tarafından gelmiş. Bu isim [Nisan 2023'teki listede görünüyordu](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), ancak birisi onu [“Tekrar hoş geldin!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860) diyerek selamlamış. Sadece o listeden yola çıkarak seçim günündeki statüsünü tespit edemiyorum. Aynı ihtiyat mektup için de geçerli. Eşleştiremediğim bir isim, projede geçmişi olan birine ait olabilir.

</details>

**Oy kullandığını kamuoyuna açıklayan 24 hesabın içinden, imzalarla yalnızca bir tanesini eşleştirebildim: [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted; mektubun daha sonra muhatap olacağı üç kişi olan lunny, techknowlogick ve zeripath lehine oy kullandı.

On ay sonra, mektup dolaşıma girdiğinde, [bakımcı listesinde](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) 52 kişi yer alıyordu. Bunlardan ikisini, yani ekibin %3.85'i olan [Gusted](https://github.com/go-gitea/gitea/pull/17581) ve [noerw](https://github.com/go-gitea/gitea/pull/13997) imzalarını, imzalarla eşleştirebildim. Seçim başlığında noerw'e ait herhangi bir oy bulamadım.

Peki ya bir diğer imzacılar, qwerty287? Gitea, bir yıl içinde [onların 34 PR'ını](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) merge etti. Ancak [bakım ekibine katılmak](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers), başvuru yapmayı veya davet edilmeyi ve kod incelemeleri üstlenmeyi gerektiriyordu. Merge edilen yama sayısı sizi otomatik olarak o ekibe dahil etmez. qwerty287'yi listede bulamadım.

Her bir katkıda bulunan kişi oy kullanmış olsaydı bile, seçim yine de sadece Gitea'yı takip eden yıl kimin yöneteceğini belirlemiş olacaktı. On ay sonra ise mektup, alan adlarının ve ticari markaların bir kâr amacı gütmeyen kuruluşa devredilmesini talep etti. O seçimdeki her bir oyu tek tek sayabilirdiniz ama bu talebi kaç katkıda bulunanın desteklediği hakkında yine de hiçbir fikriniz olmazdı.

Organizasyon ekibinin [taslak daveti](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) durumu oldukça iyi özetlemiş. Bir grup Gitea geliştiricisi ve kullanıcısı bir mektup yazmıştı. Bu, mevcut kanıtlarla örtüşüyor. **“A group of Gitea developers and users wrote this letter” (“Bir grup Gitea geliştiricisi ve kullanıcısı bu mektubu yazdı”) ile “we write in the name of the Gitea Community” (“Gitea Topluluğu adına yazıyoruz”) iki farklı iddiadır. Birincisi bize mektubu kimin yazdığını söylüyor. İkincisi ise topluluk adına konuşmaya kimin yetki verdiğine dair bir açıklama bekliyor.**

### Commit’lerin %16,34’üne katkıda bulunmak, katkı sağlayan herkes adına konuşma hakkı verir mi?

[29 Ekim arşivi](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) 44 isim gösteriyor. [Final listesi](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) ise 49 isim içeriyor. [Gitea o dönemde](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) 1.000'den fazla katkıda bulunduğunu rapor etmişti. Her imza farklı bir katkıda bulunan kişiden gelse bile, bu sayı onların **%4.9'undan daha az** demek.

Burada haklı bir itiraz var. Ya sadece bir avuç maintainer imzalamışsa ama mektuptaki kişiler işin büyük kısmını yaptıysa?

Sadece sayıları saymak önemli bir şeyi gözden kaçırıyor. Bu isimlerin bazıları, hafta içi ve hafta sonu demeden Gitea için kod yazan kişilere aitti. Projenin geleceği hakkında ne düşündüklerini duymak isterdim.

Grubun tamamında, 12 giriş [Gitea’nın mektup öncesi geçmişindeki](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353) yazar veya ortak yazar kredileriyle eşleşiyor. Sadece bu geçmiş bile çeviri, test veya tartışma süreçlerine başka kimlerin yardımcı olduğunu bize söyleyemez. Bu isimler, Gogs'tan ayrılmadan bu yana yapılan 9,698 non-merge commit içinden 369 tanesinde, yani %3.80 oranında görünüyor. Pencereyi mektuptan önceki yıla daralttığımızda ise ana daldaki (main branch) pay **1,848 commit içinden 302'ye, yani %16.34'e** yükseliyor.

Bu çalışma imzacılar arasında ne kadar geniş bir yelpazeye yayılmıştı?

| Mektuptan önceki yıl | Commit sayısı | Toplam 1,848 commit içindeki payı |
| --- | ---: | ---: |
| En az bir eşleşen imzalayan | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) veya [qwerty287](https://github.com/go-gitea/gitea/pull/18002) isimlerinden en az biri | 272 | 14.72% |
| Diğer imzacılar, bu üçü dışındakiler | 30 | 1.62% |

Gusted, 198 commit'te yazar, diğer 27 commit'te ise ortak yazar olarak kaydedilmiş. Paylaşılan her commit'i sadece bir kez saydığımızda, **imzacılara atfedilen 302 commit'in on tanesinden dokuzu bu üç kişiden en az birini içeriyordu.**

<details>
<summary>İlk dokuz imzacı ne kadar katkıda bulundu? Peki birleştirilen PR’ları sayarsak?</summary>

“DRAFT” başlığı kalktığında mektupta halihazırda bulunan o 9 ismi hatırlıyor musunuz? Sadece bu 9 isim, önceki yılın 1,848 commit'inin 255'inden, yani %13.80'inden sorumluydu. Liste 9 isimden 49 isme çıktıkça, eşleştirebildiğim commit sayısı 255'ten 302'ye yükseldi.

Sonradan eklenen 40 giriş 54 commit ile eşleşti. Toplam neden sadece 47 arttı? Yedi commit her iki gruptan da birer kişiyi içeriyordu. [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a) örneğine bakalım. Yazarı Gusted, mektupta sekizinci sıradaydı. Bir ortak yazar olan Felipe Sologuren ise on beşinci sıradaydı. Her ikisi de katkıda bulundu. Commit sayıları bir kez sayılır.

Pull request'ler de aşağı yukarı aynı hikâyeyi anlatıyor. O yıl boyunca GitHub, Gitea'nın dalları genelinde [2,112 birleştirilmiş PR](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) kaydetti. [Gusted 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted) tane, [qwerty287 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) tane ve [noerw 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw) tane açtı. Toplamda bu 304, yani %14.4 yapıyor. Bir backport'un kendi PR'ı olabileceği için bu rakamlar, ana daldaki commit'lerden farklı bir şeyi ifade ediyor.

</details>

Eğer Gusted'in Gitea kod tabanına ne kadar hâkim olduğunu bilmek isteseydim, o 225 commit oldukça ikna edici bir kanıt olurdu. Peki ama kaç kişi şirketin ismini değiştirmesini istiyordu? **Gusted’in imzası bana tek bir kişinin nerede durduğunu söylüyor. O 225 commit'in tamamını okusam bile, ikinci bir kişinin bu soru karşısında nerede durduğu hakkında hâlâ hiçbir şey öğrenemem.**

Dolayısıyla “In the name of the Gitea Community” (“Gitea Topluluğu adına”) ifadesini okuduğumda hâlâ bir sorum var. Commit'lerin %16.34'ü üzerinde çalışıyor olmak, imzacılara tüm katkıda bulunanlar adına konuşma hakkını nasıl veriyor? İmzalamayan kişilerden bazıları muhtemelen aynı fikirdeydi. Diğerleri ise katılmamış olabilir. Bunu öğrenmek için onlara sormamız gerekir.

Commit'leri saydıktan sonra listenin en başına geri döndüm. Gitea'nın fazladan parası olduğunu söyleyen o blog yazarı hatırlıyor musunuz?

[İlk imza](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) Loïc Dachary’ye aitti. [İlk taslağı](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) da o yazmıştı. Sonra onun blogunda [“Neden GitHub hesabımı sildim”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/) başlıklı daha eski bir yazıya rastladım.

### GitHub hesabını sildikten sonra Gitea'ya nasıl katkı sağlamaya devam edebildi?

O yazı 2018 yılına aitti. Belki de başka bir hesap açmıştı? [Lunny'ye 14 Haziran 2022'de yazdığı bir yanıt](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3) buldum. Bir GitHub hesabı olmadığı için son gelişmeleri kaçırmış olabileceğini söylemişti.

Bu tanıdık gelmişti. Codeberg üzerindeki taslak davetiyede yazar artık Ghost olarak listeleniyor, bu yüzden benzer bir ifade kalıbı yazarı teşhis etmeye yetmeyecek.

Dachary’nin kendi Codeberg profiline bakalım. [Mart 2023 anlık görüntüsü](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) ve [23 Ağustos 2024 anlık görüntüsü](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) her ikisi de Loïc Dachary ismini ve 15 Nisan 2021 katılım tarihini gösteriyor. [Aynı kullanıcı adını](https://codeberg.org/api/v1/users/dachary) Aralık 2026'da kontrol ettiğimde ise hesabın oluşturulma tarihi 4 Ekim 2026 olarak görünüyordu.

[Ocak 2024'teki ekip üyeliklerini değiştirme önerisi](https://codeberg.org/forgejo/governance/pulls/66) artık yazar olarak Ghost'u gösteriyor. [Git commit'i](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) hâlâ Loïc Dachary'nin adını taşıyor. Sadece bugünkü kullanıcı adları, daveti kimin yazdığını veya o Codeberg handle'ını şu an kimin kullandığını anlamam için yeterli değil.

Peki, kodu Gitea'ya nasıl dahil etti? [Gitea'nın kendi Git geçmişinde Dachary’nin ismine rastladım](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Lunny'ye verdiği yanıttan üç haftadan kısa bir süre sonra Gitea, depo taşıma (repository migration) için testler ekleyen bir commit birleştirdi. Mesajın son satırında `Co-authored-by: Loïc Dachary` ifadesini buldum.

Mektuptan önceki Gitea geçmişini tekrar inceledim. **12 commit** onu ortak yazar olarak listeliyordu.

<details>
<summary>Dachary’nin 12 co-author kredisine hangi pull request'ler karşılık geliyor?</summary>

Bu Gitea main-branch commit'leri, 26 Ekim 2022 tarihine kadar Dachary'yi `Co-authored-by` altında listeliyor. Bunları her bir pull request'i açan hesaba göre gruplandırmak, işin GitHub'a nasıl ulaştığını gösteriyor.

- realaravinth tarafından açılan 5 adet [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- singuliere tarafından açılan 7 adet: [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

Ayrı bir örnek olan #18124’te Dachary’nin adı Signed-off-by satırında geçiyor, ancak ortak yazarlar arasında yok. Dolayısıyla bu commit o on iki commit arasında sayılmadı. Aynı pull request’e birden fazla kişi katkıda bulunabilir. Bu sayılardan kimin ne kadar ücret aldığını öğrenemeyiz.

</details>

Cevap tam olarak [#20121](https://github.com/go-gitea/gitea/pull/20121) numaralı pull request'in, yani o Temmuz commit'inin arkasındaydı. Bunu açan hesap realaravinth idi. İlk cümle ForgeFriends'ten Dachary'ye atıfta bulunuyor, bir sonraki cümle ise orijinal değişikliğe bağlantı veriyor. Bu bağlantı [ForgeFriends’in kendi GitLab instance'ına](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52'ye işaret ediyor.

Birkaç ay geriye gittim. [#18124](https://github.com/go-gitea/gitea/pull/18124) numaralı issue'da realaravinth, yamayı Dachary adına sunduğunu açıkça belirtiyor. [Birleştirilen commit](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22) içerisinde ise Dachary'nin ismi `Signed-off-by` altında görünüyor. Sadece ortak yazar (co-author) kredilerini saymak bu durumu gözden kaçıracaktır.

Demek bir başkası onun adına pull request açıyordu. realaravinth ismini arattım ve kendimi yine [imza listesinde](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) buldum. **İlk isim yamayı yazan Loïc Dachary idi. İkinci isim ise onu gönderen Aravinth Manivannan idi.**

#### ForgeFriends neydi?

ForgeFriends'in amacı, farklı platformlardaki geliştiricilerin aynı kod, issue ve yamalar üzerinde birlikte çalışabilmesini sağlamaktı. [Gitea’nın forumunda](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406) Dachary, bu durumun kendisini Gitea’nın migrasyon formatı ve proje aynalama (mirroring) özellikleri üzerinde çalışmaya nasıl yönelttiğini açıkladı.

ForgeFriends kodlarını barındırmak için Gitea mi kullandı? Yamayı (patch) az önce GitLab'a kadar takip ettim. [Ocak ayındaki bir webinar duyurusu](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225), ForgeFriends'in bir yazılım kütüphanesi olarak Gitea kullandığını açıklamıştı. Mektubun dördüncü imzacısı olan yazar Arnold Schrijver, aynı zamanda [mektubun deposuna yapılan ilk commit'i de](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15) gerçekleştiren kişiydi.

[İmza listesine](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) tekrar göz attım. İlk 8 isimden birkaçı tanıdık gelmişti.

- İlk olarak Loïc Dachary. ForgeFriends için kod yazdı ve [geliştirme planlarını](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852) ortaya koydu.
- İkinci olarak, Aravinth Manivannan. Kendisi [Dachary adına Gitea'ya yamalar gönderdi](https://github.com/go-gitea/gitea/pull/18446).
- Dördüncü olarak Arnold Schrijver. O, [şu webinarı organize etmeye yardımcı oldu](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Beşincisi, Anthony Wang. ForgeFriends'in [Mart](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) ve [Haziran](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) raporlarındaki bağlantılar beni aynı ismi taşıyan [federasyon için bir Gitea commit'ine](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) götürdü. İki hesabı doğrudan birbirine bağlayamadığım için onu sayıya dahil etmedim.
- Sekizincisi, Gusted. Kendisi [federasyon için bir kütüphaneyi değerlendirdi](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) ve [Temmuz ayındaki yeni bir hibe başvurusu tartışmasında](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) adı geçti.

Tüm bunlar Gitea şirketi duyurmadan önce gerçekleşti. İlk 8 imzacının 4'ü, ForgeFriends geliştirme süreçlerine, etkinliklerine veya finansman tartışmalarına halihazırda dahil olmuştu.

**Gitea topluluğundan gelen bir mektuptaki imzaları kontrol ettiğimi sanıyordum. Kendimi nasıl olup da bir ForgeFriends aylık raporu okuyormuş gibi hissederken buldum?**

İlişkiyi nihayet netleştiren şey [Dachary’nin 28 Ağustos'ta yayınladığı geliştirme stratejisi](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852) oldu. Kendisi, onun adına yama (patch) gönderdikleri için realaravinth ve singuliere'e teşekkür etti. Ayrıca ForgeFriends'i **Gitea'nın uzun süredir devam eden bir fork'u** olarak daha kesin bir şekilde tanımladı.

[Bakım kılavuzu](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) bunun ne anlama geldiğini gösteriyordu. ForgeFriends ne zaman yeni Gitea kodu çekse, kendi değişikliklerini yeniden uygulamak zorunda kalıyordu. [21 Ekim raporuna](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/) göre, bu durum her hafta yaşanıyordu. Bir yamayı upstream tarafında kabul ettirirseniz, gelecek hafta bakımını yapmanız gereken bir yama daha eksilmiş olur.

Tanıdık geldi mi? Forgejo da ilk günlerinde aynı şekilde [her hafta Gitea’nın development branch'ini takip ediyordu](https://gitea-open-letter.coding.social/updates/).

Dachary, zaman içinde değişikliklerin çoğunun Gitea'ya merge edilmesini umuyordu. Ancak mimari değişiklikleri upstream tarafında kabul ettirmekte zorlandığını fark etti. Planlarını değiştirerek, Gitea'nın kabul etmesi gereken değişiklik miktarını azaltmak amacıyla F3 veri değişim formatı üzerindeki çalışmaları ayrı bir pakete taşıdı.

Değerlendirmesi daha da ileriye gitti. Onun görüşüne göre, bir sahip veya merge yetkisi olan biri kodu yazmadığı sürece mimari değişikliğe yönelik küçük adımlar bile imkansızdı. Oysa Gitea, Mart ayında bahsettiği o ilk adımı çoktan merge etmişti. [İçe aktarılan issue'lar artık orijinal ID'lerini koruyabiliyordu](https://github.com/go-gitea/gitea/pull/18446). [ForgeFriends’in kendi raporu](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md), bir veritabanı tablosu ekleyen bir değişiklik için 7 haftalık bir tartışma sürecinin oldukça normal olduğunu söylüyordu. Bir ID'yi hatırlamak, tam kapsamlı iki yönlü senkronizasyondan çok uzaktı. Bir sonraki adımlar nerede tıkandı?

#### O tabloya ne oldu?

`ForeignReference` ismini kullanarak tabloyu arattım. Bir sonraki karşımıma çıktığı yer ise bir veritabanı yükseltmesi hakkındaki tartışmaydı.

[6 Eylül 2022](https://github.com/go-gitea/gitea/issues/21086) tarihinde bir kullanıcı, MySQL cluster'larındaki her tablonun bir primary key'e sahip olması gerektiğini bildirdi. Gitea'ya yapılan bir yükseltme işlemi, primary key içermeyen tablolarla karşılaşmıştı. [26 Ekim](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515)'de ise aynı kullanıcı, hâlâ yükseltme yapamadığını belirtmek üzere geri döndü.

Ertesi gün, [Lunny tabloyu adlandırdı](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). Bu tablo, orijinal sitedeki issue numaralarını takip etmek amacıyla Mart ayında eklenmişti. Üç dakika sonra, [wxiaoguang tablonun ne işe yaradığını sordu](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430). Eğer henüz hiçbir şey buna bağımlı değilse ve kimse onu tam olarak nasıl kullanacağını bilmiyorsa, tabloyu kaldırıp ihtiyaç duyduklarında geri getirebilirler miydi?

Yaklaşık sekiz buçuk saat sonra, Dachary [açık mektubun ilk taslağını](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) yazdı. O yorumu görüp görmediğini bilmiyorum. Önümüzdeki birkaç haftalık tartışmalardan öğrendiğim şey ise tasarımın nerede sorun yaşadığı oldu.

[wxiaoguang bir örnek verdi](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). Site A, bir issue'yu site B'ye gönderir; site B de bunu site C'ye iletir. Her site kendi numarasını atar. Şimdi B kapanıyor. Eğer C'nin elindeki tek şey B'nin atadığı numara ise, A üzerindeki orijinal issue'yu nasıl bulacak?

Sonradan yaptığı yorumlardan biri, kodu kontrol ettiğimde geçerliliğini yitirdi. Gitea'nın [tabloya yazdığını ama asla okumadığını](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931) söylemişti. O dönemde, [bir issue'nun detaylarını yüklemek](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) [o tabloya sorgu gönderiyordu](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). B'nin numarasını aratmak, C'ye A ile senkronizasyonu nasıl devam ettireceğini hâlâ söylemeyecekti.

Masayı kim tutmak istiyordu?

17 Kasım'da [Lunny, federasyon üzerindeki gelecekteki çalışmaların buna ihtiyaç duyacağını açıkladı](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965). 4 Aralık'ta [zeripath, eksik olan primary key'i eklemek için bir yama paylaştı](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971). 23 Aralık gibi geç bir tarihte bile [Lunny, önce düzeltmeyi birleştirmelerini ve tabloyu kaldırma konusunu ayrı bir PR'da tartışmalarını öneriyordu](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721).

Ardından [tabloyu yeniden oluştururken başka bir test başarısız oldu](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [o gün onu bıraktı](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo ise [tam olarak aynı commit'i](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed) devraldı.

Şu iki isme bir kez daha bakın: Lunny ve zeripath.

**Açık mektup [üç Gitea sahibine](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) hitaben yazılmıştı. İçlerinden biri tablonun neden hâlâ gerekli olduğunu açıklıyordu. Bir diğeri ise çoktan bir düzeltme yazmıştı.**

### Gitea’nın yeni şirketi ForgeFriends için ne anlama geliyordu?

O 12 commit'in açıklamasını aramaya koyulmuştum. Dachary'nin Ağustos ayındaki strateji yazısına geri döndüğümde, kendisini Gitea şirketinin kamuoyuna duyurulmasından önce bile bu konuyu tartışırken buldum.

Dachary, işe Gitea'nın bir şirket desteği olmaksızın gönüllüler tarafından yönetildiğini varsayarak başladığını söyledi. Ayrıca bir proje sahibinin kendisine özel olarak, Gitea tabanlı bir servis şirketi kurmak için fon toplandığını belirttiğini yazdı. **Ağustos ayına gelindiğinde, bir şirket kurma planlarını çoktan duymuştu.** Alan adlarının ve ticari markanın da bununla birlikte gideceğini bildiğini ise söylemedi.

Bir ay önce, Gitea forumunda [Hostea adlı ayrı bir proje sunmuştu](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541). Üç proje sahibini Gitea'nın da katılımını değerlendirmeye davet etti ve gelirin %25'inin Gitea dahil bağımlılıklara ayrılmasını öngören bir plan tarif etti. Hostea barındırma ve hizmetler sunuyordu. ForgeFriends ise platformlar arası iş birliği üzerinde çalışıyordu.

Bu arka plan, mektubu okuma biçimimi değiştirdi. Eğer kendi işiniz her hafta Gitea'yı güncel tutmaya bağlıysa, hangi değişikliklerin upstream tarafında kabul edileceğine kimin karar verdiği büyük önem taşır. Ancak Dachary, duyurudan önce de zaten bu zorluklarla karşılaşmıştı. Zamanlama, hepsini ticarileşmeye bağlamayı zorlaştırıyor.

#### Dachary'ye kim ödeme yaptı?

Bu durum beni, Dachary'nin 31 Ekim tarihli blog yazısının üzerinde asılı bıraktığım o soruya geri götürdü. Dachary, Gitea için yaptığı çalışmalar karşılığında en başından beri ödeme aldığını söylemişti. Bu yamaların geldiği yer göz önüne alındığında, ForgeFriends'in finansman kayıtlarında neler bulacağımı merak ettim.

Onun [9 Ocak 2022 tarihli finansman açıklaması](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573), yıl için planlarını ortaya koyuyor. ForgeFriends üzerinde tam zamanlı çalışmak istiyordu. İşvereni Easter Eggs, maaşının yaklaşık 6 ayını karşılayabilirdi. [Diğer 6 ayı kendisi ödemeyi](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473) planlıyordu. Projenin [Şubat raporu](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) bunu dolaylı finansman olarak tanımladı.

İşvereni bu parayı nereden buldu? Dachary, Fransa'nın araştırma vergi kredisine (CIR) ve [Yazılım Mirasımızı Verimli Bir Şekilde Depolamak](https://nlnet.nl/project/SWH-Retrieval/) için alınan bir NLnet hibesine atıfta bulundu. Veri değişim formatları üzerine yapılan çalışmanın bir kısmı ForgeFriends ile örtüşüyordu. Söz konusu hibe, Ekim ayındaki blog yazısında bahsettiği 50.000 €'dan ayrıydı.

Yani evet, Gitea'ya katkıda bulundu. Fonlama planları bize her bir yama için kimin ödeme yaptığını söylemiyor. **İşvereni bu çalışma için ona ödeme yapmaktan memnun olsa bile, bu durum Gitea'nın bakıcıları maaşlı çalışan olarak tutabilme yeteneği hakkında bize ne söyler?**

## III. Bölüm — Açık bir mektuptan yeni bir proje nasıl doğdu?

### İmzalar atıldıktan sonra sayfa neden değişmeye devam etti?

Listedeki ilk ismi takip etmek beni tekrar mektubun kendisine götürdü. Kimlerin imzaladığını biliyoruz. Peki, bugün sayfada gördüklerimizin ne kadarı onlar imzaladığında oradaydı?

Genellikle bir açık mektubu, insanlardan isimlerini eklemelerini istemeden önce yazıp bitirirsiniz. Çoğu imza toplandığında, bu sayfadaki en can alıcı pasajlar henüz yazılmamıştı bile.

[29 Ekim anlık görüntüsüyle](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/) başlardım. [Sayfa bugün](https://gitea-open-letter.coding.social/) Forgejo'nun yayında olduğuna dair bir duyuruyla açılıyor.

[Organizatörlerin fork kararını eklemeden önceki mektubun son versiyonuna](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) geri döndüm. Zaten **47 imzası** vardı. Gitea sahiplerinden topluluk tarafından yönetilen bir kâr amacı gütmeyen kuruluş kurmalarını, ticari markayı ve alan adlarını bu kuruluşa devretmelerini ve şirketin adını değiştirmelerini talep ediyordu. Hiçbir yerde kimse bir fork'u desteklemeye çağrılmıyordu.

[30 Ekim'de organizatörler ayrı bir kapanış bildirisi yayınladılar](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). Mektubun başarısız olduğunu ve geriye kalan tek seçeneğin yeni bir isim altında fork atmak olduğunu söylediler. Ertesi gün bu [bildiriyi mektubun üstüne yerleştirdiler](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). 16 Kasım'da [Forgejo ismini duyurdular](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) ve [Codeberg'in projeyi barındırma konusundaki onayını kayda geçirdiler](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). 15 Aralık'ta [lansman duyurusunu kapanış bildirisinin üstüne koydular](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). [Final versiyonunda](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) bile, imza daveti hâlâ insanlardan “bu açık mektubu” desteklemelerini istiyordu.

Forgejo’nun [ilk aylık raporu](https://forgejo.org/2022-12-26-monthly-update/), duyuru için 15 Aralık 2022 şeklinde kesin bir tarih veriyor. [İkinci](https://forgejo.org/2024-10-monthly-update/) ve [üçüncü](https://forgejo.org/2025-10-monthly-report/) yıl dönümü anlatılarının her ikisi de olayı Ekim ayına yerleştiriyor ve açık mektuba bağlantı veriyor.

**Bunun bir açık mektubu sunmanın kurnazca bir yolu olduğunu düşünüyorum.**

Üç talep de hâlâ orada duruyor ve imzalar tam olarak oldukları yerde. Ancak sayfayı bugün açtığınızda göreceğiniz ilk şey Forgejo'nun lansman duyurusu oluyor. Aşağı kaydırdığınızda ise fork kararını görüyorsunuz. Ancak ondan sonra orijinal mektuba ve o 49 isme ulaşabiliyorsunuz.

Git geçmişini incelememiş olsaydım, o isimlerden 47'sinin daha kimse fork kararını eklemeden önce orada olduğunu nasıl bilebilirdim?

Burada bir iddiadan diğerine kaymak çok kolay. “Bu kişiler Gitea'dan alan adlarını ve ticari markasını bir kâr amacı gütmeyen kuruluşa devretmesini istedi” ifadesi, kolayca “Bu kişiler Forgejo'yu başlatma kararımızı destekledi” şekline dönüşebilir.

İmzalar ilk iddiayı destekliyor. Peki, ikincisini ne destekliyor?

Eğer amaç okuyucuları güncel tutmak olsaydı, neden güncellemeleri imzaların altına ekleyip organizatörlerin kendi isimleriyle imzalamadılar? O zaman kimin neyin arkasında durduğunu bir bakışta anlayabilirdik.

**"Bugün imzamı alıp yarın onun üzerine başka neler ekleneceğine karar verme hakkına sahip değilsiniz."**

### “Kontrolü ele geçirme” iddiası nasıl kesin bir olgu gibi kabul görmeye başladı?

15 Aralık’ta [Forgejo faaliyete geçti](https://forgejo.org/2022-12-15-hello-forgejo/). Alan adlarını ve markaları Codeberg e.V. elinde tutacaktı. Duyuruda mektubun “yanıtsız kaldığı” (remained unanswered) yazıyordu. Ekim ayındaki kayıtlara göre mektubu kaleme alanlar hissedarların tutumunu biliyordu. Öyleyse bunu neden belirtmediler? Okuyanlar karşı tarafın tamamen sessiz kaldığını düşünebilirdi. Mektuba resmî bir yanıt gönderilip gönderilmediği ise ayrı bir konu.

[Kapanış ifadesi](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) daha da ileri gidiyor. Gitea'nın, şirketin proje üzerinde “total control” (tam kontrol) sahibi olduğunu onayladığını söylüyor. Atıfı takip ettiğinizde Gitea'nın 30 Ekim tarihli yanıtına ulaşıyorsunuz. Devir işlemi, şirkete marka üzerinde hatırı sayılır bir güç vermişti. Yazıda ayrıca proje sahiplerinin oylamaya devam edeceği de belirtilmişti. Bu durum, Gitea'ya bir “total control” (tam kontrol) iddiası atfetmeyi desteklemiyor.

Kelimeler birkaç saat içinde değişime uğradı. 30 Ekim saat 10:47 CET'de [organizatörlerin çalışma notları](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636), şirket kontrolünü ve girişim sermayesi fonlamasını planlanması gereken bir ihtimal olarak ele alıyordu. Saat 17:02 CET'ye gelindiğinde ise sonuç bölümü, kontrolün teyit edildiğini söylüyordu. [Aynı günün günlüğü](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) ise hissedarların anlaşamadığını belirtiyor. Bu, daha önce gördüğümüz alışveriş. Birisiyle anlaşamamak, onu görmezden gelmek ve bir projenin kontrolünü ele geçirmek üç farklı iddiadır. Yazı, girişim sermayesi fonlamasını da kanıtlamadı.

İşte atıf izinin ilginçleştiği nokta burası. [Codeberg’in lansman yazısı](https://blog.codeberg.org/codeberg-launches-forgejo.html) Gitea’nın ikinci yazısını kabul etmiş ancak ele geçirme iddiası için açık mektuba bağlantı vermiş. [Forgejo’nun ilk aylık raporu](https://forgejo.org/2022-12-26-monthly-update/), Gitea Ltd'nin ele geçirmeyi onayladığını belirtmiş. Bağlantısı sizi organizatörlerin sonucuna geri götürüyor. [Bir yıl sonra](https://forgejo.org/2023-11-monthly-update/) ele geçirme konusu, doğrudan açılış cümlesinin bir parçası haline gelmiş. [Karşılaştırma sayfası](https://forgejo.org/compare-to-gitea/) ise daha ileri giderek, orada belirli bir kararı tanımlamadan, kararları kâr peşinde koşmaya bağlıyor. Bağlantıları en başa kadar takip etseniz bile yine 30 Ekim gönderisinin tartışmalı yorumunda takılıp kalıyorsunuz.

Sonra aynı aylık raporda başka bir pasajla karşılaştım.

Forgejo’nun kendi beyanına göre, Forgejo'yu nihayetinde Codeberg kontrol ediyor. Oysa Forgejo'nun nasıl yönetileceğine kendisinin karar vermesi bekleniyor.

Bir dakika.

Yani nihai kontrol Codeberg'de olabilir ve Forgejo yine de kendi kendini yönetebilir.

Gitea’nın seçilmiş sahipleri projenin yönü hakkında oy kullanmaya devam ederken, Gitea Ltd neden alan adlarını ve ticari markayı elinde tutamadı?

O kadar çok atıf yapılan blog yazısında Gitea'nın aslında doğruladığı şey, alan adlarının ve ticari markanın şirkete devredilmiş olduğuydu.

**Peki, şirketin artık projenin tam kontrolünü elinde bulundurduğunu kim söyledi?**

#### Gitea o Aralık ayında hâlâ bir seçim düzenlemiş miydi?

Eğer şirket tam kontrolü ele alsaydı, yıllık seçimlere ne olacaktı?

[Gitea sonuçları 3 Şubat 2023 tarihinde yayınladı](https://blog.gitea.com/quarterly-23q1/). Mektubu alan üç kişi, Aralık 2022'deki ankette de yine zirvedeydi. techknowlogick 16 oy, Lunny 13 ve zeripath 10 oy almıştı. Oysa [yeni listede](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491), ilk ikisi şirket atamaları altında görünüyor.

Açıklama, [ilk tur sayımında](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png) alt yarıda yer alıyor. Seçmenler, insan seçmenin yanı sıra iki soruya yanıt verdiler. Yeni yönetişim önerisi kabul edilmeli mi? 18 lehine, 1 aleyhine, 5 çekimser. Eğer bunun sonucunda seçilmiş koltuklar boşalırsa, sıradaki adaylar bu koltukları doldurmalı mı? 20 lehine, 1 aleyhine, 3 çekimser.

Seçilen 3 sahip, yerini 6 kişiden oluşan bir Teknik Denetim Komitesi'ne bıraktı. Topluluk 3 üyeyi seçti, şirket ise 3 üyeyi atadı. Lunny ve techknowlogick şirket koltuklarına geçti. zeripath topluluk koltuğunu korudu. Sıradaki isim 9 oyla 6543 oldu. Son koltuk için iki aday 6'şar oy alarak berabere kaldı. [İkinci turda](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png), jolheiser bir çekimser oyla birlikte 12'ye 5 kazandı.

Bu kez oylama gizli yapıldı. Gitea, bir gözlemcinin birinci tur toplamlarına geç oy eklediğini iddia etti. Tablolardaki aritmetiği kontrol edebiliriz ancak geçen yıl yapabildiğimiz gibi münferit oyları yeniden saymamız mümkün değil. Daha da önemlisi, **o 18 oy yönetişim önerisini onayladı. Bu sayımda seçmenlerden alan adlarının ve ticari markanın devrini onaylamaları istenen hiçbir madde bulunmuyordu.**

Şimdi, şirketin alan adlarının ve ticari markanın sahipliği yoluyla projeyi kontrol ettiğini söyleyen [Forgejo’nun karşılaştırma sayfasına](https://forgejo.org/compare-to-gitea/) bakalım. Şirket kesinlikle 3 garantili koltuk kazandı. Ancak [Gitea’nın yol haritası için oylama kuralı](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531), topluluk koltuklarına biraz daha fazla ağırlık veriyordu. Bu kural uyarınca, şirketin 3 oyu, 3 topluluk üyesinin itirazlarını aşarak bir öneriyi kabul ettirmeye yetemezdi. Kuralın ima ettiği şey bu. Bu doğrultuda, yol haritası oylamasının 3'e 3 şeklinde sonuçlandığını gösteren yayınlanmış bir imza listesi bulamadım. Ticari markayı kimin elinde tuttuğu ile bir yol haritası önerisini kimin geçirebileceği ayrı sorulardır.

<details>
<summary>Gitea seçimlerinde ilk kez ne zaman iki aday eşit oy aldı?</summary>

[Gitea’nın 2026 seçim duyurusu](https://blog.gitea.com/toc-election-2026/), iki adayın ilk kez berabere kaldığını belirtiyor. Oysa [daha önceki üç aylık rapor](https://blog.gitea.com/quarterly-23q1/), bir beraberlik sonrası ikinci tura geçildiğini anlatıyor. Burada bir ayrım var. Önceki seçim sahipleri belirliyordu, yeni tüzük ise sonucu komite koltukları için bir yarışa dönüştürdü. 2026'da adaylar en başından beri komite için yarışıyordu.

Bir kez daha, iki aday 6'şar oy aldı. Bu sefer eşitliği bir script bozdu. [delvh'in paylaştığı oturumda](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), listede TheFox, Christopher'dan önce geldi. TheFox kazandı. delvh'in de belirttiği gibi, alfabetik sıralama kuralı kura çekildikten sonra eklendi.

Aynı seed ile çekilişi tekrarladım. Ekran görüntüsündeki sıralama TheFox sonucunu veriyor. [Sonradan yazılan kural](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198) gereği ChristopherHX'i başa koyduğunuzda ise ChristopherHX kazanıyor. [İkinci bir ekran görüntüsü](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) ChristopherHX'in sonucu kabul ettiğini gösteriyor. İki kaydı birlikte okuduğunuzda, bugün yayınlanan talimatları takip etmenin neden farklı bir kazanan verdiğini görebilirsiniz.

</details>

### Fork planlamasına ne zaman başladılar?

Kapanış metni bir olaylar dizisi sundu. Gitea talepleri kabul etmemişti, bu yüzden geriye tek seçenek olarak bir fork kalmıştı. Organizatörler bunu tartışmaya ne zaman başlamıştı?

[Forgejo’nun planlama başlıklarından birinde](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949), birisi teklifleri tarihe göre listeleme nezaketini göstermişti. [En eski taslağın](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) girişinde, sert fork planının büyük kısmını Loïc Dachary'nin, Gitea ikinci blog yazısını yayınlamadan önce, **29 Ekim** tarihinde yazdığı belirtiliyor. Ertesi sabah, [açık mektubun durum sayfası](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) hâlâ organizatörlerin bir yanıt beklediğini söylüyordu.

Bir B planına sahip olmanın olağan bir yanı yok. Hatta [31 Ekim güncellemesi](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5), 29'undaki hard fork önerisini bir kenara bırakacaklarını söylüyor. [3 Kasım'da Codeberg'den barındırmasını istedikleri](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea) şey ise Gitea'yı takip etmeye devam edecek bir soft fork'tu.

Dikkatimi çeken şey, [30 Ekim akşam güncellemesinden](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872) bağlantısı verilen [ortak bir planlama dokümanı](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download) oldu. Fork kararında ForgeFriends ihtiyaçlarının ne kadar rol oynadığını merak ediyordum. Birisi daha doğrudan bir soru sormuştu.

> Fork ile amacınız nedir?

[CET ile saat 23:03'te kaydedilen versiyonda](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095), “loic” imzasıyla yer alan giriş, federasyonu ilerletebileceği, sağlıklı yönetime sahip aktif bir proje istediğini belirtiyor. Büyük oranda GitHub kullanamadığı için, ForgeFriends bünyesinde kendisi ve birkaç kişi için bir Gitea fork'u sürdürüyor. Yazısını şu cümleyle bitirmiş.

> "Hedefim her zaman geliştirmeyi upstream'e taşımak oldu ve bunu Gitea fork'u ile yapabilirim."

Birkaç satır aşağıda, [personel planı](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) loic'in haftada iki buçuk gün ForgeFriends'ten yeni fork'a geçeceğini belirtiyor. Daha aşağıda ise taslak, federasyon özelliklerinin birleştirilmesini 3 Aralık tarihine koymuştu. Plan buydu. Peki, birileri bunları gerçekte ne zaman kullanabilecekti?

### Fork sonrası emekler ve fonlar nereye gitti?

Kodla başlayalım. Ekim ayında ForgeFriends hâlâ Gitea ile yaptığı haftalık senkronizasyonları raporluyordu. [16 Kasım](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/) itibarıyla ekip, Forgejo'ya geçişi tartışmaya başlamıştı. Rapor iki neden sunuyordu: Katılımcılar GitHub, Crowdin ve Discord gibi servislerle daha az sürtünme yaşayacaktı. Ve Forgejo, ForgeFriends'in istediği federasyon önceliğini sağlıyordu.

[Haziran ayındaki retrospektif](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/), bu geçişin tarihini Aralık 2022 olarak veriyor.

7 Haziran 2023'te birisi Fransız CHATONS forumundaki ilerlemeyi sordu. [Dachary](https://forum.chatons.org/t/federation-de-forges/1869/40), insanların hâlâ kullanabileceği bir şey olmadığını yanıtladı. Forgejo'yu hayata geçirmenin yaklaşık 9 aylık bir çabayı başka yöne kaydırdığını tahmin etti. Kendi görüşüne göre, bu sapma yapmaya değerdi. Eğer Gitea ile devam etselerdi, pek çok başka özelliğin federasyondan daha öncelikli hale geleceğini hesapladı. Şimdi ise bunu bir öncelik haline getiren bir proje vardı ve bunun yıllar kazandıracağını düşünüyordu.

ForgeFriends izlerini bulmak için Forgejo’nun kodlarını didik didik etmem gerekeceğini sanmıştım. Sonra [Forgejo’nun Mayıs 2024 raporunu](https://forgejo.org/2024-05-monthly-update/) okudum. O zamana kadar Forgejo, ForgeFriends web sitesine bile ev sahipliği yapmaya başlamıştı. ForgeFriends ve F3 için ayrı organizasyonlar kurmuş, her iki makineye de otomatize işleri çalıştırması için görev vermişti. 14 Haziran'da Forgejo [ilk F3 sürücüsünü birleştirdi](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Bu kez kredileri kontrol ettim. Ocak ayında [Dachary, F3'e odaklanmayı ve Forgejo sürücüsünün uygulanmasına yardımcı olmayı planladığını yazmıştı](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78). [Sürücü Haziran ayında geldiğinde](https://codeberg.org/forgejo/forgejo/pulls/3590), [Git yazar alanı](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) Earl Warren olarak görünüyordu.

Dachary’nin ismi neredeydi? [Issue'ları yöneten dosyanın](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go) ikinci satırında. [Driver dizinindeki](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) 43 Go dosyasının tamamı her iki adam için de telif hakkı bildirimleri taşıyordu. Bu satırlar bana her birinin ne kadar yazdığını söyleyemezdi. Ancak sadece Git author alanına bakarak bir ismi gözden kaçırmanın ne kadar kolay olduğunu gösterdiler.

<details>
<summary>Kod ForgeFriends ile Forgejo arasında nasıl gidip geldi?</summary>

ForgeFriends deposuna ne oldu? Ocak 2025 itibarıyla, [ForgeFriends uzak bir F3 arşivini yerel olarak aynalayabilen bir API'ye sahipti](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). 18 Mart'ta, [Forgejo gof3 sürümünü 3.10.6'ya yükseltti](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258) içerisinde Earl Warren, değişikliği ForgeFriends'ten aldığını ancak aynalama API'sini dışarıda bıraktığını söyledi. Bunu beraberinde getirmenin çok riskli olduğunu düşündü.

Warren'ın bağlantı verdiği orijinal commit artık o adreste mevcut değil. Ancak hayatta kalan bir ForgeFriends branch'indeki olayların sırasına bir bakın. İçerisinde tam da Forgejo'nun yeni merge ettiği commit yer alıyor, ardından birkaç commit sonra [ForgeFriends tarafındaki mirroring API](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac) ve sonrasında ise [3.10.6'dan 3.10.7'ye yükseltme](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd) geliyor. Projeler, özelliği sunma konusunda farklı kararlar alırken yükseltmeyi ortaklaşa paylaştılar.

Haziran ayında Warren [komut satırı araçlarını yükseltti](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) ve kaynağı yine ForgeFriends olarak gösterdi.

</details>

Ocak 2026'da, limiting-factor olarak bilinen bir geliştirici [ForgeFriends bünyesinde değişiklikleri orijinal forge'a geri aynalamak üzerine çalışıyordu](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). 18 Ağustos'ta ise aynı isim, [gof3 ve ilgili kodun Forgejo'dan kaldırıldığı commit'te](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b) görüldü. Açıklama oldukça netti: Kod henüz prodüksiyon için hazır değildi. Yayınlamak için bir neden oluşana kadar çalışmalar ayrı bir pull request üzerinden devam edebilirdi.

Bu beni Dachary’nin Gitea hakkındaki değerlendirmesine geri götürdü. Federasyonu öncelik haline getiren Forgejo bile bu çalışmaların bir kısmını yayınlamaktan alıkoydu. **Gitea'da hangi değişiklikler kodun daha fazla çalışmaya ihtiyacı olduğu için duraksadı, hangileri ise yazanın kim olduğu nedeniyle?**

#### Bir 50.000 € daha

[Açık mektubun Aralık 2 güncelleme sayfasında](https://gitea-open-letter.coding.social/updates/) yine 50.000 € ile karşılaştım. Aynı fon sağlayıcı, NLnet. Aynı hedef, federasyon. Bu kez okuyucular, çalışmaları takip etmeleri için Forgejo’nun feature branch'lerine yönlendirilmişti.

Bir dakika. Hibenin süresi 1 Ekim'de dolmamış mıydı? Nasıl olur da daha yeni Aralık ayında başlamış olabilir?

Dachary’nin hibe raporuna geri döndüm. İpucu, takip eden bir yorumdaydı. İlk hibe süresi dolmadan önce ekip, ikinci bir hibe için başvurmuştu. Yanıtındaki bağlantıyı takip etmek bana yeni proje numarası olan **2022-08-067**'yi verdi.

[28 Temmuz başvuru tartışması](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) hâlâ Gitea'ya federasyon eklenmesi hakkındaydı. Dachary; Gusted, Dodecahedron, 6543 ve kendisini listeledi. Gusted ile seçim başlığında ve mektupta zaten karşılaşmıştık. [24 Ekim bildirimi](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) projenin incelemeden geçtiğini söylüyordu. Miktar hâlâ tartışmaya açıktı. Ertesi gün Gitea şirketini duyurdu ve Dachary [başarılı başvurunun haberini](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) forumda paylaştı. İki gün sonra ise açık mektup imza toplamaya başladı.

Tarihlere bir bakın. 16 Kasım'da ForgeFriends, Forgejo'ya geçişi kamuoyuna açık bir şekilde tartışıyordu. 30 Kasım'da ise Dachary, hâlâ Gitea adını taşıyan grup adına [mutabakat zaptı](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) imzaladı. [1 Aralık'ta NLnet'ten karşı imzalı belgeyi aldığını bildirdi](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). Ertesi gün, mektubun web sitesi bu çalışmayı Forgejo ile ilişkilendirdi.

Gitea adına kayıtlı bir uygulamanın Forgejo ile nasıl bağlantılı olduğunu görmek için proje numarasını araştırdım. [Forgejo muhtırayı yayınladığında](https://codeberg.org/forgejo/sustainability/pulls/50), hem orijinal uygulama tartışmasına hem de NLnet proje sayfasına bağlantı vermişti. Muhtıra, Gitea'da federasyon kurulması çağrısında bulunuyordu. Çıktılar; Gitea, bağımlılıkları ve üçüncü taraf araçlara yönelik birleştirilmiş değişiklikleri veya yeni Go paketlerini içerebilirdi. Grubun imzacısı olarak Dachary, değişiklikler konusunda NLnet'i bilgilendirmekle sorumluydu.

NLnet’in kendi web sitesi de değişti. [Eylül 2023'te](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) hâlâ Gitea ismini kullanıyordu. [Şubat 2024 itibarıyla](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) ise Forgejo ismini veriyordu. [Eski proje adresi](https://nlnet.nl/project/Federated-Gitea/) artık [Forgejo sayfasına](https://nlnet.nl/project/Federated-Forgejo/) yönlendiriyor. Tarafların ne üzerinde ve ne zaman anlaştığını açıkça belirten ayrı bir yazılı ek belge bulamadım. Sadece isim değişikliği, bana fonların kötüye kullanıldığına dair bir iddiada bulunmam için hiçbir gerekçe sunmuyor.

#### Diğer €47,500'a ne oldu?

[NLnet fonu ayırır](https://nlnet.nl/entrust/faq/) ve üzerinde anlaşılan kilometre taşlarına ulaşıldığında talep üzerine ödeme yapar. [Forgejo’nun kapanış raporuna](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) göre, moderasyon araçları üzerindeki çalışmaların bir kısmı için 2.500 € ödenmiş. **Geriye kalan 47.500 €, yani %95'lik kısım, talep edilmedi.** Bu para zaten en başından beri Forgejo'ya hiç gitmemişti. [Kapanış açıklaması](https://codeberg.org/forgejo/sustainability/pulls/68), NLnet'in bu tutarı diğer projeler için kullanmakta özgür olduğunu söylüyor. Paranın bir sonraki adımda nereye gittiğine dair bir döküm bulamadım.

€2,500'u kim aldı? Özet bir isim vermiyor ancak [kullanıcıların diğer hesapları engellemesine olanak tanıyan PR'a](https://codeberg.org/forgejo/forgejo/pulls/540) bağlantı veriyor. Bu da beni sekizinci imzacısı olan Gusted'e geri götürdü. Ocak 2024'te [Gusted,](https://codeberg.org/forgejo/sustainability/pulls/34) işin çoğunun gönüllü olduğunu ve moderasyon özelliğinin NLnet tarafından ödendiğini yazmıştı. [Aynı değişiklik](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) bu rakamı netleştirdi. €2,500.

€47,500'ü masada bırakmak, Forgejo'nun ne yapacağını bilemeyeceği kadar çok parası olduğu anlamına mı geliyor?

Pek sanmıyorum. Talep edilmemiş bir hibe, bir projenin gelecek yılın maaşlarını ödeme kapasitesi hakkında bize pek bir şey söylemez. **Öyleyse, ilk turdaki kullanılmamış 50.000 € neden Gitea bakımcılarının harcayacak fazladan parası olduğunun kanıtı olarak sunuldu?**

<details>
<summary>Neden bir 50.000 €'luk başvuru daha var?</summary>

[Ayrı bir uygulama tartışması](https://codeberg.org/forgejo/sustainability/issues/1), halihazırda incelemeden geçmiş olan federasyon hibesini, Forgejo geliştirmesini desteklemeye yönelik yeni bir tekliften ayırıyor. Son tarih 1 Aralık idi. Revize edilen başvuru, 2022-12-035 olarak [25 Kasım'da yeniden sunuldu](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807). [Bu projenin kendine ait bir sayfası var](https://nlnet.nl/project/Forgejo/). Dachary'nin işvereni için tarif ettiği finansman, iki tur federasyon finansmanı ve bu başvuru, onun kişisel geliri olarak toplanamaz.

</details>

### €50,000 hakkındaki blog yazısı da plandaydı.

[30 Ekim akşamındaki taslak eylem planına](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093) geri döndüm. Daha önce okuduğum bir blog yazısı taslağı vardı.

Takvimdeki ilk madde olan 31 Ekim'de, Gitea'nın geçmişi, bugünü ve gelecekteki sürdürülebilirliği üzerine bir yazı yayınlanacaktı. Tartışılan konulardan biri, maaşlar için 50.000 €'dan fazla fon toplanmış olmasına rağmen, ortada kimse bulunmadığı için bu paranın boşa gitmiş olmasıydı. Taslak, sonucu bile sunuyordu: Gitea tam zamanlı personel istihdam edebilecek güçteydi; eksik olan ise bu işleri üstlenmeye istekli insanlardı.

Ertesi gün Dachary, [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/) başlıklı yazıyı yayımladı. [O günkü güncelleme](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) de yazıya bağlantı veriyordu. Bu makalenin başında bahsettiğimiz harcanmamış 50.000 €'yu hatırlıyor musunuz? Yazı yayımlanmadan bir gün önce, organizatörlerin fork için hazırladığı taslak eylem planı, bu tutarı Gitea'nın yeterli parası olduğunun bir kanıtı olarak çoktan listelemişti.

Loïc Dachary, [mektubun ilk taslağını](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) ve bir fork'un alternatifi olmadığını ilan eden [kapanış bildirisini](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c) yazdı. 2 Aralık'ta, 50.000 € tutarındaki hibe üzerindeki çalışmaları takip edebilmeleri için [okuyucuları Forgejo'nun feature branch'lerine](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf) yönlendirdi. 15 Aralık'ta ise [Forgejo lansman duyurusunu mektubun üstüne yerleştirdi](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[NLnet’in kuralları](https://nlnet.nl/entrust/faq/) işletmelerin katılımına izin veriyordu. Gitea bir şirket kurduğu için NLnet'in finansmanı geri çekmeyi planladığına dair hiçbir belirti bulamadım. Dachary'nin fork ile neyi başarmayı umduğuna gelince, bunu zaten yazılı olarak belirtmişti.

Bu beni tekrar açık mektuba geri getiriyor. **Organizatörler Gitea topluluğu adına taleplerini dile getirirken, aslında kimin çıkarlarını savunuyorlardı?**

## IV. Bölüm — Forgejo hayata geçtikten sonra

### Katkıda bulunmak için telif haklarını devretmek mi gerekiyordu?

Ekim 2023'te, bir kaynak dosyasının en üstündeki bir yorumla iki proje arasında başka bir anlaşmazlık başladı.

Forgejo ekibi Gitea'ya bir güvenlik düzeltmesi gönderdi. Yamadaki 3 dosya, biri Gitea yazarlarına diğeri ise Forgejo yazarlarına atıfta bulunan iki ayrı telif hakkı bildirimiyle açılmıştı. Bir Gitea maintainer'ı olan techknowlogick, ikinci satırın çıkarılmasını talep etti.

Sonra nedenini açıkladı. [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833) içinde, “copyright assignment” (telif hakkı devri) talep ettiğini söyledi. Eğer o yamayı ben gönderseydim, katkıda bulunan kişinin sorduğu sorunun aynısını ben de sorardım. Bir hatayı düzeltmek ne zamandan beri kodumun telif hakkını devretmek anlamına geliyordu? Bu kural nerede yazılıydı?

[5 Ekim'de techknowlogick, Codeberg üzerinden yanıt verdi](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Yanlış terim kullanmış olabileceğini söyledi. Gitea'nın yeni dosyalar için neden standart bir bildirim kullandığını açıklamaya çalışıyordu. Bir dosyayı düzenleyen herkesin bir satır eklemesi durumunda, bazı dosyaların bin satırdan fazla yorumla başlayabileceğini belirtti.

9 Ekim'de, [katılımcı](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) orijinal yazar Gusted'in Forgejo bildiriminin kaldırılmasına izin verdiğini doğruladı. Katılımcı bunu protesto ederek yaptı. [Commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) aynı değişikliği her 3 dosyada da gerçekleştirdi. Sadece eksi işaretiyle işaretlenen satır çıktı.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

Bu bize dosya üzerinde hangi ismin kaldığını söylüyor. Yazarın herhangi bir haklarından feragat edip etmediğini anlamak için, kodu katkı olarak sunarken yazarın tam olarak neyi kabul ettiğini bilmemiz gerekiyor.

[O dönemdeki Gitea kılavuzu](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) yeni dosyalarda bir Gitea telif hakkı bildirimi gerektiriyordu. [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) ise katkıda bulunanlardan, kodu ilgili lisans kapsamında sunma hakkına sahip olduklarını teyit etmelerini istiyordu. Her iki belge de sahipliği Gitea'ya devretmelerini gerektirmiyordu.

Bakımcı, talihsiz kelime seçimleriyle ne kastettiğini açıkladıktan sadece 18 gün sonra, Forgejo [aylık raporunda](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment) Gitea'ya kod katkısında bulunmanın artık telif hakkı devri gerektirdiğini vakur bir şekilde duyurdu.

Rapor, katkıda bulunan kişinin Forgejo telif hakkı bildirimini neden kaldırdığına dair ayrıntılara girdi. Ancak bakımcının yaptığı açıklamaya dair tek bir kelime bile etmedi.

İşin tuhaf kısmı şurada: Forgejo'nun “require a copyright assignment” (telif hakkı devri gerektiriyor) sözcüklerine eklediği [bağlantıyı](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428) takip ederseniz, tartışmanın hemen içinde bakımcının kendi açıklamasını bulacaksınız.

**Bakımcının sözleri, katkıda bulunanlara Gitea'nın politikasını değiştirip değiştirmediğini sormak için haklı bir sebep verdi. Forgejo'nun raporu ise bu soruyu çoktan yanıtlanmış bir mesele olarak ele aldı.** [Karşılaştırma sayfası](https://forgejo.org/compare-to-gitea/) bu iddiayı tekrarlıyor. Eğer bu Gitea'nın politikasıysa, [katkı şartlarındaki](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) hangi madde yazarların telif haklarını devretmesini gerektiriyor?

### “Öncelikli” nasıl oldu da “yalnızca müşterilere” dönüştü?

Forgejo’nun [karşılaştırma sayfasında](https://forgejo.org/compare-to-gitea/) bir cümle daha dikkatimi çekti.

> Advance notice of security releases is for **customers only**.

Güvenlik güncellemelerinin çıkacağı önceden yalnızca müşterilere bildiriliyormuş.

Neyse ki bu kez de kaynak vermişler. [Gitea’nın 24 Kasım 2023’te arşivlenen fiyat sayfasını](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) açtım ve ilgili hizmeti buldum.

> Priority security bug fix notifications

Güvenlik hatalarının giderildiğine dair öncelikli bildirimler.

**“Priority” öncelik demek. “Customers only” ise yalnızca müşteriler demek.**

Aradaki farkı açıklamama gerek yok sanırım.

GitHub’da herkes [Gitea’nın güvenlik duyurularını okuyabilir](https://github.com/go-gitea/gitea/security/advisories) ve [yeni sürüm bildirimlerine abone olabilir](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Fiyat sayfasının arşivlenmesinden üç gün sonra Gitea [1.21.1 ve 1.20.6 sürümlerini yayımladı](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) ve güvenlik düzeltmelerini herkesin görebileceği şekilde listeledi.

Hatta Forgejo ekibine de teşekkür etti.

Elbette bir sürümün çıktığı gün bildirim almakla çıkacağını önceden öğrenmek farklı şeyler. Ödeme yapan müşterilere ne kadar önceden haber veriliyordu? Başkalarının önceden haberdar olmasının gerçekten hiçbir yolu yok muydu? Forgejo’nun kaynak gösterdiği fiyat sayfasında bu iki sorunun da yanıtını bulamadım.

### Öneri değiştiğinde önceden verilen beğeniler geçerliliğini korur mu?

İsimlerin üzerinde yeni metinler belirdikçe yerinde sabit kaldığı o açık mektubu hatırlıyor musunuz? Forgejo, sert bir fork yapıp yapmamaya karar verme aşamasına geldiğinde, birisi aslında halihazırda mutabık kalmış olan kişilere geri dönüp dönülmemesi gerektiğini sordu. [Teklifi yazan](https://codeberg.org/forgejo/governance/issues/58) Earl Warren idi.

14 Ocak 2024'te Warren, eğer katılıyorlarsa teklife bir "thumbs-up" bırakmalarını, endişeleri varsa da yorum yapmalarını istedi. [Bir Shields.io katkıcısı](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731), aynı kodun hem Gitea hem de Forgejo için rozet verilerini çekebileceğini açıkladı. Peki, sonunda iki ayrı entegrasyon mu sürdürmek zorunda kalacaklardı? 21 Ocak'ta Warren, [API'leri uyumlu tutmaya çalışacağına dair bir taahhüt ekledi](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) ve konuyu gündeme getiren kişiyle durumu teyit etti. [Bu da onların endişesini giderdi](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

Peki ya halihazırda onay vermiş olan kişiler ne olacak? [Warren, iki başka geliştiriciye](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) şimdilik bu taahhüdü yerine getirmek zorunda olacak tek kişinin kendileri üçü olduğunu söyledi. Diğer herkes bundan fayda sağlayacaktı, bu yüzden eski destekçilerden teklifi tekrar okumalarını istemeye gerek görmedi. İki geliştiriciyi, eğer katılmıyorlarsa söylemeleri için davet etti.

Forgejo’nun [karar alma kılavuzu](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92), herkesin revize edilmiş öneriyle yaşayıp yaşayamayacağını sormayı öneriyor. Prosedürün isteğe bağlı olduğunu [en başta belirtiyor](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12). Neyse ki Warren, önerinin alt kısmına eklemeleri kaydetmiş. Bu tarihleri [tepki zaman damgalarıyla](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50) eşleştirebiliriz.

Gördüğüm 41 beğeni arasından 10 tanesi 21 Ocak taahhüdünden önceydi. Warren [26 Ocak'ta Gitea commit'lerini takip etme planlarını eklediğinde](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), o ilk 10 tanesi de dahil olmak üzere sayı 14'e yükselmişti. Bu erken dönem destekçileri her değişikliği okumuş ve onaylamış olabilirler. **Peki, kaç kişi nihai sürümü okuyup "evet" dedi? Beğeni sayısını saymak size bunu söylemeyecektir.**

Teklifin tamamını en baştan okuyup geçseniz bile gözden kaçırabileceğiniz bir değişiklik daha vardı.

[18 Ocak özeti](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) uygulama ile pratiği birbirinden ayırmıştı. Geliştiriciler yeni iş akışını 14 Ocak itibarıyla denemeye başlayabiliyordu. Anlaşma en erken 14 Şubat'ta belgelenecekti. Tüm özellik dallarının (feature branches) nihai birleştirilmesi (merge), bir sonraki büyük sürümü veya 1 Mart'ı (hangisi önce gelirse) bekleyecekti. [9 Şubat özeti](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) hâlâ aynı takvimi veriyordu.

Aynı sayfanın aşağılarına inin. [6 Şubat tarihli bir yorumda](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115) Warren, geliştirme sohbetinde sorduğunu ve hiçbir itiraz duymadığını söyledi. Anlaşmayı nihai olarak kabul etti. Uygulama süreci, zamanlama işi yapanlara bırakılmak kaydıyla derhal başlayabilirdi. Dört gün sonra, [PR #2319 tüm özellik dallarını (feature branches) birleştirdi](https://codeberg.org/forgejo/forgejo/pulls/2319). 1 Mart hâlâ haftalarca uzaktaydı. Bir sonraki ana sürüm ise [23 Nisan'da yayınlandı](https://forgejo.org/2024-04-release-v7-0/).

**9 Şubat'ta öneriyi okuyup görüş bildirmek için önünüzde bir sonraki haftaya kadar vakit olduğunu sandığınızı hayal edin. Kod, ertesi sabah merge edildi.**

### Gitea, Forgejo'dan yalnızca en basit düzeltmeleri mi kabul etti?

[Hard fork önerisindeki “Zamanlama” bölümünde](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) Warren, kaybedilecek çok az iş birliği olduğunu savundu. Forgejo'dan Gitea'ya sadece en önemsemsiz hata düzeltmelerinin aktarıldığını yazdı. Özellikler duraklatıldı, yeniden yazıldı veya reddedildi.

Destekleyici bağlantısı [Gitea üzerindeki kendi pull request'lerine](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren) gidiyordu. Bağlantıyı takip ettim ve bizzat kendisinin yazdığı bir özelliği buldum.

10 Eylül 2023 tarihinde Warren, [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403) numaralı issue'yu açtı. Verdiği örnekte, otomatik işler adına paylaşım yapan tek bir sistem hesabına yapılan aramanın 83 kullanıcı döndürdüğünü gösterdi. Harici uygulamaların bu hesabı doğrudan sorgulayabilmesini istiyordu. [Issue zaman çizelgesi](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50), Warren'ın aynı gün içinde `enhancement/feature` etiketini uyguladığını gösteriyor. Dört gün sonra Forgejo, issue'yu [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405) ile kapattı.

13 Kasım'da Gitea, [Warren’ın #28013 numaralı PR'ını](https://github.com/go-gitea/gitea/pull/28013) merge etti. Warren, Forgejo'dan cherry-pick ettiği commit'in ID'sini de eklemişti. [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) ve [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) üzerindeki yamaları (patches) indirip karşılaştırdım. İki site de diff başlıklarındaki Git nesne ID'lerini farklı uzunluklarda kısaltmıştı. Testler dahil her iki dosyadaki değişiklikler de birebir aynıydı. 12 Aralık'ta, [Gitea’nın 1.21.2 sürüm notları](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) bu değişikliği “Enhancements” başlığı altında listeledi.

Buna makul bir şekilde hata düzeltmesi de denebilir. Ancak her iki proje de bunu bir geliştirme olarak sınıflandırdı; Gitea ise yamayı hiçbir değişiklik yapmadan kabul edip yayınladı. 3 Şubat'ta Warren, iki proje arasındaki iş birliği üzerine yapılan özel bir tartışmada [önemsiz düzeltmelerle ilgili iddiayı tekrarladı](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631).

Burada kodun peşine kimin düştüğü önemli. Warren yamayı bizzat Gitea'ya getirdi. Bu örnek, Gitea bakımcılarının Forgejo'da yama arayıp aramadığı konusunda bize hiçbir şey söylemiyor. Ancak öneri, upstream'e gönderilen özellikler için 3 olası sonuç da sundu. **Onun kendi katkısını hangisi tanımlıyor? Duraklatılmış, yeniden yazılmış mı yoksa reddedilmiş mi?**

### Ortak bir düzeltme nasıl oldu da iki ayrı pull request'e dönüştü?

Forgejo ile olan bağlar nedeniyle bir Gitea maintainer'ı ile çalışırken gerçekten sorun yaşayan oldu mu? Aynı tartışmada, [algernon başına gelenleri anlattı](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Bir veritabanı sorunu üzerinde hatırı sayılır bir zaman harcadığını, ancak Codeberg ile sözleşmeli olduğu için çalışmasının kendisine atıf yapılmadan yeniden yazıldığını gördüğünü söyledi.

Git, isimleri yalnızca büyük/küçük harf farkıyla ayrılan iki dala sahip olmanıza izin veriyor. Bazı veritabanları ise bu isimleri özdeş kabul ediyor. 29 Aralık 2023 tarihinde, Gitea maintainer'ı wxiaoguang, [algernon ile birlikte bu düzeltme üzerinde çalışıp çalışamayacağını sordu](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon da kabul etti](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Birkaç saat sonra ise [PR #28651 üzerinden wxiaoguang'a](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) davetin yolda olduğunu ve kodu uygun gördüğü şekilde düzenleyebileceğini söyledi.

Aynı günün ilerleyen saatlerinde, konuşma başka bir sitede yön değiştirdi. [Forgejo başlığının arşivlenmiş bir kopyasında](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048), algernon’un yanıtı, yorumlarının sürekli silindiğinden şikayet eden birini alıntılıyor. Eğer bu yorum da kaybolursa, bunu iş birliği yapmayı reddetmek olarak kabul edeceklerdi. algernon onlardan Gitea için doğru düzeltmeyi yapmak adına GitHub üzerinden kendisiyle birlikte çalışmaları için ricada bulundu. Forgejo tarafıyla kendisi ilgilenecekti.

Ertesi gün, [wxiaoguang GitHub'da yazdığı bir yorumda](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) yorumunun tekrar silindiğini ve yamaya (patch) dokunmayacağını belirtti. [Daha sonra Forgejo ile arasına mesafe koyma isteğini detaylandırarak](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431), sadece kendi adına konuştuğunu ve Gitea topluluğu adına konuşamayacağını vurguladı. Elimizdeki tek alıntı, hangi yorumu kimin sildiğini bize söyleyemiyor. Kendi hesabı ise, teknik anlaşmazlıkların tek başına bu ikilinin neden yollarını ayırdığını açıklamaya yetmediğini gösteriyor.

10 Ocak'ta algernon [#28651](https://github.com/go-gitea/gitea/pull/28651) numaralı issue'yu bizzat kapattı. Sadece dört saatten biraz fazla bir süre sonra ise Lunny, [wxiaoguang’ın #28662](https://github.com/go-gitea/gitea/pull/28662) numaralı pull request'ini merge etti. Merge commit'inde algernon ortak yazar olarak listelenmemişti. Ayrıca uygulamalar da birbirinden farklıydı. Örneğin, algernon Microsoft SQL Server'ı açıkça kapsam dışında bırakmıştı; ikinci öneri ise bunu kapsıyordu.

Peki Forgejo sonunda hangi sürümü kullandı? 21 Ocak'ta, [algernon geri bildirimde bulunarak](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) Gitea'nın çözümünün sorunu çözmüş gibi göründüğünü belirtti, ancak test kapsamı konusunda hâlâ çekinceleri vardı. Hard fork gününe gelindiğinde, [Forgejo'nun veritabanı collation kontrolleri](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go), [Gitea'nın merge ettiği dosya](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go) ile bayt bayt aynıydı.

**İki geliştirici tek bir düzeltmeyi birlikte yazmaya karar verdi. Sonuçta iki tane yazdılar. Ve her iki proje de sonunda aynı olanı kullandı.**

### Diğer cevap nereye gitti?

Hard fork önerisindeki silinen yorumlar hakkında bir başka yazışma daha var. Bunu takip edebilmek için iki sekmenin açık olması gerekiyor.

3 Şubat 2024 tarihinde, [CactiChameleon9, Warren'a](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) Gitea'nın sadece önemsiz düzeltmeleri kabul ettiği iddiasının bir mübalağa olup olmadığını sordu. İnceledikleri kapatılmış pull request'lerin çoğu makul açıklamalara sahip görünüyordu. [Warren iki örnek verdi](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) ve okuyucuları projeler arasındaki iş birliği hakkında ayrı bir tartışmaya yönlendirdi.

CactiChameleon9 onu orada takip etti. [İkinci başlıktaki yanıtlarında](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741), her PR'ı kontrol etmediklerini kabul ettiler. Ardından orijinal başlıktaki bir cevaba geri link verdiler ve bunun kendi gördükleriyle eşleştiğini söylediler. Daha sonra yapılan bir düzenleme, cevabın moderasyondan geçtiğini belirtti. O linki takip ettiğinizde, yanıtı bulmayı beklediğiniz yerde [arşivlenmiş öneride](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) bir kaldırma bildirimiyle karşılaşıyorsunuz.

Bir başka katılımcı olan [KN4CK3R, sorunu özetledi](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Birisi bir soru sordu. Warren A cevabını verdi, bir başkası B cevabını verdi ve sonra B ortadan kayboldu. [Cyborus,](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029) mesajın içeriğine bakılmaksızın, yazarı yasaklandığı için gönderinin kaldırıldığını belirtti. Ertesi gün [Codeberg,](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) bir proje yasağına rağmen aynı mesajın defalarca paylaşılması nedeniyle başka kaldırma işlemlerinin yapıldığını bildirdi. Forgejo moderasyon ekibine de bir kopya ulaştı.

[İkinci başlıkta Warren,](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) 2023 sonlarında yasaklanan bir Gitea bakımcısının her iki yerde de paylaşım yaptığını yazdı. Ona göre bu durum, iş birliğinin ne kadar kötü bir noktaya geldiğinin başlı başına bir göstergesiydi. Ancak soruyu soran kişiye geri dönelim. **Onlar tam olarak neye katılmışlardı?** İki sekme arasında, hem desteklerini hem de kaldırılma nedenini okuyabilirsiniz. Okuyamayacağınız tek şey ise onayladıkları cevabın kendisi.

### Forgejo “bağımsız olarak geliştirildi” (developed independently) derken neyi kastediyordu?

[Şubat 2024'teki sert fork duyurusundan](https://forgejo.org/2024-02-forking-forward/) önce, Forgejo [her hafta Gitea'nın geliştirme dalgasını takip ediyordu](https://gitea-open-letter.coding.social/updates/). Değişen şey, bunu yapma biçimiydi. Önceden Forgejo, kendi değişikliklerini daha yeni Gitea kodunun üzerine yeniden uyguluyordu. Şimdi ise aktarmak için münferit değişiklikleri seçiyor. Yamaları kimin seçeceği ile onları kimin yazdığı iki farklı sorudur.

Forgejo'nun kendisini [2 Aralık 2024 karşılaştırma sayfasında](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/) nasıl tanımladığına bakalım.

> 2024 başı itibarıyla Forgejo, Gitea'dan bağımsız olarak bir "hard-fork" şeklinde geliştirilmektedir.

Aynı sayfada aşağıya doğru inip bir yamanın nereye gönderilmesi gerektiğine dair bir soruya bakın. Cevap, Forgejo katkıcılarının, içeri aktarmak üzere commit'leri düzenli olarak Gitea'dan kontrol ettiğini söylüyor.

Ne sıklıkla? [Mart raporu](https://forgejo.org/2024-03-monthly-update/) oldukça spesifikti. **Her hafta. İki kişi işi paylaşıyordu ve ekip, işin bir kısmını otomatize etmek için bir araç geliştirmişti.**

İkinci cümlenin daha sonra eklenmiş olabileceğini düşünmüştüm. [Web sitesi geçmişi](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) her ikisinin de birlikte yazıldığını gösteriyor. Yazar tarihi 8 Şubat'tı. Değişiklik [15 Şubat'ta web sitesinin ana dalına (main branch) işlendi](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). [Sayfanın o versiyonunda](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73), 57. satır geliştirmenin bağımsız olduğunu söylüyordu. 73. satır ise katkıda bulunanların, aktarmak üzere düzenli olarak Gitea'daki commit'leri kontrol ettiğini belirtiyordu.

On ay sonra, [11 Aralık'ta](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), bir okuyucu bu ifadeyi alıntılayarak hikayenin her iki kısmının da detaylandırılmasını önerdi. Forgejo bağımsız bir projeydi ve Gitea'dan gelen değişiklikleri seçici bir şekilde birleştiriyordu. [O gün verilen yanıt](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350), bağımsız geliştirmeyi, kodun nasıl değiştirileceğine kimsenin iznini almadan karar verebilme özgürlüğü olarak tanımladı.

Eğer mesele “we make our own technical decisions” (kendi teknik kararlarımızı kendimiz veriyoruz) olsaydı, web sitesi neden “developed independently of Gitea” (Gitea'dan bağımsız olarak geliştirildi) ifadesini kullandı? Gitea'dan gelen düzenli yama akışını öğrenebilmek için okuyucuların bir pull request'in nereye gönderileceği sorusuna kadar gelmesi gerekti.

İki gün sonra, Forgejo [cümleyi kaldırdı](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). [Düzenlemeye dair açıklama](https://codeberg.org/forgejo/website/pulls/514), açıkça [o tartışmaya](https://codeberg.org/forgejo/discussions/issues/251) atıfta bulunuyor ve teknik yönetişim ile kod bağımlılıkları için aynı kelimeyi kullanmanın okuyucuların kafasını nasıl karıştırabileceğini tarif ediyor. [14 Aralık](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/) itibarıyla sayfa, kod tabanlarının ayrışmaya başladığını belirtiyordu.

**Forgejo'nun yamaların nereden geldiğini hiçbir zaman açıklamadığını söylemek yanlış olur. Ancak her iki ifade de en başından beri sayfada mevcutsa, neden okuyucuların bunları kendilerinin birleştirmesine izin verildi ki? Forgejo, her hafta Gitea'dan hangi değişiklikleri alacağına kendisi karar verdi.**

<details>
<summary>Neden hard fork'u Şubat 2024 olarak tarihlendiriyoruz?</summary>

[İkinci yıl dönümü raporu](https://forgejo.org/2024-10-monthly-update/) sert fork işlemini Mart 2023'e, [üçüncü raporu](https://forgejo.org/2025-10-monthly-report/) ise Mart 2024'e dayandırıyor. Ben **Şubat 2024** tarihini kullanıyorum çünkü [o ayın raporunda](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) geçişin tamamlandığı belirtilmişti ve [v7 sürüm notları](https://forgejo.org/2024-04-release-v7-0/) da tarihi Şubat olarak gösteriyor.

</details>

### Aynı sekiz satır. Peki yazar neden farklı?

Gitea'dan Forgejo'ya giden bir yamanın (patch) yolculuğunda neler olduğunu görmek için gözle kontrol edilebilecek kadar küçük bir tane seçtim.

Mart 2024'te wxiaoguang, Gitea için bir webhook testi üzerinde çalışırken küçük bir yardımcı araç yazdı. Adı `IfZero`. Sağlanan değer sıfır olduğunda bir varsayılan değer döndürüyor. Yorum satırı dahil 8 satır.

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

İşte [orijinal Gitea commit'i](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). [Forgejo’nun Eylül commit'ini](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) açarsanız, yorumdaki noktalama işaretlerine kadar aynı sekiz satırı bulacaksınız. Gitea commit'i ayrıca bir testi de değiştirmişti. Forgejo ise sadece fonksiyonu almıştı.

Şimdi şu iki Git kaydına bir göz atın.

| | Gitea | Forgejo |
|---|---|---|
| Yazar | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

Forgejo commit mesajı, wxiaoguang’ın orijinal commit'inin ID'si olan `43de021…` ifadesini içeriyor. Bunu takip ederek kaynağa ulaşabilirsiniz. Ancak, bu yazının başında yaptığım gibi yazar ve yardımcı yazar (co-author) bazında katkıları sayarsanız, **Forgejo commit'inin kredisi Earl Warren'a yazılıyor. Sekiz satırın tamamını yazan kişi ise bu sayımda hiçbir kredi alamıyor.**

Bu, fonksiyonun Forgejo'ya ikinci gelişiydi. Mart ayında, [ilk portun commit mesajı](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) wxiaoguang ismini orijinal yazar olarak belirtmişti. Bu değişiklik [hızla geri alındı](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Fonksiyon Eylül ayında geri döndüğünde ise mesajda isim yerine upstream commit ID'si yer alıyordu. Fonksiyon [daha sonra tekrar kaldırıldı](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Bir yamayı port etmek, yazarı değiştirmek anlamına mı gelir?

Git, bir değişikliği yazan kişi ile onu depoya commit eden kişi için ayrı alanlara sahiptir. Bir kişi kodu yazıp bir başkası onu port ettiğinde, her iki isme de yer açılmış olur.

Forgejo tam olarak bunu yaptı. [Gitea'dan başka bir portta](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d) yazar Eric Hawicz, committer ise Michael Jerger. Hatta [orijinal commit](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) üzerindeki wxiaoguang için verilen co-author kredisi bile hayatta kaldı.

Peki ya dijital imzalar? [Forgejo’nun Aralık 2024 raporu](https://forgejo.org/2024-12-monthly-update/), bir yamayı (patch) taşıyan kişinin yeni commit'i kendi anahtarıyla imzalayabileceğini açıklıyor. Bir imza belirli bir commit'i kapsar. Onu farklı bir commit'e taşıyıp doğrulanmasını bekleyemezsiniz. Git, fonksiyonu yazan kişiyi, yeni commit'i imzalayan kişiden ayrı olarak hâlâ kaydedebilir. **Bu durum imzanın neden değiştiğini açıklıyor. Ancak yazarın (author) neden değiştiğini açıklamasız bırakıyor.**

<details>
<summary>İki kod taşıma örneği daha ve yanlış değişikliği gösteren bir commit kimliği</summary>

Diğer iki portta ise işin içine daha fazla muhakeme girdi. [Rezerve kullanıcı adı değişiklikleri](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc)'ya geçerken, porter kullanıcı adlarındaki noktalar konusunda projelerin farklı kuralları olduğu gerekçesiyle bir test dosyasındaki değişiklikleri eledi. [Avatar değişiklikleri](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f) için ise [Forgejo portu](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15), refactoring işlemini dışarıda bıraktı ve başka bir PR'dan bir test dosyasını dahil etti. Her ikisi de upstream commit ID'sini korudu. Her ikisinde de yazar alanındaki wxiaoguang ismi Earl Warren olarak değiştirildi. Bu vakalarda porter ek iş yapmak zorunda kaldı ve yamalar birbirinden farklılık gösteriyor.

Ve bazen hash bile yanlış oluyor. [Bir Forgejo submodule düzeltmesi](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) doğru [birleşik Gitea commit'ine](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa) bağlantı veriyor, ardından sadece ilk yamayı, yani [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e)'i aldığını söylüyor. Bu bağlantı sizi birleşik commit'in ebeveyni olan, bir token ile giriş yapmaya dair bir değişikliğe götürüyor. [Beş yamalık seri](https://github.com/go-gitea/gitea/pull/32571.patch) aslında [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2) ile başlıyor. Submodule düzeltmesi orada bulunuyor.

</details>

F3 sürücüsündeki o iki telif hakkı bildirimini hatırlıyor musunuz? Git yazar alanında Dachary’nin ismini gözden kaçırmıştım ama dosyayı açarak basitçe bulabildim.

O sekiz satıra geri dönelim. Faydalı bir fonksiyonu seçip diğerine taşıyan kişi takdiri hak ediyor. **Kim tarafından yazıldığını öğrenmek için neden başka bir depoya bir commit ID taşımak zorunda kalayım?**

#### O 500 commit'in kredisi kime yazıldı?

Sadece 2.500 € ödenen federasyon hibesini hatırlıyor musunuz? [Kapanış raporunda](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) koda dahil edilmiş bir özellik de listelenmişti. Bir sitede bir depoyu yıldızladığınızda, başka bir site bu aktiviteyi yakalayabiliyordu. Bağlantı beni Michael Jerger tarafından açılan [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680) numaralı konuya götürdü.

Aylar önce, pull request'in nasıl bölüneceğini tartışırken Jerger, [orijinal yazarlık bilgilerinin nasıl korunacağını sormuştu](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

6 Haziran 2024 tarihinde Earl Warren [PR'ı onayladı](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) ve geliştirme dalına (development branch) merge etti. Bir anda 500'den fazla commit sisteme girdi. [O gün açıkladığı](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638) üzere, yanlış merge seçeneğini seçmişti ve sonuç geçmişin okunmasını zorlaştırmıştı. Geçici olarak dal korumasını (branch protection) devre dışı bıraktı, dalı merge öncesindeki konumuna geri çekti, değişiklikleri tek bir commit olarak push etti ve korumayı yeniden sağladı.

Warren bu korumaları [dört ay önce bizzat duyurmuştu](https://codeberg.org/forgejo/discussions/issues/119). Ayrıca geri alma işlemi hakkında insanları bilgilendirmek için [ayrı bir tartışma da başlatmıştı](https://codeberg.org/forgejo/discussions/issues/173). Onaylanan sürüm ile final sürümünü karşılaştırdım. Git tree hash'leri birebir eşleşiyordu. Kod değişmemişti. [Tartışma kapandığında](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020) henüz hiçbir katkıcı etkilenmiş olduğunu bildirmemişti.

Jerger'ın sorduğu isimlere ne oldu?

[Branch üzerinde kalan commit](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557), Earl Warren'ı hem yazar hem de committer olarak listeliyor. Mesajı genişlettiğinizde orijinal geçmişten gelen 527 girişi hâlâ okuyabiliyorsunuz. 21 merge işlemini bir kenara bırakırsak, geri kalan 506 giriş beş isim taşıyor. Bunların 253'ü Michael Jerger'a ait. Warren'ın ismi ise iki merge işleminde görünüyor.

Bu yazının başında kullandığım yöntemi uygulayıp her bir yazar veya ortak yazarı için her commit'i bir kez sayarsak, Warren bu değişiklik için 1 kredi alıyor. Diğer 5 kişi ise hiç alamıyor. İsimleri mesajın gövdesinde yer alıyor ancak hiçbirinde `Co-authored-by` trailer'ı bulunmuyor. Forgejo daha sonra [katılımcı istatistiklerine ortak yazarları eklediğinde](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), okuduğu alan buydu.

Burada bir detay önem arz ediyor. Warren bu birleştirmeyi (merge) komut satırında manuel olarak yeniden yaptı. Forgejo’nun [web arayüzü](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) eş-yazar isimlerini zaten doldurabiliyordu, ancak [varsayılan ayarlar](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) yalnızca 50 commit ile sınırlıydı. Bu kadar uzun bir geçmiş yine de manuel bir kontrol gerektirecekti.

Bir yıl sonra, [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) ve [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070) numaralı kayıtlarda aynı iki isimle karşılaştım. Bu kez üç commit'in de yazarı Jerger, committer'ı ise Warren idi. Bu mesajlarda açıkça cherry-picked olarak işaretlenmiş olan sekiz Gitea commit'ini kontrol ettim. Her bir orijinal yazar, ilgili co-author listesinde yer alıyordu.

Birinin neden 500'den fazla commit'i tek bir commit altında squashlamak isteyeceğini anlayabiliyorum. **Peki, eğer mesajda orijinal geçmişten gelen 527 giriş için yer varsa, neden o 5 kişinin her biri için bir kredi satırı ayrılmadı?**

### Kaybolan lisans bildirimi

Bir okuyucu, bir yamayı Git üzerinden takip edebilir. Kaynak kod arşivini indiren biri ise commit log'u hiç açmayabilir. Peki, telif hakkı ve izin bildirimlerinden hangileri kodla birlikte gerçekten taşınır?

Bu değişikliğin tam da o zamanda gerçekleşmesinin bir sebebi var. [Haziran 2023](https://forgejo.org/2023-06-copyleft/) tarihinde Forgejo, proje bir bütün olarak geçiş yaptığında her dosyanın kendi lisansını koruyacağını belirtmişti. [Ekim ayında kabul edilen anlaşma](https://codeberg.org/forgejo/governance/pulls/24) ise GPLv3 veya daha yeni bir sürüm üzerinde uzlaşmış, geçişin ise bir katkı (contribution) bunu gerektirdiğinde gerçekleşmesine karar vermişti.

26 Temmuz 2024 tarihinde Warren, [konteyner imajlarını temizlemek için bir değişiklik](https://codeberg.org/forgejo/forgejo/pulls/4698) sundu. [Bir incelemeciye](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755), lisans değişikliğinin beklenmekte olduğunu söyledi. Eğer bu çok uzun sürerse MIT lisansına geri döneceğini belirtti. 22 Ağustos'ta, [lisans değişikliği](https://codeberg.org/forgejo/forgejo/pulls/4737) önce sisteme girdi. Temizlik kodu ise sadece bir dakikadan biraz sonra takip etti.

Ağustos 2024'te [Forgejo, GPLv3 veya daha yeni bir sürüme geçiş yapacağını duyurdu](https://forgejo.org/2024-08-gpl/). Kendi [sürüm 9 sürüm notlarında](https://forgejo.org/2024-10-release-v9-0/) kodun çoğunun hâlâ MIT lisanslı olduğu belirtilmişti. Bu durum, sürüm 9'u indiren birinin gerçekte ne aldığı sorusunu sormayı gerektiriyor.

[Gitea’nın MIT lisansı](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) modifikasyona ve alt lisanslamaya izin veriyor. Ayrıca telif hakkı ve izin bildirimlerinin, yazılımın kopyalarına veya önemli kısımlarına **dahil edilmesi gerektiğini** belirtiyor. Bu bildirimlerin ileriye taşınması, lisansın bir koşulu.

[Eski kök dizin dosyası](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE), Forgejo, Gitea ve Gogs yazarlarının isimlerini doğrudan MIT şartlarının üzerine yerleştirmişti. [94631cc numaralı commit](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) bu dosyanın yerine GPL'i koydu. [Forgejo 9.0.0 kaynak arşivi](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) hâlâ, [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz) içerisindeki aynı yollardaki dosyalarla bayt bazında tamamen aynı olan ve Gitea telif hakkı bildirimlerini taşıyan **1,119 Go dosyası** barındırıyor. Bunlardan 1,115 tanesi açıkça MIT diyor.

MIT lisansı, bildirimlerin deponun kök dizinindeki `LICENSE` dosyasında bulunması gerektiğini söylemiyor. Forgejo, GPL'i benimseyip orijinal telif hakkı ve MIT izin bildirimlerini, hangi kodları kapsadıklarını açıklayan bir notla birlikte ayrı bir dosyada bir arada tutabilirdi.

[version 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) ve [version 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz) için resmi kaynak sürümlerini indirdim. Her ikisi de, depo etiketini (repository tag) indirerek elde edemeyeceğiniz `public/assets/licenses.txt` adlı bir dosya içeriyor. [Sayfa alt bilgisindeki Lisans bağlantısı](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28) sizi buraya yönlendiriyor. Eski bildirim oraya mı taşınmıştı?

Versiyon 9'daki o dosyada “The Gitea Authors” (Gitea Yazarları) ifadesini aratırsanız 3 sonuçla karşılaşırsınız. Üstlerindeki başlıklara bir bakın. Biri actions-proto-go için, biri Gitea SDK için ve biri de nektos/act içindeki bir paket için. Versiyon 8'de dördüncü bir girdi olarak [Gitea’nın LFS modülü](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26) bulunuyordu.

Neden biri ortadan kayboldu? Lisansı değiştiren aynı commit, [lisansları toplayan komuta](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) `--ignore code.gitea.io/gitea` parametresini ekledi ve [Forgejo’nun GPL metnini başa koydu](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren,](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) aracın farklı lisanslar altında aynı Go paket ismini kullanan iki proje nedeniyle sorun yaşadığını açıkladı. [LFS lisans dosyasının kendisi](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) hâlâ hem Gitea'ya hem de LFS katkıcılarına atıfta bulunuyor. Her iki sürümde de bayt bazında tamamen aynı. Ortadan kaybolan şey, listedeki girişiydi.

<details>
<summary>8 sürümünden 17.0.3’e kadar asıl lisans bildirimini hangi kaynak kod arşivlerinde aradım?</summary>

Ardından, boşlukları, noktalama işaretlerini ve büyük/küçük harf kullanımını göz ardı ederek Gitea deposunun kök dizininden tam bildirimi aradım. 8. versiyonda tek eşleşme kök dizindeki `LICENSE` dosyasıydı. 9. versiyonda ise ne etiket arşivinde ne de oluşturulan liste ile resmi kaynak sürümünde herhangi bir eşleşme bulamadım.

Kimse geri koydu mu? 10 Aralık 2026 tarihinde yayınlanan iki resmi kaynak sürümü olan [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) ve [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz) üzerinde aynı kontrolü yaptım. Hiçbirinde orijinal bildirimin bozulmamış bir kopyası bulunmuyordu. Sayfanın her iki versiyonunda da “The Gitea Authors” (Gitea Yazarları) ifadesi, hem actions-proto hem de SDK altında ikişer kez listelenmişti.

</details>

**Peki, Gitea’nın kendi MIT lisans bildirimi tam olarak nerede?**

[Bir Gitea testinde](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5) daha küçük bir örnek mevcut. Forgejo, kaynak dosyadaki Gitea telif hakkı satırını aktarmadan [testi mevcut bir dosyaya kopyaladı](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc). Bu sefer Git yazar kredisi hayatta kaldı.

**Forgejo kendi projesi için GPL'i benimseyebilir. Gitea'nın kopyalarını veya önemli kısımlarını dağıttığı sürece, orijinal telif hakkı ve MIT izin bildirimlerini hâlâ dahil etmek zorundadır.**

Lisans etiketlerinde yorum payı daha az. [Daha sonraki bir Forgejo ağacında](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4), 62 Go dosyası [SPDX listesinde](https://spdx.org/licenses/) bulunmayan tanımlayıcılar kullanıyor. Altmış tanesi [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), biri [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go) diyor ve [biri de sonuna nokta eklemiş](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). Versiyon 3 veya sonrası için standart yazım şekli [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html) biçimindedir.

### Bir kütüphane lisans listesinden nasıl kaybolur?

Aralık 2025'te, Forgejo geliştiricisi Gusted [pratik bir soru ortaya attı](https://codeberg.org/forgejo/discussions/issues/431). Forgejo'daki bazı dosyalar Gogs, Gitea ve Forgejo geliştiricilerinin ellerinden geçmişti. Her okuyucunun, hangi kodu okuduğunu ve hangi lisansın geçerli olduğunu anlamak için Git geçmişini didik didik etmesi mi gerekiyordu?

Altı ay sonra, ilgisiz bir kütüphanenin lisansını incelerken, otomatik olarak oluşturulan listede bir boşluk keşfetti.

[Forgejo 15.0.3 bağımlılık listesini](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) [Go lisans envanteriyle](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json) yan yana açın. Avatar fotoğraflarından meta verileri temizlemek için kullanılan bir kütüphane olan exif-terminator'ı arayın. İlk dosyada var, ikincisinde ise eksik. 13.0.0 ile 13.0.5 arası, 14.0.0 ile 14.0.5 arası ve 15.0.0 ile 15.0.3 arasını kontrol ettim. **16 sürümün tamamında aynı eksiklik mevcuttu.**

<details>
<summary>Kütüphane 16 sürümün lisans listesinde yoktu. Aracın uyarısı derleme sırasında neden görünmedi?</summary>

[Derleme komutu](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) aracın hata çıktısını göz ardı ediyor ve komut başarısız olsa bile derlemenin devam etmesine izin veriyordu. Bu davranış [GPL geçişinden önce de mevcuttu](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). 16 Haziran 2026'da [Gusted çıktıyı tekrar aktif hale getirdi](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). Araç kütüphaneyi tanıdı ve onu yasaklı olarak listeledi. Ertesi gün Forgejo [bu özelliği kaldıran bir değişikliği birleştirdi](https://codeberg.org/forgejo/forgejo/pulls/13105). [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod) sürümüyle birlikte kütüphane bağımlılık listesinden de silinmişti.

Ayrıca [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) ve [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz) için resmi kaynak sürümlerini de paketlerinden çıkardım. Üçü de kütüphanenin kendi AGPL lisans dosyasını beraberinde getiriyordu. Hiçbiri lisans sayfasında kütüphanenin adını zikretmemişti.

</details>

Bir aracın bir kütüphaneyi yasaklı olarak işaretlemesi hukuki sorunu çözer mi? [GPLv3'ün 13. Bölümü](https://spdx.org/licenses/GPL-3.0-only.html) bir eseri, geçerli ağ etkileşimi gerekliliklerine tabi olmak kaydıyla AGPLv3 koduyla birleştirmeye açıkça izin verir. **Doğrulayabildiğimiz şey, okuyucuların kütüphaneyi lisanslar sayfasında bulamadığı ve derleme işleminin aracın uyarısını geliştiricilerin görüş alanının dışında tuttuğudur.**

## V. Bölüm — Aynı ölçüt

Mektubu yazanları 2022 yılında rahatsız eden şey, Gitea ismine ne olduğunun ancak devir işlemi tamamlandıktan sonra öğrenilmiş olmasıydı. Bence haklı bir noktaya değiniyorlardı. Koda bağlı isimlere de aynı özenin gösterilmesini isterdim. Forgejo indiren biri, bir dosyayı açtığında kimin çalışmasını hangi şartlarla aldığını görebilmeli.

Mektup, Gitea'dan topluluğa saygı duymasını ve önemli kararları açıkça açıklamasını talep ediyordu. Organizatörlerin, topluluk adına konuşmalarını kimin istediğini bize söylemelerini isterdim. İsimlerinin üzerine eklenen beyanları kaç kişi imzaladı?

Açık mektuptan kaynak arşivine kadar benim için önemli olan, hangi ismin hangi söz ve işle yan yana geldiğidir. Bir mektubu imzalayan kişiler, isimlerinin neyin altında görüneceğini bilmelidir. Kod yazan kişiler ise kendi isimlerini yazdıkları kodun yanında bulabilmelidir.

**2022’de bunu Gitea’dan istemek yerindeyse bugün neden Forgejo’dan da aynısını istemeyelim?**

---

**Son bir not**

Bu yazının araştırma, analiz, yazım ve çeviri aşamalarında GPT ve diğer yapay zekâ araçlarından yoğun biçimde yararlandım. Araştırma sırasında bu araçlar burada ele aldığım ipuçlarının önemli bir bölümünü kendileri bulup izini sürdü, kanıtlar ortaya çıkardı ve yazıda tartıştığım soruların önemli bir kısmını gündeme getirdi.

Forgejo’ya katkıda bulunuyorsanız ve burada değindiğim sorunlar üzerine kodu, belgeleri, duyuruları ya da proje karşılaştırma sayfasını değiştirmeyi düşünüyorsanız önce kendi yapay zekâ sözleşmenizi ([AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md)) okuyun.

Özellikle de ilk maddeyi.

> This includes content that you authored but was motivated by a suggestion of AI.

Her kelimeyi kendiniz yazmış olsanız bile fikir bir yapay zekâ önerisinden doğduysa bunu açıklamanız gerekiyor.

**Unutmayın.**
