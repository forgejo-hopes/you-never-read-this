In October 2022, Gitea announced it had formed a company. A few days later, an open letter began collecting signatures in the name of the Gitea community. Two months later, Forgejo launched. That’s probably the story most people know. In the announcements and blog posts that followed over the next few years, Forgejo described its origins as the community’s response to the commercialization of Gitea and what it called a corporate takeover of the project. It emphasized community governance, transparency, software freedom and a development path independent of Gitea.

I wanted to know how well those claims held up. So I went back through the open letter, the election records, the list of signers, announcements from both projects and their Git histories. What I found was a very different story from the one most people know. Let’s start at the beginning.

## Part I — How it started

### Why did Gitea set up a company?

By its sixth year, Gitea had tried bounties, donations and grants. Where else could it find steady income for the people maintaining the software?

[Gitea’s October 25, 2022 announcement](https://blog.gitea.com/open-source-sustainment/) gave a practical example. Some businesses were willing to pay for support but had internal rules against contracting with individuals. A company could sign those contracts and pay maintainers to do the work. Gitea said it had already offered several maintainers part-time jobs and hoped to make them full-time.

The same post said Lunny Xiao had already transferred the Gitea domains and trademarks to the new company. Two questions emerged over the next few days. Did Gitea need a company to pay its developers? And even if it did, why should the company get the Gitea name?

### Does leaving €50,000 on the table mean Gitea had plenty of money?

On October 31, 2022, Loïc Dachary offered a very different explanation on [his personal blog](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). He said he’d been paid for his work on Gitea from the start. As he saw it, the project had no trouble paying developers. The core maintainers had so much money, he argued, that they could afford to walk away from €50,000. He accused the shareholders of using sustainability as cover for a drive to maximize profits.

Remember the name Loïc Dachary. We’ll come back to him when we get to the signatures. First, let’s follow the €50,000.

I clicked on the €50,000 figure in Dachary’s blog post. It took me to [his October 3, 2022 grant report](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981). The report gives no amount. It does explain why the work stalled.

So where did the figure come from? I followed the report’s links back to the application. In August 2021, [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) spelled out a plan to request €50,000 from NLnet for federation. Say you have an account on one site and spot a bug in a project hosted on another. The idea is to let you report the bug and join the discussion using your existing account, without signing up all over again. The [draft work plan](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) used the same budget. [NLnet’s project page](https://nlnet.nl/project/Gitea/) confirms the grant but gives no figures for the amount awarded or paid out.

The intended recipients weren’t sure they could spare the time. Offers to help add other developers to the grant went unanswered until it expired. Here’s the odd part. Developers actually [got some of the groundwork merged](https://github.com/go-gitea/gitea/pull/19133) as volunteers while the specific tasks covered by the grant went untouched. This grant expired on October 1, 2022.

I’d like to know why nobody answered those offers of help. But suppose the paperwork had gone through and every last task had been completed. **Who would pay someone the following year to fix bugs, review patches and answer support requests?**

Gitea hoped support contracts would help cover that work. Whether that would work out was a fair question. Dachary’s own report documents problems finding people with time to spare and getting a response. It gives no indication that anyone passed up the grant because they already had enough money. It tells us even less about whether the shareholders were hiding a profit motive.

### An open letter to Gitea’s owners

Back to October 27. The letter took up the other question raised by the company announcement. What would happen to Gitea’s domains and trademark?

The [October 2022 open letter](https://gitea-open-letter.coding.social/) opens with “Dear Gitea Owners.” It’s addressed to [Lunny Xiao, Matti Ranta and Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). In Gitea, “owner” was a project role that came up for election every year. Those three had been elected to serve in 2022.

The first sentence begins “In the name of the Gitea Community who elected you last year” and goes on to welcome the creation of a for-profit company.

The second half is easy to miss if you’ve heard the story told as a fight over commercializing Gitea. The people who wrote the letter were quite happy for the developers to make a living. What upset them was finding out, in [the announcement of the new company](https://blog.gitea.com/open-source-sustainment/), that Lunny Xiao had already transferred the Gitea domains and trademarks to it. The letter made three demands.

1. Create a nonprofit owned by the Gitea community.
2. Transfer the Gitea trademark and domains to it.
3. Rename the company to avoid confusion with the nonprofit.

The letter closed with a judgment about how poorly the announcement had been received. On October 28, [a self-described Gitea maintainer](https://news.ycombinator.com/item?id=33374148) agreed that the announcement had been badly handled and called the letter an overreaction. The organizers [recorded that objection](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406) themselves. He couldn’t speak for every maintainer either. His comment shows how easily two questions got bundled together. Were you unhappy about the announcement? Did you want the company renamed?

#### When did the domains and trademark become community property?

[According to Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), he personally owned both `gitea.io` and `gitea.com` from the start. As the project grew, he registered the Gitea trademark to protect its brand.

By the time the letter appeared, Gitea was a popular open source project with over a thousand contributors. The organizers wanted the domains and trademark transferred to a nonprofit that didn’t yet exist. They even wanted Gitea Ltd to change its name.

When, exactly, did the community come to own those assets? When the project received its first outside contribution? When the first maintainer joined? When the star count on GitHub hit a certain number?

I followed the letter’s first footnote to [the contribution guidelines in force at the time](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). They did call for annual elections and a handover to the newly elected project owners. I couldn’t find a clause requiring Lunny to hand over his personally held domains and trademark along with it.

What did “ownership” mean here? I went back to [Lunny’s first draft](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) on November 4, 2016. The outgoing owners had to hand over power to their successors. The very next sentence said that if an owner broke the contribution rules, contributors could fork the project and carry on.

So the first person to bring up a fork in this document was Lunny himself. [A reviewer suggested](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) letting the other owners revoke the offending owner’s status instead. [The version merged that day](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) already contained that change. A month later, when Gitea [explained its own split from Gogs](https://blog.gitea.com/welcome-to-gitea/), the questions it raised were who could write to the repository and who decided which contributions to accept.

It was [PR #631](https://github.com/go-gitea/gitea/pull/631), merged on January 10, 2017, that [changed the wording](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) from handing over power to giving up ownership. That was the wording the letter writers found in 2022. Read to the end of the sentence, though, and the recipients are still the newly elected owners. The clause names neither the domains nor the trademark, and it designates no nonprofit to receive them.

Open source projects have put nonprofits in charge of their trademarks and domains before. In 2021, Mozilla [transferred Rust’s trademarks and infrastructure assets to the newly formed Rust Foundation](https://rustfoundation.org/media/hello-world/).

So the proposal to set up a nonprofit struck me as perfectly ordinary.

What struck me as odd was how the wording changed. The [open letter](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) asked for the domains and trademark to be “transferred.” In [a draft message promoting the letter](https://codeberg.org/forgejo/gitea-open-letter/issues/5), the organizers wanted them “given back.”

**Giving something to the community and giving it back to the community are two different things.**

One is a proposal about who should hold those assets from now on. The other leaves you with the impression that the community once owned them and someone took them away.

I went through [Gitea’s launch announcement](https://blog.gitea.com/welcome-to-gitea/), the [election records](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) and the [contribution guidelines](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). I still haven’t found a record of the community ever owning those domains and the trademark or asking Lunny to hold them on its behalf.

#### Did Gitea answer?

On October 30, Lunny and techknowlogick [wrote on Gitea’s official blog](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) that the transfer had taken place and that the project owners would keep voting on funding and project direction. Their post addressed community concerns. It never mentioned the letter, intermediaries or a decision by shareholders on the three demands.

The account of intermediaries comes from [the letter organizers’ October 30 update](https://gitea-open-letter.coding.social/updates/). **They said** discussions had taken place and the shareholders disagreed with the demands. I found no statement from Gitea confirming that account of the talks.

In the [closing statement](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md), the organizers themselves acknowledged that talks had taken place. Yet “the shareholders of Gitea Ltd do not agree to the demands” had become “Gitea Ltd decided to ignore the demands.” For the shareholders to reject the demands is one thing. To ignore them is another.

Did the post answer all three demands point by point? No. But Gitea publicly addressed who held the domains and trademark and who would decide the project’s direction. The organizers even linked to that post in their closing statement. **Their own log records disagreement. Their closing statement cites a public response. What evidence did they have that the company “decided to ignore the demands”?**

Follow the link in the closing statement and you land on Gitea’s official blog. To sign the letter in the name of the Gitea community, though, you had to go outside Gitea’s own repository and find an organization called SocialCoding on another platform.

## Part II — Who speaks for the Gitea community?

### Why collect signatures on Codeberg to speak for the Gitea community?

If you wanted to put your name on the letter, [the instructions on October 27](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) sent you to Codeberg. You were asked to add your name to a file and open a pull request in `SocialCoding/gitea-open-letter`. The list was kept there, outside Gitea’s GitHub repository. **You didn’t have to show that you had ever contributed to Gitea.**

If I followed Gitea through its GitHub repository and official forum, how would I know that a group called SocialCoding was collecting signatures in my community’s name on another platform?

One detail in [the draft invitation](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) caught my eye. The writer worked with Gitea code every day but didn’t have a GitHub account. Keep that in mind.

That explains why one person might have trouble opening a pull request on GitHub. But the organizers were asking for support across the Gitea community. How did they plan to reach people who only followed the project on GitHub?

The organizers did try to reach Gitea contributors. [Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) asked people to contact recent contributors before the public announcement. It ranked candidates by three months of commits, leaving out people the author believed were involved in the company. The author also suggested contacting past election participants. The next day, [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) asked supporters to spread the word and boost each other’s posts.

The outreach plan was written in October 2022 and referred to people who had voted in “last year’s election.” That vote took place in [December 2021](https://github.com/go-gitea/gitea/issues/17872) and chose the owners for 2022. The link in the plan, though, leads to [the December 2020 vote](https://github.com/go-gitea/gitea/issues/13801). The “2021” in its title refers to the term of office.

How many people wrote back? On the afternoon of October 28, [one organizer reported](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) receiving a single reply and said another batch of emails would go out. [Someone else had offered to help contact contributors](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). That was one person’s progress report, and it tells us little about the overall response.

The signature list gives us a useful point of comparison. When the organizers [added “DRAFT”](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea) on the evening of October 27, [six names were already there](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). By the time they [removed that heading](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6) the next day, [there were nine](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). The letter’s three demands stayed the same throughout.

The organizers were free to choose a venue and decide whom to invite first. But how many people never saw the invitation? The list tells us who chose to sign. It can’t tell us how many contributors heard about the letter, how many declined or how the rest felt.

### How many voters signed the letter?

The letter opens by invoking the community that elected Gitea’s owners the year before. The votes are still public.

Who got to vote in the election the letter refers to? The [contributor guide in effect at the time](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) said all contributors could vote. But the first paragraph of the [December 2021 election notice](https://github.com/go-gitea/gitea/issues/17872) said only maintainers could vote or stand for election.

In [the December 2021 election](https://github.com/go-gitea/gitea/issues/17872), voters named their choices in GitHub comments. I counted 25 ballots before [the results were posted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847). One account listed the same three candidates on [December 1](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) and [December 29](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208).

<details>
<summary>Why do 25 votes in the comments add up to 24 accounts?</summary>

I added up the votes. Counting all 25 comments gives lunny and zeripath 23 votes each and techknowlogick 22, exactly the totals Gitea announced. Counting each account once gives 22, 22 and 21. Fourth place had three votes, so the same three people won either way. **That leaves 24 distinct voting accounts.**

Matching those accounts against [the maintainer roster at the time](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) turned up a trap. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) isn’t on it. Open [the PR where he added himself](https://github.com/go-gitea/gitea/pull/1229/files) and there he is, under geek1011. Another vote came from [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). That name [appeared on the roster in April 2023](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), yet someone greeted him with [“Welcome back!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860) I can’t establish his status on election day from that roster alone. The same caution applies to the letter. A name I can’t match may belong to someone with a history in the project.

</details>

**Of the 24 accounts that publicly cast a ballot, I could match just one to the signatures, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted voted for lunny, techknowlogick and zeripath, the three people the letter would later address.

Ten months later, when the letter circulated, [the maintainer roster](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) listed 52 people. I could match two of them to signatures, [Gusted](https://github.com/go-gitea/gitea/pull/17581) and [noerw](https://github.com/go-gitea/gitea/pull/13997), or 3.85% of the team. I found no vote from noerw in the election thread.

What about another signer, qwerty287? Gitea merged [34 of their PRs](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) in a year. But [joining the maintainer team](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) involved applying or being invited and taking on code reviews. No number of merged patches put you on that team automatically. I couldn’t find qwerty287 on the roster.

Even if every contributor had voted, the election would still only have decided who would run Gitea the following year. Ten months later, the letter called for the domains and trademarks to go to a nonprofit. You could count every vote in that election and still have no idea how many contributors backed that demand.

The organizers’ [draft invitation](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) put it rather well. A group of Gitea developers and users had written a letter. That fits the evidence. **“A group of Gitea developers and users wrote this letter” and “we write in the name of the Gitea Community” are two different claims. The first tells us who wrote it. The second calls for an explanation of who authorized them to speak for the community.**

### Does working on 16.34% of commits mean you speak for all contributors?

The [October 29 archive](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) shows 44 names. The [final list](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) has 49. [Gitea reported](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) more than 1,000 contributors at the time. Even if every signature came from a different contributor, that’s **less than 4.9%** of them.

There’s a fair objection here. What if only a handful of maintainers signed, but the people on the letter did most of the work?

A head count misses something important. Some of those names belonged to people who were writing code for Gitea week in, week out. I’d want to hear what they thought about the project’s future.

Across the whole group, twelve entries match author or co-author credits in [Gitea’s pre-letter history](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353). That history alone can’t tell us who else helped with translation, testing or discussion. Those names appear on 369 of 9,698 non-merge commits since the split from Gogs, or 3.80%. Narrow the window to the year before the letter and the share on the main branch rises to **302 of 1,848 commits, or 16.34%**.

How widely was that work spread among the signers?

| In the year before the letter | Commits | Share of all 1,848 commits |
| --- | ---: | ---: |
| At least one matched signer | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| At least one of Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) or [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Other signers, with none of those three | 30 | 1.62% |

Gusted was credited as author on 198 commits and co-author on another 27. Counting each shared commit just once, **nine out of ten of the 302 commits credited to signers involved at least one of those three people.**

<details>
<summary>How much did the first nine signers contribute? What if we count merged PRs?</summary>

Remember the nine names already on the letter when the “DRAFT” heading came off? Those nine alone accounted for 255 of the previous year’s 1,848 commits, or 13.80%. As the list grew from nine names to 49, the number of commits I could match rose from 255 to 302.

The 40 later entries matched 54 commits. Why did the total go up by only 47? Seven commits had someone from each group. Take [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). Its author, Gusted, was eighth on the letter. A co-author, Felipe Sologuren, was fifteenth. Both contributed. The commit counts once.

Pull requests tell much the same story. During that year GitHub records [2,112 merged PRs](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) across Gitea’s branches. [Gusted opened 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 opened 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) and [noerw opened 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). Together that’s 304, or 14.4%. A backport can have its own PR, so these figures count a different thing from commits on the main branch.

</details>

If I wanted to know whether Gusted knew his way around the Gitea codebase, those 225 commits would be pretty compelling evidence. But how many people wanted the company to change its name? **Gusted’s signature tells me where one person stood. I could read all 225 commits and still learn nothing about where a second person stood on that question.**

So when I read “In the name of the Gitea Community,” I still have a question. How does working on 16.34% of the commits entitle the signers to speak for all contributors? Some of the people who didn’t sign may well have agreed. Others may have disagreed. To find out, we’d have to ask them.

After counting the commits, I went back to the top of the list. Remember the blogger who said Gitea had money to spare?

[The very first signature](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) was Loïc Dachary’s. He’d also written [the first draft](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Then I came across an older post on his blog called [“Why I deleted my GitHub account”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### How did he keep contributing to Gitea after deleting his GitHub account?

That post was from 2018. Maybe he’d opened another account? I found [a reply he wrote to Lunny on June 14, 2022](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). He said he might have missed recent developments because he didn’t have a GitHub account.

That sounded familiar. The draft invitation on Codeberg now lists its author as Ghost, so a similar turn of phrase can’t identify the writer.

Take Dachary’s own Codeberg profile. The [March 2023 snapshot](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) and the [August 23, 2024 snapshot](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) both show Loïc Dachary and a join date of April 15, 2021. When I checked [the same username](https://codeberg.org/api/v1/users/dachary) in December 2026, the account’s creation date was October 4, 2026.

His [January 2024 proposal to change his team memberships](https://codeberg.org/forgejo/governance/pulls/66) now lists Ghost as its author. [The Git commit](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) still carries Loïc Dachary’s name. Today’s usernames alone can’t tell me who wrote the invitation or who now uses that Codeberg handle.

So how did he get code into Gitea? I found [Dachary’s name in Gitea’s own Git history](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Less than three weeks after his reply to Lunny, Gitea merged a commit adding tests for repository migration. On the last line of the message I found `Co-authored-by: Loïc Dachary`.

I went back through Gitea’s history before the letter. **Twelve commits** listed him as a co-author.

<details>
<summary>Which pull requests correspond to Dachary’s twelve co-author credits?</summary>

These Gitea main-branch commits listed Dachary under `Co-authored-by` through October 26, 2022. Grouping them by the account that opened each pull request shows how the work reached GitHub.

- Five opened by realaravinth, [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Seven opened by singuliere, [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

The separate example, #18124, records a sign-off without a co-author credit for Dachary. It’s outside the twelve. Several people can contribute to one pull request, and the count tells us nothing about anybody’s pay.

</details>

The answer was right there in [#20121](https://github.com/go-gitea/gitea/pull/20121), the pull request behind that July commit. The account that opened it was realaravinth. The first sentence credits Dachary at ForgeFriends, and the next one links to the original change. It points to [ForgeFriends’ own GitLab instance](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52.

I went back a few months. In [#18124](https://github.com/go-gitea/gitea/pull/18124), realaravinth explicitly says he’s submitting the patch on Dachary’s behalf. In [the merged commit](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22), Dachary’s name appears under `Signed-off-by`. A count of co-author credits alone would miss that one.

So someone else had been opening pull requests for him. I looked up realaravinth and found myself back at [the list of signatures](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **The first name was Loïc Dachary, who wrote the patch. The second was Aravinth Manivannan, who submitted it.**

#### What was ForgeFriends?

ForgeFriends aimed to let developers on different platforms work together on the same code, issues and patches. On [Gitea’s forum](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406), Dachary explained how that led him to work on Gitea’s migration format and project mirroring.

Did ForgeFriends use Gitea to host its code? I’d just traced the patch back to GitLab. A [webinar announcement from January](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) explained that ForgeFriends used Gitea as a software library. The author, Arnold Schrijver, was the fourth signer of the letter. He also made [the initial commit to the letter’s repository](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

I pulled up [the signature list](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) again. Several of the first eight names looked familiar.

- First, Loïc Dachary. He wrote code for ForgeFriends and laid out its [development plans](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852).
- Second, Aravinth Manivannan. He [submitted patches to Gitea on Dachary’s behalf](https://github.com/go-gitea/gitea/pull/18446).
- Fourth, Arnold Schrijver. He [helped organize that webinar](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Fifth, Anthony Wang. Links in the ForgeFriends reports for [March](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) and [June](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) led me to [a Gitea commit for federation](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) bearing the same name. I couldn’t directly link the two accounts, so I left him out of the count.
- Eighth, Gusted. He [evaluated a library for federation](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) and came up in [July’s discussion of a new grant application](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823).

All of this happened before Gitea announced the company. Four of the first eight signers had already been involved in ForgeFriends development, events or funding discussions.

**I thought I was checking signatures on a letter from the Gitea community. How did I end up reading what sounded like a ForgeFriends monthly report?**

What finally made the relationship clear was [Dachary’s development strategy, published on August 28](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). He credited realaravinth and singuliere with submitting patches for him. And he described ForgeFriends more precisely as **a long-running fork of Gitea**.

The [maintenance guide](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) shows what that meant. Every time ForgeFriends pulled in new Gitea code, it had to reapply its own changes. According to the [October 21 report](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/), that happened every week. Get one patch accepted upstream and you have one less patch to maintain next week.

Sound familiar? In its early days, Forgejo also [caught up with Gitea’s development branch every week](https://gitea-open-letter.coding.social/updates/) the same way.

Dachary had hoped to get most changes merged into Gitea over time. But he found it hard to get architectural changes accepted upstream. He adjusted his plans, moving work on the F3 data exchange format into a separate package to reduce the changes Gitea would have to accept.

His assessment went further. In his view, even small steps toward architectural change were out of reach unless an owner or someone with merge rights wrote the code. Yet Gitea had merged the very first step he cited back in March. [Imported issues could now retain their original IDs](https://github.com/go-gitea/gitea/pull/18446). [ForgeFriends’ own report](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) said seven weeks of discussion was quite normal for a change that added a database table. Remembering an ID was a long way from full two-way synchronization. Where did the next steps stall?

#### What happened to that table?

I searched for the table by name, `ForeignReference`. The next place it turned up was a discussion about a database upgrade.

On [September 6, 2022](https://github.com/go-gitea/gitea/issues/21086), a user reported that their MySQL cluster required every table to have a primary key. An upgrade to Gitea had run into tables without one. On [October 26](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515), the same user came back to say they still couldn’t upgrade.

The next day, [Lunny named the table](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). It was the one added in March to keep track of issue numbers on the original site. Three minutes later, [wxiaoguang asked](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) what the table was doing. If nothing depended on it yet and nobody knew quite how to use it, could they drop it and bring it back when they needed it?

About eight and a half hours later, Dachary wrote [the first draft of the open letter](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). I don’t know whether he’d seen that comment. What I did learn from the next few weeks of discussion was where the design ran into trouble.

[wxiaoguang gave an example](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). Site A sends an issue to site B, which passes it on to site C. Each site assigns its own numbers. Now B shuts down. If all C has is the number B assigned, how does it find the original issue on A?

One of his later comments didn’t hold up when I checked the code. He said Gitea [wrote to the table but never read it](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). At the time, [loading the details of an issue](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) did [query that table](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Looking up B’s number still wouldn’t tell C how to resume syncing with A.

Who wanted to keep the table?

On November 17, [Lunny explained](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965) that future work on federation would need it. On December 4, [zeripath posted a patch](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971) to add the missing primary key. As late as December 23, [Lunny was still suggesting](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721) they merge the fix first and discuss dropping the table in a separate PR.

Then [another test failed while rebuilding the table](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [dropped it that day](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo inherited [the very same commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Take another look at those two names, Lunny and zeripath.

**The open letter was addressed to [three Gitea owners](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). One of them was explaining why the table was still needed. Another had already written a fix.**

### What did Gitea’s new company mean for ForgeFriends?

I’d gone looking for an explanation of those twelve commits. When I went back to Dachary’s August strategy post, I found him discussing the Gitea company before it had been publicly announced.

Dachary said he had started out assuming Gitea was run by volunteers without company backing. He also wrote that a project owner had privately told him people were raising funds to start a service company based on Gitea. **By August, he had already heard about plans for a company.** He didn’t say he knew the domains and trademark would go with it.

A month earlier, he had [introduced a separate project called Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541) on Gitea’s forum. He invited the three project owners to consider having Gitea join and described a plan to dedicate 25% of revenue to dependencies including Gitea. Hostea offered hosting and services. ForgeFriends worked on collaboration across platforms.

That background changed how I read the letter. If your own work depends on keeping up with Gitea every week, who decides which changes get accepted upstream matters a great deal. But Dachary had already run into these difficulties before the announcement. The timing makes it hard to blame them all on commercialization.

#### Who paid Dachary?

That brought me back to the question I’d left hanging over his October 31 blog post. Dachary said he’d been paid for his work on Gitea from the start. Given where those patches came from, I wondered what I’d find in ForgeFriends’ funding records.

His [January 9, 2022 funding disclosure](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) lays out his plans for the year. He wanted to work full time on ForgeFriends. His employer, Easter Eggs, could cover about six months of his salary. He planned to pay for [the other six months himself](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). The project’s [February report](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) described this as indirect funding.

Where did his employer get the money? Dachary cited France’s research tax credit (CIR) and an NLnet grant for [Storing Efficiently Our Software Heritage](https://nlnet.nl/project/SWH-Retrieval/). Part of the work on data exchange formats overlapped with ForgeFriends. That grant was separate from the €50,000 in his October blog post.

So yes, he contributed to Gitea. His funding plans don’t tell us who paid for each patch. **Even if his employer was happy to pay him for that work, what does that tell us about Gitea’s ability to keep maintainers on the payroll?**

## Part III — How an open letter led to a new project

### Why did the page keep changing after people signed?

Following the first name on the list brought me back to the letter itself. We know who signed. How much of what we see on the page today was there when they did?

Usually you finish writing an open letter before you ask people to put their names to it. By the time most of the signatures were in, the most prominent passages on this page hadn’t even been written.

I’d start with the [October 29 snapshot](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/). [The page today](https://gitea-open-letter.coding.social/) opens with an announcement that Forgejo is live.

I went back to [the last version of the letter before the organizers added their decision to fork](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). It already had **47 signatures**. It asked Gitea’s owners to set up a community-owned nonprofit, transfer the trademark and domains to it, and rename the company. Nowhere did it ask anyone to endorse a fork.

[On October 30 the organizers wrote a separate closing statement](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). The letter had failed, they said, and the only option left was to fork under a new name. The next day they [put that statement above the letter](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). On November 16 they [announced the name Forgejo](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) and [recorded Codeberg’s agreement to host the project](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). On December 15 they [put the launch announcement above the closing statement](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Even in [the final version](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md), the invitation to sign still asked people to support “this open letter.”

Forgejo’s [first monthly report](https://forgejo.org/2022-12-26-monthly-update/) gives a precise date for the announcement, December 15, 2022. The [second](https://forgejo.org/2024-10-monthly-update/) and [third](https://forgejo.org/2025-10-monthly-report/) anniversary accounts both put it in October and link to the open letter.

**I think that’s a sly way to present an open letter.**

All three demands are still there, and the signatures are right where they were. But open the page today and the first thing you see is the announcement launching Forgejo. Scroll down and you get the decision to fork. Only then do you reach the original letter and those 49 names.

If I hadn’t gone through the Git history, how would I have known that 47 of those names were already there before anyone added the decision to fork?

It’s easy to slip from one claim to another here. “These people asked Gitea to transfer the domains and trademark to a nonprofit” can easily turn into “These people backed our decision to start Forgejo.”

The signatures support the first claim. What supports the second?

If the point was to keep readers up to date, why not put the updates below the signatures and sign them in the organizers’ own names? Then we’d know at a glance who stood behind what.

**You don’t get to take my signature today and decide what else goes above it tomorrow.**

### How did the “takeover” become an established fact?

On December 15, [Forgejo launched](https://forgejo.org/2022-12-15-hello-forgejo/) under the care of Codeberg e.V., which would hold its domains and trademarks. The announcement said the letter had “remained unanswered.” If the organizers knew the shareholders’ position, as their October account says, why leave that out? Readers could easily come away thinking there had been silence. Whether anyone sent a formal reply to the letter is a separate question.

The [closing statement](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) goes further. It says Gitea confirmed the company had “total control” of the project. Follow the citation and you land on Gitea’s October 30 response. The transfer gave the company considerable power over the brand. The post also said the project owners would keep voting. It does not support attributing a claim of total control to Gitea.

The wording shifted in a matter of hours. At 10:47 CET on October 30, the [organizers’ working notes](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) treated company control and venture funding as a contingency to plan for. By 17:02 CET the conclusion said control had been confirmed. The [same day’s log](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) says the shareholders disagreed. That’s the exchange we saw earlier. Disagreeing with someone, ignoring them and taking control of a project are three different claims. The post didn’t establish venture funding either.

Here’s where the trail of citations gets interesting. [Codeberg’s launch post](https://blog.codeberg.org/codeberg-launches-forgejo.html) acknowledged Gitea’s second post but linked to the open letter for the takeover claim. [Forgejo’s first monthly report](https://forgejo.org/2022-12-26-monthly-update/) said Gitea Ltd had confirmed the takeover. Its link takes you back to the organizers’ conclusion. [A year later](https://forgejo.org/2023-11-monthly-update/) the takeover was simply part of the opening sentence. The [comparison page](https://forgejo.org/compare-to-gitea/) goes further, attributing decisions to the pursuit of profit without identifying a particular decision there. Follow the links all the way back and you still end up at the disputed interpretation of the October 30 post.

Then I came across another passage in that same monthly report.

By Forgejo’s own account, Codeberg ultimately controls Forgejo. Yet Forgejo is expected to decide for itself how it’s governed.

Hang on.

So Codeberg can have ultimate control and Forgejo can still govern itself.

Why couldn’t Gitea Ltd hold the domains and trademark while Gitea’s elected owners kept voting on the direction of the project?

What Gitea actually confirmed in that much-cited blog post was that the domains and trademark had been transferred to the company.

**So who said the company was now in total control of the project?**

#### Did Gitea still hold an election that December?

If the company had taken full control, what became of the annual election?

[Gitea published the results on February 3, 2023](https://blog.gitea.com/quarterly-23q1/). The three people who received the letter topped the poll again in December 2022. techknowlogick got 16 votes, Lunny 13 and zeripath 10. Yet on [the new roster](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491), the first two appear under company appointments.

The explanation is in the bottom half of the [first-round tally](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Besides choosing people, voters answered two questions. Should the new governance proposal pass? 18 in favor, one against, five abstentions. If elected seats opened up as a result, should the next candidates in line fill them? 20 in favor, one against, three abstentions.

The three elected owners gave way to a six-person Technical Oversight Committee. The community elected three members and the company appointed three. Lunny and techknowlogick moved to company seats. zeripath kept a community seat. Next in line was 6543 with nine votes. Two candidates tied at six for the last seat. [In the runoff](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png), jolheiser won 12 to five with one abstention.

This time the ballot was secret. Gitea said an observer added late votes to the first-round totals. We can check the arithmetic in the tables, but we can’t recount individual ballots the way we could the year before. More importantly, **those 18 votes approved the governance proposal. Nothing on that tally asked voters to approve the transfer of the domains and trademark.**

Now consider [Forgejo’s comparison page](https://forgejo.org/compare-to-gitea/), which says the company controls the project through its ownership of the domains and trademark. The company certainly gained three guaranteed seats. But [Gitea’s voting rule for the roadmap](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) gave community seats slightly more weight. Under that rule, the company’s three votes couldn’t carry a proposal over the objections of all three community members. That’s what the rule implies. I couldn’t find a published roll call showing a roadmap vote split three to three along those lines. Who holds the trademark and who can pass a roadmap proposal are separate questions.

<details>
<summary>When did Gitea have its first tie?</summary>

[Gitea’s 2026 election announcement](https://blog.gitea.com/toc-election-2026/) calls it the first time two candidates tied. Yet [the earlier quarterly report](https://blog.gitea.com/quarterly-23q1/) describes a runoff after a tie. There is a distinction. The earlier election chose owners, and the new charter turned the result into a contest for committee seats. In 2026 the candidates were running for the committee from the outset.

Once again, two candidates had six votes each. This time a script broke the tie. In [the session delvh posted](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), TheFox came before Christopher in the list. TheFox won. As delvh pointed out, the alphabetical ordering rule was added after the draw.

I repeated the draw with the same seed. The order in the screenshot gives TheFox. Put ChristopherHX first, as [the subsequent written rule](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198) requires, and ChristopherHX wins. [A second screenshot](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) shows ChristopherHX accepting the result. Read the two records together and you can see why following the published instructions today gives a different winner.

</details>

### When did they start planning the fork?

The closing statement gave a sequence of events. Gitea hadn’t agreed to the demands, so a fork was the only option left. When had the organizers started discussing it?

In [one of Forgejo’s planning threads](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949), someone had helpfully listed the proposals by date. The introduction to [the earliest draft](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) says Loïc Dachary wrote most of the hard fork plan on **October 29**, before Gitea published its second blog post. The next morning, [the open letter’s status page](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) still said the organizers were waiting for a response.

There’s nothing unusual about having a contingency plan. In fact, [the October 31 update](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5) says they’d set aside the hard fork proposal from the 29th. What they [asked Codeberg to host on November 3](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea) was a soft fork that would keep tracking Gitea.

What caught my attention was [a shared planning document](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download) linked from [the evening update on October 30](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872). I’d been wondering how much the needs of ForgeFriends figured in the decision to fork. Someone had asked a more direct question.

> What is your goal with the fork?

In [the version saved at 11:03 p.m. CET](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095), the entry signed “loic” describes wanting an active project with healthy governance where he could advance federation. He’d been maintaining a Gitea fork in ForgeFriends for himself and a handful of others, in large part because he couldn’t use GitHub. He ended with this sentence.

> My goal has always been to move the development upstream and I can do that with the Gitea fork.

A few lines down, [the staffing plan](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) lists two and a half days a week that loic would shift from ForgeFriends to the new fork. Further down, the draft put merging federation features on the calendar for December 3. That was the plan. When would anyone actually be able to use them?

### Where did the work and the funding go after the fork?

Start with the code. In October, ForgeFriends was still reporting on its weekly sync with Gitea. By [November 16](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/), the team was discussing a switch to Forgejo. The report gave two reasons. Contributors would face less friction from services like GitHub, Crowdin and Discord. And Forgejo gave federation the priority that ForgeFriends wanted.

[The following June’s retrospective](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) dates the move to December 2022.

On June 7, 2023, someone asked about progress on the French CHATONS forum. [Dachary answered](https://forum.chatons.org/t/federation-de-forges/1869/40) that there was still nothing people could use. He estimated that getting Forgejo off the ground had diverted about nine months of effort. In his view, the detour was worth it. He reckoned that if they’d stayed with Gitea, plenty of other features would have taken priority over federation. Now there was a project that made it a priority, and he thought that would save years.

I thought I’d have to look through Forgejo’s code to find traces of ForgeFriends. Then I read [Forgejo’s May 2024 report](https://forgejo.org/2024-05-monthly-update/). By then Forgejo was even hosting the ForgeFriends website. It had set up separate organizations for ForgeFriends and F3 and given both machines to run automated jobs. On June 14, Forgejo [merged the first F3 driver](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

This time I checked the credits. In January, [Dachary wrote](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) that he planned to focus on F3 and help implement the Forgejo driver. When [the driver landed in June](https://codeberg.org/forgejo/forgejo/pulls/3590), [the Git author field](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) read Earl Warren.

Where was Dachary’s name? On the second line of [the file that handles issues](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). All 43 Go files in [the driver directory](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) carried copyright notices for both men. Those lines couldn’t tell me how much each had written. They did show how easy it was to miss a name by looking only at the Git author field.

<details>
<summary>How did code move between ForgeFriends and Forgejo?</summary>

What happened to the ForgeFriends repository? By January 2025, [ForgeFriends had an API to mirror a remote F3 archive locally](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). On March 18, [Forgejo upgraded gof3 to 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). In [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258), Earl Warren said he’d picked the change from ForgeFriends but left out the mirroring API. He considered it too risky to bring over.

The original commit Warren linked to is no longer available at that address. But look at the order of events on a surviving ForgeFriends branch. It contains the very commit Forgejo had just merged, followed a few commits later by [the mirroring API on the ForgeFriends side](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac) and then [an upgrade from 3.10.6 to 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). The projects shared the upgrade while making different decisions about shipping the feature.

In June Warren [upgraded the command-line tools](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) and again credited ForgeFriends as the source.

</details>

In January 2026, a developer credited as limiting-factor was [working on mirroring changes back to the original forge in ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). On August 18, the same name appeared on [the commit removing gof3 and related code from Forgejo](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). The explanation was straightforward. The code wasn’t ready for production. Work could continue in a separate pull request until there was a reason to ship it.

That brought me back to Dachary’s assessment of Gitea. Even Forgejo, which made federation a priority, held some of this work back from release. **Which changes at Gitea stalled because the code needed more work, and which stalled because of who wrote it?**

#### Another €50,000

On [the open letter’s December 2 updates page](https://gitea-open-letter.coding.social/updates/), I ran into €50,000 again. Same funder, NLnet. Same goal, federation. This time readers were directed to Forgejo’s feature branches to follow the work.

Wait a minute. Hadn’t the grant expired on October 1? How could it have just started in December?

I went back to Dachary’s grant report. The clue was in a follow-up comment. Before the first grant expired, the team had applied for a second one. Following the link in his reply gave me the new project number, **2022-08-067**.

The [July 28 application discussion](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) was still about adding federation to Gitea. Dachary listed Gusted, Dodecahedron, 6543 and himself. We’ve already met Gusted in the election thread and on the letter. [The October 24 notice](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) said the project had passed review. The amount was still open for discussion. The next day Gitea announced its company and Dachary [shared the news of the successful application](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) on the forum. Two days later the open letter began collecting signatures.

Look at the dates. On November 16, ForgeFriends was publicly discussing a move to Forgejo. On November 30, the [memorandum of understanding](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) Dachary signed for the group still named Gitea. [On December 1 he reported receiving the countersigned document from NLnet](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). The next day, the letter’s website linked that work to Forgejo.

I looked up the project number to see how an application in Gitea’s name connected to Forgejo. [When Forgejo published the memorandum](https://codeberg.org/forgejo/sustainability/pulls/50), it linked both the original application discussion and the NLnet project page. The memorandum called for federation in Gitea. Deliverables could include merged changes to Gitea, its dependencies and third-party tools, or new Go packages. As the group’s signatory, Dachary was responsible for notifying NLnet of changes.

NLnet’s own website changed too. [In September 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) it still named Gitea. [By February 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) it named Forgejo. The [old project address](https://nlnet.nl/project/Federated-Gitea/) now redirects to [the Forgejo page](https://nlnet.nl/project/Federated-Forgejo/). I couldn’t find a separate written amendment spelling out what the parties agreed to and when. The change of name alone gives me no grounds to allege misuse of funds.

#### What happened to the other €47,500?

[NLnet reserves the funding](https://nlnet.nl/entrust/faq/) and pays on request once agreed milestones are met. According to [Forgejo’s closing report](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md), €2,500 was paid for part of the work on moderation tools. **The remaining €47,500, or 95%, went unclaimed.** That money never went to Forgejo in the first place. [The closing explanation](https://codeberg.org/forgejo/sustainability/pulls/68) says NLnet was free to use it for other projects. I haven’t found a breakdown of where it went next.

Who received the €2,500? The summary gives no name, but it links to [the PR that let users block other accounts](https://codeberg.org/forgejo/forgejo/pulls/540). That led me back to Gusted, the eighth signer. In January 2024, [Gusted wrote](https://codeberg.org/forgejo/sustainability/pulls/34) that most of the work was voluntary and that NLnet had paid for the moderation feature. [The same change](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) put a figure on it. €2,500.

Does leaving €47,500 on the table mean Forgejo had more money than it knew what to do with?

I don’t think so. An unclaimed grant tells us little about a project’s ability to pay next year’s salaries. **Why, then, was the unused €50,000 in the first round evidence that Gitea’s maintainers had money to spare?**

<details>
<summary>Why is there another €50,000 application?</summary>

[A separate application discussion](https://codeberg.org/forgejo/sustainability/issues/1) distinguishes the federation grant, which had already passed review, from a new proposal to support Forgejo development. December 1 was the deadline. The revised application was [resubmitted on November 25](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) as 2022-12-035. [That project has its own page](https://nlnet.nl/project/Forgejo/). The funding Dachary described for his employer, the two rounds of federation funding and this application can’t be added up as his personal income.

</details>

### The blog post about €50,000 was in the plan, too

I went back to [the draft action plan from the evening of October 30](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093). There was an outline for a blog post I’d already read.

The first item on the calendar, October 31, was to publish a piece on Gitea’s past, present and future sustainability. One talking point was that more than €50,000 had been raised for salaries and gone to waste because nobody was available. The outline even supplied the conclusion. Gitea could afford full-time staff. What it lacked was people willing to take the jobs.

The next day, Dachary published [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). [That day’s update](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) linked to the post, too. Remember the unspent €50,000 at the beginning of this article? The day before the post appeared, the organizers’ draft action plan for the fork already listed it as evidence that Gitea had enough money.

Loïc Dachary wrote [the first draft of the letter](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) and [the closing statement](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c) that declared there was no alternative to a fork. On December 2, he [pointed readers to Forgejo’s feature branches](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf) to follow the work on the €50,000 grant. On December 15, he [put the Forgejo launch announcement above the letter](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[NLnet’s rules](https://nlnet.nl/entrust/faq/) allowed businesses to participate. I found no indication that NLnet planned to withdraw funding because Gitea had formed a company. As for what Dachary hoped to accomplish with the fork, he’d already put that in writing.

That brings me back to the open letter. **When the organizers made their demands in the name of the Gitea community, whose interests were they speaking for?**

## Part IV — After Forgejo launched

### Did contributors have to give up their copyright?

Back in October 2023, another disagreement between the two projects began with a comment at the top of a source file.

The Forgejo team sent Gitea a security fix. Three files in the patch opened with two copyright notices, one crediting the Gitea authors and one crediting the Forgejo authors. A Gitea maintainer, techknowlogick, asked for the second line to come out.

Then he explained why. In [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833), he said he was asking for “copyright assignment.” If I’d sent that patch, I’d have had the same question the contributor did. Since when did fixing a bug mean signing over the copyright to my code? Where was that rule written down?

[On October 5, techknowlogick responded on Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). He said he might have used the wrong term. He was trying to explain why Gitea used a standard notice for new files. If everyone who edited a file added a line, he said, some files could start with over a thousand lines of comments.

On October 9, [the contributor confirmed](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) that the original author, Gusted, had given permission to remove the Forgejo notice. The contributor did so under protest. [The commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) made the same change in all three files. Only the line marked with a minus sign came out.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

That tells us whose name stayed on the file. To find out whether the author signed away any rights, we need to know what the author agreed to when contributing the code.

[Gitea’s guide at the time](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) required a Gitea copyright notice on new files. The [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) asked contributors to confirm they had the right to submit the code under the applicable license. Neither document required them to transfer ownership to Gitea.

Just 18 days after the maintainer explained what he’d meant by his unfortunate choice of words, Forgejo solemnly announced in its [monthly report](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment) that contributing code to Gitea now required copyright assignment.

The report went into detail about why the contributor removed Forgejo’s copyright notice. It didn’t say a word about the maintainer’s clarification.

Here’s the curious part. Follow the link Forgejo put on the words “require a copyright assignment” and you’ll find [the maintainer’s own clarification](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428) right there in the discussion.

**The maintainer’s words gave contributors good reason to ask whether Gitea had changed its policy. Forgejo’s report treated that question as settled.** The [comparison page](https://forgejo.org/compare-to-gitea/) repeats the claim. If this is Gitea policy, which clause in [the contribution terms](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) requires authors to sign over their copyright?

### How did “priority” become “customers only”?

A little further down [Forgejo’s comparison page](https://forgejo.org/compare-to-gitea/), I came across another claim.

> Advance notice of security releases is for **customers only**.

Luckily, they gave this one a source too. I opened [Gitea’s pricing page as archived on November 24, 2023](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) and found the service in question.

> Priority security bug fix notifications

**“Priority.” “Customers only.”**

I doubt I need to explain the difference.

Anyone can read [Gitea’s security advisories](https://github.com/go-gitea/gitea/security/advisories) on GitHub or [subscribe to release notifications](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Three days after that pricing page was archived, Gitea [released 1.21.1 and 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) and publicly listed the security fixes.

They even thanked the Forgejo team.

Of course, hearing about a release on the day it ships is different from getting advance notice. How much of a head start did paying customers get? Was there really no way for anyone else to find out in advance? The pricing page Forgejo cited didn’t answer either question.

### Does a thumbs-up carry over when the proposal changes?

Remember the open letter, where the names stayed put as more text appeared above them? When Forgejo came to decide whether to make a hard fork, someone actually raised the question of whether to go back to the people who had already agreed. It was Earl Warren, who [wrote the proposal](https://codeberg.org/forgejo/governance/issues/58).

On January 14, 2024, Warren asked people to give the proposal a thumbs-up if they agreed and leave a comment if they had concerns. [A Shields.io contributor](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) explained that the same code could fetch data for badges from both Gitea and Forgejo. Would they end up maintaining two integrations? On January 21, Warren [added a commitment to try to keep the APIs compatible](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) and checked with the person who had raised the issue. [That answered their concern](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

What about the people who had already given it a thumbs-up? [Warren told two other developers](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) that, for now, only the three of them would have to deliver on that commitment. Everyone else stood to benefit, so he saw no need to ask earlier supporters to read the proposal again. He invited the two developers to say if they disagreed.

Forgejo’s [decision-making guide](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) suggests asking everyone whether they can live with the revised proposal. It [says up front](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12) that the procedure is optional. Fortunately, Warren logged the additions at the bottom of the proposal. We can line those dates up with the [timestamps on the reactions](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50).

Of the 41 thumbs-ups I could see, 10 predated the January 21 commitment. By the time Warren [added plans to track Gitea commits on January 26](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), the count was up to 14, including those first 10. Those early supporters may well have read and agreed with every change. **But how many people read the final version and said yes? Counting thumbs-ups won’t tell you.**

There was another change you could miss even if you went back and read the whole proposal again.

The [January 18 snapshot](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) distinguished practice from implementation. Developers could try out the new workflow starting January 14. The agreement would be documented on February 14 at the earliest. The final merge of all the feature branches would wait until the next major release or March 1, whichever came first. The [February 9 snapshot](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) still gave the same timetable.

Scroll down that very same page. In a [February 6 comment](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115), Warren said he had asked in the development chat and heard no objections. He considered the agreement final. Implementation could start immediately, with the timing left to the people doing the work. Four days later, [PR #2319 merged all the feature branches](https://codeberg.org/forgejo/forgejo/pulls/2319). March 1 was still weeks away. The next major release [shipped on April 23](https://forgejo.org/2024-04-release-v7-0/).

**Imagine reading the proposal on February 9 and thinking you had until the following week to weigh in. The code was merged the next morning.**

### Did Gitea accept only the most trivial fixes from Forgejo?

Under [“Timing” in the hard fork proposal](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58), Warren argued that there was little cooperation to lose. Only the most trivial bug fixes from Forgejo had made it into Gitea, he wrote. Features got stalled, rewritten or rejected.

His supporting link went to [his own pull requests on Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). I followed it and found a feature he’d written himself.

On September 10, 2023, Warren opened [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). His example showed a search for one system account, the one that posts on behalf of automated jobs, returning 83 users. He wanted external applications to be able to look up that account directly. [The issue timeline](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) shows Warren applying the `enhancement/feature` label that same day. Four days later, Forgejo closed the issue with [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

On November 13, Gitea merged [Warren’s PR #28013](https://github.com/go-gitea/gitea/pull/28013). He’d included the ID of the commit he cherry-picked from Forgejo. I downloaded the patches from [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) and [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) and compared them. The two sites abbreviated the Git object IDs in the diff headers to different lengths. The changes to both files, tests included, were identical. On December 12, [Gitea’s 1.21.2 release notes](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) listed it under “Enhancements.”

You could reasonably call that a bug fix too. But both projects classified it as an enhancement, and Gitea accepted the patch unchanged and shipped it. On February 3, Warren [repeated the claim about trivial fixes](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) in a discussion specifically about cooperation between the two projects.

Who went looking for the code matters here. Warren brought the patch to Gitea himself. This example tells us nothing about whether Gitea maintainers went looking for patches in Forgejo. But the proposal also gave three possible outcomes for features sent upstream. **Which one describes his own contribution? Stalled, rewritten or rejected?**

### How did a joint fix turn into two pull requests?

Did anyone actually have trouble working with a Gitea maintainer because of ties to Forgejo? In that same discussion, [algernon described what happened to him](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). He said he’d spent considerable time researching a database problem, only to see his work rewritten without credit because he was under contract with Codeberg.

Git lets you have two branches whose names differ only in capitalization. Some databases treat those names as identical. On December 29, 2023, Gitea maintainer wxiaoguang [asked if he could work on the fix alongside algernon](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon agreed](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). A few hours later, [he told wxiaoguang in PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) that the invitation was on its way and he could edit the code as he saw fit.

Later that day, the conversation took a turn on another site. In [an archived copy of the Forgejo thread](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048), algernon’s reply quotes someone complaining that their comments kept getting deleted. If this one disappeared too, they would take that as a refusal to cooperate. algernon asked them to work with him on GitHub to get the fix right for Gitea. He’d take care of the Forgejo side.

The next day, [wxiaoguang wrote on GitHub](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) that his comment had been deleted again and he wouldn’t touch the patch. [He later spelled out](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431) his wish to keep his distance from Forgejo, stressing that he was speaking for himself and couldn’t speak for the Gitea community. The surviving quotation can’t tell us who deleted which comments. His own account does tell us that technical disagreements alone don’t explain why the two went their separate ways.

On January 10, algernon closed [#28651](https://github.com/go-gitea/gitea/pull/28651) himself. Just over four hours later, Lunny merged [wxiaoguang’s #28662](https://github.com/go-gitea/gitea/pull/28662). The merge commit didn’t list algernon as a co-author. The implementations also differed. For instance, algernon explicitly left Microsoft SQL Server out of scope. The second proposal covered it.

So which version did Forgejo end up using? On January 21, [algernon reported back](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) that Gitea’s solution appeared to address the problem, though he still had reservations about test coverage. By the day of the hard fork, [Forgejo’s database collation checks](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) were byte for byte identical to [the file Gitea had merged](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Two developers agreed to write one fix together. They ended up writing two. And both projects wound up using the same one.**

### Where did the other answer go?

There’s another exchange about deleted comments in the hard fork proposal. To follow it, you need two tabs open.

On February 3, 2024, [CactiChameleon9 asked Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) whether the claim about Gitea accepting only trivial fixes was an exaggeration. Most of the closed pull requests they’d looked at seemed to have reasonable explanations. [Warren gave two examples](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) and pointed readers to a separate discussion about cooperation between the projects.

CactiChameleon9 followed him there. In [their reply in the second thread](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741), they acknowledged they hadn’t checked every PR. Then they linked back to an answer in the original thread and said it matched what they’d seen. A later edit noted that the answer had been moderated. Follow that link back and [the archived proposal](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) has a removal notice where you’d expect to find the reply.

Another participant, [KN4CK3R, summed up the problem](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Someone asked a question. Warren answered A, somebody else answered B, and then B disappeared. [Cyborus replied](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029) that the post was removed because its author was banned, regardless of what the message said. The next day, [Codeberg reported further removals](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) for repeatedly posting the same message in defiance of a project ban. The Forgejo moderation team received a copy.

[In the second thread, Warren wrote](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) that a Gitea maintainer banned in late 2023 had posted in both places. To him, that was itself a sign of how badly cooperation had broken down. But go back to the person who asked the question. **What was it they agreed with?** Between the two tabs you can read their endorsement and the reason for the removal. The one thing you can’t read is the answer they endorsed.

### What did Forgejo mean by “developed independently”?

Before [announcing the hard fork in February 2024](https://forgejo.org/2024-02-forking-forward/), Forgejo [followed Gitea’s development branch every week](https://gitea-open-letter.coding.social/updates/). What changed was how it did that. Previously, Forgejo reapplied its changes on top of newer Gitea code. Now it picked individual changes to bring across. Who gets to choose the patches and who wrote them are two different questions.

Here’s how Forgejo described itself on its [December 2, 2024 comparison page](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> As of early 2024, Forgejo is developed independently of Gitea, as a "hard-fork".

Scroll down that same page to a question about where to submit a patch. The answer says Forgejo contributors regularly check Gitea for commits to bring over.

How regularly? [The March report](https://forgejo.org/2024-03-monthly-update/) was quite specific. **Every week. Two people shared the job, and the team had built a tool to automate part of it.**

I thought the second sentence might have been added later. [The website history](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) shows both were written together. February 8 was the author date. The change [landed on the website’s main branch on February 15](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). On [that version of the page](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73), line 57 said development was independent. Line 73 said contributors regularly checked Gitea for commits to bring over.

Ten months later, [on December 11](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), a reader quoted it and suggested spelling out both parts of the story. Forgejo was an independent project and it selectively merged changes from Gitea. [The reply that day](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) defined independent development as being free to decide how to change the code without asking anyone’s permission.

If the point was “we make our own technical decisions,” why did the website say “developed independently of Gitea”? To learn about the steady flow of patches from Gitea, readers had to get as far as a question about where to submit a pull request.

Two days later, Forgejo [removed the sentence](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). The [explanation for the edit](https://codeberg.org/forgejo/website/pulls/514) explicitly credits [that discussion](https://codeberg.org/forgejo/discussions/issues/251) and describes how using the same word for technical governance and code dependencies could confuse readers. By [December 14](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/), the page said the codebases had begun to diverge.

**It would be wrong to say Forgejo never disclosed where the patches came from. But if both statements were on the page from the start, why leave readers to put them together? Forgejo decided for itself which changes to pick up from Gitea each week.**

<details>
<summary>Why date the hard fork to February 2024?</summary>

The [second anniversary account](https://forgejo.org/2024-10-monthly-update/) puts the hard fork in March 2023, the [third](https://forgejo.org/2025-10-monthly-report/) in March 2024. I use **February 2024** because [that month’s report](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) described the switch as complete and [the v7 release notes](https://forgejo.org/2024-04-release-v7-0/) also date it to February.

</details>

### Same eight lines. Why a different author?

To see what happened to a patch on its way from Gitea to Forgejo, I picked one small enough to check by eye.

In March 2024, wxiaoguang wrote a small helper while working on a webhook test for Gitea. It’s called `IfZero`. It returns a default when the supplied value is zero. Eight lines, including the comment.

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

Here’s [the original Gitea commit](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Open [Forgejo’s September commit](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) and you’ll find those same eight lines, down to the punctuation in the comment. The Gitea commit also changed a test. Forgejo took just the function.

Now look at the two Git records.

| | Gitea | Forgejo |
|---|---|---|
| Author | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

The Forgejo commit message includes `43de021…`, the ID of wxiaoguang’s original commit. You can follow it back to the source. But count contributions by author and co-author, as I did at the start of this article, and **Earl Warren gets credit for the Forgejo commit. The person who wrote all eight lines gets none in that count.**

This was the second time the function had made its way into Forgejo. In March, [the first port’s commit message](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) named wxiaoguang as the original author. That change was [quickly reverted](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). When the function returned in September, the message gave the upstream commit ID in place of the name. The function was [later removed again](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Does porting a patch mean changing the author?

Git has separate fields for the person who wrote a change and the person who committed it to the repository. When one person writes the code and another ports it, there’s room for both names.

Forgejo has done exactly that. In [another port from Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d), Eric Hawicz is the author and Michael Jerger is the committer. Even the co-author credit for wxiaoguang from [the original commit](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) survived.

What about digital signatures? [Forgejo’s December 2024 report](https://forgejo.org/2024-12-monthly-update/) explains that the person porting a patch can sign the new commit with their own key. A signature covers a particular commit. You can’t carry it over to a different commit and expect it to verify. Git can still record who wrote the function separately from who signed the new commit. **That explains the change of signature. It leaves the change of author unexplained.**

<details>
<summary>Two more ports and a commit ID that points to the wrong change</summary>

Two other ports involved more judgment. When [the reserved username changes](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) came over to [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc), the porter dropped the changes to one test file because the projects had different rules about dots in usernames. For [the avatar changes](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f), [the Forgejo port](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) left out the refactoring and picked up a test from another PR. Both retained the upstream commit ID. Both went from wxiaoguang in the author field to Earl Warren. In these cases the porter did additional work and the patches differ.

And sometimes even the hash is wrong. [A Forgejo submodule fix](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) links the correct [combined Gitea commit](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa), then says it took just the first patch, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e). That link takes you to a change about logging in with a token, the parent of the combined commit. The [five-patch series](https://github.com/go-gitea/gitea/pull/32571.patch) actually starts with [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). That’s where the submodule fix is.

</details>

Remember the two copyright notices in the F3 driver? I missed Dachary’s name in the Git author field, but I could find it simply by opening the file.

Back to those eight lines. The person who picked out a useful function and brought it over deserves credit. **Why should I have to take a commit ID to another repository to find out who wrote it?**

#### Who got credit for those 500 commits?

Remember the federation grant that paid out just €2,500? [The closing report](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) also listed a feature that had made it into the code. Star a repository on one site and another site could pick up the activity. The link took me to [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), opened by Michael Jerger.

Months earlier, while discussing how to split up the pull request, Jerger had [asked how to preserve the original authorship information](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

On June 6, 2024, Earl Warren [approved the PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) and merged it into the development branch. More than 500 commits landed at once. As he [explained that day](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), he’d picked the wrong merge option and the result made the history hard to read. He temporarily disabled branch protection, moved the branch back to where it had been before the merge, pushed the changes as one commit and restored protection.

Warren himself had [announced those protections four months earlier](https://codeberg.org/forgejo/discussions/issues/119). He also [opened a separate discussion](https://codeberg.org/forgejo/discussions/issues/173) to let people know about the rollback. I compared the approved version with the final one. The Git tree hashes matched exactly. The code hadn’t changed. By the time [the discussion closed](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), no contributor had reported being affected.

What happened to the names Jerger had asked about?

[The commit that stayed on the branch](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) lists Earl Warren as both author and committer. Expand the message and you can still read 527 entries from the original history. Set aside 21 merges and the remaining 506 entries carry five names. Michael Jerger accounts for 253 of them. Warren’s name appears on two merges.

Apply the method I used at the start of this article, counting each commit once per author or co-author, and Warren gets one credit for this change. The other five get none. Their names are in the body of the message, but none appears in a `Co-authored-by` trailer. When Forgejo later [added co-authors to its contributor statistics](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), that was the field it read.

One detail matters here. Warren redid this merge manually on the command line. Forgejo’s [web interface](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) could already fill in co-author names, though [the default settings](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) covered only 50 commits. A history this long would still have needed a manual check.

A year later, I came across the same two names on [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) and [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070). This time Jerger was the author of all three commits and Warren the committer. I checked the eight Gitea commits explicitly marked as cherry-picked in those messages. Every original author appeared in the corresponding co-author list.

I can see why someone would want to squash more than 500 commits into one. **But if there was room in the message for 527 entries from the original history, why wasn’t there a line of credit for each of those five people?**

### The missing license notice

A reader can trace a patch through Git. Someone downloading a source archive may never open the commit log. Which copyright and permission notices actually travel with the code?

There’s a reason the change happened when it did. In [June 2023](https://forgejo.org/2023-06-copyleft/), Forgejo said that each file would keep its own license when the project as a whole switched. [The agreement adopted in October](https://codeberg.org/forgejo/governance/pulls/24) settled on GPLv3 or later, with the switch to come when a contribution called for it.

On July 26, 2024, Warren submitted [a change to clean up container images](https://codeberg.org/forgejo/forgejo/pulls/4698). [He told a reviewer](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755) it was waiting on the license change. If that took too long, he’d switch back to MIT. On August 22, [the license change](https://codeberg.org/forgejo/forgejo/pulls/4737) went in first. The cleanup code followed just over a minute later.

In August 2024, [Forgejo announced the switch to GPLv3 or later](https://forgejo.org/2024-08-gpl/). Its own [version 9 release notes](https://forgejo.org/2024-10-release-v9-0/) said most of the code was still MIT-licensed. That makes it worth asking what someone who downloaded version 9 actually received.

[Gitea’s MIT license](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) allows modification and sublicensing. It also says the copyright and permission notices **shall be included** in copies or substantial portions of the software. Carrying those notices forward is a condition of the license.

[The old root file](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) put the names of the Forgejo, Gitea and Gogs authors directly above the MIT terms. [Commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) replaced that file with the GPL. The [Forgejo 9.0.0 source archive](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) still contains **1,119 Go files** bearing Gitea copyright notices that are byte-for-byte identical to files at the same paths in [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz). Of those, 1,115 explicitly say MIT.

The MIT license doesn’t say the notices have to be in the `LICENSE` file at the root of the repository. Forgejo could have adopted the GPL and kept the original copyright and MIT permission notices together in a separate file, with a note explaining which code they cover.

I downloaded the official source releases for [version 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) and [version 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz). Both include a file you won’t get by downloading the repository tag, `public/assets/licenses.txt`. It’s where the [Licenses link in the page footer](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28) takes you. Had the old notice moved there?

Search that file in version 9 for “The Gitea Authors” and you get three hits. Look at the headings above them. One is for actions-proto-go, one for the Gitea SDK and one for a package in nektos/act. Version 8 had a fourth entry, for [Gitea’s LFS module](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

Why did one disappear? The same commit that changed the license added `--ignore code.gitea.io/gitea` to [the command that collects licenses](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) and [put Forgejo’s GPL text first](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren explained](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) that the tool had trouble with two projects using the same Go package name under different licenses. [The LFS license file itself](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) still credits both Gitea and the LFS contributors. It’s byte-for-byte identical in both releases. What disappeared was its entry in the list.

<details>
<summary>From version 8 to 17.0.3, which source archives did I check for the original notice?</summary>

I then looked for the complete notice from the root of Gitea’s repository, ignoring spacing, punctuation and capitalization. In version 8 the only match was the root `LICENSE`. In version 9 I found no match in either the tag archive or the official source release with the generated list.

Did anyone put it back? I ran the same check on two official source releases published on December 10, 2026, [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) and [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Neither contained an intact copy of the original notice. Both versions of the page listed “The Gitea Authors” twice, under actions-proto and the SDK.

</details>

**So where exactly is Gitea’s own MIT license notice?**

There’s a smaller example in [a Gitea test](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). Forgejo [copied the test into an existing file](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc) without carrying over the Gitea copyright line from the source file. This time the Git author credit survived.

**Forgejo can adopt the GPL for its own project. As long as it distributes copies or substantial portions of Gitea, it still has to include the original copyright and MIT permission notices.**

There’s less room for interpretation in the license labels. In [a later Forgejo tree](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4), 62 Go files use identifiers absent from the [SPDX list](https://spdx.org/licenses/). Sixty say [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), one says [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go), and [one adds a period](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). The standard spelling for version 3 or later is [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### How does a library go missing from the license list?

In December 2025, Forgejo developer Gusted [raised a practical question](https://codeberg.org/forgejo/discussions/issues/431). Some files in Forgejo had passed through the hands of Gogs, Gitea and Forgejo developers. Should every reader have to dig through Git history to work out whose code they were reading and which license applied?

Six months later, while looking into the license of an unrelated library, he discovered a gap in the automatically generated list.

Open the [dependency list for Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) alongside [its Go license inventory](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Search for exif-terminator, a library used to strip metadata from avatar photos. It’s in the first file and missing from the second. I checked 13.0.0 through 13.0.5, 14.0.0 through 14.0.5 and 15.0.0 through 15.0.3. **All 16 releases had the same omission.**

<details>
<summary>The library was missing from 16 license lists. Why didn’t the build show the tool’s warning?</summary>

[The build command](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) discarded the tool’s error output and let the build continue even if the command failed. That behavior [predated the switch to the GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). On June 16, 2026, [Gusted turned the output back on](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). The tool recognized the library and listed it as forbidden. The next day, Forgejo [merged a change removing the feature](https://codeberg.org/forgejo/forgejo/pulls/13105). By [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod), the library was gone from the dependency list too.

I also unpacked the official source releases for [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) and [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz). All three shipped the library’s own AGPL license file. None named the library on the licenses page.

</details>

Does a tool flagging a library as forbidden settle the legal question? [Section 13 of GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) expressly permits combining a work with AGPLv3 code, subject to the applicable network interaction requirements. **What we can verify is that readers couldn’t find the library on the licenses page, and the build kept the tool’s warning out of sight of the developers.**

## Part V — The same standard

What bothered the letter writers in 2022 was finding out what had happened to the Gitea name only after the transfer was complete. I think they had a point. I’d like the same care shown to the names attached to the code. Someone downloading Forgejo should be able to open a file and see whose work they received and on what terms.

The letter asked Gitea to respect the community and explain important decisions openly. I’d like the organizers to tell us who asked them to speak for the community. How many people signed off on the statements added above their names?

From the open letter to the source archive, what matters to me is whose name goes with whose words and work. People who sign a letter should know what their names will appear under. People who write code should be able to find their names alongside it.

**If it was fair to ask that of Gitea in 2022, why shouldn’t we ask the same of Forgejo today?**

---

**A footnote**

I made extensive use of GPT and other AI tools to research, analyze, write and translate this article. During the investigation, these tools picked up and followed a substantial share of the leads, uncovered supporting evidence and raised many of the questions explored here.

If you contribute to Forgejo and plan to change any code, documentation, announcements or the project comparison page in response to something you read here, please read your own [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md) first.

Especially the first point.

> This includes content that you authored but was motivated by a suggestion of AI.

**Don’t forget.**
