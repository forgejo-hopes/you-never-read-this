2022年10月、Gitea は会社の設立を発表した。その数日後、Gitea コミュニティの名で公開書簡への署名集めが始まった。さらに2か月後、Forgejo が誕生した。多くの人が知っているのは、おそらくここまでの話だ。その後数年にわたり、Forgejo は告知やブログで、自分たちが生まれた経緯をこう説明してきた。Gitea の商業化と、Forgejo の言う「企業によるプロジェクトの乗っ取り」に、コミュニティが応えたのだと。そこで強調されていたのは、コミュニティによる運営、透明性、ソフトウェアの自由、そして Gitea から独立した開発方針だった。

この話はどこまで裏付けが取れるのだろう。そう思って、当時の公開書簡、選挙の記録、署名者一覧、両プロジェクトの発表、そして Git の履歴をたどってみた。調べてみると、事実は多くの人が知る話とはまるで違っていた。最初から話そう。

## 第1部 — 事の始まり

### なぜ Gitea は会社を設立したのか

6年目を迎える頃には、Giteaはバウンティ、寄付、そして助成金の活用を試みていた。ソフトウェアのメンテナンスを担う人々へ、これ以外にどこで安定した収入を見出せというのだろうか。

[2022年10月25日の Gitea の発表](https://blog.gitea.com/open-source-sustainment/)には、具体例が挙がっていた。サポートにお金を払う意思があっても、社内規定で個人とは契約できない企業がある。Gitea が法人になれば契約を結び、実際に作業するメンテナーに報酬を払える。すでに数人のメンテナーにパートタイムの仕事を打診していて、いずれはフルタイムに移行してほしいとも書いてあった。

同じ投稿には、Lunny XiaoがすでにGiteaのドメインと商標を新会社へ譲渡したとも記されていた。その後の数日間で、2つの疑問が浮上した。Giteaが開発者に報酬を支払うためには、会社が必要なのか？そして、仮に必要だとしても、なぜその会社がGiteaの名前を手に入れなければならないのか？

### 50,000ユーロを請求しなかったからといって、Gitea には資金の余裕があったのか

2022年10月31日、Loïc Dacharyは[自身の個人ブログ](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/)において、全く異なる説明を展開した。彼は、Giteaでの活動に対して当初から報酬を受け取っていたと述べている。彼の見解によれば、プロジェクトには開発者への支払いに困るような事情などなかったという。コアメンテナーたちは、50,000ユーロを捨て去ることなど造作もないほど十分な資金を持っていた、と彼は主張した。彼は、株主たちが利益最大化への動きを隠蔽するために「持続可能性」という言葉を隠れ蓑にしていると非難した。

Loïc Dacharyという名前を覚えておいてほしい。署名の話になったら、また彼のことに触れる。まずは、50,000ユーロの行方を追おう。

Dacharyのブログ記事にある50,000ユーロという数字をクリックしてみた。すると[彼の2022年10月3日の助成金報告書](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981)へと飛ばされた。その報告書には金額の記載はない。ただ、なぜ作業が停滞したのかについては説明されている。

では、その数字は一体どこから出てきたのだろうか。レポートのリンクを辿り、アプリケーションまで遡ってみた。2021年8月、[Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) では、フェデレーションのために NLnet へ 50,000ユーロを申請するという計画が詳しく述べられていた。例えば、あるサイトにアカウントを持っていて、別のサイトでホストされているプロジェクトにバグを見つけたとする。その際、改めてサインアップし直すことなく、既存のアカウントを使ってバグを報告したり議論に参加したりできるようにする、というのがそのアイデアだ。[ドラフト作業計画](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) でも同額の予算が用いられていた。[NLnetのプロジェクトページ](https://nlnet.nl/project/Gitea/) は助成の事実は認めているが、実際にいくら授与され、いくら支払われたのかという具体的な数字については一切触れていない。

宛先となった当事者たちは、その時間を割けるかどうか確信が持てずにいた。助成金の対象に他の開発者を追加する手伝いをするという申し出も、期限が切れるまで返答がないままだった。奇妙なのはここからだ。助成金でカバーされるはずだった特定のタスクは手つかずのままだった一方で、開発者たちはボランティアとして実際に[一部の基礎作業をマージさせていた](https://github.com/go-gitea/gitea/pull/19133)のだ。この助成金は2022年10月1日に失効した。

なぜあの助けの手が差し伸べられた提案に対して、誰も返答しなかったのかを知りたい。だが、仮に書類手続きがすべて完了し、最後の一つのタスクまでやり遂げられたとしよう。**その翌年、バグを修正し、パッチをレビューし、サポートへの問い合わせに対応する誰かに、一体誰が報酬を支払うのだろうか？**

Giteaは、サポート契約が業務費用を賄う助けになることを期待していたが、それがうまくいくかどうかは妥当な疑問であった。Dachary自身のレポートには、時間に余裕のある人材を見つけることや、返信を得ることの難しさが記録されている。そこには、十分な資金があるために助成金を辞退した者がいたという兆候は一切示されていない。また、株主たちが営利目的を隠していたかどうかについては、さらに何も語られていない。

### Gitea のプロジェクト責任者に宛てた公開書簡

10月27日の話に戻ろう。その書簡は、会社側による発表が提起したもう一つの疑問、すなわちGiteaのドメインと商標はどうなるのか、という点についても触れていた。

[2022年10月の公開書簡](https://gitea-open-letter.coding.social/) は、“Dear Gitea Owners” (“Giteaのオーナーへ”) という言葉で始まる。これは [Lunny Xiao、Matti Ranta、Andrew Thornton の3人](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners) に宛てられたものである。Giteaにおいて “owner” (“オーナー”) とは、毎年選挙が行われるプロジェクト上のロール（役割）であった。これら3名は、2022年度の任期を務めるために選出されていた。

最初の文は “In the name of the Gitea Community who elected you last year” (昨年あなたを選出したGiteaコミュニティの名において) と始まり、営利企業の設立を歓迎する内容へと続いている。

もしこの話が「Giteaの商用化を巡る争い」として語られているのを聞いてきたなら、後半の部分は見落としがちだ。書簡の執筆者たちは、開発者が生計を立てることを全く否定していなかった。彼らを憤慨させたのは、[新会社の設立発表](https://blog.gitea.com/open-source-sustainment/)の中で、Lunny XiaoがすでにGiteaのドメインと商標を同社に移転させていたことを知ったことだった。書簡では3つの要求がなされた。

1. Giteaコミュニティによって所有される非営利団体を設立せよ。
2. Giteaの商標とドメインを、それ（Forgejo）へ譲渡すること。
3. 非営利団体との混同を避けるため、社名を変更する。

その書簡は、発表がいかに不評であったかという判断を下して締めくくられていた。10月28日、[自称Gitea maintainer](https://news.ycombinator.com/item?id=33374148)は、発表の進め方が悪かったという点には同意したものの、書簡については過剰反応であると述べた。主催者側は[その異議についても記録している](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406)。彼もまた、すべてのmaintainerを代表して発言できるわけではなかった。彼のコメントは、2つの問いがいかに容易に混同されてしまったかを物語っている。発表に対して不満があったのか？ それとも、会社名の変更を望んでいたのか？

#### ドメインと商標はいつからコミュニティのものだったのか

[Lunnyによれば](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/)、彼は当初から`gitea.io`と`gitea.com`の両方を個人で所有していたとのことだ。プロジェクトの成長に伴い、彼はブランドを保護するためにGiteaの商標を登録した。

その書簡が登場したとき、Giteaは1,000人を超えるコントリビューターを抱える人気のあるオープンソースプロジェクトとなっていた。主催者たちは、ドメインと商標を、まだ存在すらしていない非営利団体へと譲渡することを望んでいた。彼らは、Gitea Ltdの名前変更までも要求していたのである。

コミュニティがそれらの資産を所有することになったのは、正確にはいつだったのか？プロジェクトが初めて外部からのコントリビューションを受け取った時か？最初のメンテナーが加わった時か？それともGitHubのスター数が特定の数に達した時なのだろうか？

私はその書簡の最初の脚注に従って、[当時施行されていたコントリビューションガイドライン](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)を確認した。そこには確かに、年次選挙の実施と、新たに選出されたプロジェクトオーナーへの引き継ぎが求められていた。しかし、Lunnyが個人で保有するドメインや商標をそれと共に引き継ぐことを義務付ける条項は見当たらなかった。

ここで言う「ownership（所有権）」とは何を意味していたのだろうか？ 2016年11月4日の[Lunny の初稿](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62)に立ち返ってみた。退任するオーナーたちは、後継者に権限を引き継がなければならなかった。その直後の文章には、もしオーナーが貢献ルールに違反した場合、コントリビューターはプロジェクトを「fork（フォーク）」して継続できると記されていた。

この文書の中で、最初にフォークについて言及したのは Lunny 自身であった。[あるレビュアーは](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) その代わりに、他のオーナーたちが問題のあるオーナーの権限を剥奪できるようにすることを提案した。[その日にマージされたバージョン](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) には、すでにその変更が含まれていた。1ヶ月後、Gitea が [Gogs から分離した経緯を説明した](https://blog.gitea.com/welcome-to-gitea/) 時、そこで提起された疑問は、誰がリポジトリへの書き込み権限を持つのか、そしてどのコントリビューションを受け入れるかを誰が決めるのか、という点であった。

2017年1月10日にマージされた[PR #631](https://github.com/go-gitea/gitea/pull/631)によって、「権限を譲渡する」という表現が「所有権を放棄する」へと[書き換えられた](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5)。書簡の署名者たちが2022年に目にしたのは、まさにその文言であった。しかし、文章を最後まで読んでみれば、受け手は依然として新たに選出されたオーナーたちである。その条項には、ドメインも商標も明記されておらず、それらを受け取るための非営利団体も指定されていない。

オープンソースプロジェクトが、商標やドメインの管理を非営利団体に委ねるというケースは過去にもあった。2021年には、Mozillaが[Rustの商標とインフラ資産を新設されたRust Foundationへ譲渡した](https://rustfoundation.org/media/hello-world/)。

だから、非営利団体を設立するという提案は、ごく当たり前のものに思えた。

私が引っかかったのは、言葉の変化だ。[公開書簡](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md)ではドメインと商標を「譲渡する」（transferred）よう求めていた。ところが、[署名を呼びかける文案](https://codeberg.org/forgejo/gitea-open-letter/issues/5)では、これが「返す」（given back）に変わっている。

**コミュニティに「渡す」のと「返す」のとでは、意味が違う。**

一方は、今後それらの資産を誰が保持すべきかという提案である。もう一方は、かつてはコミュニティがそれらを所有していたのに、誰かに奪い取られてしまったかのような印象を抱かせるものである。

[Giteaのローンチ告知](https://blog.gitea.com/welcome-to-gitea/)、[選挙記録](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399)、そして[コントリビューションガイドライン](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)をすべて読み込んだが、コミュニティがそれらのドメインや商標を所有していた、あるいはLunnyに対して代理での保持を依頼したという記録はいまだに見当たらない。

#### 結局、Gitea は返答したのか

10月30日、Lunnyとtechknowlogickは[Giteaの公式ブログ](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/)にて、譲渡が完了したこと、そしてプロジェクトオーナーが引き続き資金調達とプロジェクトの方向性について投票を行うことを報告した。彼らの投稿はコミュニティの懸念に応えるものだったが、あの書簡や仲介者、あるいは3つの要求に対する株主の決定については、一切言及していなかった。

仲介者に関する説明は[レター主催者による10月30日のアップデート](https://gitea-open-letter.coding.social/updates/)によるものである。**彼らの話では**、議論が行われたものの、株主たちは要求に同意しなかったとのことだ。しかし、Gitea側からその協議内容を裏付ける声明は見当たらない。

[結びの声明](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)において、主催者自身も話し合いが行われたことを認めていた。しかしながら、「the shareholders of Gitea Ltd do not agree to the demands」("Gitea Ltdの株主は要求に同意しない") は、「Gitea Ltd decided to ignore the demands」("Gitea Ltdは要求を無視することに決めた") へと変貌していた。株主が要求を拒絶することと、それらを無視することは全く別の話である。

その投稿は3つの要求すべてに対して、一つずつ回答したのだろうか。いいえ。しかしGiteaは、誰がドメインと商標を保持しているのか、そして誰がプロジェクトの方向性を決定するのかについて、公に言及した。主催者たちは、結びの声明の中でその投稿へのリンクさえ貼っている。**「Their own log records disagreement (彼ら自身のログが不一致を記録している)」。 「Their closing statement cites a public response (彼らの結びの声明は公開された回答を引用している)」。 会社が “decided to ignore the demands (要求を無視することに決めた)” という証拠を、彼らはどこから得たのだろうか。**

結びの言葉にあるリンクを辿ると、Giteaの公式ブログに辿り着く。しかし、Giteaコミュニティの名においてこの書簡に署名するには、Gitea自身のレポジトリの外へ出て、別のプラットフォーム上にあるSocialCodingという組織を見つけ出さなければならなかった。

## 第2部 — 誰が Gitea コミュニティを代表しているのか

### Gitea コミュニティを代表するのに、なぜ署名を集めたのは Codeberg だったのか

もしこの書簡に署名したいと考えたなら、[10月27日の指示](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md)に従ってCodebergへと導かれたはずだ。そこでは、ファイルに名前を追記した上で `SocialCoding/gitea-open-letter` に対してプルリクエストを作成することが求められていた。リストはGiteaのGitHubリポジトリの外側、そこに保管されていた。**Giteaへの貢献実績をこれまで一度でも示した必要はなかったのだ。**

もしGitHubのリポジトリや公式フォーラムを通じてGiteaを追っていたとしたら、SocialCodingというグループが別のプラットフォーム上で、私のコミュニティの名を借りて署名を集めていることを、どうやって知ることができただろうか。

[招待状の草案](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827)の中に、ひとつ気になる点があった。執筆者は毎日Giteaのコードに触れてはいたものの、GitHubのアカウントは持っていなかったということだ。この点は念頭に置いておいてほしい。

それなら、GitHubでプルリクエストを開こうとして苦労する人がいても不思議ではない。しかし、主催者たちが求めていたのはGiteaコミュニティ全体からの支持であった。GitHub上でプロジェクトをフォローしているだけの層に対して、彼らは一体どうやってリーチしようと考えていたのだろうか。

主催者側はGiteaのコントリビューターに接触を試みていた。[Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7)では、公表前に直近のコントリビューターに連絡を取るよう呼びかけていた。そこでは過去3ヶ月のコミット数に基づいて候補者がランク付けされており、著者が「会社に関与している」と判断した人々は除外されていた。また著者は、過去の選挙参加者にも連絡を取ることを提案していた。その翌日には、[issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19)において、支持者に対し、情報を拡散し、互いの投稿をブースト（拡散）するよう求めていた。

そのアウトリーチ計画は2022年10月に作成されたもので、「昨年の選挙」で投票した人々について言及していた。しかし、その投票が行われたのは[2021年12月](https://github.com/go-gitea/gitea/issues/17872)であり、2022年のオーナーを選出したものである。それにもかかわらず、計画内のリンクは[2020年12月の投票](https://github.com/go-gitea/gitea/issues/13801)へと繋がっている。タイトルの「2021」は、任期を指しているようだ。

返信をくれた人は何人いたのだろうか？10月28日の午後、[ある主催者は](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168)返信はたった1件のみだったと報告し、さらなるメールを送信する予定だと述べた。[別の人物は、コントリビューターへの連絡を支援すると申し出ていた](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828)。それはある一人の進捗報告に過ぎず、全体の反応についてはほとんど何も語っていない。

署名リストは、比較検討する上で有用な指標を与える。主催者が10月27日の夜に[「DRAFT」と追記した](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea)時点では、[すでに6名の名前があった](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md)。翌日、彼らがその[見出しを削除した](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6)ときには、[9名に増えていた](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md)。書面における3つの要求事項は、終始変わることはなかった。

主催者には開催場所を選ぶ自由も、誰を最初に招待するかを決める自由もあった。しかし、招待状すら届かなかった人は一体何人いたのだろうか。リストが教えてくれるのは、署名することを選択した人々についてだけである。どれほどのコントリビューターがこの書状の存在を知ったのか、何人が辞退したのか、あるいは残りの人々がどう感じたのかについては、このリストからは何も分からない。

### 投票した人のうち、何人が署名したのか

その書簡は、前年にGiteaのオーナーを選出したコミュニティに言及することから始まる。投票結果は今も公開されたままである。

その書簡が言及している選挙で、投票権を持っていたのは一体誰だったのだろうか。[当時有効だったコントリビューター・ガイド](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282)によれば、すべてのコントリビューターに投票権があるとのことであった。しかし、[2021年12月の選挙告知](https://github.com/go-gitea/gitea/issues/17872)の第1パラグラフには、メンテナーのみが投票および立候補が可能であると記されていた。

[2021年12月の選挙](https://github.com/go-gitea/gitea/issues/17872)では、投票者はGitHubのコメント欄で自身の選択を表明した。私は[結果が公開される](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847)前に、25通の投票を数えた。あるアカウントは、[12月1日](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395)と[12月29日](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208)に全く同じ3名の候補者を挙げていた。

<details>
<summary>投票コメントは25件なのに、なぜアカウントは24個なのか</summary>

票を集計してみた。全25件のコメントを数えると、lunnyとzeripathがそれぞれ23票、techknowlogickが22票となり、Giteaが発表した合計値と正確に一致する。各アカウントを1回ずつとして数えると、22票、22票、21票となる。4位は3票だったので、どちらの数え方でも勝者は同じ3人だ。**となると、重複を除いた投票アカウントは24件ということになる。**

それらのアカウントを[当時のメンテナー名簿](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS)と照らし合わせたところ、落とし穴が見つかった。[pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636)は名簿に載っていない。彼が自身を名簿に追加した[PR](https://github.com/go-gitea/gitea/pull/1229/files)を開けば、geek1011として確かに存在している。もう1票は[wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068)によるものだった。その名前は[2023年4月の名簿に記載されていた](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64)が、誰かが彼に対して[「おかえりなさい！」](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860)と挨拶している。その名簿だけでは、選挙当日の彼のステータスを確定させることはできない。公開書簡についても同様の注意が必要だ。照合できない名前は、プロジェクトに経歴を持つ人物のものである可能性がある。

</details>

**公開投票を行った24のアカウントのうち、署名と一致させることができたのはわずか1つ、[Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795) だけだった。** Gustedは、その公開書簡が後に宛先とした3人、lunny、techknowlogick、そしてzeripathに投票していた。

10ヶ月後、その書簡が広まった際、[メンテナー名簿](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS)には52名が名を連ねていた。そのうち署名と一致したのは[Gusted](https://github.com/go-gitea/gitea/pull/17581)と[noerw](https://github.com/go-gitea/gitea/pull/13997)の2名、つまりチームの3.85%だった。なお、選挙のスレッドにおいてnoerwによる投票は確認できなかった。

もう一人の署名者、qwerty287についてはどうだろうか？Giteaは1年間で[彼らのPRを34件](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287)マージしている。しかし、[メンテナーチームに加わる](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers)には、申請するか招待を受ける必要があり、さらにコードレビューも引き受けなければならない。マージされたパッチが何件あったとしても、それだけで自動的にチーム入りできるわけではない。名簿の中にqwerty287を見つけることはできなかった。

たとえ全コントリビューターが投票していたとしても、その選挙で決まるのはあくまで翌年のGiteaの運営者だけだった。それから10ヶ月後、この書簡はドメインと商標を非営利団体に移管することを要求している。あの選挙の全得票数を数え上げたところで、どれほどのコントリビューターがその要求を支持しているのかについては、依然として何も分からないのである。

主催者による[招待状の草案](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827)は、かなりうまく表現されていた。Giteaの開発者とユーザーのグループがある書簡を執筆したのだが、それは証拠と合致している。**“A group of Gitea developers and users wrote this letter” (“Giteaの開発者とユーザーのグループがこの書簡を書いた”) と “we write in the name of the Gitea Community” (“私たちはGiteaコミュニティの名において執筆している”) は、2つの異なる主張である。前者は誰がそれを書いたのかを伝えている。後者は、誰が彼らにコミュニティを代表して発言する権限を与えたのかという説明を求めているのだ。**

### 全コミットの16.34%に関われば、貢献者全員を代表できるのか

[10月29日のアーカイブ](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/)には44名の名前が記載されている。[最終的なリスト](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)には49名。当時、[Giteaは報告](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/)によれば1,000人以上のコントリビューターがいた。たとえ署名がすべて異なるコントリビューターによるものだったとしても、それは全体の**4.9%未満**に過ぎない。

ここには正当な反論の余地がある。もし署名したのがほんの一握りのメンテナーだけで、実際の手柄のほとんどは書簡に名を連ねた人々によるものだとしたら、どうなるのだろうか。

人数を数えるだけでは、重要なことを見落としてしまう。署名した名前の中には、毎週欠かさずGiteaのコードを書いていた人たちのものも含まれているのだ。彼らがプロジェクトの将来についてどう考えているのか、私はぜひ聞いてみたい。

グループ全体で見ると、[公開書簡以前の Gitea のコミット履歴](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353) における著者または共同著者のクレジットと一致するエントリは12件ある。その履歴だけでは、翻訳やテスト、議論に他に誰が協力したのかまでは分からない。それらの名前が登場するのは、Gogs からのフォーク以降の 9,698 件の非マージコミットのうち 369 件、つまり 3.80% である。対象期間を公開書簡の前の1年間に絞ると、メインブランチにおける割合は **1,848 コミット中 302 コミット、すなわち 16.34%** に上昇する。

その活動は、署名者の間でどの程度広く拡散されていたのだろうか。

| 書簡が書かれる前の1年間 | コミット数 | 全1,848コミットに占める割合 |
| --- | ---: | ---: |
| 一致する署名者が少なくとも1名 | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Gusted、[noerw](https://github.com/go-gitea/gitea/pull/7869)、[qwerty287](https://github.com/go-gitea/gitea/pull/18002) のうち少なくとも1名 | 272 | 14.72% |
| 上記3名以外の署名者 | 30 | 1.62% |

Gustedは198件のコミットで作成者として、さらに別の27件で共同作成者としてクレジットされている。共有されたコミットをそれぞれ1回として数えると、**署名者に帰属する302件のコミットのうち10件中9件に、これら3人のうち少なくとも1人が関わっていた。**

<details>
<summary>最初の9人はどれだけ貢献したのか。マージされた PR で数えると？</summary>

「DRAFT」の表記が消えたとき、すでに書簡に名を連ねていた9人の名前を覚えているだろうか？その9人だけで、前年の1,848件のコミットのうち255件、つまり13.80%を占めていた。リストが9人から49人に増えるにつれ、私が照合できたコミット数は255件から302件へと上昇した。

後続の40件のエントリは54件のコミットに一致した。なぜ合計は47件しか増えなかったのか。7件のコミットには、それぞれのグループから1名ずつが含まれていた。[Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a)を例に挙げる。その作成者であるGustedは、書簡の中で8番目に記載されていた。共同作成者のFelipe Sologurenは15番目であった。両者が貢献しているが、コミット数は1回としてカウントされる。

プルリクエストを見ても、ほぼ同じことが言える。その1年間で、GitHubはGiteaのブランチ全体で[2,112件のマージ済みPR](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26)を記録した。[Gustedが248件](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted)、[qwerty287が34件](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287)、そして[noerwが22件](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw)を作成している。合計すると304件、つまり14.4%となる。バックポートには独自のPRが伴うこともあるため、これらの数値はメインブランチへのコミットとは異なるものをカウントしていることになる。

</details>

もしGustedがGiteaのコードベースを理解していたかを知りたいのであれば、それら225件のコミットはかなり説得力のある証拠になるだろう。しかし、社名の変更を望んでいた人は一体何人いたのだろうか。**Gustedの署名は、ある1人がどこに立っていたかを教えてくれる。だが、たとえ225件のコミットをすべて読み解いたとしても、その問いに対して2人目の人間がどのような立場をとっていたのかについては、何も知ることはできないのだ。**

したがって、“In the name of the Gitea Community” (“Giteaコミュニティの名において”) という一文を読んだとき、どうしても疑問が拭えない。コミットのわずか 16.34% にしか関わっていないことが、どうして署名者たちに全コントリビューターの代弁者となる権利を与えるのだろうか。署名しなかった人たちの中には、同意していた人もいれば、反対していた人もいるはずだ。それを確かめるには、彼らに直接尋ねるしかない。

コミット数を数え終えた後、私はリストの冒頭に戻った。Giteaには余剰資金があると言っていたブロガーを覚えているだろうか？

[最初の署名](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449)はLoïc Dacharyによるものだった。彼は[最初の草案](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)も執筆している。それから、彼のブログにある[「Why I deleted my GitHub account」](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/)という少し古い記事を見つけた。

### GitHubアカウントを削除した後、彼はどのようにしてGiteaへのコントリビューションを継続できたのだろうか？

あの投稿は2018年のものだ。もしかしたら、彼は別の 계정 を作っていたのだろうか。[2022年6月14日に彼が Lunny に送った返信](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3) を見つけた。彼は、GitHubのアカウントを持っていないために、最近の動向を見逃しているかもしれない、と述べていた。

どこかで聞いたような表現だ。Codeberg上の招待状のドラフトは、現在その作成者がGhostと記載されているため、似たような言い回しから執筆者を特定することはできない。

Dachary自身のCodebergプロフィールを見てみよう。[2023年3月のスナップショット](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary)と[2024年8月23日のスナップショット](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary)は、どちらもLoïc Dacharyという名前と、参加日が2021年4月15日であることを示している。ところが、2026年12月に[同じユーザー名](https://codeberg.org/api/v1/users/dachary)を確認したところ、アカウントの作成日は2026年10月4日になっていた。

彼の[2024年1月に行われたチームメンバーシップ変更の提案](https://codeberg.org/forgejo/governance/pulls/66)は、現在Ghostが作成者として記載されている。[Git commit](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78)には依然としてLoïc Dacharyの名前が残っている。今日のユーザー名だけでは、誰が招待状を書いたのか、あるいは現在そのCodebergのハンドルネームを使用しているのが誰なのかを判断することはできない。

では、彼はどのようにしてGiteaにコードを紛れ込ませたのだろうか。[Gitea自身のGit履歴の中にDacharyの名前を見つけた](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d)。

Lunny への返信から3週間足らずの間に、Gitea はリポジトリ移行のテストを追加するコミットをマージした。そのメッセージの最終行に、私は `Co-authored-by: Loïc Dachary` を見つけた。

公開書簡が出る前のGiteaの履歴を遡ってみた。**12個のコミット**に、彼の共同作成者としての記載があった。

<details>
<summary>Dacharyの12件の共同作成者クレジットに対応するプルリクエストはどれか？</summary>

これらのGiteaのメインブランチへのコミットには、2022年10月26日まで`Co-authored-by`としてDacharyが記載されていた。これらを各プルリクエストを開いたアカウントごとにグループ化すると、どのようにしてその作業がGitHubに到達したのかが見えてくる。

- realaravinthによってオープンされた5件：[#20121](https://github.com/go-gitea/gitea/pull/20121)、[#18446](https://github.com/go-gitea/gitea/pull/18446)、[#18450](https://github.com/go-gitea/gitea/pull/18450)、[#18203](https://github.com/go-gitea/gitea/pull/18203)、[#18237](https://github.com/go-gitea/gitea/pull/18237)。
- singuliereによって作成された7件：[#19656](https://github.com/go-gitea/gitea/pull/19656)、[#19598](https://github.com/go-gitea/gitea/pull/19598)、[#18806](https://github.com/go-gitea/gitea/pull/18806)、[#18752](https://github.com/go-gitea/gitea/pull/18752)、[#18621](https://github.com/go-gitea/gitea/pull/18621)、[#18604](https://github.com/go-gitea/gitea/pull/18604)、[#18506](https://github.com/go-gitea/gitea/pull/18506)。

別の例として挙げた #18124 には Dachary のサインオフがあるが、共同作者としての記載はない。だからこのコミットは先ほどの12件には含めていない。一つのプルリクエストに複数の人が関わることもあるし、件数を数えても、誰がいくら受け取ったかは分からない。

</details>

答えは [#20121](https://github.com/go-gitea/gitea/pull/20121)、あの7月のコミットの背後にあるプルリクエストの中にあった。それを作成したアカウントは realaravinth であった。最初の文では ForgeFriends の Dachary に謝意が述べられ、次の文で元の変更へのリンクが示されている。それは [ForgeFriends 自身の GitLab インスタンス](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends) のマージリクエスト 52 を指している。

数ヶ月前に遡ってみた。[#18124](https://github.com/go-gitea/gitea/pull/18124)において、realaravinthはDacharyに代わってパッチを提出すると明言している。[マージされたコミット](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22)では、`Signed-off-by`の欄にDacharyの名前が記載されている。共同作成者（co-author）のクレジット数だけを数えていては、これを見落としてしまうだろう。

つまり、他の誰かが彼に代わってプルリクエストを送っていたということだ。realaravinth を調べてみると、結局また [署名リスト](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) に戻ることになった。**1人目の名前は Loïc Dachary で、彼がパッチを書いた。2人目は Aravinth Manivannan で、彼がそれを提出した。**

#### ForgeFriendsとは何だったのか？

ForgeFriendsの目的は、異なるプラットフォーム上の開発者が、同じコードやIssue、パッチに対して共同作業を行えるようにすることであった。[Giteaのフォーラム](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406)において、Dacharyは、その試みがどのようにして彼をGiteaの移行フォーマットやプロジェクトミラーリングの開発へと向かわせたのかを説明している。

ForgeFriendsはコードのホスティングにGiteaを使用していたのだろうか？私は今、パッチをGitLabまで遡ったところだ。[1月のウェビナー告知](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225)によれば、ForgeFriendsはソフトウェアライブラリとしてGiteaを使用していたという。著者のArnold Schrijverは、この書簡の4番目の署名者であった。彼はまた、[書簡のリポジトリへの最初のコミット](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15)も行っている。

[署名リスト](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)を再び開き直してみた。最初の8名のうち、数名はどこかで見たことがあるような顔ぶれだった。

- まずは、Loïc Dacharyだ。彼はForgeFriendsのためにコードを書き、その[開発計画](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852)を策定した。
- 次に、Aravinth Manivannan。彼は[Dacharyに代わってGiteaへパッチを提出した](https://github.com/go-gitea/gitea/pull/18446)。
- 4人目は、Arnold Schrijverだ。彼は[あのウェビナーの運営を支援した](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md)。
- 5番目は、Anthony Wang。ForgeFriendsの[3月](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md)と[6月](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md)のレポートにあるリンクを辿ると、同名の[Giteaのfederationに関するコミット](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666)に辿り着いた。この2つのアカウントを直接結びつけることはできなかったため、彼についてはカウントから除外しておいた。
- 8人目はGustedだ。彼は[フェデレーション用のライブラリを評価し](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md)、[7月の新しい助成金申請に関する議論](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823)にも名前が挙がっていた。

これらすべては、Giteaが法人化を発表する前に起きたことだ。最初の8人の署名者のうち4人は、すでにForgeFriendsの開発やイベント、あるいは資金調達に関する議論に関わっていた。

**Giteaコミュニティからの公開書簡の署名を確認しているつもりだったが、どうしていつの間にかForgeFriendsの月次報告書のようなものを読まされることになったのだろうか。**

結局のところ、両者の関係性を明確にしたのは[8月28日に公開されたDacharyの開発戦略](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852)だった。彼は、自身の代わりにパッチを提出してくれたrealaravinthとsinguliereに謝意を表している。そして、ForgeFriendsについて、**Giteaの長期的なフォークである**とより正確に記述した。

[保守ガイド](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) を見れば、それが何を意味していたかは明らかだ。ForgeFriends が新しい Gitea のコードを取り込むたびに、独自の変更を再適用しなければならなかったのだ。[10月21日の報告](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/) によれば、それは毎週発生していたという。アップストリームにパッチを1つ受理させれば、来週メンテナンスすべきパッチが1つ減ることになる。

聞き覚えがあるだろうか？ Forgejoもその初期段階においては、同様に[毎週 Gitea の開発ブランチを取り込んでいた](https://gitea-open-letter.coding.social/updates/)。

Dacharyは、時間をかけてほとんどの変更をGiteaにマージしていくことを望んでいた。しかし、アーキテクチャ上の変更をアップストリームで受け入れさせるのは困難だと気づいた。そこで彼は計画を修正し、Giteaが受け入れなければならない変更量を減らすため、F3データ交換フォーマットに関する作業を別個のパッケージへと切り出した。

彼の評価はさらに踏み込んだものだった。彼の見解によれば、オーナーやマージ権限を持つ者がコードを書かない限り、アーキテクチャ変更に向けたたとえ小さな一歩であっても、それは手の届かないものだという。しかし、Giteaは彼が3月に挙げたまさにその最初の一歩をすでにマージしていた。[インポートされたIssueが元のIDを保持できるようになったのだ](https://github.com/go-gitea/gitea/pull/18446)。[ForgeFriends自身のレポート](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md)によれば、データベースにテーブルを1つ追加するような変更に対して、7週間の議論が必要になるのは極めて通常のことだという。IDを記憶しておくことと、完全な双方向同期ができることの間には、大きな隔たりがある。次のステップは、どこで停滞したのだろうか？

#### あのテーブルはどうなってしまったのだろうか？

`ForeignReference` という名前でテーブルを検索してみた。次にその名前が出てきたのは、データベースのアップグレードに関する議論の中だった。

[2022年9月6日](https://github.com/go-gitea/gitea/issues/21086)に、あるユーザーから「MySQLクラスターにおいて、すべてのテーブルに主キーが必要である」との報告があった。Giteaへのアップグレードを実行した際、主キーのないテーブルに突き当たったようだ。[10月26日](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515)になると、同じユーザーが「依然としてアップグレードできない」と再び戻ってきた。

翌日、[Lunny がテーブル名を挙げた](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672)。それは、元のサイトのIssue番号を追跡するために3月に追加されたものだった。その3分後、[wxiaoguang が尋ねた](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) そのテーブルは何のためにあるのか、と。もし、まだ何もそれに依存しておらず、使い方も誰もよく分かっていないのであれば、一旦削除して、必要になった時にまた戻せばいいのではないか、という問いだ。

それから約8.5時間後、Dacharyが[公開書簡の初稿](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)を書き上げた。彼がそのコメントを目にしていたかどうかは分からない。ただ、その後の数週間にわたる議論から私が学んだのは、設計のどこに問題が生じていたかということだ。

[wxiaoguang が例を挙げている](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453)。サイトAがサイトBにIssueを送り、BがそれをサイトCへ転送する。各サイトはそれぞれ独自の番号を割り当てる。ここで、もしBが停止してしまったらどうなるだろうか。もしCが持っているのがBによって割り当てられた番号だけだった場合、どうやってサイトAにあるオリジナルのIssueを見つけ出せばよいのだろうか。

彼が後から残したコメントの一つは、コードを確認してみると事実とは異なっていた。彼は、Giteaが[テーブルに書き込みはするが、読み込みは決してしない](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931)と言っていた。当時は、[Issueの詳細をロードする](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413)際に[そのテーブルに対してクエリを実行して](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348)いた。Bの番号を照会したところで、CがどうやってAとの同期を再開すべきかを知ることは、依然として不可能だろう。

誰がテーブルを残したがっていたのか？

11月17日、[Lunnyは](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965)フェデレーションに関する今後の作業にはそれが必要になると説明した。12月4日には、[zeripathが](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971)欠落しているプライマリキーを追加するためのパッチを投稿した。12月23日という遅い時期になっても、[Lunnyは](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721)まず修正をマージし、テーブルの削除については別のPRで議論することを依然として提案していた。

その後、[テーブルの再構築中に別のテストが失敗した](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855)。Giteaは[その日にそれを放棄した](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed)。Forgejoは[全く同じコミット](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed)を継承した。

Lunnyとzeripath、この2つの名前をもう一度よく見てほしい。

**その公開書簡は[3人のGiteaオーナー](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)に宛てられたものであった。そのうちの1人は、なぜその表が依然として必要であるのかを説明していた。もう1人は、すでに修正案を書き終えていた。**

### Giteaの新会社設立は、ForgeFriendsにとって何を意味していたのだろうか？

あの12個のコミットに関する説明を探しに行った際、Dacharyの8月の戦略に関する投稿を読み返してみたところ、彼がGitea社について、それが公に発表される前から議論しているのを見つけた。

Dacharyは、当初Giteaは企業のバックアップがないボランティアによって運営されているものだと想定していたと述べている。また彼は、あるプロジェクトオーナーから、Giteaを基盤としたサービス会社を設立するために資金を集めている人々がいるという話を個人的に聞いたとも記している。**8月の時点で、彼はすでに会社設立の計画について耳にしていた。** ドメインや商標もそれに伴って移行することを知っていた、とは彼は言っていない。

その1ヶ月前、彼はGiteaのフォーラムで[Hosteaという別プロジェクトを紹介](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541)していた。彼は3人のプロジェクトオーナーに対し、Giteaが参加することを検討してはどうかと呼びかけ、収益の25%をGiteaを含む依存関係に充てる計画を説明した。Hosteaはホスティングとサービスを提供し、ForgeFriendsはプラットフォーム間のコラボレーションに取り組んでいた。

その背景を知ったことで、あの書簡の読み方が変わった。もし自分の仕事が、毎週のようにGiteaの動向を追い続けることに依存しているのだとしたら、どの変更をアップストリームに受け入れるかを誰が決めるのかという問題は、極めて重大だ。しかし、Dacharyは発表前からすでにこうした困難に直面していた。そのタイミングを考えると、すべてを商業化のせいにすることには無理がある。

#### 誰がDacharyに支払ったのか？

そのことは、彼の10月31日のブログ記事に残したままの疑問へと私を立ち返らせた。Dacharyは、最初からGiteaでの仕事に対して報酬を受け取っていたと述べている。それらのパッチがどこから来たのかを考えれば、ForgeFriendsの資金調達記録に何が見つかるのか、私は疑問に思った。

彼の[2022年1月9日の資金調達に関する開示](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573)には、その年の計画が記されている。彼はForgeFriendsにフルタイムで取り組みたいと考えていた。雇用主であるEaster Eggsが、彼の給与の約6ヶ月分をカバーできる見込みだった。彼は[残りの6ヶ月分については自費で](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473)支払う計画だった。プロジェクトの[2月報告書](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/)では、これは間接的な資金調達であると説明されている。

彼の雇用主はどこから資金を得たのか？ Dacharyは、フランスの研究税額控除（CIR）と、[Storing Efficiently Our Software Heritage](https://nlnet.nl/project/SWH-Retrieval/) に対する NLnet の助成金を挙げている。データ交換フォーマットに関する作業の一部は ForgeFriends と重複していた。その助成金は、彼の 10 月のブログ記事にある 50,000 ユーロとは別のものである。

そう、彼はGiteaに貢献していた。彼の資金調達計画からは、どのパッチに対して誰が支払ったのかは分からない。**たとえ彼の雇用主がその業務への対価を喜んで支払っていたとしても、それがGiteaのメンテナーを給与体系内に留めておく能力について、何を物語っているというのだろうか？**

## 第3部 — 一通の公開書簡から新しいプロジェクトが生まれるまで

### 署名が集まり始めた後も、なぜページは書き換えられ続けたのか

リストの最初に名前がある人物を辿っていくうちに、私は再びその書簡へと引き戻された。署名者が誰であるかは分かっている。しかし、今日このページで見えているもののうち、彼らが署名した当時に存在していたものは、一体どれほどあるのだろうか。

通常、公開書簡は人々に署名を求める前に書き終えるものだ。しかし、ほとんどの署名が集まった時点では、このページにある最も重要な一節さえまだ書かれていなかった。

まずは[10月29日時点のスナップショット](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/)から始めよう。[今日のページ](https://gitea-open-letter.coding.social/)を開くと、Forgejoが稼働したというアナウンスが目に飛び込んでくる。

[主催者がフォークの決定を追記する前の、公開書簡の最終版](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md)に立ち返ってみた。その時点ですでに**47件の署名**が集まっていた。そこには、Giteaのオーナーに対し、コミュニティが所有する非営利団体を設立し、商標とドメインをそこに譲渡し、社名を変更することを求める内容が記されていた。どこにも、フォークを支持するよう誰かに求めている箇所はなかった。

[10月30日、主催者たちは別途、結びの声明を執筆した](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)。彼らによれば、書簡は失敗に終わり、残された唯一の選択肢は新しい名前でフォークすることだったという。その翌日、彼らは[その声明を書簡の上に配置した](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283)。11月16日、彼らは[Forgejoという名前を発表し](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644)、[Codebergがプロジェクトのホスティングに同意したことを記録した](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648)。12月15日、彼らは[ローンチの告知を結びの声明の上に配置した](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f)。[最終版](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)においてさえ、署名への呼びかけは、依然として人々に対して「この公開書簡」への支持を求めていた。

Forgejoの[最初の月次報告書](https://forgejo.org/2022-12-26-monthly-update/)では、発表日は2022年12月15日と正確に記されている。一方、[2回目](https://forgejo.org/2024-10-monthly-update/)と[3回目](https://forgejo.org/2025-10-monthly-report/)の記念報告では、いずれも10月とされており、公開書簡へのリンクが貼られている。

**それは、公開書簡を提示するための巧妙なやり方だ。**

3つの要求は依然として残っており、署名も元の場所に存在する。しかし、今日そのページを開いて最初に目に飛び込んでくるのは、Forgejoの立ち上げに関するアナウンスだ。下にスクロールすると、フォークの決定が目に付く。ようやく、元の書簡と49名の名前へと辿り着けるのだ。

もしGitの履歴を辿っていなければ、フォークするという決定が下される前から、それらの名前のうち47件がすでにそこに存在していたことに、どうやって気づけただろうか。

ここでは、ある主張から別の主張へと容易に滑り落ちてしまう危険がある。「これらの人々はGiteaに対し、ドメインと商標を非営利団体へ譲渡するよう求めた」という事実は、いとも簡単に「これらの人々は我々がForgejoを開始するという決定を支持した」という解釈へと変貌しかねない。

署名は最初の主張を裏付けている。では、2番目の主張を裏付けるものは何だろうか？

もし目的が読者に最新情報を伝えることだったのであれば、なぜアップデートを署名の下に記載し、主催者自身の名前で署名しなかったのだろうか。そうすれば、誰が何を支持しているのかが一目で分かったはずだ。

**「今日私の署名を受け取ったからといって、明日以降にその上に何を付け加えるかを勝手に決める権利など、あなたにはない。」**

### 「乗っ取り」はどうやって既成事実になったのか

12月15日、Codeberg e.V.がドメインと商標を保持する形で[Forgejoが立ち上がった](https://forgejo.org/2022-12-15-hello-forgejo/)。その発表では、書簡は「remained unanswered（回答されないままだった）」とされている。もし主催者側が、彼らの10月の報告にある通り株主の立場を把握していたのであれば、なぜそれを伏せたのだろうか。読者は、沈黙が守られていたのだと容易に誤解してしまう可能性がある。誰かがその書簡に対して正式な返答を送ったかどうかは、また別の問題である。

[結びの言葉](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)はさらに踏み込んでいる。そこには、Giteaが、その会社がプロジェクトに対して “total control” (完全な支配権) を持っていることを認めたと記されている。引用元を辿ると、Giteaによる10月30日の回答に辿り着く。この譲渡によって、その会社はブランドに対してかなりの権限を持つことになった。また、その投稿では、プロジェクトオーナーは引き続き投票権を保持するとも述べられている。これは、Giteaが “total control” (完全な支配権) という主張をしたとする説を裏付けるものではない。

文言はわずか数時間のうちに変遷した。10月30日 10:47 CET時点の[発起人たちの作業メモ](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636)では、企業の支配やベンチャーキャピタルによる資金調達は、想定すべき不測の事態として扱われていた。しかし17:02 CETまでには、結論として支配が確定したと記されていた。[同日のログ](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md)によれば、株主たちは反対していたという。これは、以前に我々が目にしたやり取りと同じだ。「誰かに反対する」こと、「誰かを無視する」こと、そして「プロジェクトの支配権を掌握する」ことは、それぞれ全く別の主張である。また、その投稿はベンチャーキャピタルによる資金調達についても立証してはいなかった。

ここから引用の足跡が興味深い展開を見せ始める。[Codebergのローンチ投稿](https://blog.codeberg.org/codeberg-launches-forgejo.html)はGiteaの2番目の投稿を認めてはいるものの、乗っ取りの主張については公開書簡へとリンクを貼っている。[Forgejoの最初の月次レポート](https://forgejo.org/2022-12-26-monthly-update/)では、Gitea Ltdが乗っ取りを認めたと記されている。そのリンク先は、主催者たちの結論へと読者を連れ戻す。[1年後](https://forgejo.org/2023-11-monthly-update/)には、その乗っ取りは単に冒頭の一文の一部となっていた。[比較ページ](https://forgejo.org/compare-to-gitea/)はさらに踏み込み、特定の決定を特定することなく、意思決定の理由を利益の追求に帰している。リンクを最後まで辿っていったとしても、結局は10月30日の投稿に関する、あの論争中の解釈に突き当たることになる。

その後、私はその同じ月次報告書の中に、別の記述を見つけた。

Forgejo自身の説明によれば、最終的にForgejoをコントロールしているのはCodebergである。しかし、Forgejoは自らのガバナンスを自ら決定するものと期待されている。

ちょっと待った。

つまり、Codebergが最終的なコントロール権を握りつつ、Forgejoは自律的な統治を維持できるということだ。

Giteaの選出されたオーナーたちがプロジェクトの方向性について投票権を持ち続けている間に、なぜGitea Ltdがドメインと商標を保持しておくことができなかったのだろうか。

あの度々引用されるブログ投稿でGiteaが実際に認めたのは、ドメインと商標が会社へと譲渡されたということだった。

**では、一体誰が「会社がプロジェクトを完全に支配することになった」と言ったのだろうか。**

#### Giteaはその12月、果たして選挙を実施したのだろうか？

もし会社が完全な支配権を握っていたとしたら、年次選挙はどうなっていたのだろうか？

[Giteaは2023年2月3日にその結果を公開した](https://blog.gitea.com/quarterly-23q1/)。この書簡を受け取った3名は、2022年12月の投票でも再びトップに君臨していた。techknowlogickが16票、Lunnyが13票、そしてzeripathが10票を獲得している。ところが、[新しい名簿](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491)を見ると、最初の2名は企業指名枠として記載されている。

その説明は[第1回投票の集計表](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png)の下半分に記載されている。有権者は、人を選ぶだけでなく、2つの問いにも答えた。新しいガバナンス案は可決されるべきか？賛成18、反対1、棄権5。もしその結果として選出された議席が空いた場合、次に控えている候補者がその席に就くべきか？賛成20、反対1、棄権3。

選出された3名のオーナーは、6名で構成されるTechnical Oversight Committeeへと道を譲った。コミュニティが3名を、会社側が3名をそれぞれ選出した。Lunnyとtechknowlogickは会社側の議席へと移り、zeripathはコミュニティ側の議席を維持した。次に当選したのは、9票を獲得した6543であった。最後の1議席を巡っては、2名の候補者が6票で並んだ。[決選投票](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png)の結果、jolheiserが棄権1票を挟んで12対5で勝利した。

今回は無記名投票であった。Giteaは、オブザーバーが第1ラウンドの集計に後出しで票を追加したと主張している。表の計算自体は検証できるが、昨年のように個々の投票用紙を再集計することはできない。さらに重要なのは、**それら18票によってガバナンス案が承認されたということだ。その集計内容には、ドメインと商標の移管への賛成を投票者に求める項目は一切含まれていなかった。**

次に、[Forgejoの比較ページ](https://forgejo.org/compare-to-gitea/)を見てみよう。そこには、その企業がドメインと商標を所有することでプロジェクトをコントロールしていると記されている。確かに、その企業は3つの確定的な議席を獲得した。しかし、[Giteaのロードマップに関する投票ルール](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531)では、コミュニティ側の議席にわずかながら重みが置かれていた。そのルールに従えば、企業の持つ3票では、コミュニティメンバー3人全員の反対を押し切って提案を可決させることはできなかったはずだ。ルールが示唆しているのはそういうことである。そのルールに基づいたロードマップの投票で、3対3の票割れが起きたという公開された記録を私は見つけられなかった。商標を誰が保持しているのかと、ロードマップの提案を誰が可決できるのかは、別問題である。

<details>
<summary>Gitea の選挙で初めて同票になったのはいつか</summary>

[Gitea の2026年の選挙結果発表](https://blog.gitea.com/toc-election-2026/) では、2人の候補者が同点になったのは今回が初めてだとされている。しかし、[以前の四半期報告書](https://blog.gitea.com/quarterly-23q1/) では、同点による決選投票について記述されている。ここには違いがある。前回の選挙はオーナーを選出するものだったが、新しい憲章によってその結果は委員会席を巡る争いへと変わった。2026年には、候補者たちは最初から委員会への出馬を目指していたのである。

またしても、2人の候補者がそれぞれ6票ずつ獲得するという事態になった。今回はスクリプトがタイブレークを行った。[delvhが投稿したセッション](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802)では、リスト上でTheFoxがChristopherよりも前に表示されていた。結果、TheFoxが勝利した。delvhが指摘した通り、アルファベット順のルールは抽選の後に追加されたものだ。

同じシード値を使って引き直したところ、スクリーンショットの順序ではTheFoxになる。[後述のルール](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198)に従ってChristopherHXを最初に持ってくると、ChristopherHXの勝利となる。[2枚目のスクリーンショット](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266)では、ChristopherHXがその結果を受け入れていることが分かる。この2つの記録をあわせて読むと、なぜ今日公開されている手順に従うと勝者が変わってしまうのか、その理由が見えてくる。

</details>

### 彼らはいつからフォークの計画を始めていたのだろうか。

結びの言葉では、一連の経緯が語られていた。Giteaが要求を受け入れなかったため、フォークは残された唯一の選択肢だった。主催者たちは、一体いつからその議論を始めていたのだろうか。

[Forgejoのプランニングスレッドの一つ](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949)では、誰かが親切にも提案を日付順にリストアップしてくれていた。[最も初期のドラフト](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download)の導入部には、Giteaが2番目のブログ記事を公開する前の**10月29日**に、Loïc Dacharyがハードフォーク計画の大部分を執筆したと記されている。その翌朝になっても、[公開書簡のステータスページ](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57)には、主催者が回答を待っている状態であると依然として記載されていた。

コンティンジェンシー・プラン（不測の事態への備え）を用意しておくこと自体、決して珍しいことではない。実際、[10月31日のアップデート](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5)では、29日時点のハードフォーク案は一旦保留にすると述べられている。彼らが[11月3日にCodebergへホスティングを依頼した](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea)ものは、Giteaの追跡を継続するソフトフォークであった。

目を引いたのは、[10月30日の夕方のアップデート](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872)からリンクされていた[共有の計画ドキュメント](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download)であった。フォークを決定するにあたって、ForgeFriendsのニーズがどの程度考慮されたのか、私はずっと疑問に思っていた。もっと直接的な問いを投げかけた人物もいた。

フォークの目的は何か。

[CETの午後11:03に保存されたバージョン](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095)では、“loic”という署名のエントリーが、自身がフェデレーションを推進できるような、健全なガバナンスを備えた活発なプロジェクトを求めていると述べている。彼は、主にGitHubが利用できなかったという理由から、自分自身と数人の仲間のためにForgeFriendsでGiteaのフォークをメンテナンスしてきた。彼は次の一文で締めくくっている。

「私の目標は常に開発をアップストリームへ移行させることであり、それはGiteaのフォークを使って実現可能だ」

数行下に進むと、[スタッフ配置計画](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095)には、loicが週に2.5日間、ForgeFriendsから新しいフォークへと業務を移行させることが記載されている。さらに読み進めると、草案ではフェデレーション機能のマージを12月3日に予定していた。それが計画であった。一体いつになれば、誰もそれらを実際に使えるようになるのだろうか。

### フォークの後、開発リソースと資金はどこへ消えたのか？

まずはコードの話から。10月の時点では、ForgeFriendsはまだGiteaとの週次同期について報告していた。しかし、[11月16日](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/)までには、チームはForgejoへの移行について議論していた。その報告書では2つの理由が挙げられていた。1つは、GitHubやCrowdin、Discordといったサービスを利用するコントリビューターの摩擦を軽減できること。そしてもう1つは、ForgejoがForgeFriendsの望む形でフェデレーションを優先していたことである。

[翌6月の振り返り](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/)によれば、移行時期は2022年12月とされている。

2023年6月7日、フランスのCHATONSフォーラムの進捗について誰かが質問した。[Dacharyは回答し](https://forum.chatons.org/t/federation-de-forges/1869/40)、まだユーザーが利用できるものは何もないと述べた。彼は、Forgejoを立ち上げるために約9ヶ月分の労力が削がれたと見積もっている。彼の見解では、その回り道には価値があった。もしGiteaに留まっていたら、フェデレーションよりも他の多くの機能が優先されていたはずだと彼は考えた。今や、それを優先事項とするプロジェクトが存在しており、それが数年間の節約につながると彼は考えている。

ForgeFriendsの痕跡を見つけるには、Forgejoのコードを隅々まで読み解かなければならないと考えていたが、[Forgejoの2024年5月のレポート](https://forgejo.org/2024-05-monthly-update/)を読んでその考えは変わった。その時点ですでにForgejoはForgeFriendsのウェブサイトまでホストしており、ForgeFriendsとF3のために個別のOrganizationを立ち上げ、両者に自動ジョブを実行するためのマシンを割り当てていた。そして6月14日、Forgejoは[最初のF3ドライバーをマージした](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92)。

今回はクレジットを確認してみた。1月に[Dacharyは](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78)F3に注力し、Forgejoドライバーの実装を支援する計画だと書いていた。しかし、[6月にドライバーがマージされた](https://codeberg.org/forgejo/forgejo/pulls/3590)とき、[Gitのauthorフィールド](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26)にはEarl Warrenの名が記されていた。

Dacharyの名前はどこにあったのか？ [issueを扱うファイル](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go)の2行目だ。[driverディレクトリ](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver)にある43個すべてのGoファイルには、2人の著作権表示が記載されていた。それらの行を見ても、それぞれがどれだけの量を書いたのかまでは分からなかった。ただ、Gitのauthorフィールドだけを見ていたら、いかに簡単に名前を見落としてしまうかという事実は示していた。

<details>
<summary>ForgeFriends と Forgejo の間でコードはどう行き来したのか</summary>

ForgeFriendsのリポジトリに何が起きたのか？2025年1月までに、[ForgeFriendsはリモートのF3アーカイブをローカルにミラーリングするためのAPIを備えていた](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4)。3月18日、[Forgejoはgof3を3.10.6にアップグレードした](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea)。[PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258)において、Earl WarrenはForgeFriendsから変更点を取り込んだが、ミラーリングAPIは除外したと述べている。彼は、それを持ち込むのはリスクが高すぎると判断したようだ。

Warrenがリンクした元のコミットは、そのアドレスではもう利用できない。しかし、生き残っているForgeFriendsのブランチにおける出来事の順序を見てほしい。そこにはForgejoがマージした直後のまさにそのコミットが含まれており、その数コミット後に[ForgeFriends側でのミラーリングAPI](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac)があり、続いて[3.10.6から3.10.7へのアップグレード](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd)が行われている。両プロジェクトはアップグレードを共有しつつも、その機能のリリースについては異なる決定を下していた。

6月にWarrenは[コマンドラインツールをアップグレード](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627)し、再びForgeFriendsをその情報源としてクレジットした。

</details>

2026年1月、limiting-factor とクレジットされた開発者が [ForgeFriends でオリジナルのforge へ変更をミラーリングする作業を行っていた](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f)。8月18日には、同じ名前が [Forgejo から gof3 と関連コードを削除するコミット](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b) に現れた。説明は明快であった。そのコードは本番環境に投入できる状態ではなく、出荷する必要性が生じるまで、別のプルリクエストで作業を継続すればよいというものだ。

そのことは、DacharyによるGiteaへの評価を思い出させた。フェデレーションを優先事項に掲げたForgejoでさえ、こうした作業の一部はリリースを保留していた。**Giteaにおいて、コードの改修が必要だったために停滞した変更はどれか、そして、誰が書いたかという理由で停滞した変更はどれか？**

#### さらなる50,000€

[公開書簡の12月2日更新ページ](https://gitea-open-letter.coding.social/updates/)で、またしても50,000ユーロという数字に出くわした。出資者は同じNLnet。目的も同じ、フェデレーションだ。今回は、作業の進捗を追うためにForgejoのフィーチャーブランチへと読者が誘導されていた。

待ってほしい。助成金は10月1日に終了していなかっただろうか。なぜ12月に始まったばかりという状況になり得るのだろうか。

Dacharyの助成金報告書を読み返してみた。手がかりは、その後のコメントの中にあった。最初の助成期間が終了する前に、チームは2つ目の助成金を申請していたのだ。彼の返信にあるリンクを辿ると、新しいプロジェクト番号、**2022-08-067**が見つかった。

[7月28日の申請に関する議論](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823)では、依然としてGiteaへのフェデレーション機能の追加について話し合われていた。DacharyはGusted、Dodecahedron、6543、そして自身の名前を挙げた。Gustedについては、選挙のスレッドや公開書簡ですでに目にする機会があった。[10月24日の通知](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30)では、プロジェクトが審査を通過したとされていた。金額については、まだ議論の余地があった。その翌日、Giteaは自社の設立を発表し、Dacharyはフォーラムで[申請が成功したニュースを共有した](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2)。その2日後、公開書簡による署名集めが始まった。

日付を見てほしい。11月16日の時点で、ForgeFriendsはForgejoへの移行について公に議論していた。それにもかかわらず、11月30日にDacharyがグループのために署名した[覚書](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt)は、まだGiteaと名乗っていた組織のものだった。[12月1日、彼はNLnetから相手方の署名済み書類を受け取ったと報告している](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3)。その翌日、その書簡のウェブサイトは、その活動をForgejoに関連付けていた。

Giteaの名義で行われているアプリケーションがどのようにForgejoと結びついているのかを確認するため、プロジェクト番号を調べてみた。[Forgejoが覚書を公開した](https://codeberg.org/forgejo/sustainability/pulls/50)際、そこには元のアプリケーションに関する議論とNLnetのプロジェクトページの両方がリンクされていた。その覚書は、Giteaにおけるフェデレーションを求めていた。成果物には、Giteaやその依存関係、サードパーティ製ツールへの変更内容の統合、あるいは新しいGoパッケージが含まれる可能性がある。グループの署名者として、Dacharyは変更内容をNLnetに通知する責任を負っていた。

NLnetの公式サイトも変わっていた。[2023年9月時点](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/)ではまだGiteaと記載されていたが、[2024年2月までには](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/)Forgejoと記載されるようになっていた。[旧プロジェクトのアドレス](https://nlnet.nl/project/Federated-Gitea/)は現在、[Forgejoのページ](https://nlnet.nl/project/Federated-Forgejo/)へとリダイレクトされる。当事者たちが何を、いつ合意したのかを明文化した別個の修正文書は見当たらなかった。名称が変わったという事実だけでは、資金の流用を主張する根拠にはなり得ない。

#### 残りの€47,500はどうなったのか？

[NLnet が資金を確保](https://nlnet.nl/entrust/faq/)し、合意されたマイルストーンが達成された際にリクエストに応じて支払う仕組みだ。[Forgejo の最終報告](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md)によれば、モデレーションツールの作業の一部に対して2,500ユーロが支払われている。**残りの47,500ユーロ、つまり95%は未請求のままだった。** その資金は、そもそも最初からForgejoに渡ったわけではない。[最終報告の説明](https://codeberg.org/forgejo/sustainability/pulls/68)では、NLnetはその資金を他のプロジェクトに使用する自由があったと述べられている。それが次にどこへ流れたのか、内訳は見つかっていない。

誰がその2,500ユーロを受け取ったのか？要約には名前が記載されていないが、[ユーザーが他のアカウントをブロックできるようにしたPR](https://codeberg.org/forgejo/forgejo/pulls/540)へのリンクがある。そこから、8番目の署名者であるGustedへと辿り着いた。2024年1月、[Gustedは](https://codeberg.org/forgejo/sustainability/pulls/34)作業のほとんどがボランティアによるものであり、NLnetがモデレーション機能の費用を支払ったと記している。[同じ変更](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1)によって、その金額が明示されていた。2,500ユーロだ。

€47,500を目の前にして放置したということは、Forgejoは使い道に困るほどのお金を持っていたということなのだろうか。

そうは思わない。未申請の助成金から、あるプロジェクトが来年の給与を支払える能力があるかどうかを判断することはほとんど不可能だ。**では、なぜ第1ラウンドで使われなかった50,000ユーロが、Giteaのメンテナーには余剰資金があるという証拠になったのだろうか？**

<details>
<summary>なぜまた別の50,000ユーロの申請があるのだろうか。</summary>

[別の申請に関する議論](https://codeberg.org/forgejo/sustainability/issues/1)では、すでに審査を通過していたフェデレーション助成金と、Forgejoの開発を支援するという新たな提案が区別されている。期限は12月1日であった。修正された申請は、2022-12-035として[11月25日に再提出された](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807)。[そのプロジェクトには独自のページがある](https://nlnet.nl/project/Forgejo/)。Dacharyが自身の雇用主のために説明した資金、2回のフェデレーション助成金、そして今回の申請を、彼の個人の所得として合算することはできない。

</details>

### €50,000に関するブログ記事も、計画に入っていた。

[10月30日の夜に作成されたアクションプランの草案](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093)に立ち返ってみた。そこには、すでに目を通していたブログ記事の構成案が記されていた。

カレンダーの最初の予定、10月31日は、Giteaの過去、現在、そして将来の持続可能性に関する記事を公開することだった。議論の的の一つは、給与のために50,000ユーロ以上が集められたものの、対応できる人間がいなかったために無駄になったという点だ。構成案には、結論までもが用意されていた。Giteaにはフルタイムのスタッフを雇う余裕はある。足りなかったのは、その仕事を引き受ける意思のある人間だった。

翌日、Dacharyは[The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/)を公開した。[その日のアップデート](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md)にも、その投稿へのリンクが貼られていた。この記事の冒頭で触れた、使われていない50,000ユーロのことを覚えているだろうか？その投稿が現れる前日の時点で、フォークに向けた主催者側の行動計画案には、すでにそれが「Giteaには十分な資金がある証拠」として挙げられていたのである。

Loïc Dacharyが[公開書簡の初稿](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)と、フォーク以外に選択肢はないと宣言した[結びの声明](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c)を執筆した。12月2日、彼は50,000ユーロの助成金に関する進捗を追えるよう、[Forgejoのフィーチャーブランチ](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf)へと読者を誘導した。12月15日、彼は[Forgejoのローンチ告知を公開書簡よりも上に配置した](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f)。

[NLnetのルール](https://nlnet.nl/entrust/faq/)では企業による参加も認められていた。Giteaが法人を設立したことを理由に、NLnetが資金提供を打ち切る計画を立てているといった形跡は見当たらなかった。Dacharyがそのフォークによって何を成し遂げようとしていたのかについては、彼はすでに書面で表明済みである。

そこで、あの公開書簡の話に戻ろう。**主催者たちがGiteaコミュニティの名の下に要求を突きつけたとき、彼らは一体誰の利益を代弁していたのだろうか？**

## 第4部 — Forgejo が始動してから

### コードを提供するには著作権を譲渡する必要があったのか

2023年10月、あるソースファイルの冒頭に記されたコメントをきっかけに、これら2つのプロジェクト間でもう一つの不一致が生じた。

ForgejoチームはGiteaにセキュリティ修正を送信した。そのパッチに含まれる3つのファイルには、Giteaの作者をクレジットするものとForgejoの作者をクレジットするものの、2つの著作権表示が併記されていた。Giteaのメンテナーであるtechknowlogickは、2行目の削除を求めた。

問題は、その理由を説明したときの言葉だ。[PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833) で彼が求めたのは「copyright assignment」、つまり著作権の譲渡だという。私がこのパッチを送った本人でも、同じことを聞いただろう。いつからバグを一つ直すのに、自分のコードの著作権まで譲らなければならなくなったのか。そんな決まりはどこに書いてあるのか。

[10月5日、techknowlogickはCodeberg上で回答した](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428)。彼は、用語を誤用した可能性があると述べている。彼は、なぜGiteaが新規ファイルに対して標準的な通知を使用しているのかを説明しようとしていた。もしファイルを編集した全員が1行ずつ追加していくようなことになれば、ファイルによっては冒頭のコメントだけで1,000行を超えてしまう可能性がある、と彼は語っている。

10月9日、[そのコントリビューターは](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102)、オリジナルの作者であるGustedがForgejoの表記を削除することを許可したことを認めた。そのコントリビューターは抗議の意を示した上で、その作業を行った。[そのコミット](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729)によって3つのファイルすべてに同じ変更が加えられたが、マイナス記号が付いた行だけが削除された。

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

それによって、誰の名前がファイルに残っているのかは分かる。しかし、著者が何らかの権利を放棄してしまったのかどうかを突き止めるには、コードをコントリビュートした際に著者が何に同意したのかを知る必要がある。

[当時のGiteaのガイドライン](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright)では、新規ファイルにGiteaの著作権表示を含めることが求められていた。[Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO)は、貢献者が適用されるライセンスに基づいてコードを提出する権利を有していることを確認するよう求めるものであった。どちらの文書も、所有権をGiteaに移転させることを要求するものではなかった。

不適切な言葉選びが何を意味していたのかをメンテナーが説明してから、わずか18日後、Forgejoは[月次レポート](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment)において、Giteaへのコード寄稿には今後著作権譲渡が必要になると厳かに発表した。

そのレポートは、なぜコントリビューターがForgejoの著作権表示を削除したのかについて詳細に述べていた。しかし、メンテナーによる釈明については一言も触れていなかった。

さらに面白いのが、Forgejo の月報の「require a copyright assignment」（著作権の譲渡が必要）という一節に張られたリンクだ。たどってみると、まさにその議論の中に[メンテナー本人の説明](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428)がある。

**メンテナーの言葉は、Giteaが方針を変更したのではないかという疑問をコントリビューターに抱かせるに十分な理由を与えていた。一方、Forgejoのレポートはその問いを既に決着済みのものとして扱っていた。** [比較ページ](https://forgejo.org/compare-to-gitea/)でもその主張が繰り返されている。もしこれがGiteaの方針であるならば、[コントリビューション規約](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco)のどの条項が、作者に著作権の譲渡を義務付けているのだろうか？

### 「優先」がいつの間に「顧客限定」になったのか

Forgejo の[比較ページ](https://forgejo.org/compare-to-gitea/)で、もう一つ気になる一文を見つけた。

> Advance notice of security releases is for **customers only**.

セキュリティ更新の事前通知を受けられるのは顧客だけだという。

ありがたいことに、ここにも出典があった。[2023年11月24日に保存された Gitea の料金ページ](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/)を開くと、該当するサービスが見つかった。

> Priority security bug fix notifications

セキュリティ上の不具合の修正を優先的に通知するという意味だ。

**「Priority」は「優先」。「Customers only」は「顧客限定」。**

違いはわざわざ説明するまでもないだろう。

GitHub では誰でも [Gitea のセキュリティ勧告](https://github.com/go-gitea/gitea/security/advisories)を読めるし、[新バージョンのリリース通知を受け取る設定](https://github.blog/changelog/2020-11-19-custom-notification-controls/)もできる。料金ページが保存されたわずか3日後、Gitea は [1.21.1 と 1.20.6 をリリース](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/)し、セキュリティ修正の内容を公開した。

ご丁寧に Forgejo チームへの謝辞まで添えてある。

もちろん、リリース当日の通知と事前の予告は別物だ。有料の顧客はどれだけ早く知らされたのか。ほかの人には事前に知る手段が本当になかったのか。Forgejo が引用した料金ページを見ても、どちらの答えも見つからなかった。

### 提案が変わっても、以前の「いいね」は有効なのか

あの公開書簡を覚えているだろうか。テキストが上に書き足されていくにつれて、名前がそのまま残っていったあの件だ。Forgejoがハードフォークを行うべきかどうかを判断する際、すでに同意した人々の方へ立ち返るべきではないか、という疑問を実際に投げかけた人物がいた。その[提案を書いた](https://codeberg.org/forgejo/governance/issues/58)のは、Earl Warrenだった。

2024年1月14日、Warrenは、賛成する場合は提案にthumbs-upを、懸念がある場合はコメントを残すよう人々に求めた。[Shields.ioのコントリビューター](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731)は、同じコードでGiteaとForgejoの両方からバッジ用のデータを取得できると説明した。結局、2つのインテグレーションをメンテナンスすることになるのだろうか？1月21日、Warrenは[APIの互換性を維持するよう努めるというコミットメントを追加](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970)し、その問題を提起した人物に確認を取った。[それで彼らの懸念は解消された](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927)。

すでに賛成（thumbs-up）を表明していた人々についてはどうなのか？ [Warrenは他の2人の開発者に](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972)、「今のところ、その約束を果たさなければならないのは我々3人だけだ」と話した。他の全員はその恩恵を受ける立場にあるため、以前からの支持者たちに改めて提案を読み直してもらう必要はないと考えていたのだ。彼はその2人の開発者に対し、もし異論があれば言ってほしいと伝えた。

Forgejoの[意思決定ガイド](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92)では、修正案に対して全員が納得できるかどうかを確認することを提案している。また、この手順は任意であると[冒頭で明記](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12)されている。幸いなことに、Warrenが提案の末尾に追加事項を記録してくれていた。これらの日付を[リアクションのタイムスタンプ](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50)と照らし合わせることは可能だ。

確認できた41件の「いいね」のうち、10件は1月21日のコミットメント以前のものであった。Warrenが[1月26日にGiteaのコミットを追跡する計画を追加した](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558)時点では、最初の10件を含めてカウントは14件に達していた。これら初期の支持者たちは、すべての変更内容を読み、同意したのかもしれない。**しかし、最終版を読んで「はい」と答えた人は一体何人いたのだろうか。「いいね」の数を数えたところで、その答えは分からない。**

提案書を最初から読み直したとしても、見落としてしまいそうな変更がもう1つあった。

[1月18日のスナップショット](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58)では、慣習と実装が区別されていた。開発者は1月14日から新しいワークフローを試用することができた。合意事項は早くとも2月14日に文書化される予定であった。すべてのフィーチャーブランチの最終的なマージは、次のメジャーリリースか3月1日の、いずれか早い方まで待機することになっていた。[2月9日のスナップショット](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58)でも、依然として同じタイムテーブルが示されていた。

同じページを下にスクロールしてみてほしい。[2月6日のコメント](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115)の中で、Warrenは開発チャットで尋ねたが異論は出なかったと述べている。彼はその合意を最終的なものと見なしていた。実装は即座に開始可能であり、そのタイミングは実作業を行う人々に委ねられた。その4日後、[PR #2319 ですべてのフィーチャーブランチがマージされた](https://codeberg.org/forgejo/forgejo/pulls/2319)。3月1日はまだ数週間先のことだった。次のメジャーリリースは[4月23日にリリースされた](https://forgejo.org/2024-04-release-v7-0/)。

**2月9日にその提案を読んで、意見を出すのは翌週まででいいだろうと考えていた自分を想像してみてほしい。コードは、その翌朝にはマージされていた。**

### GiteaはForgejoから、ごく些細な修正のみを受け入れていたのだろうか。

[「ハードフォーク提案におけるタイミング」](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58)の中で、Warrenは、失うほどの協力関係などほとんど存在しないと主張した。ForgejoからGiteaに導入されたのは、ごく些細なバグ修正のみであった、と彼は記している。機能の実装は停滞し、書き直され、あるいは拒絶されてきたのだ。

彼の支持を示すリンク先は[Giteaにおける彼自身のプルリクエスト](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren)だった。それを辿ってみると、彼自身が書き上げた機能が見つかった。

2023年9月10日、Warrenが[Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403)をオープンした。彼の例では、自動ジョブの代わりに投稿を行うシステムアカウントを検索したところ、83人のユーザーが返されることが示されていた。彼は、外部アプリケーションがそのアカウントを直接検索できるようにしたいと考えていたのだ。[Issueのタイムライン](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50)を見ると、Warrenはその日のうちに`enhancement/feature`ラベルを適用している。その4日後、Forgejoは[#1405](https://codeberg.org/forgejo/forgejo/pulls/1405)をもってこのissueをクローズした。

11月13日、Giteaは[Warren の PR #28013](https://github.com/go-gitea/gitea/pull/28013)をマージした。彼はForgejoからcherry-pickしたコミットのIDを記載していた。私は[Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff)と[Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff)からパッチをダウンロードして比較してみた。両サイトとも、diffヘッダーにおけるGitオブジェクトIDの省略長が異なっていた。テストを含め、両方のファイルへの変更内容は同一だった。12月12日、[Gitea 1.21.2 のリリースノート](https://github.com/go-gitea/gitea/releases/tag/v1.21.2)では、これが「Enhancements」の項目に記載されていた。

それをバグ修正と呼んでも差し支えないだろう。しかし、両プロジェクトともこれを機能拡張（enhancement）として分類しており、Giteaはパッチをそのまま受け入れてリリースした。2月3日、Warrenは2つのプロジェクト間の協力関係に特化した議論の中で、[些細な修正に関する主張を繰り返した](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631)。

ここで重要なのは、誰がコードを探しに行ったかだ。Warrenは自らGiteaにパッチを持ち込んだ。この例から、GiteaのメンテナーたちがForgejoのパッチを探しに行ったかどうかについては、何も言えない。しかし、その提案では、アップストリームに送られた機能に対して3つの起こり得る結果が示されていた。**彼自身の貢献は、どれに該当するのだろうか？停滞、書き直し、あるいは拒絶か？**

### 共同の修正が、いかにして2つのプルリクエストへと分かれてしまったのか？

Forgejoとの繋がりを理由に、Giteaのメンテナーとの作業で実際にトラブルになった人なんていたのだろうか？同じ議論の中で、[algernonは自身に何が起きたかを説明している](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744)。彼はデータベースの問題を調査するためにかなりの時間を費やしたというが、Codebergと契約中であったという理由だけで、自身の成果物がクレジットもなしに書き換えられてしまったのだと語っている。

Gitでは、大文字・小文字の違いだけで名前が異なる2つのブランチを持つことができる。一部のデータベースでは、それらの名前を同一のものとして扱う。2023年12月29日、Giteaのメンテナーであるwxiaoguangは、[algernonと一緒に修正作業を行ってもよいかとの問いを投げかけた](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271)。[algernonはこれに同意した](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976)。その数時間後、[彼はPR #28651においてwxiaoguangに対し](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509)、「招待を送るから、あとは適宜コードを編集していいよ」と伝えた。

その日の後半、会話は別のサイトへと移った。[Forgejoのスレッドのアーカイブコピー](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048)の中で、algernonの返信は、自分のコメントが削除され続けていると不満を漏らす誰かの言葉を引用している。もしこれも消えてしまったら、協力を拒否されたと受け取ると。algernonは、Gitea向けの修正を正しく行うためにGitHubで自分と一緒に作業してほしいと彼に頼んだ。Forgejo側の対応は自分が引き受けると。

翌日、[wxiaoguangはGitHub上で](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) 自分のコメントが再び削除されたこと、そしてパッチには一切関与しないことを[書き残した](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431)。彼はその後、Forgejoとは距離を置きたいという意向を詳しく説明し、あくまで自分個人の意見であり、Giteaコミュニティを代表して話しているわけではないと強調した。残された引用文からは、誰がどのコメントを削除したのかまでは判別できない。ただ、彼自身の記述からは、技術的な意見の相違だけでは、この2つが別々の道を歩むことになった理由を説明しきれないことが読み取れる。

1月10日、algernon自身が [#28651](https://github.com/go-gitea/gitea/pull/28651) をクローズした。そのわずか4時間後、Lunnyが [wxiaoguangの #28662](https://github.com/go-gitea/gitea/pull/28662) をマージした。そのマージコミットには、共同作成者としてalgernonの名前は記載されていなかった。また、実装内容も異なっていた。例えば、algernonはMicrosoft SQL Serverを明示的にスコープ外としていたが、2番目の提案ではそれが対象に含まれていた。

結局、Forgejoはどのバージョンを採用することになったのだろうか？1月21日、[algernonが報告した](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079)ところによれば、Giteaの解決策は問題を解消しているように見えたが、テストカバレッジについては依然として懸念が残っているとのことだった。ハードフォークが行われた当日には、[Forgejoのデータベースの照合順序（collation）のチェック](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go)は、[Giteaがマージしたファイル](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go)とバイト単位で完全に一致していた。

**2人の開発者が、1つの修正を共同で書くことに合意した。結果として彼らは2つの修正を書くことになった。そして、最終的に両方のプロジェクトが同じ方を使用した。**

### もう一つの回答はどこへ消えたのだろうか。

ハードフォーク案を巡る、削除されたコメントに関するもう一つのやり取りがある。これを確認するには、タブを2つ開いておく必要がある。

2024年2月3日、[CactiChameleon9はWarrenに対し](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575)、Giteaが些細な修正しか受け入れていないという主張は誇張ではないかと問いかけた。彼らが確認したクローズ済みのプルリクエストのほとんどには、妥当な説明が付されているように見えた。[Warrenは2つの例を挙げ](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670)、プロジェクト間の協力に関する別の議論へと読者を誘導した。

CactiChameleon9 もそこで彼を追った。[2番目のスレッドでの彼らの返信](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741)の中で、彼らはすべての PR を確認したわけではないことを認めている。それから元のスレッドにある回答へリンクを戻し、自分たちが目にしたものと一致していると述べた。後の編集で、その回答はモデレーションされたと記されている。そのリンクを辿って戻ると、[アーカイブされた提案](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756)では、返信があるはずの場所に削除通知が表示されている。

別の参加者である[KN4CK3Rは、この問題を簡潔にまとめている](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027)。ある人が質問を投げ、WarrenがAと答え、別の誰かがBと答えた後、Bは姿を消した。[Cyborusは、その投稿の内容がどうあれ、投稿者がBANされていたために削除されたのだと返信した](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029)。翌日、[Codebergは、プロジェクトのBANに反して同じメッセージを繰り返し投稿したことによる、さらなる削除について報告した](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549)。Forgejoのモデレーションチームにもそのコピーが届いている。

[2番目のスレッドで、Warrenは](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) 2023年末にBANされたGiteaのメンテナーが両方の場所に投稿していたと書いた。彼にとって、それ自体が協力体制がいかに崩壊しているかを示す兆候であった。しかし、質問をした人物に立ち返ってみよう。**彼らが同意した内容とは一体何だったのだろうか？** 2つのタブを切り替えれば、彼らの支持表明と削除の理由を読むことができる。ただ、彼らが支持した「回答」だけは、どこにも書かれていないのである。

### Forgejo の言う「独自に開発」（developed independently）とは

[2024年2月にハードフォークを発表する](https://forgejo.org/2024-02-forking-forward/)前、Forgejoは[毎週Giteaの開発ブランチを追跡していた](https://gitea-open-letter.coding.social/updates/)。変わったのは、そのやり方だ。以前は、Forgejoは最新のGiteaのコードに対して自らの変更を再適用していた。現在は、個々の変更を選択して取り込む方式をとっている。どのパッチを採用するかを決めるのは誰か、そしてそのパッチを誰が書いたのか、というのは全く別の問題である。

Forgejoが[2024年12月2日の比較ページ](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/)で自らをどのように説明していたかは、以下の通りだ。

2024年初頭の時点で、ForgejoはGiteaから独立して開発されており、「ハードフォーク」という扱いになっている。

同じページを下にスクロールしていくと、パッチをどこに提出すべきかという質問が出てくる。その回答によれば、Forgejoのコントリビューターは、取り込むためのコミットがないか定期的にGiteaをチェックしているとのことだ。

どのくらいの頻度で？ [3月のレポート](https://forgejo.org/2024-03-monthly-update/) はかなり具体的だった。**毎週だ。2人がその業務を分担しており、チームはその一部を自動化するためのツールを構築していた。**

2文目は後から追加されたものかもしれない、と私は考えていた。[ウェブサイトの履歴](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea)を見ると、両者は同時に書かれている。作成日は2月8日だった。変更は[2月15日にウェブサイトのメインブランチにマージされた](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e)。[そのバージョンのページ](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73)では、57行目に開発は独立していると記されていた。73行目には、コントリビューターが持ち込みのために定期的にGiteaのコミットをチェックしていると書かれていた。

10ヶ月後の[12月11日](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270)、ある読者がそれを引用し、物語の両面を詳しく説明すべきだと提案してきた。Forgejoは独立したプロジェクトであり、Giteaからの変更を限定的にマージしていたのだ。[その日の返信](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350)では、独立した開発とは「誰の許可を得ることもなく、コードをどのように変更するかを自由に決定できること」と定義されていた。

もし論点が「私たちは自分たちで技術的な決定を下す (we make our own technical decisions)」であったなら、なぜウェブサイトには「Giteaとは独立して開発されている (developed independently of Gitea)」と書かれていたのだろうか。Giteaからパッチが絶え間なく流れてきている実態を知るには、読者はプルリクエストをどこに提出すべきかという疑問に辿り着くまで読み進めなければならなかった。

2日後、Forgejoは[その一文を削除した](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd)。[編集に関する説明](https://codeberg.org/forgejo/website/pulls/514)では、[あの議論](https://codeberg.org/forgejo/discussions/issues/251)に明確に言及されており、技術的なガバナンスとコードの依存関係に対して同じ言葉を使うことは、読者を混乱させる可能性があると述べられている。[12月14日](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/)までに、そのページにはコードベースが分岐し始めたと記されていた。

**Forgejoがパッチの出所を一度も開示していなかったというのは誤りだろう。しかし、もし両方の記述が最初からページ上に存在していたのであれば、なぜ読者にそれらを繋ぎ合わせさせるような真似をしたのだろうか。Forgejoは、毎週Giteaからどの変更を取り込むかを自ら決定していたのである。**

<details>
<summary>なぜハードフォークの日付を2024年2月とするのか。</summary>

[2周年記念の報告](https://forgejo.org/2024-10-monthly-update/)ではハードフォークを2023年3月としており、[3周年](https://forgejo.org/2025-10-monthly-report/)では2024年3月としている。私が**2024年2月**を用いているのは、[その月のレポート](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork)で切り替えが完了したと記されており、[v7のリリースノート](https://forgejo.org/2024-04-release-v7-0/)でも2月の日付が付けられているからだ。

</details>

### 同じ8行なのに、なぜ作者が違うのか

GiteaからForgejoへと渡る途中でパッチに何が起きたのかを確認するため、目視でチェックできる程度に小さなものを1つ選んでみた。

2024年3月、wxiaoguangはGiteaのwebhookテストに取り組んでいる際、`IfZero`と呼ばれる小さなヘルパー関数を書いた。これは渡された値がゼロの場合にデフォルト値を返すもので、コメントを含めてわずか8行である。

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

こちらが[Giteaの元のコミット](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c)である。[Forgejoの9月のコミット](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8)を開けば、コメント内の句読点に至るまで、全く同じ8行が見つかるはずだ。Giteaのコミットではテストも変更されていたが、Forgejoが取り込んだのはその関数のみであった。

それでは、2つのGitレコードを見てみよう。

| | Gitea | Forgejo |
|---|---|---|
| 著者 | wxiaoguang | Earl Warren |
| コミッター | GitHub | Earl Warren |

Forgejoのコミットメッセージには、wxiaoguangによるオリジナルのコミットIDである`43de021…`が含まれており、これを使えばソースまで遡ることが可能だ。しかし、この記事の冒頭で行ったように、著者（author）と共同著者（co-author）ごとに貢献数をカウントすると、**Forgejoのコミットの功績はEarl Warrenに帰属することになる。8行すべてを書き込んだ本人は、そのカウントでは1件も得られないのだ。**

この機能がForgejoに組み込まれたのは、これで2度目だった。3月の[最初のポートのコミットメッセージ](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c)では、wxiaoguangがオリジナルの作者として記されていた。その変更は[すぐにリバートされた](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe)。9月にこの機能が再び導入された際、メッセージには名前の代わりにアップストリームのコミットIDが記載されていた。その後、この機能は[再び削除された](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53)。

#### パッチをポートすることは、作者を変更することを意味するのだろうか。

Gitには、変更を書いた人物と、それをリポジトリにコミットした人物のための別々のフィールドが存在する。一人がコードを書き、別の人がそれをポートする場合、両者の名前を記載する余地があるのだ。

Forgejoはまさにそれを実行した。[Giteaからの別のポート](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d)では、Eric Hawiczが著者であり、Michael Jergerがコミッターである。[元のコミット](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915)におけるwxiaoguangへの共同著者クレジットさえも、そのまま残っている。

デジタル署名についてはどうか。[Forgejo の2024年12月の月報](https://forgejo.org/2024-12-monthly-update/) によれば、パッチをポートする作業者は、新しいコミットに対して自身の鍵で署名を行うことができる。署名は特定のコミットを対象とするものである。あるコミットの署名を別のコミットに持ち越して、検証が通ることを期待することはできない。Gitであれば、新しいコミットに署名した人物とは別に、その関数を誰が書いたのかを記録しておくことが可能だ。**これによって署名が変わった理由は説明がつく。しかし、作成者（author）が変わったことについては、説明がつかないままである。**

<details>
<summary>ほかの移植例2件と、別の変更を指すコミット ID</summary>

他の2つのポートには、より多くの判断が介在していた。[予約済みユーザー名の変更](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a)が[Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc)に移植された際、ユーザー名に含まれるドットに関するプロジェクトごとのルールの違いから、移植担当者は1つのテストファイルの変更を破棄した。[アバターの変更](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f)については、[Forgejoへの移植](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15)はリファクタリングを除外し、別のPRからテストを拾い上げた。どちらもupstreamのcommit IDを保持している。また、どちらもauthorフィールドがwxiaoguangからEarl Warrenへと変更されている。これらのケースでは、移植担当者が追加の作業を行っており、パッチの内容が異なっている。

時にはハッシュ値すら間違っていることがある。[Forgejo のサブモジュール修正](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) は正しい[Gitea 側で一つにまとめたコミット](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa) へリンクしているが、最初のパッチである [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e) だけを取り込んだと述べている。しかし、そのリンク先はトークンによるログインに関する変更であり、combined commit の親コミットだ。実際の[一連の5件のパッチ](https://github.com/go-gitea/gitea/pull/32571.patch) は [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2) から始まっている。submodule fix があるのはそこだ。

</details>

F3ドライバーにあった2つの著作権表示を覚えているだろうか。GitのauthorフィールドからDacharyの名前を見落としてしまったが、単にファイルを開くだけで見つけることができた。

あの8行の話に戻ろう。有用な関数を抜き出して持ち込んできた人物は、賞賛に値する。**誰がそれを書いたのかを知るために、わざわざ別のリポジトリまでコミットIDを追いかけなければならないのだろうか？**

#### その500件のコミットの功績は、一体誰にあるのだろうか。

わずか2,500ユーロしか支払われなかった、あのフェデレーションの助成金を覚えているだろうか。[最終報告書](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md)には、コードに実装されたある機能についても記載されていた。あるサイトでリポジトリにスターを付けると、別のサイトがそのアクティビティを検知できるというものだ。そのリンクは、Michael Jergerによってオープンされた[#1680](https://codeberg.org/forgejo/forgejo/pulls/1680)へと私を導いた。

数ヶ月前、プルリクエストの分割方法について議論していた際、Jergerは[元の作成者情報をどのように保持するかについて質問していた](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866)。

2024年6月6日、Earl Warrenは[PRを承認](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50)し、それを開発ブランチにマージした。一度に500件以上のコミットが着地したのである。彼が[その日説明した](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638)通り、マージオプションの選択を誤ったために、結果として履歴が非常に読みづらいものになってしまった。彼は一時的にブランチ保護を無効化し、ブランチをマージ前の状態まで戻した後、変更内容を1つのコミットとしてプッシュし、それから保護を復元した。

Warren自身が[4ヶ月前にそれらの保護策を発表して](https://codeberg.org/forgejo/discussions/issues/119)いた。彼はまた、ロールバックについて周知するために[別の議論を立ち上げ](https://codeberg.org/forgejo/discussions/issues/173)た。承認されたバージョンと最終的なバージョンを比較したが、Gitツリーのハッシュは完全に一致しており、コードは変更されていなかった。[議論が終了](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020)する時までに、影響を受けたという報告をしたコントリビューターはいなかった。

Jergerが問いかけていた名前はどうなったのだろうか？

[そのブランチに残ったコミット](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557)には、Earl Warren が作成者（author）とコミッター（committer）の両方として記載されている。メッセージを展開すれば、オリジナルの履歴から 527 件のエントリを読み取ることができる。21 件のマージを除くと、残りの 506 件のエントリには 5 つの名前が含まれており、そのうち Michael Jerger が 253 件を占めている。Warren の名前は 2 件のマージに登場する。

この記事の冒頭で用いた手法を適用し、各コミットを著者または共同著者ごとに1回ずつカウントすると、この変更に対してWarrenは1クレジットを得る。他の5人は0である。彼らの名前はメッセージの本文中にあるが、`Co-authored-by`トレーラーには誰も記載されていない。Forgejoが後に[コントリビューター統計に共同著者を反映させた](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204)際、読み取られたフィールドはこれであった。

ここで重要な詳細が1つある。Warrenはこのマージをコマンドラインから手動でやり直した。Forgejoの[ウェブ画面](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835)はすでに共同執筆者の名前を入力できる状態にあったが、[デフォルト設定](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235)では50コミットまでしかカバーされていなかった。これほど長い履歴となれば、それでも手動でのチェックは必要だったはずだ。

1年後、私は [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36)、[#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe)、そして [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070) で再び同じ2つの名前を目にした。今回は、3つのコミットすべてにおいて Jerger が作成者（author）であり、Warren がコミッター（committer）であった。私は、それらのメッセージ内で明示的に cherry-pick されたと記されている 8 件の Gitea のコミットを確認した。元の作成者は全員、対応する co-author リストに記載されていた。

500件以上のコミットを1つに squash したい理由が分かる。**だが、もしメッセージ内に元の履歴から527件のエントリを収める余裕があったのだとしたら、なぜその5人のそれぞれに対してクレジット（貢献の記録）が用意されなかったのだろうか？**

### 消えたライセンス表記

Gitを通じてパッチを追跡することは可能だが、ソースアーカイブをダウンロードする人はコミットログを一度も開かないかもしれない。果たして、どの著作権表示や許諾通知が、実際にコードと共に受け継がれるのだろうか。

この変更がそのタイミングで行われたのには理由がある。[2023年6月](https://forgejo.org/2023-06-copyleft/)にForgejoは、プロジェクト全体が移行する際も、各ファイルはそれぞれのライセンスを維持すると表明した。[10月に採択された合意](https://codeberg.org/forgejo/governance/pulls/24)では、GPLv3以降とすることが決定され、コントリビューションが必要としたタイミングで切り替えを行うことになっている。

2024年7月26日、Warrenが[コンテナイメージを整理するための変更](https://codeberg.org/forgejo/forgejo/pulls/4698)を提出した。[彼はレビュアーに対し](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755)、ライセンス変更の完了を待っている状態だと伝えた。もし時間がかかりすぎるようなら、MITに戻すと。8月22日、先に[ライセンスの変更](https://codeberg.org/forgejo/forgejo/pulls/4737)が取り込まれた。整理用のコードはそのわずか1分強後に続いている。

2024年8月、[ForgejoはGPLv3以降への移行を発表した](https://forgejo.org/2024-08-gpl/)。その[バージョン9のリリースノート](https://forgejo.org/2024-10-release-v9-0/)によれば、コードの大部分は依然としてMITライセンスであるとのことだ。そうなると、バージョン9をダウンロードした人が実際に何を受け取ったのか、疑問を呈さざるを得ない。

[Gitea の MIT ライセンス](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) は、改変およびサブライセンスを許可している。また、著作権および許諾表示を、ソフトウェアの複製物または実質的な部分に**含めなければならない**とも規定されている。これらの表示を引き継ぐことは、ライセンスの条件である。

[以前のルートファイル](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE)では、MITライセンスの条項の直上にForgejo、Gitea、およびGogsの作者名が記載されていた。[コミット 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a)によって、そのファイルはGPLへと置き換えられた。[Forgejo 9.0.0 のソースアーカイブ](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz)には、依然として**1,119個のGoファイル**が含まれており、それらには[Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz)の同パスにあるファイルとバイト単位で完全に一致するGiteaの著作権表示が付与されている。そのうち、1,115個は明示的にMITと記されている。

MITライセンスは、通知をリポジトリのルートにある`LICENSE`ファイルに記載しなければならないとは規定していない。ForgejoはGPLを採用した上で、元の著作権表示とMITの許諾通知を別ファイルにまとめて保持し、それらがどのコードを対象としているかを説明する注釈を添えることもできたはずだ。

[version 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) と [version 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz) の公式ソースリリースをダウンロードしてみた。どちらにも、リポジトリのタグをダウンロードしただけでは手に入らない `public/assets/licenses.txt` というファイルが含まれている。[ページフッターにあるLicensesリンク](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28) の遷移先だ。以前の通知はここに移動されたのだろうか？

バージョン9のそのファイルで「The Gitea Authors」を検索すると、3件ヒットする。それぞれの見出しを見ると、actions-proto-go、Gitea SDK、nektos/act 内のパッケージが1件ずつだ。バージョン8にはもう1件、[Gitea の LFS モジュール](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26)の項目があった。

なぜ1つが消えたのか。ライセンスを変更したのと同じコミットで、[ライセンスを収集するコマンド](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597)に `--ignore code.gitea.io/gitea` が追加され、[ForgejoのGPLテキストが先頭に配置された](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93)。[Warrenは](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780)、異なるライセンスの下で同じGoパッケージ名を使用している2つのプロジェクトがあるため、ツールに問題が生じたのだと説明している。[LFSのライセンスファイル自体](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE)には、依然としてGiteaとLFSのコントリビューターの両方のクレジットが記載されている。両方のリリースにおいて、それはバイト単位で完全に同一である。消えたのは、リスト内におけるそのエントリだけだった。

<details>
<summary>バージョン8から17.0.3まで、元の表記を探したソースアーカイブ</summary>

次に、空白、句読点、大文字小文字を無視して、Giteaのリポジトリのルートから通知の全文を探した。バージョン8では、唯一の一致はルートの`LICENSE`だけだった。バージョン9では、生成されたリストと照らし合わせても、タグアーカイブにも公式のソースリリースにも一致するものはない。

誰かが元に戻したのだろうか？ 2026年12月10日に公開された2つの公式ソースリリース、[15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) と [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz) に対して同じチェックを実行してみたが、どちらにも元の通知の完全なコピーは含まれていなかった。ページのどちらのバージョンにおいても、actions-proto と SDK の下に “The Gitea Authors” (Giteaの著者たち) が2回ずつ記載されていた。

</details>

**では、Gitea自身のMITライセンス通知は、一体どこにあるのだろうか。**

[Gitea のテスト](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5) には、より小さな例がある。Forgejo は、ソースファイルにあった Gitea の著作権表示を引き継ぐことなく、[既存のファイルにそのテストをコピーした](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc)。今回は、Git の author クレジットは残っていた。

**Forgejoは自らのプロジェクトにGPLを採用することが可能だ。ただし、Giteaのコピーまたは実質的な部分を配布する限り、元の著作権表示およびMITライセンスの許諾通知を含めなければならない。**

ライセンス表記に関しては、解釈の余地は少なくなっている。[後のForgejoツリー](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4)では、62個のGoファイルが[SPDXリスト](https://spdx.org/licenses/)に存在しない識別子を使用している。60個は[GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go)とあり、1個は[GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go)であり、[1個は末尾にピリオドが付いている](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go)。バージョン3以降の標準的な綴りは[GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html)である。

### ライセンス一覧から、どのようにしてライブラリが消えてしまうのか。

2025年12月、Forgejoの開発者であるGustedは[実用的な疑問を投げかけた](https://codeberg.org/forgejo/discussions/issues/431)。Forgejo内の一部のファイルは、Gogs、Gitea、そしてForgejoの開発者の手を経てきた。読者は、自分が読んでいるコードが誰のものであり、どのライセンスが適用されているのかを突き止めるために、いちいちGitの履歴を掘り起こさなければならないのだろうか。

6ヶ月後、彼が全く無関係なライブラリのライセンスを調べていた際、自動生成されたリストに欠落があることに気づいた。

[Forgejo 15.0.3の依存関係リスト](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod)を[そのGoライセンス目録](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json)と並べて開いてみてほしい。アバター写真からメタデータを削除するために使用されているライブラリ、exif-terminatorを探してみよう。それは1つ目のファイルにはあるが、2つ目のファイルには存在しない。13.0.0から13.0.5、14.0.0から14.0.5、そして15.0.0から15.0.3までを確認した。**計16個のリリースすべてにおいて、同じ欠落が見られた。**

<details>
<summary>16バージョンのライセンス一覧から漏れたライブラリ。なぜビルド時にツールの警告が表示されなかったのか</summary>

[build command](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) はツールのエラー出力を破棄しており、コマンドが失敗してもビルドを続行させていた。その挙動は [GPLへの切り替え以前](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597) からのものだった。2026年6月16日、[Gusted が出力を再び有効にした](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932)。ツールはそのライブラリを認識し、禁止されているものとしてリストアップした。翌日、Forgejo は [その機能を削除する変更をマージした](https://codeberg.org/forgejo/forgejo/pulls/13105)。[15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod) までには、依存関係リストからもそのライブラリは消えていた。

[13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz)、[14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz)、そして[15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz)の公式ソースリリースも解凍してみた。3つとも、ライブラリ独自のAGPLライセンスファイルが含まれていた。ライセンスのページに、このライブラリの名前を記載しているものは一つもなかった。

</details>

あるツールがライブラリを「禁止」とフラグ立てしたからといって、法的な問題が解決するのだろうか。[GPLv3 第13条](https://spdx.org/licenses/GPL-3.0-only.html) は、適用されるネットワーク相互作用の要件に従うことを条件に、著作物を AGPLv3 コードと組み合わせることを明示的に許可している。**我々に検証できるのは、読者がライセンス一覧ページでそのライブラリを見つけられなかったこと、そしてビルドプロセスにおいてツールの警告が開発者の目に触れない状態になっていたことだけである。**

## 第5部 — 同じ物差しで

2022年に書簡の署名者たちが憤慨したのは、移管が完了した後に初めてGiteaという名前がどうなったかを知らされたことだった。彼らの主張には一理ある。コードに付随する名前に対しても、同様の配慮がなされるべきだと考える。Forgejoをダウンロードする人は、ファイルを開いたときに、誰のどのような条件による成果物を受け取ったのかを確認できるべきなのだ。

その書簡は、Giteaに対してコミュニティを尊重し、重要な決定をオープンに説明するよう求めていた。私は、主催者側に対して、誰が彼らに「コミュニティの代表として話せ」と命じたのかを明らかにしてもらいたいと考えている。また、名前の上に記載された声明には、一体何人が署名したのだろうか。

公開書簡からソースアーカイブに至るまで、私にとって重要なのは、誰の言葉や成果物に誰の名前が紐付いているかという点だ。書簡に署名する者は、自分の名前がどのような文脈で掲載されるのかを理解しているべきである。コードを書く者は、その傍らに自分の名前を見つけられるべきなのだ。

**2022年に Gitea に求めたことなら、今の Forgejo にも同じことを求めていいのではないだろうか。**

---

**追記**

この記事の調査、分析、執筆、翻訳には、GPT をはじめとする AI ツールを幅広く活用した。調査の過程で、AI は自ら多くの手がかりを見つけて掘り下げた。ここで紹介した裏付け資料や、そこから浮かび上がった疑問のかなりの部分も、そうして AI が見いだしたものだ。

Forgejo に貢献している皆さん。この記事で指摘した点を受けてコードやドキュメント、告知、比較ページを修正するつもりなら、まずはご自身のプロジェクトの [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md) を読んでほしい。

特に第1項を。

> This includes content that you authored but was motivated by a suggestion of AI.

自分の手で書いたものでも、AI の提案がきっかけなら、そのことを明らかにする必要がある。

**お忘れなく。**
