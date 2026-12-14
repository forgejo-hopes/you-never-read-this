2022 年 10 月，Gitea 宣布成立商业公司。几天后，一封以 Gitea 社区名义发出的公开信开始征集签名。两个月后，Forgejo 正式上线。这大概是很多人知道的故事。在随后几年的公告和博客中，Forgejo 将自己的诞生描述为社区对 Gitea 商业化和公司接管项目的回应。它强调社区治理、透明度、软件自由，以及独立于 Gitea 的发展方向。

我想知道，这些说法经得起多大程度的核实。于是我翻出了当年的公开信、选举记录、签名名单、双方的公告，以及两个项目的 Git 提交历史。结果发现，事实和大多数人所熟知的故事完全不同。我们还是从头说起。

## 第一部分　事情是怎么开始的

### Gitea 为什么要成立一家公司？

Gitea 做到第六年，已经试过悬赏、直接捐款和项目资助。要让维护者长期靠这份工作谋生，还能从哪里拿到稳定的收入？

Gitea 在 [2022 年 10 月 25 日的公告](https://blog.gitea.com/open-source-sustainment/)里举了个很具体的例子。有些企业愿意付钱购买技术支持，内部规定却不允许它们直接跟个人签合同。成立公司，就可以接这些合同，给维护者提供有报酬的工作。公告说，几位维护者已经有了兼职，下一步希望能让他们转成全职。

同一篇公告还说，Lunny Xiao 已经把 Gitea 的域名和商标转给了新公司。接下来几天，争议沿着两条线展开。Gitea 真的需要靠一家公司养活开发者吗？即使需要，为什么连项目的名字也要交给公司？

### 五万欧元没用上，就说明 Gitea 不缺钱？

2022 年 10 月 31 日，Loïc Dachary 在[个人博客](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/)上给出了截然不同的解释。他说自己从开始参与 Gitea 相关工作起就拿到了报酬，在他看来，项目根本没有养不活开发者的问题。他还举了个例子，核心维护者手里的钱多到连五万欧元都能放着不要。他据此认定，股东拿项目的长期发展当幌子，真正图的是利润最大化。

先记住 Loïc Dachary 这个名字。等翻到公开信的签名表，我们再回来说这个人。眼下先看看那五万欧元。

我最先点开的是博客里“五万欧元”这几个字。链接指向 Dachary 在 2022 年 10 月 3 日写的[资助总结](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981)。这份总结没提金额，倒是讲清了工作为什么没按计划开展。

那五万欧元这个数字又是从哪儿来的？我顺着总结里的链接一路翻回了申请阶段。早在 2021 年 8 月，Gitea 的 [#16827](https://github.com/go-gitea/gitea/issues/16827) 就写明，开发者打算向 NLnet 申请五万欧元，用来开发“联邦互联”（federation）。打个比方，你在甲站有账号，发现乙站的项目有个 bug，就能用甲站的账号去乙站报错、参与讨论，省得每到一个新站点都得重新注册。后面贴出的[工作计划草案](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924)也按五万欧元做了预算。[NLnet 的项目页](https://nlnet.nl/project/Gitea/)能确认项目获批，但没列出批了多少钱、实际付了多少。

按 Dachary 的记录，原定接活的人一开始就不确定能不能腾出时间。有人提出帮忙把其他开发者加进受资助名单，直到资助到期也没等到答复。最容易让人忽略的是，[这段时间里确实有人写出了相关功能](https://github.com/go-gitea/gitea/pull/19133)，只是大家做的都是志愿工作，资助清单上的任务反倒一项也没人动。这一轮资助在 2022 年 10 月 1 日到期。

这份记录倒是让人很想问一句，有人愿意帮忙换人接手，为什么一直没人回？可就算当时手续全办妥了，**做完这批功能，明年谁来付钱请人修漏洞、审补丁、给用户做支持？**

Gitea 希望靠技术支持合同解决这个问题。这个办法管不管用，当然值得讨论。可在 Dachary 自己的总结里，能找到的是人手和沟通出了问题，找不到哪位维护者因为钱已经够多才放弃这笔资助。拿这件事证明股东在掩饰逐利动机，就更说不通了。

### 那封写给 Gitea 的公开信

现在回到 10 月 27 日。除了开发者靠什么谋生，公司公告里还有一件事引起了争议。Lunny 为什么把域名和商标转给了公司？

2022 年 10 月的那封[公开信](https://gitea-open-letter.coding.social/)写给了[当时的三位 Gitea 项目负责人](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)，Lunny Xiao、Matti Ranta 和 Andrew Thornton。Gitea 把这个每年改选的职务叫作 Owner。信里称呼的“你们”，就是这三个人。

信的第一句话，翻成中文大致是这样。

> 我们谨代表去年选出你们三位的 Gitea 社区，欢迎你们成立一家营利性公司，让你们能靠 Gitea 谋生。

如果只听说过 Forgejo 是因为 Gitea 商业化才分出去的，读到后半句可能会有点意外。写信的人介意的是，等到[公司成立的消息](https://blog.gitea.com/open-source-sustainment/)公布，Lunny Xiao 已经把手里的 Gitea 域名和商标转给了公司。信里提出了三项要求。

1. 成立一家由 Gitea 社区拥有的非营利组织。
2. 把 Gitea 的商标和域名转给这家组织。
3. 给营利公司改名，免得两者混淆。

信的结尾说，公司成立的消息反响不佳。10 月 28 日，[一位自称 Gitea 维护者的用户](https://news.ycombinator.com/item?id=33374148)也批评公告没写好，却认为公开信反应过度。组织者自己就[收录了这条反对意见](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406)。这位用户同样代表不了所有维护者。不过他把两个问题分得很清楚。你对这次公告满意吗？你赞成让公司改名吗？完全可以两次都回答“不”。

#### 域名和商标，什么时候成了社区的财产？

按照 [Lunny 的公开声明](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/)，`gitea.io` 和 `gitea.com` 从一开始就由他个人持有。随着项目的发展，他又为 Gitea 注册了商标，以保护项目品牌。

多年以后，Gitea 有了上千名贡献者，成为一个颇受欢迎的开源项目。然后，公开信的发起人要求把域名和商标交给一家尚未成立的非营利组织，甚至要求 Gitea Ltd 改名。

我有点好奇，这些资产究竟是什么时候属于社区的？是项目收到第一份外部贡献的时候？第一位维护者加入的时候？还是 GitHub 上的 Star 数量达到某个数字以后？

我顺着公开信的第一条脚注，翻了[当年的贡献指南](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)。里面确实规定了项目负责人需要通过选举产生，并在换届时向继任者交接项目。可我没有找到哪一条规定，要求 Lunny 将自己持有的域名和商标一并交出去。

这里的 ownership 到底指什么？我去翻了这句话最早的版本。2016 年 11 月 4 日，Lunny 在[第一稿](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62)里写的是，换届时，上一届必须把权力移交给下一届。紧接着还有一句，负责人要是不遵守贡献指南，贡献者可以分叉出去，把项目继续做下去。

没想到，最早在这份文件里提起分叉的，恰恰是 Lunny。不过，[有人在评审时建议](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612)把这句改成其他负责人可以撤销违规者的资格。[当天合入的版本](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96)就已经改了。一个月后，Gitea [介绍自己为什么从 Gogs 分出来](https://blog.gitea.com/welcome-to-gitea/)，谈的也是谁能往仓库写代码，谁来决定接受哪些贡献。

直到 2017 年 1 月 10 日合并的 [#631](https://github.com/go-gitea/gitea/pull/631)，原来的「移交权力」才[改写成了「交出所有权」](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5)。到了 2022 年，公开信引用的就是这个版本的措辞。可把句子读完，接手的仍然是下一届当选的负责人。条文没有列出域名和商标，更没有指定一家非营利组织来接收它们。

把开源项目的商标和域名交给非营利组织管理，并不是什么新鲜事。早在 2021 年，Mozilla 就把 Rust 的商标和基础设施资产[转给了新成立的 Rust 基金会](https://rustfoundation.org/media/hello-world/)。

所以，公开信提议成立一家非营利组织，我倒不觉得有什么奇怪的。

奇怪的是，[公开信](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md)里写的还是「转让」，到了[发起人准备的宣传文案](https://codeberg.org/forgejo/gitea-open-letter/issues/5)里，却成了「归还」。

**交给社区和还给社区，是两回事。**

前者是一项关于这些资产今后应该由谁持有的提议。后者却给人一种印象，仿佛这些资产原本就属于社区，只是后来被人拿走了。

可我翻了 [Gitea 成立时的公告](https://blog.gitea.com/welcome-to-gitea/)、[历年的选举记录](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399)和[贡献指南](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)，至今也没找到社区曾经拥有这些域名和商标，或委托 Lunny 代为持有的记录。

#### Gitea 到底回没回应？

10 月 30 日，Lunny 和 techknowlogick 在 [Gitea 官方博客发文](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/)确认转让，并表示项目所有者将继续投票决定资金分配和项目方向。文章回应了社区关切，全文没有提到公开信、中间人，或股东对那三项要求作了什么决定。

中间人沟通的说法，出自[公开信发起方 10 月 30 日的日志](https://gitea-open-letter.coding.social/updates/)。**按发起方的说法**，中间人参与了沟通，股东不同意信里的要求。我没找到 Gitea 一方确认这段沟通经过的声明。

可到了[公开信的结语](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)里，尽管发起人自己也承认双方有过交涉，「股东不同意」却变成了「Gitea Ltd 决定无视这些要求」。股东拒绝了要求，和股东对要求置之不理，是两回事。

要说 Gitea 没在这篇文章里逐条答复那三项要求，没错。可域名和商标转给了谁，今后谁来决定项目方向，Gitea 已经在官方博客上公开作了回应。发起人甚至在结语里直接链接了这篇文章。**既然自己的日志说股东不同意，结语又引用了对方的公开回应，那“决定无视”这四个字，依据是什么？**

顺着结语里的链接，任何人都能在 Gitea 的官方博客上读到这份回应。可要是当时想在公开信上签个名，你得离开 Gitea 的官方仓库，去另一个平台找一个叫 SocialCoding 的组织。

## 第二部分　谁在代表 Gitea 社区？

### 既然代表 Gitea 社区，为什么去 Codeberg 征集签名？

假如你在 10 月 27 日看到这封信，打算署名支持，按[当时的说明](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md)，你得去 Codeberg，在一个文件末尾加上自己的名字，再向 `SocialCoding/gitea-open-letter` 提一个 PR。名单放在这里，和 Gitea 在 GitHub 上的主仓库分开。**签名也不用先证明你给 Gitea 做过贡献。**

如果我平时只看 Gitea 的 GitHub 仓库和官方论坛，要怎么知道另一个平台上有个叫 SocialCoding 的组织，正在以我所在的社区的名义征集签名？

我在[当时的邀请邮件草稿](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827)里读到一个细节。写信的人说，自己每天都在和 Gitea 的代码打交道，却没有 GitHub 账号。先记住这句话。

个人用哪个平台方便是一回事。公开信要以 Gitea 社区的名义发出去，发起人打算怎么让平时只在 GitHub 上参与项目的人也看到这封信？

发起人确实尝试过联系 Gitea 贡献者。[第 7 号议题](https://codeberg.org/forgejo/gitea-open-letter/issues/7)请大家在公开宣传之前先联系近期参与开发的人。列名单的人按过去三个月的提交数排序，排除了据其所知参与公司的人，也提议联系以前参加过选举的人。第二天，[第 19 号议题](https://codeberg.org/forgejo/gitea-open-letter/issues/19)又请支持者到各处转发，互相帮忙推广。

联络计划写于 2022 年 10 月，原文说想联系参加过“去年选举”的人。去年那场投票在 [2021 年 12 月](https://github.com/go-gitea/gitea/issues/17872)举行，选出的是 2022 年的三位负责人。可点开计划里的链接，看到的却是 [2020 年 12 月那场投票](https://github.com/go-gitea/gitea/issues/13801)。标题里的“2021 年”指的是任期。

这些邀请发出去，有多少人回了信？10 月 28 日下午，[负责联络的人说](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168)，自己只收到一条回复，准备再发一批邮件。那是一个人当时的进度。[另有人表示愿意帮忙联络](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828)，不能把这一条回复当成整个征集活动的结果。

签名表倒是留下了一个清楚的分界。10 月 27 日晚，发起人给公开信[加上「草稿」两个字](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea)时，下面[已经有 6 条署名](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md)。第二天[去掉这个标记](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6)之前，名单上[已经有了 9 条](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md)。前后对照，信里的三项要求没有变。

地点可以自己选，第一批邀请发给谁，发起人也可以自己定。可如果要用这张签名表说明社区的态度，就得问一句，有多少人连邀请都没看到？我们知道谁愿意签名，却不知道多少贡献者听说过这件事，多少人拒绝了，剩下的人又怎么想。

### 当年投过票的人里，有几位签了这封信？

公开信一开头说，写信的人代表“去年选出你们的 Gitea 社区”。当年的选票，现在还看得到。

那么，信里说的“去年选出你们三位的 Gitea 社区”，当时究竟有哪些人能投票？[投票时的贡献指南](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282)说所有贡献者都有投票权。可翻到 [2021 年底的选举公告](https://github.com/go-gitea/gitea/issues/17872)，第一段就写明，只有维护者才能投票和参选。

[2021 年底那场选举](https://github.com/go-gitea/gitea/issues/17872)是公开投票，投票者直接在 GitHub 评论里写下人选。[公布结果](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847)前有 25 条投票留言，其中一个账号在 [12 月 1 日](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395)和 [12 月 29 日](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208)各写了一次，选的都是同样三个人。

<details>
<summary>25 条投票留言，为什么只有 24 个账号？</summary>

我又把票数加了一遍。按 25 条留言算，lunny 和 zeripath 各 23 票，techknowlogick 22 票，和 Gitea 公布的数字一票不差。每个账号只算一次，就变成了 22、22、21。第四名只有 3 票，两种算法选出的都是同样三个人。**不过，留下选票的账号一共是 24 个。**

拿这 24 个账号去查[投票时的维护者名册](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS)，还有个容易踩的坑。[pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) 不在上面。可点开[他当年把自己加进名册的 PR](https://github.com/go-gitea/gitea/pull/1229/files)，就会看到他当时用的名字是 geek1011。还有一张票来自 [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068)。这个名字到 [2023 年 4 月才写进名册](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64)，偏偏当时还有人对他说了句[「欢迎回来」](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860)。单凭那张名册，我判断不了他投票时的身份。后面查签名也一样，名字没对上，不能就说查无此人。

</details>

**24 个公开投票的账号里，我能和签名表对上的只有 [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795)。** 他当时投给了 lunny、techknowlogick 和 zeripath，正是后来收到这封信的三个人。

再看十个月后公开信发表时的[维护者名册](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS)。52 人里，我能对上两位签名者，[Gusted](https://github.com/go-gitea/gitea/pull/17581) 和 [noerw](https://github.com/go-gitea/gitea/pull/13997)，占 3.85%。noerw 当时在册，但我在那场选举的评论里没找到他的选票。

还有一位签名者值得单独提一下，qwerty287。他一年就有 [34 个 PR 被合并](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287)，怎么没算上他？因为[当时的规则](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers)还要求申请或受邀加入维护团队，承担代码审查工作。合并再多补丁也不会自动成为维护者。他的名字不在那份名册上。

就算所有贡献者都投了票，那次选举决定的也只是下一年由谁负责 Gitea。十个月后，公开信提出要把域名和商标交给非营利组织。社区有多少人赞成这个要求，翻遍当年的选票也找不到答案。

发起人自己在[邀请邮件草稿](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827)里有个更贴切的说法，写这封信的是“一些 Gitea 开发者和用户”。这个说法和名单对得上。**“一些 Gitea 开发者和用户写了这封信”和“我们代表 Gitea 社区写了这封信”，是两回事。前一句说的是谁写了信，后一句还得说清楚，谁授权他们代表社区。**

### 参与了 16.34% 的提交，就能代表全体贡献者吗？

[10 月 29 日的存档](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/)里有 44 个名字，[最终名单](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)有 49 条署名。当时 [Gitea 公布的贡献者人数](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/)已超过 1,000 人。即使每一条署名都来自不同的贡献者，覆盖率也**不到 4.9%**。

有人可能会问，签名的维护者是少，可要是项目里的活儿大半都是签名的人干的呢？

只看人数，很容易漏掉一个重要事实。签名的人里，有几位是 Gitea 非常活跃的开发者。这样的人，哪怕只签了一个名字，他对项目去向的看法也值得认真听。

把整个名单和[公开信发表前的 Gitea 提交历史](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353)对照，有 12 条署名能匹配到主作者或共同作者。其余人的翻译、测试或讨论记录，单靠这份提交历史没法判断。从 Gitea 脱离 Gogs 算起，9,698 条非合并提交里，369 条能找到这些名字，占 3.80%。只看公开信前一年，主分支上这个比例升到了 **16.34%，也就是 1,848 条里的 302 条**。

不过，看到 16.34% 这个数字，我还想知道，这些提交有多集中？

| 公开信发表前一年 | 参与的提交数 | 占同期全部 1,848 条提交的比例 |
| --- | ---: | ---: |
| 能匹配到的签名者合计 | 302 | 16.34% |
| 其中有 [Gusted](https://github.com/go-gitea/gitea/pull/21461) 参与的 | 225 | 12.18% |
| 有 Gusted、[noerw](https://github.com/go-gitea/gitea/pull/7869)、[qwerty287](https://github.com/go-gitea/gitea/pull/18002) 中至少一人参与的 | 272 | 14.72% |
| 有其他签名者参与、但这三人都没参与的 | 30 | 1.62% |

Gusted 是其中 198 条的主作者，另有 27 条列他为共同作者。算上另外两人，同一条提交只算一次。也就是说，**签名者参与的 302 条提交里，有九成能看到这三人中至少一人的名字。**

<details>
<summary>最初 9 位署名者的贡献怎么算？换成合并的 PR 呢？</summary>

还记得去掉「草稿」两个字时，名单上已经有 9 条署名吗？只看这 9 条，就能对上前一年 1,848 条提交里的 255 条，占 13.80%。后来名单从 9 条涨到 49 条，能对上的提交从 255 条涨到 302 条。

后签的 40 条署名其实能对上 54 条提交，为什么只多了 47 条？有 7 条是两拨人一起做的。比如 [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a)，主作者 Gusted 是第 8 位署名者，共同作者 Felipe Sologuren 是第 15 位。两人都做了贡献，同一条提交只算一次。

换个算法，看同一年 GitHub 上 Gitea 各个分支[合并的 2,112 个 PR](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26)。其中 [Gusted 发起了 248 个](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted)，[qwerty287 发起了 34 个](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287)，[noerw 发起了 22 个](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw)。三人合计 304 个，占 14.4%。同一个修复移植到旧版分支时，可能还要单独提一次 PR，所以这里的数字和主分支的提交数对不上很正常。

</details>

拿 Gusted 来说，他参与了 225 条提交。要是我想知道谁熟悉 Gitea 的代码，这 225 条记录很有说服力。可要是我想知道有多少人赞成让公司改名，**Gusted 签下自己的名字，我就知道有一个人赞成。哪怕把那 225 条提交逐条读完，我也不会因此知道第二个人的态度。**

所以，读到信开头的“我们谨代表 Gitea 社区”，我还是想问，签名者参与了 16.34% 的提交，凭什么就能代表全体贡献者？没签名的人里，可能有人赞成，也可能有人反对。要知道他们怎么想，得去问他们。

算完这些数字，我又把签名表从头看了一遍。还记得前面说 Gitea 不缺钱的那位博主吗？

排在[第一位](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449)的就是 Loïc Dachary。再查这封信的提交历史，连[第一版正文](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)也是他写的。可我翻他以前的博客时，看到一篇题目很有意思的文章，[《为什么我删除了自己的 GitHub 账号》](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/)。

### GitHub 账号都删了，他怎么还在给 Gitea 贡献代码？

博客是 2018 年写的。会不会后来又注册了？我找到他在 [2022 年 6 月 14 日给 Lunny 的一条回复](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3)。他说自己没有 GitHub 账号，可能错过了最新进展。

这让我想起了 Codeberg 上那封邀请邮件。可那条留言的作者如今显示为 Ghost，单凭一句话认不出写信的人。

拿 Dachary 自己的账号来说，同一个网址，隔几年点进去，看到的就已经是两份不同的注册记录了。[2023 年的存档](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary)和 [2024 年 8 月 23 日的存档](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary)都写着 Loïc Dachary，注册日期是 2021 年 4 月 15 日。可我在 2026 年 12 月查 [Codeberg 的同名账号](https://codeberg.org/api/v1/users/dachary)，注册日期已经变成了 2026 年 10 月 4 日。

他在 2024 年 1 月提交的[团队调整申请](https://codeberg.org/forgejo/governance/pulls/66)，作者一栏如今也写着 Ghost。翻到[合并进仓库的那条提交](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78)，Loïc Dachary 的名字还在。也正因如此，单看今天的用户名，我既认不出当年写邀请邮件的人，也没法断定现在这个同名账号是谁在用。

那他是怎么给 Gitea 写代码的？我在 Gitea 的提交记录里找到[一条写着 Dachary 名字的提交](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d)。

他在论坛上说自己没有账号还不到三个星期，Gitea 就合并了一条给迁移功能补测试的提交。翻到说明的最后一行，写着 `Co-authored-by: Loïc Dachary`。

我把公开信发表前的提交又查了一遍。这样的共同作者记录，一共有 **12 条**。

<details>
<summary>Dachary 的 12 条共同作者记录，对应哪些 PR？</summary>

这 12 条按 Gitea 主分支提交说明里的 `Co-authored-by` 统计，截止到 2022 年 10 月 26 日。按 GitHub 上发起 PR 的账号分组，便能看到补丁是怎么传过去的。

- realaravinth 提交的 5 条，[#20121](https://github.com/go-gitea/gitea/pull/20121)、[#18446](https://github.com/go-gitea/gitea/pull/18446)、[#18450](https://github.com/go-gitea/gitea/pull/18450)、[#18203](https://github.com/go-gitea/gitea/pull/18203)、[#18237](https://github.com/go-gitea/gitea/pull/18237)。
- singuliere 提交的 7 条，[#19656](https://github.com/go-gitea/gitea/pull/19656)、[#19598](https://github.com/go-gitea/gitea/pull/19598)、[#18806](https://github.com/go-gitea/gitea/pull/18806)、[#18752](https://github.com/go-gitea/gitea/pull/18752)、[#18621](https://github.com/go-gitea/gitea/pull/18621)、[#18604](https://github.com/go-gitea/gitea/pull/18604)、[#18506](https://github.com/go-gitea/gitea/pull/18506)。

另举的 #18124 只有签署记录，没有把 Dachary 列为共同作者。它没有计入上述 12 条。一条 PR 可以有多人参与，这个数字也不能换算成某个人的工资。

</details>

答案就在那条提交对应的 [#20121](https://github.com/go-gitea/gitea/pull/20121) 里。提 PR 的账号叫 realaravinth。他在开头就说，这份补丁来自 ForgeFriends 的 Dachary，还特地给了一个链接。链接指向 [ForgeFriends 自己的 GitLab](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends)，原始合并请求编号是 52。

我又往前翻了几个月。[#18124](https://github.com/go-gitea/gitea/pull/18124) 写得更直白，realaravinth 说自己是替 Dachary 提交的。再看[合并后的记录](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22)，Dachary 的名字在 `Signed-off-by` 一栏。只按共同作者统计，连这条都算不进去。

原来，他直接在 GitHub 上提不了 PR，有人帮他递了过去。顺手查了一下 realaravinth 是谁，结果又绕回了[那张签名表](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)。**第一行是写补丁的 Loïc Dachary，第二行就是替他提交补丁的 Aravinth Manivannan。**

#### 那 ForgeFriends 又是什么？

ForgeFriends 想让不同平台上的开发者能一起处理同一个项目的代码、议题和补丁。Dachary 在 [Gitea 论坛](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406)上说，他为此要改进 Gitea 的迁移格式和项目镜像功能。

说 ForgeFriends 在用 Gitea，指的是用它托管代码吗？可刚才那份补丁明明放在 GitLab 上。再看[当年 1 月的一场研讨会介绍](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225)，里面说的是 ForgeFriends 在程序里把 Gitea 当作软件库使用。发帖的 Arnold Schrijver，恰好是公开信的第四位署名者。后来，[公开信仓库的初始提交](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15)也是他做的。

读到这里，我又把[那张签名表](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)翻了出来。光看前八个名字，就有好几位眼熟。

- 第一位，Loïc Dachary，给 ForgeFriends 写代码，也写了它的[开发计划](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852)。
- 第二位，Aravinth Manivannan，[替 Dachary 向 Gitea 提交补丁](https://github.com/go-gitea/gitea/pull/18446)的人。
- 第四位，Arnold Schrijver，[帮忙筹办了上面那场研讨会](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md)。
- 第五位，Anthony Wang。顺着 ForgeFriends [三月](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md)和[六月](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md)的月报查到 Gitea，做联邦互联的[那条提交](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666)也署了这个名字。两个账号之间还缺一条直接的联系，我没把这一位算进去。
- 第八位，Gusted，评估过[联邦互联要用的软件库](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md)，名字也出现在[七月的新一轮资助申请讨论](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823)里。

这些事都发生在 Gitea 宣布成立公司之前。光是前八位署名者，就有四位已经参与过 ForgeFriends 的开发、活动或资助讨论。

**我原本以为自己在核对一张 Gitea 社区的签名表，怎么查着查着，倒像是在翻 ForgeFriends 的项目月报？**

真正让我看懂两者关系的，是 Dachary 在 8 月 28 日写的[开发策略](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852)。他在里面感谢 realaravinth 和 singuliere 帮忙递交补丁，还用了一个更具体的说法来描述 ForgeFriends，**一个长期维护的 Gitea 分叉。**

看一眼[维护指南](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429)就明白了。每次从 Gitea 主分支取回新代码，ForgeFriends 都得把自己的改动重新应用上去。按 [10 月 21 日的月报](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/)，这套流程每周跑一次。假如能说服 Gitea 把一项修改合进去，下周就少一项要自己维护的补丁。

看着有没有一点眼熟？后来 Forgejo 刚分出来时，[每周跟进 Gitea 的开发分支](https://gitea-open-letter.coding.social/updates/)，用的也是这个办法。

Dachary 原来希望把大部分改动逐步合回 Gitea。可他觉得，涉及架构的修改很难得到上游接受。他为此调整了方案，打算把 F3 这套交换项目数据的格式做成独立的软件包，尽量缩小需要 Gitea 接受的改动。

他在那篇文章里说得更绝。按他的判断，除非是项目所有者或有合并权限的人亲自写，否则哪怕把架构调整拆成小步，也做不成。可他自己举的第一步，[让 Gitea 记住导入的议题在原站的编号](https://github.com/go-gitea/gitea/pull/18446)，当年 3 月就合并了。[ForgeFriends 的月报](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md)还说，给数据库加一张表，讨论七周并不稀奇。记住编号当然离完整的双向同步还很远。可后面几步究竟卡在哪儿了？

#### 那张表后来怎么样了？

我顺着表名 `ForeignReference` 往下查，下一次看到它，竟然是在一场关于数据库升级的讨论里。

[2022 年 9 月 6 日](https://github.com/go-gitea/gitea/issues/21086)，一位用户说，他们用的 MySQL 集群要求每张表都得有主键，升级 Gitea 时却碰到了没有主键的表。到了 [10 月 26 日](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515)，这位用户又来留言，说还是升不了级。

第二天，[Lunny 指出了表名](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672)。正是三月份为了记住原站议题编号加的那张表。三分钟后，[wxiaoguang 追问](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430)，这张表现在到底用来做什么？如果眼下用不上，以后怎么用也没想清楚，能不能先删掉，等需要的时候再加回来？

大约八个半小时后，Dachary 写下了[公开信的初稿](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)。我不知道他当时有没有看过那条留言。倒是接下来几周的讨论，让我看清了这项设计究竟难在哪儿。

wxiaoguang [举了个例子](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453)。甲站的议题同步到乙站，乙站又把它传给丙站。三个站各有各的编号。哪天乙站关了，丙站手里只有乙站给的编号，它怎么认出甲站原来的那条议题？

不过，他后来又说这张表[只写不读](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931)。我翻了一下当时的源码，这句话没对上。Gitea [加载议题信息时](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413)，确实会去[查这张表](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348)。只是查得到乙站的编号，还是回答不了丙站怎么跟甲站接着同步。

那谁还想把这张表留下来？

11 月 17 日，[Lunny 解释](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965)，后面的联邦互联功能还要用它。12 月 4 日，[zeripath 直接贴出了补主键的代码](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971)。直到 12 月 23 日，[Lunny 仍建议](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721)先合并修复，要不要删表另开一个 PR 讨论。

后来，[重建这张表的测试又出了错](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855)。当天 Gitea [最终删掉了它](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed)，Forgejo 的历史里也能找到[同一条删除提交](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed)。

再看一眼刚才那两个名字，Lunny 和 zeripath。

**公开信写给了[三位 Gitea 负责人](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)。其中两位，一个在解释为什么还需要这张表，另一个已经动手写了修复代码。**

### Gitea 要成立公司，跟 ForgeFriends 有什么关系？

我本来只想知道那 12 条提交是怎么来的。回头再读 Dachary 八月写的开发策略，我才发现，他当时就提到了还没有对外宣布的 Gitea 公司。

他说，自己起初假定 Gitea 由志愿者主导，没有公司支持。可一位项目负责人已经私下告诉他，有人正在筹款成立一家基于 Gitea 的服务公司。**至少在 8 月，他就听说过筹办公司的事。** 至于当时是否知道域名和商标会转给公司，文中没有说。

再往前一个月，他还在 Gitea 论坛上[介绍过另一个项目 Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541)，提供 Gitea 托管和服务。他邀请三位项目负责人考虑让 Gitea 加入，并提到计划拿出收入的 25% 支持包括 Gitea 在内的依赖项目。这里要分清楚，做托管生意的是 Hostea，做跨平台协作的是 ForgeFriends。

这些背景让我重新读了一遍公开信。对一个每周都得跟进 Gitea 的开发者来说，谁决定上游接受哪些修改，确实和自己的工作息息相关。可他早在公司公布前就遇到了这些困难。把它们都算到商业化头上，时间也对不上。

#### 给 Dachary 发工资的是谁？

再看他 10 月 31 日那篇博客，我才想起前面留下的那个问题。他说自己参与 Gitea 开发一直有报酬。可刚才那几份补丁，明明是从 ForgeFriends 的 GitLab 递过来的。要找谁付了钱，或许该先翻翻 ForgeFriends 的账。

他在 [2022 年 1 月 9 日的经费声明](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573)里倒是把那一年的打算写得很清楚。他想全职开发 ForgeFriends，雇主 Easter Eggs 能负担大约半年的工资，剩下半年他打算[自己掏钱](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473)。[2 月的项目月报](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/)也把这笔支持称为间接资助。

雇主的钱从哪儿来？按他的说法，一部分来自法国的研发税收抵免（CIR），另一部分来自 NLnet 资助的[软件遗产存储项目](https://nlnet.nl/project/SWH-Retrieval/)。后者有些数据交换格式方面的工作，恰好和 ForgeFriends 重合。这笔资助和前面提到的五万欧元分属不同的项目。

所以，问他有没有给 Gitea 做过贡献，答案很清楚。至于每个补丁究竟由谁付钱，年初的预算说明回答不了。**即便他的雇主愿意付钱让他做这些工作，又能说明 Gitea 有多少钱可以长期雇用维护者呢？**

## 第三部分　一封公开信是怎么变成一个新项目的？

### 名字签完了，怎么上面的内容还在变？

顺着第一位署名者查了一圈，最后还是得回到那张签名表。我们知道谁签了名。可今天打开这个网页，哪些话是他们签名时就已经写在上面的？

一封公开信，通常是先把话写好，再请认同这些话的人签名。这封信有意思的地方在于，签名陆续收齐了，页面上最显眼的几段话却还没写出来。

读这封信，我建议从 [10 月 29 日的存档](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/)看起。[今天的网页](https://gitea-open-letter.coding.social/)一打开就是 Forgejo 的上线公告。

我翻到了[发起方加上分叉结语前的最后一版公开信](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md)。名单上已经有 **47 条署名**。信里请 Gitea 的负责人牵头成立一家由社区拥有的非营利组织，把商标和域名交给它，再给营利公司换个名字。请大家支持分叉的那句话，整封信里都找不到。

[10 月 30 日，发起方另写了一段结语](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)，宣布公开信没能达到目的，只剩下换个名字分叉这一条路。第二天，他们[把这段结语放到了信的上方](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283)。到了 11 月 16 日，才有了[公布 Forgejo 名字的记录](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644)和[Codeberg 同意接纳项目的记录](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648)。12 月 15 日，[上线公告又被放到了结语上方](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f)。即便是[最终版的签名邀请](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)，请大家支持的依然是“这封公开信”。

Forgejo 的[第一份月报](https://forgejo.org/2022-12-26-monthly-update/)把项目宣布的日期写得很清楚，2022 年 12 月 15 日。可[两周年](https://forgejo.org/2024-10-monthly-update/)和[三周年](https://forgejo.org/2025-10-monthly-report/)回顾都把这件事写在了 10 月，链接也都指向公开信。

**在我看来，这种做法很狡猾。**

原信里的三项要求一条都没改，签名也一个都没动。可今天再打开这个页面，先看到的是 Forgejo 的上线公告，再往下是决定分叉的结语，然后才是当年的公开信和那 49 个名字。

如果不是翻了 Git 的提交记录，我怎么知道其中 47 个名字，在决定分叉的那段话出现之前就已经签上去了？

这里很容易偷换一个概念。“这些人签了公开信，要求 Gitea 把域名和商标交给非营利组织”，读着读着，就成了“这些人支持我们另起炉灶，成立 Forgejo”。

前一句有签名为证。后一句呢？

要交代后续进展，为什么不把它写在签名表下面，署上发起人自己的名字？这样谁赞成什么，一眼就看得明白。

**总不能我先把名字签好，你们再慢慢决定往上面写什么。**

### “公司接管”是怎样成为既定事实的？

12 月 15 日，[Forgejo 正式上线](https://forgejo.org/2022-12-15-hello-forgejo/)，域名和商标交由 Codeberg e.V. 保管。公告称公开信“未获答复”。如果发起方像自己在 10 月写的那样，已经知道股东的态度，为什么这里又略去了这件事？读者很容易以为一直没人回应。至于有没有人正式回过这封信，是另一个问题。

再看[公开信的结语](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)。发起方称，Gitea 已经确认公司“完全控制”了项目。点开他们给的链接，看到的正是前面提过的 Gitea 10 月 30 日那篇博文。域名和商标转给公司，当然意味着公司手里多了很大的权力。可原文还说项目所有者会继续投票。把“完全控制”写成对方亲口确认的事实，这篇博文支撑不了。

措辞的变化只用了几个小时。10 月 30 日中欧时间上午 10 点 47 分，[发起方的工作记录](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636)还把公司控制项目并获得风投当作要做预案的假设。到了下午 5 点 02 分，结语已经说控制权得到确认。[当天的日志](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md)写的是股东不同意诉求，这正是前面提到的那次沟通。不同意、无视、接管整个项目，是三件需要分别举证的事。至于风投，那篇博文也没给答案。

再顺着后来的文章往回点，会发现一件有意思的事。[Codeberg 的上线公告](https://blog.codeberg.org/codeberg-launches-forgejo.html)承认 Gitea 发了第二篇博文，但说到“接管”，链接给的是公开信。[Forgejo 第一份月报](https://forgejo.org/2022-12-26-monthly-update/)写着 Gitea Ltd 已经确认接管，点进去，还是公开信发起方写的结语。[一年后](https://forgejo.org/2023-11-monthly-update/)，“接管”已经成了文章第一句的背景常识。[项目对比页](https://forgejo.org/compare-to-gitea/)又往前走了一步，说这导致项目为利润最大化而决策，却没在那段话里举出一项具体决定。几篇文章来回引用，最后还是绕回了对 10 月 30 日那篇博文的解读。

有意思的是，我在 Forgejo 自己的第一份月报里，还读到了另外一段话。

按照他们自己的解释，Codeberg 对 Forgejo 拥有最终控制权。不过，Forgejo 依然可以实行自治。

等一下。

Codeberg 拥有最终控制权，和 Forgejo 可以自治，这两件事原来是可以同时成立的。

那么，Gitea Ltd 持有域名和商标，和 Gitea 的项目负责人继续投票决定项目方向，为什么就不能同时成立呢？

更何况，Gitea 在那篇被反复引用的博文里，亲口确认的是域名和商标已经转给了公司。

**至于公司已经完全控制了整个项目，这句话究竟是谁说的？**

#### 那一年年底，Gitea 还选了负责人吗？

要是公司已经完全接管了项目，原来一年一度的选举后来怎么样了？

[按 Gitea 在 2023 年 2 月 3 日公布的结果](https://blog.gitea.com/quarterly-23q1/)，2022 年底照常选了，得票最高的还是收到公开信的那三个人。techknowlogick 16 票，Lunny 13 票，zeripath 10 票。可翻到[新一届的名单](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491)，前两个人的名字却列在了公司委派的一栏。

答案就在[第一轮计票表](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png)下半截。除了选人，大家还表决了两件事。要不要通过新的治理方案？18 票赞成，1 票反对，5 票弃权。如果方案通过后有人腾出民选席位，能不能按得票顺序递补？20 票赞成，1 票反对，3 票弃权。

原来三个民选席位，改成了六人技术监督委员会，社区选三个，公司派三个。Lunny 和 techknowlogick 转到了公司席位，zeripath 留在社区席位。接下来是拿了 9 票的 6543。最后一席有两个人同得 6 票，[加赛](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png)中 jolheiser 以 12 票对 5 票胜出，另有 1 票弃权。

这回用的是秘密投票。Gitea 说有些人投晚了，监票人把这些票补进了第一轮汇总。我们能核对表里的加总，没法像上一年那样逐张复算。更重要的是，**18 票赞成的是新的治理方案。表里没有一道题问大家是否同意把域名和商标转给公司。**

反过来看，[Forgejo 的对比页](https://forgejo.org/compare-to-gitea/)从公司拿到域名和商标，推到了公司控制项目。公司确实有了三个固定席位。可 [Gitea 写进路线图的表决规则](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531)还规定，需要投票时，社区席位的票权略高。按这条规则，三名社区委员如果一致反对，公司靠自己的三票就赢不了。我没找到双方恰好三对三、又公开了每个人怎么投票的路线图表决记录。这是按规则推算的结果。域名和商标握在谁手里，路线图上的提案谁能投票通过，是两个得分别回答的问题。

<details>
<summary>顺便核对一下，Gitea 说的「第一次同票」是哪一次？</summary>

[Gitea 的 2026 年选举公告](https://blog.gitea.com/toc-election-2026/)说，这一年第一次出现两名候选人同票。可[上面那份季报](https://blog.gitea.com/quarterly-23q1/)明明记着一场同票加赛。两次的区别在于，上一回先选项目负责人，再按新章程递补委员会席位。这一回从一开始选的就是委员会成员。

2026 年也是两个人各得 6 票。这次没加赛，改用脚本抽签。[delvh 贴出的运行记录](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802)里，TheFox 排在 Christopher 前面，抽中了 TheFox。他还特意说明，按用户名排序的规则是抽完以后才定的。

我用相同的种子复算了一遍。按截图里的顺序，抽中 TheFox。要是照[后来写进文档的规则](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198)排，ChristopherHX 在前，抽中的就是 ChristopherHX。[另一张截图](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266)里，ChristopherHX 明确接受了结果。把两份记录放在一起，才看得出为什么今天照着文档做一遍，会选出另一个人。

</details>

### 他们是什么时候开始准备分叉的？

按公开信结语的说法，Gitea 没有接受他们的要求，于是只剩下分叉这一条路。我想知道，他们是从哪一天开始商量这件事的？

在 Forgejo 的[筹备议题](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949)里，有人把讨论过的几套方案按日期列了出来。翻到最早的那份，[硬分叉草案](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download)开头就写着，主要内容是 Loïc Dachary 在 **10 月 29 日**写的。那时 Gitea 的第二篇博客还没发表。第二天早上，[公开信网站的工作日志](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57)还在说，等对方的回应。

提前做个预案很正常。况且，[10 月 31 日的日志](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5)还特地交代，29 日那份硬分叉方案已经搁置。到了 [11 月 3 日](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea)，他们向 Codeberg 提议托管的是一个继续跟进 Gitea 的软分叉。

真正让我停下来的，是[10 月 30 日晚的工作日志](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872)里贴出的[协作文档](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download)。我原本还在猜，ForgeFriends 的开发需求在这次分叉里占了多大分量。文档里有人问得更直接。

> 你希望通过这次分叉达到什么目的？

[当晚 11 点 03 分保存的版本](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095)里，署名 loic 的回答说，他想找一个开发活跃、治理健康的项目，推进联邦互联。此前他在 ForgeFriends 里为自己和少数几个人维护着一个 Gitea 分叉，主要原因之一是他用不了 GitHub。最后一句是这样写的。

> 我一直想把开发工作移到上游去。有了这个 Gitea 分叉，我就能做到了。

往下看，[人力安排](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095)里还写着，loic 每周能拿出两天半，从 ForgeFriends 转到新分叉。再往下翻，草案已经把合并联邦互联功能排在了 12 月 3 日。这是当时的计划，到了那天能不能用，还得另说。

### 分叉以后，ForgeFriends 的开发和资助去了哪里？

先看代码。10 月的 ForgeFriends 月报还在讲每周怎么跟进 Gitea。到了 [11 月 16 日](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/)，他们已经在讨论把底层代码换成 Forgejo。月报给了两个理由。以后参与开发，可以少受 GitHub、Crowdin 和 Discord 等平台的限制。更重要的是，Forgejo 把联邦互联放在优先位置，正合 ForgeFriends 的需要。

[次年 6 月的回顾](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/)把开发工作转向 Forgejo 的时间记在了 2022 年 12 月。

2023 年 6 月 7 日，有人在法国 CHATONS 论坛上问，联邦互联做得怎么样了？[Dachary 本人答道](https://forum.chatons.org/t/federation-de-forges/1869/40)，还用不了。他估计，筹建 Forgejo 分走了大约九个月的精力。可在他看来，这个弯绕得值。按他的估计，要是继续留在 Gitea，恐怕还会有一大堆别的功能排在联邦互联前面。如今终于有了一个把它放在优先位置的项目，他觉得这一来能省下好几年。

我原以为，接下去只要在 Forgejo 里找 ForgeFriends 留下的代码就行了。翻到 [Forgejo 2024 年 5 月的月报](https://forgejo.org/2024-05-monthly-update/)才发现，连 ForgeFriends 的网站都搬到了 Forgejo 提供的服务器上。Forgejo 还给 ForgeFriends 和 F3 分别建了组织，分配了跑自动化任务的机器。6 月 14 日，[第一版 F3 驱动](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92)合进了 Forgejo。

这回我特意看了一眼署名。年初，Dachary 在[调整团队分工时](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78)写过，自己打算把主要精力放在 F3 上，帮忙做 Forgejo 的驱动。到了六月，[驱动合入](https://codeberg.org/forgejo/forgejo/pulls/3590)，[Git 作者栏](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26)里写的却是 Earl Warren。

Dachary 的名字去哪儿了？打开[处理议题的源文件](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go)，第二行就是他的名字。再翻[当时的驱动目录](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver)，43 个 Go 文件都在开头保留了两人的版权声明。这几行字没告诉我两人各写了多少，却提醒我，想知道一段代码从哪儿来，只看 Git 作者栏，很容易漏掉一个名字。

<details>
<summary>ForgeFriends 和 Forgejo 之间的代码是怎么来回流动的？</summary>

那 ForgeFriends 自己的仓库呢？2025 年 1 月，[它已经有了把远端 F3 存档镜像到本地的接口](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4)。3 月 18 日，Forgejo [把 gof3 升到了 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea)。Earl Warren 在 [#7258](https://codeberg.org/forgejo/forgejo/pulls/7258) 里说，这份改动是从 ForgeFriends 挑过来的，唯独没带上镜像接口。他觉得这项功能还不够稳妥。

Warren 引用的原提交现在打不开了。不过，顺着 ForgeFriends 留下来的分支往回看，能看到一个有意思的顺序。先是 Forgejo 刚合进去的那条升级，接着是 [ForgeFriends 自己保留的镜像接口](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac)，紧接着又把 [3.10.6 升到 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd)。也就是说，两个项目可以共用一次升级，又在要不要带上这个功能的问题上各走各的。

[同年 6 月升级命令行工具](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627)时，Warren 又写明，代码是从 ForgeFriends 挑过来的。

</details>

再往后看，同一个署名 limiting-factor，2026 年 1 月还在 [ForgeFriends 里做反向同步](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f)，8 月 18 日又在 [Forgejo 里移除了 gof3 和相关代码](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b)。提交说明给的理由很直接，离实际可用还有距离，可以在另一份 PR 里继续做，没必要急着随版本发布。

这让我想起了 Dachary 当年对 Gitea 的那番评价。连把联邦互联列为优先事项的 Forgejo，也会把一部分代码挡在发布版本之外。**当年在 Gitea，哪些改动是因为技术上还没准备好，哪些又是因为写代码的人不在那个圈子里？**

#### 又一笔五万欧元

翻到[公开信网站 12 月 2 日的工作日志](https://gitea-open-letter.coding.social/updates/)，我又看到了五万欧元。还是 NLnet，还是做联邦互联。可这次，日志让读者去 Forgejo 的功能分支看进度。

等等。那笔钱不是 10 月 1 日就到期了吗？怎么到了 12 月，又说刚刚开始？

我回去重读了 Dachary 的资助总结。答案藏在他后来补的一条回复里。第一轮还没结束，他们就已经申请了第二轮。顺着回复里的链接，我找到了新一轮的项目编号，**2022-08-067**。

[7 月 28 日的申请讨论](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823)还在讲给 Gitea 做联邦互联。Dachary 列出了 Gusted、Dodecahedron、6543 和他自己。Gusted 这个名字，前面核对选票和签名时我们已经见过了。[10 月 24 日的通知](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30)说项目通过了评审，金额还要商议。第二天，Gitea 宣布成立公司，Dachary 也在论坛上[公布了新申请获批的消息](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2)。两天后，公开信开始征集签名。

这里的日期值得放在一起看。11 月 16 日，ForgeFriends 已经公开讨论改用 Forgejo。11 月 30 日，Dachary 代表小组签署的[资助备忘录](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt)，项目名称里写的仍是 Gitea。[12 月 1 日，他在论坛上确认收到了 NLnet 签回的文件](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3)。第二天，公开信网站就把这项工作和 Forgejo 连在了一起。

我又拿着这个编号去查，想知道申请时写着 Gitea 的项目，怎么跟 Forgejo 对上了。[Forgejo 后来公开备忘录时](https://codeberg.org/forgejo/sustainability/pulls/50)，同时给出了原申请讨论和 NLnet 项目页的链接。备忘录写着要在 Gitea 上实现联邦互联，交付记录可以包括 Gitea、相关依赖、第三方工具的合并请求，或新开发的 Go 软件包。Dachary 是小组签字人，负责把项目变化告知 NLnet。

资助方自己的网页也变了。[2023 年 9 月的存档](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/)写的还是 Gitea。[2024 年 2 月的存档](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/)已经写成了 Forgejo。现在打开[原来的项目地址](https://nlnet.nl/project/Federated-Gitea/)，会跳到 [Forgejo 项目页](https://nlnet.nl/project/Federated-Forgejo/)。我没找到单独的书面变更批复，没法确定双方何时谈妥了哪些调整。光凭这两个项目名称，不能说谁擅自挪了钱。

#### 还有 47,500 欧元呢？

[NLnet 的付款规则](https://nlnet.nl/entrust/faq/)说，先预留额度，完成约定的阶段性工作后再申请付款。[Forgejo 的结项记录](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md)写得很清楚，内容管理工具的一部分工作获付 2,500 欧元。**剩下的 47,500 欧元，占 95%，没有人申领。** 这笔钱没有先打给 Forgejo 再退回去。[结项说明](https://codeberg.org/forgejo/sustainability/pulls/68)说，NLnet 可以把它用于其他项目。我没查到这笔余额后来具体分给了哪些项目。

那领了 2,500 欧元的是谁？结项摘要没写名字，却列出了[让用户屏蔽其他账号的 PR](https://codeberg.org/forgejo/forgejo/pulls/540)。顺着这条线索，又碰到了签名表第八位的 Gusted。2024 年 1 月，[他自己写道](https://codeberg.org/forgejo/sustainability/pulls/34)，大部分工作都是义务做的，屏蔽功能这部分拿到了 NLnet 的报酬。他在[同一次提交](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1)里把金额也写上了，2,500 欧元。

所以，这笔资助有 47,500 欧元没领，就能说明 Forgejo 钱多得用不完吗？

我看不能。没申领多少钱，告诉不了我们一个项目付不付得起明年的工资。**那为什么换成 Gitea，第一轮没用上的五万欧元就成了维护者不缺钱的证据？**

<details>
<summary>为什么还有一笔五万欧元的申请？</summary>

[另一个申请议题](https://codeberg.org/forgejo/sustainability/issues/1)把两项工作分得很清楚。联邦互联那笔已经通过评审，他们又在筹备一项支持 Forgejo 开发的申请。12 月 1 日是截止日，修改后的申请已于 [11 月 25 日重新提交](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807)，编号是 2022-12-035。[这项申请的项目页](https://nlnet.nl/project/Forgejo/)另列。Dachary 年初提到的雇主经费、两轮联邦互联资助，以及这笔申请，都不能加在一起当成他的个人收入。

</details>

### 那篇谈五万欧元的博客，也在行动计划里

翻回 10 月 30 日晚的[分叉行动草案](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093)，我才发现，前面读过的那篇博客，连提纲都在里面。

草案把第一项任务排在了 10 月 31 日。当天要发一篇文章，讲 Gitea 过去、现在和将来能不能维持运转。下面列了几条要点，其中一条说，筹到了五万多欧元发工资，却因为没人有空而白白浪费了。连结论也写好了，Gitea 有钱支付全职工资，缺的是愿意接手的人。

第二天，Dachary 发表了[《The Gitea Ltd sustainability smokescreen》](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/)。[当天的工作日志](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md)也把这篇博客列了进去。还记得文章开头那笔没用上的五万欧元吗？现在我们知道，在这篇博客发表的前一天，这笔钱就已经被写进了分叉行动草案，用来论证 Gitea 不缺钱。

再看那几条提交。Dachary 写了[公开信的初稿](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)，也写了那段说“只剩下分叉这一条路”的[结语](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c)。12 月 2 日，[告诉大家去 Forgejo 的功能分支跟进这笔五万欧元资助的](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf)是他。12 月 15 日，[把 Forgejo 上线的消息放到公开信上方的](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f)，还是他。

[NLnet 的资助规则](https://nlnet.nl/entrust/faq/)允许商业公司参与。我没找到 NLnet 因为 Gitea 成立公司就打算撤回资助的记录。至于 Dachary 想借分叉解决什么问题，他在那份文档里已经说得很清楚了。

再回头读那封公开信，我想问的是，**当发起人以 Gitea 社区的名义提出要求时，他们说的社区利益，究竟是谁的利益？**

## 第四部分　Forgejo 成立之后

### 给 Gitea 写代码就得交出版权吗？

把时间拨回到 2023 年 10 月。两个项目之间又起了一场争论。这一次，争的是源文件开头的一行字。

Forgejo 团队把一份修复安全问题的补丁提交给了 Gitea。补丁中有三个文件的开头写了两行版权声明，一行署名 Gitea 的作者，另一行署名 Forgejo 的作者。Gitea 维护者 techknowlogick 要求去掉第二行。

争议就出在他解释原因时用的一个词。在 [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833) 里，他明确说自己要求的是 “copyright assignment”，也就是“版权转让”。如果我是提交补丁的人，看到这里也会追问一句，给项目修个漏洞，怎么还得把这段代码的版权交出去？这条规定写在哪儿？

[10 月 5 日，techknowlogick 在 Codeberg 上回应了这个问题](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428)。他说自己可能用错了词。他想解释的是，Gitea 要求新文件使用统一的版权声明。如果每个改过文件的人都加一行署名，有些文件光是开头的注释就能写上千行。

10 月 9 日，[提交补丁的人确认](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102)，他虽然反对这项要求，还是征得原作者 Gusted 的同意，删掉了 Forgejo 那一行。[这次提交](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729)对三个文件做了同样的改动。下面只有带减号的那一行被删掉了。

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

从这份改动里，可以看出文件上还写着谁的名字。可要弄清楚作者有没有把版权转给别人，就得接着问，作者提交代码时到底同意了什么？

[当时的贡献指南](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright)要求新文件写上 Gitea 的版权声明。[开发者来源证明（DCO）](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO)要求提交者确认自己有权按相应的许可证提交代码。两份文件里都找不到要求作者把版权转给 Gitea 的条款。

可就在维护者解释了自己用词不当、澄清了原意的 18 天后，Forgejo 在[月报](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment)里郑重其事地宣布，现在给 Gitea 贡献代码需要转让版权。

月报详细解释了为什么提交者删掉了 Forgejo 的版权声明，却只字未提维护者此前的澄清。

更有意思的是，月报给「需要转让版权」这几个字附上的链接，点进去，恰好就能读到[维护者本人的澄清](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428)。

**维护者最初那句话，足以让人追问 Gitea 是不是改了政策。Forgejo 的月报却把这个疑问直接写成了结论。** [项目对比页](https://forgejo.org/compare-to-gitea/)也沿用了这个说法。既然说这是 Gitea 的政策，那就该指出[贡献条款](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco)里的哪一句要求作者交出版权。

### 优先通知，怎么就成了只有客户才能提前收到通知？

在 Forgejo 的[项目对比页](https://forgejo.org/compare-to-gitea/)上，我又读到了一句话。

> Advance notice of security releases is for **customers only**.

安全更新的提前通知仅限付费客户。

好在他们又给这句话附上了出处。我打开了 [2023 年 11 月 24 日存档的 Gitea 价格页](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/)，找到了对应的服务项目。

> Priority security bug fix notifications

安全修复优先通知。

**Priority，优先。Customers only，仅限客户。**

这两个说法的区别，应该不需要我来解释。

Gitea 的[安全公告](https://github.com/go-gitea/gitea/security/advisories)可以在 GitHub 上公开查阅，普通用户也可以自行[订阅版本发布通知](https://github.blog/changelog/2020-11-19-custom-notification-controls/)。就在这份价格页被存档的三天后，Gitea [发布了 1.21.1 和 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/)，公开列出了安全修复内容。

顺便还感谢了一下 Forgejo 团队。

发布当天收到通知，当然和提前收到预告是两回事。至于付费客户究竟能提前多久收到通知，其他人是否完全没有提前获知的渠道，我在 Forgejo 引用的这份价格页上都没找到答案。

### 点赞以后，提案改了，还要再问一遍吗？

前面说到公开信，签名一直留在原处，上面的文字却越写越多。到了决定要不要硬分叉的时候，Forgejo 的讨论里还真有人把这个问题提了出来。这个人就是[提案](https://codeberg.org/forgejo/governance/issues/58)的发起人 Earl Warren。

2024 年 1 月 14 日，Warren 请赞成硬分叉的人在提案下点个赞，有顾虑的就留言。[一位给 Shields.io 做项目徽章的开发者](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731)担心，眼下同一套代码能从两边取数据，以后会不会得维护两套？1 月 21 日，Warren [补上了尽量保持 API 兼容的承诺](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970)，又特意问了提意见的人。对方[回答说，这样写就放心了](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927)。

那先前点过赞的人呢？[Warren 给另外两位开发者的留言](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972)说，眼下需要兑现这项承诺的只有他们三个，对其他人来说，改了总比没改好，所以他觉得没必要再请先前赞成的人看一遍。他也请两人有不同意见就说出来。

Forgejo 的[决策指南](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92)建议，提案改过，再问大家能不能接受。指南[开头](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12)也说了，这套办法并不强制。好在提案末尾记下了每次加了什么，还能跟[点赞时间](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50)对一对。

我查到的 41 条赞里，10 条早于 1 月 21 日的兼容性承诺。到 [1 月 26 日又加上跟踪 Gitea 提交的安排](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558)时，已经有了 14 条，算上了前面那 10 条。先点过赞的人后来可能读过新版，也可能完全赞成。**可要问有多少人看过最后那一版，点头说行，数一遍下面的赞就答不出来了。**

还有一处变动，就连重新读一遍正文也看不出来。

[1 月 18 日存档](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58)把准备和正式执行分开写。1 月 14 日起，开发者就可以练习新流程。提案说，最早要到 2 月 14 日才会把协议正式记录下来。至于把所有功能分支最后一次合到一起，要等下一个大版本发布，或者等到 3 月 1 日，哪个先到算哪个。翻到 [2 月 9 日的存档](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58)，正文还是这么写的。

可就在同一页往下翻，[2 月 6 日的留言](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115)里，Warren 说他在开发聊天室问过，没人反对。他认为可以定案了，执行工作立即就能开始，具体哪天动手由干活的人决定。四天后，[合并所有功能分支的 #2319](https://codeberg.org/forgejo/forgejo/pulls/2319) 就进了主分支。原定的两个时间点，一个是 3 月 1 日，另一个后来落在了 [4 月 23 日](https://forgejo.org/2024-04-release-v7-0/)。

**假如你在 2 月 9 日读完提案，打算下周再来谈谈这件事，第二天代码就已经合进去了。**

### Gitea 从 Forgejo 收下的，只有最琐碎的修复吗？

再看这份提案里解释[为什么现在适合硬分叉](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58)的那一段。Warren 说，反正双方也没什么合作可损失。从 Forgejo 送到 Gitea 的改动，只有最琐碎的错误修复能被接受。至于新功能，要么搁置，要么重写，要么拒绝。

他给的依据是[自己在 Gitea 提交的 PR 列表](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren)。我照着这个链接翻，翻到了一条他自己写的功能。

2023 年 9 月 10 日，Warren 在 Forgejo 开了 [#1403](https://codeberg.org/forgejo/forgejo/issues/1403)。他举了个例子，想查一个代表自动化任务发言的系统账号，接口却一口气返回了 83 个用户。他想让外部应用也能直接查到这个账号。[当天的记录](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50)显示，他给这条需求打的标签是 `enhancement/feature`，也就是增强或新功能。四天后，Forgejo 用 [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405) 解决了这个问题。

11 月 13 日，Gitea 合并了 Warren 提交的 [#28013](https://github.com/go-gitea/gitea/pull/28013)。他在说明里写明了从 [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) 挑过来的提交编号。我把[两边的补丁](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff)下载下来比了一遍。除了文件头里 Git 对象编号的缩写长短不同，两个文件改了哪些地方、加了哪些代码，连同测试在内，一模一样。12 月 12 日，[Gitea 1.21.2 发布说明](https://github.com/go-gitea/gitea/releases/tag/v1.21.2)也把它列在了「功能增强」下面。

这项改动当然也可以说是修了个毛病。可两边都把它列作增强，Gitea 收下了原样的补丁，还发了版。到了次年 2 月 3 日，Warren 在[专门回顾双方合作的讨论](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631)里，又说了一遍只有最琐碎的修复能被接受。

这里要分清谁主动去挑了代码。这次是 Warren 自己把补丁送过去的，不能拿它证明 Gitea 维护者会主动去 Forgejo 挑代码。可提案还说，送过去的功能只有三种下场。**他自己送去的这一项，搁置、重写、拒绝，算哪一种？**

### 原本打算一起写的补丁，怎么成了两份？

读到这里，可能有人要问，难道就没有人真的因为给 Forgejo 干活，碰过 Gitea 维护者的钉子？还真有一段当事双方都留下了记录的交涉。

在同一场讨论里，[algernon 讲了自己的遭遇](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744)。他说，自己花了不少时间研究一个数据库问题，最后因为跟 Codeberg 有合约，Gitea 另写了一份，连他的名字都没提。

问题说起来很简单。Git 里，两个分支的名字哪怕只差一个字母的大小写，也可以是两个分支。有些数据库却会把它们当成同一个。2023 年 12 月 29 日，Gitea 维护者 wxiaoguang [主动问能不能一起改同一份代码](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271)。algernon [答应了](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976)，还在 [#28651 里告诉他](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509)，邀请已经发出，尽管动手。

当天晚些时候，事情在另一个网站上起了变化。翻开 [Forgejo 那边的网页存档](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048)，algernon 的回复里还引着一段话。对方抱怨自己的留言接连被删，如果这条再被删，就当对方拒绝合作。algernon 劝他回 GitHub 一起把 Gitea 的问题解决，Forgejo 那头由自己来管。

第二天，wxiaoguang [在 GitHub 上说留言又被删了](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756)，他不碰这份补丁了。后来他[把话说得更直白](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431)，自己想跟 Forgejo 保持距离，同时强调这是他个人的决定，代表不了 Gitea 社区。谁删了哪几条留言，存档里的引文交代不了。但要说双方分开写代码只因为技术上谈不拢，也解释不了他自己这番话。

1 月 10 日，algernon 自己关了 [#28651](https://github.com/go-gitea/gitea/pull/28651)。四个多小时后，Lunny 合并了 wxiaoguang 的 [#28662](https://github.com/go-gitea/gitea/pull/28662)。合并提交没列 algernon 为共同作者，两份方案也确有区别。比如 algernon 在原提案里明说没处理微软的 SQL Server，后一个方案把它也考虑了进去。

那 Forgejo 后来用了哪一份？1 月 21 日，[algernon 看过 Gitea 的实现后](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079)，认为它基本解决了问题，对测试覆盖还有保留。到了硬分叉当天，把 [Forgejo 的数据库检查代码](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go)和 [Gitea 合进去的那个文件](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go)一比，内容完全相同。

**两个人本来愿意合写一份代码。后来各写各的，到头来，两个项目用的还是同一份。**

### 另一条回答去哪儿了？

说到删帖，硬分叉提案里也有一段对话，得开两个网页才能读明白。

2024 年 2 月 3 日，[CactiChameleon9 问 Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575)，说 Gitea 只收最琐碎的修复，会不会有点夸张？自己看过一些没合并的 PR，多数关得还算有道理。[Warren 举了两个例子](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670)，又把大家引到另一个专门讨论双方合作的帖子里。

提问者跟了过去。在[那边的回复](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741)里，他承认自己没逐条查完，又贴了一条指回原提案的链接，说这条回答和自己看到的情况相符。后来他补了一句，那条回答已被处理。点回去，[原提案的存档](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756)里能找到删帖通知，找不到他指的那条回答了。

这时，另一位参与者 [KN4CK3R 把问题说得很直白](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027)。同一个人提问，Warren 回答了 A，另一个人回答了 B，随后 B 被删掉了。[Cyborus 回应](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029)，删帖的原因是发言人已经被禁言，与那条回复写了什么无关。第二天，[Codeberg 也出面说明](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549)，他们又处理了绕过项目封禁、反复发布相同内容的留言，副本交给了 Forgejo 的管理团队。

[Warren 在另一帖里说](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771)，一位在 2023 年底遭封禁的 Gitea 维护者在两处发言，这件事本身就说明合作出了问题。可如果想知道，**当初提出质疑的人究竟认同了什么**，两个网页来回翻，能读到他认同那条回答，也能读到为什么删帖，唯独读不到回答本身。

### Forgejo 说的“独立开发”，独立到哪一步？

在 [2024 年 2 月宣布硬分叉](https://forgejo.org/2024-02-forking-forward/)以前，Forgejo [每周跟进 Gitea 的开发分支](https://gitea-open-letter.coding.social/updates/)。硬分叉之后，变的是跟进方式。以前把自己的改动放到新版 Gitea 上，现在由 Forgejo 自己挑选要带过来的改动。谁来挑，和谁写了被挑中的代码，显然是两个问题。

[2024 年 12 月 2 日的官网对比页](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/)上，Forgejo 用的是这句话。

> As of early 2024, Forgejo is developed independently of Gitea, as a "hard-fork".

照这句话理解，Forgejo 从 2024 年初起就独立于 Gitea 开发了。可同一页往下翻，有人问补丁该往哪个项目交。回答里又说，Forgejo 的贡献者会定期去 Gitea 挑选提交。

“定期”是多久一次？[当年 3 月的月报](https://forgejo.org/2024-03-monthly-update/)写得很具体。**每周一次，两个人负责，还专门写了工具把一部分工作自动化。**

我原以为，下面这句是后来补的。翻到[网站的改动记录](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea)才发现，两句话是一起写的。2 月 8 日是作者写下这份改动的日期，网站主分支在 [2 月 15 日合入](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e)。[当时的页面](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73)第 57 行写着独立开发，第 73 行就说会定期从 Gitea 挑选提交。

十个月后，有人在 [12 月 11 日的讨论](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270)里把这句话摘出来，建议把话说全，明说 Forgejo 是独立项目，也会有选择地合入 Gitea 的改动。[当天得到的答复](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350)是，只要能自己决定代码怎么改，不用征得别人的许可，就是独立开发。

可要是想说“技术决策由我们自己做”，为什么官网写的却是“独立于 Gitea 开发”？想知道 Forgejo 还在定期从 Gitea 挑选补丁，读者倒得去翻一条教人往哪儿交补丁的问答。

两天后，Forgejo [删掉了“独立开发”这句话](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd)。[改稿说明](https://codeberg.org/forgejo/website/pulls/514)明确写着，这次修改源于[那场讨论](https://codeberg.org/forgejo/discussions/issues/251)，也解释了用同一个词谈技术决策和代码依赖，容易让人混淆。[12 月 14 日的页面](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/)改成了“两个项目的代码库开始分化”。

**说 Forgejo 从没公开过代码来源，显然说不通。可既然两句话从第一天起就写在同一页上，为什么不把它们放在一起，直接告诉读者，Forgejo 自己决定每周从 Gitea 挑哪些改动？**

<details>
<summary>为什么把硬分叉的时间定在 2024 年 2 月？</summary>

至于硬分叉的时间，[两周年回顾](https://forgejo.org/2024-10-monthly-update/)写的是 2023 年 3 月，[三周年回顾](https://forgejo.org/2025-10-monthly-report/)写的是 2024 年 3 月。我采用的是 **2024 年 2 月**，因为[当月的记录](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork)已经说切换完成，[第 7 版发布说明](https://forgejo.org/2024-04-release-v7-0/)也把时间定在了 2 月。

</details>

### 函数一字没改，作者怎么变了？

既然每周都要挑补丁，我就挑了一个最容易核对的例子。

2024 年 3 月，wxiaoguang 给 Gitea 的 Webhook 补测试，顺手写了一个小函数。它叫 `IfZero`，遇到零值就返回预先给定的默认值。连注释算上，一共八行。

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

这是 [Gitea 的原始提交](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c)。再打开 [Forgejo 同年 9 月的提交](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8)，你会看到上面这八行，连注释里的标点都一模一样。Gitea 那条提交还改了测试，Forgejo 只取了这个函数。

再看两边的 Git 记录。

| | Gitea | Forgejo |
|---|---|---|
| 作者（Author） | wxiaoguang | Earl Warren |
| 提交者（Committer） | GitHub | Earl Warren |

Forgejo 的提交说明里留着一串编号 `43de021…`，指向 wxiaoguang 的原始提交。顺着它能查到代码的来路。可如果像本文开头那样，按作者和共同作者统计贡献，**这八行代码到了 Forgejo，Earl Warren 记一笔，写出它的 wxiaoguang 一笔也没有。**

这还不是这个函数第一次到 Forgejo。早在 3 月，[第一次移植的提交说明](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c)就明明白白写着原作者是 wxiaoguang。那次改动[很快被撤回](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe)。9 月再把函数加回来时，原作者的名字换成了上游提交编号。后来[函数又被删除了](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53)。

#### 移植代码，作者也得跟着换吗？

Git 把“谁写了这段代码”和“谁把它提交到这个仓库”分成了两栏。一个人写，另一个人移植，两个名字都能留下。

Forgejo 自己就这么做过。看[另一条从 Gitea 移植的修改](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d)，作者 Eric Hawicz，提交者 Michael Jerger，连[原提交](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915)里的共同作者 wxiaoguang 也保留了。

那数字签名呢？[Forgejo 在 2024 年 12 月的月报](https://forgejo.org/2024-12-monthly-update/)里解释过，移植者可以用自己的密钥签署新提交。数字签名能验证的是这一次提交。原提交的签名不能直接拿来验证另一条提交。可是谁签署了新提交，和谁写了这个函数，Git 可以分别记录。**这能解释数字签名为什么变了，却解释不了作者为什么也换了。**

<details>
<summary>另外两次移植，还有一个指错地方的提交编号</summary>

另外两条移植需要分开看。[保留用户名列表](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a)移到 [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc) 时，移植者舍弃了一个测试文件的改动，因为两个项目对用户名里的点号有不同规定。[头像处理的改动](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f)到了 [Forgejo](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15)，只取了其中一部分，又从另一个 PR 补了一项测试。两次都保留了来源编号，也都从 wxiaoguang 署名变成了 Earl Warren 署名。这里确实有移植者自己的工作，不能说两份补丁原封不动。

有时连哈希也会指错地方。[Forgejo 的一项子模块修复](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b)链接了正确的 [Gitea 合并提交](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa)，又说只取了第一条补丁 [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e)。点开一看，讲的却是怎么用令牌登录。它恰好是合并提交的父提交。再去翻[原来的五条补丁](https://github.com/go-gitea/gitea/pull/32571.patch)，第一条其实是 [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2)。子模块修复在这里。

</details>

还记得 F3 驱动里那两行版权声明吗？只看 Git 作者栏，我会漏掉 Dachary。可打开源文件，我就能读到他的名字。

回到那八行代码。移植者挑出了有用的函数，值得署名。**写出这个函数的人，怎么反倒得让读者拿着一串编号，去另一个仓库里找？**

#### 五百多条提交，算在了谁头上？

还记得前面那笔只领了 2,500 欧元的联邦互联资助吗？[结项表](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md)里还列了一项已经做出来的功能。你在一个站点给仓库点了星，另一个站点也能收到。顺着链接，我找到了 Michael Jerger 发起的 [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680)。

几个月前，Jerger 在讨论怎么拆分这份 PR 时，专门[问过一句](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866)，怎样才能保留原来的作者信息？

到了 2024 年 6 月 6 日，Earl Warren [批准了这份 PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50)，随后把它合进了开发分支。五百多条提交一下子进了主线。按他[当天的解释](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638)，他选错了合并方式，这么多记录挤在一起，历史很难读。于是他临时关闭分支保护，把主线退回合并前的位置，再把所有改动压成一条提交推上去，最后恢复保护。

这套保护是 Warren 自己在[四个月前宣布启用的](https://codeberg.org/forgejo/discussions/issues/119)。他也[另开了一个议题](https://codeberg.org/forgejo/discussions/issues/173)，把这次回退的经过告诉大家。我对比过获批版本和最终版本，两个 Git 文件树的哈希完全相同。代码没变。[议题关闭时](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020)，也没有贡献者报告受到影响。

那 Jerger 当初关心的署名呢？

打开[最后留下的那条提交](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557)，作者和提交者都是 Earl Warren。把提交说明展开，里面还留着 527 条历史记录。扣掉 21 条合并记录，剩下 506 条，分别署了五个名字。光是 Michael Jerger 就有 253 条。Warren 的名字在两条合并记录上。

如果沿用本文开头的算法，每条提交给作者和共同作者各记一次，这项改动会给 Warren 记上一笔，另外五个人一笔也没有。原因很简单。那五个名字都能在正文里读到，却没有一个写进 `Co-authored-by`。后来 Forgejo 给自己的[贡献者统计加上共同作者支持](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204)，读的也正是这个字段。

这里有个容易忽略的区别。Warren 这次是在命令行里手动重做合并。当时 Forgejo 的[网页合并功能](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835)已经能帮人填写共同作者，但[默认只检查 50 条提交](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235)，这么长的历史仍得人工核对。

一年后，我在 [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36)、[#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) 和 [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070) 又见到了这两个人。这回，三条提交的作者都是 Jerger，提交者都是 Warren。对照说明里明确标为已移植的八条 Gitea 提交，原作者的名字全能在共同作者栏里找到。

我能理解为什么要把五百多条提交压成一条。**可既然提交说明里放得下 527 条历史记录，怎么就没给那五个名字各留一行共同作者署名呢？**

### 消失的许可声明

Git 记录能告诉我们谁写了代码。可下载源码包的人未必会去翻 Git 历史。他们拿到的文件里，还能看到哪些版权和许可声明？

这次换证有个前因。Forgejo 在 [2023 年 6 月的公告](https://forgejo.org/2023-06-copyleft/)里说，项目整体可以换许可证，各个文件仍保留各自的许可。到了 10 月，[通过的协议](https://codeberg.org/forgejo/governance/pulls/24)选定了 GPLv3 或更高版本，等有需要的贡献合进来再换。

后来就有人等着换证。2024 年 7 月 26 日，Warren 提交了[一项清理容器镜像的改动](https://codeberg.org/forgejo/forgejo/pulls/4698)。他[告诉评审者](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755)，这份改动在等项目换许可证，实在等不到就改回 MIT。8 月 22 日，[更换许可证的 PR](https://codeberg.org/forgejo/forgejo/pulls/4737) 先合并，一分多钟后，这项改动也合了进去。

2024 年 8 月，[Forgejo 宣布改用 GPLv3 或更高版本](https://forgejo.org/2024-08-gpl/)。它自己在[第 9 版发布说明](https://forgejo.org/2024-10-release-v9-0/)里写得很清楚，大部分代码仍然采用 MIT 许可。那么，下载第 9 版的人实际拿到了什么？

[Gitea 的 MIT 许可证](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE)允许修改和再许可，也明确要求软件副本或实质性部分**必须随附版权声明和许可声明**。这是使用这份许可证的条件。

[旧的根目录文件](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE)在 MIT 条款上方直接列出了 Forgejo、Gitea 和 Gogs 三方作者。[94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) 把这个文件换成了 GPL。[Forgejo 9.0.0 的源码包](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz)里仍有 **1,119 个 Go 文件**带有 Gitea 版权头，并且与 [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz) 同路径文件逐字节相同。其中 1,115 个明确写着 MIT。

MIT 许可证没有规定这些声明必须放在根目录的 `LICENSE` 里。Forgejo 完全可以在采用 GPL 的同时，把原来的版权声明和 MIT 许可声明完整保存在另一个文件里，写清楚它们适用于哪些代码。

我又下载了 Forgejo 正式发布的[第 8 版](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz)和[第 9 版](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz)源码包。这两份附件里有个从仓库标签打包时看不到的文件，叫 `public/assets/licenses.txt`。[页面底部的「许可证」链接](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28)就指向这里。会不会原来的声明挪到这里来了？

在第 9 版的这份清单里，搜「The Gitea Authors」能搜到三次。顺着各自的标题往上看，分别是 actions-proto-go、Gitea SDK 和 nektos/act 里的一个包。第 8 版还多一条，列在 [Gitea 的 LFS 模块](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26)下面。

为什么少了一条？换证的同一次提交给[生成清单的命令](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597)加了 `--ignore code.gitea.io/gitea`，又[单独把 Forgejo 的 GPL 全文放在最前面](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93)。[Warren 解释过](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780)，两个项目用着同一个 Go 包名，许可证却不同，生成工具碰到了麻烦。[LFS 自己的许可文件](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE)里照样写着 Gitea 和 LFS 贡献者的名字，两个版本连一个字节都没变。少的是清单里的那一项。

<details>
<summary>从第 8 版查到 17.0.3，我在哪些源码包里找过原声明？</summary>

再拿 Gitea 根目录那份声明去比，忽略空格、标点和大小写，第 8 版只有根目录的 `LICENSE` 匹配。第 9 版，无论是按标签打的包，还是带着这份清单的正式源码附件，都找不到完整的一份。

后来补上了吗？我又查了 2026 年 12 月 10 日发布的 [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) 和 [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz)。两份正式源码包里仍然没有完整的原声明。两份页面清单里都只剩两处「The Gitea Authors」，一处列在 actions-proto 下面，一处列在 SDK 下面。

</details>

**那 Gitea 本身的 MIT 许可声明到底在哪儿？**

还有个更小的例子。[Gitea 新增的一个测试](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5)被 Forgejo [放进了已有文件](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc)，原文件里的 Gitea 版权行没跟过来。这一次，Git 里的原作者署名倒是保留了。

**Forgejo 有权为自己的项目采用 GPL，但只要它继续分发 Gitea 代码的副本或实质性部分，就仍有义务随附原来的版权声明和 MIT 许可声明。**

许可标识的问题就很明确了。[Forgejo 后来的一个版本](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4)里，62 个 Go 文件使用了 [SPDX 清单](https://spdx.org/licenses/)中不存在的标识。60 处写成 [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go)，一处写成 [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go)，还有[一处多了个句点](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go)。第三版或更高版本的标准写法是 [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html)。

### 许可证清单是怎么漏掉一个库的？

2025 年 12 月，Forgejo 开发者 Gusted [提出了一个很实际的问题](https://codeberg.org/forgejo/discussions/issues/431)。项目里有 Gogs、Gitea 和 Forgejo 各自写的代码，有些文件后来又经几方修改。想知道一段代码归谁、用什么许可，难道还得让每个读者自己去翻 Git 记录？

半年后，他在查另一个库的许可证时，发现连自动生成的清单也会漏项。

拿 [Forgejo 15.0.3 的依赖表](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod)和[同一版的许可清单](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json)做个对照。搜一下 exif-terminator，这个用来清除头像照片附加信息的库，前一份里有，后一份里没有。往前翻，13.0.0 到 13.0.5、14.0.0 到 14.0.5、15.0.0 到 15.0.3，**16 个版本，次次如此。**

<details>
<summary>16 个版本的清单都漏了这个库，构建工具为什么标了禁用却没报出来？</summary>

[当时的构建命令](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627)把工具的错误输出丢掉了，命令失败也会继续往下走。这个写法[换 GPL 之前就有](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597)。2026 年 6 月 16 日，[Gusted 把错误输出打开](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932)，发现工具能认出这个库，还把它列在了禁用项里。第二天，Forgejo [合并了移除这项功能的修改](https://codeberg.org/forgejo/forgejo/pulls/13105)。到了 [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod)，依赖表里也没有它了。

我还拆开了 [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz)、[14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) 和 [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz) 的正式源码包。三个包都带着这个库自己的 AGPL 许可文件，页面上的清单却都搜不到库名。

</details>

工具标了禁用，法律上就一定不能一起用吗？[GPLv3 第 13 条](https://spdx.org/licenses/GPL-3.0-only.html)明确允许与 AGPLv3 作品组合，同时规定组合后的作品要遵守相应的网络交互要求。这里能确认的是，**用户翻开许可证清单看不到这个库，开发者也没能从构建结果里及时看到工具的警告。**

## 第五部分　同一把尺子

2022 年写公开信的人不满的是，等事情办完了，大家才知道 Gitea 这个名字去了哪里。这一点我能理解。我希望他们对待代码上那些名字的时候也一样认真。下载 Forgejo 的人，应该能打开一个文件，就看清楚自己拿到了谁的工作，又要遵守哪些条款。

当年，公开信的发起人要求 Gitea 尊重社区、公开交代重要决定。我也想请他们说清楚，谁同意让他们代表社区发言？后来加到署名上方的那些话，又有多少人签过？

从一封公开信到一份源码包，我在意的其实是同一件事。签名的人应该知道自己的名字会被放在哪些话下面。写代码的人，也应该能在自己的工作旁边找到自己的名字。

**既然当年可以这样要求 Gitea，今天为什么不能这样要求 Forgejo？**

---

**附注**

本文的调查、分析、撰写及翻译过程中大量使用了 GPT 等人工智能工具。文中相当一部分线索、证据及由此产生的质疑，均由人工智能在调查过程中主动发现并进一步挖掘。

如果 Forgejo 的贡献者打算根据本文指出的问题修改代码、文档、公告或项目对比页，请务必先阅读你们自己的 [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md)。

尤其是第一条。

> This includes content that you authored but was motivated by a suggestion of AI.

即使是你亲手写的，只要灵感来自 AI 的建议，也需要披露。

**别忘了。**
