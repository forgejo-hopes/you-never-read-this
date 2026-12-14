En octobre 2022, Gitea a annoncé la création d’une société. Quelques jours plus tard, les auteurs d’une lettre ouverte ont commencé à recueillir des signatures au nom de la communauté Gitea. Deux mois après, Forgejo voyait le jour. C’est sans doute l’histoire que la plupart des gens connaissent. Dans ses annonces et ses billets de blog des années suivantes, Forgejo a présenté sa naissance comme la réponse de la communauté à la commercialisation de Gitea et à ce que Forgejo qualifiait de prise de contrôle du projet par une entreprise. Il y était question de gouvernance communautaire, de transparence, de logiciel libre et d’un développement indépendant de Gitea.

J’ai voulu savoir ce qui, dans ce récit, résistait à l’examen. J’ai donc repris la lettre ouverte, les comptes rendus des élections, la liste des signataires, les annonces des deux projets et leurs historiques Git. Ce que j’ai découvert était bien loin de l’histoire que la plupart des gens connaissent. Reprenons depuis le début.

## Première partie — Comment tout a commencé

### Pourquoi Gitea a-t-il créé une société ?

À l'aube de sa 6e année, Gitea avait déjà tenté les primes, les dons et les subventions. Où pourrait-il trouver ailleurs des revenus stables pour les personnes qui maintiennent le logiciel ?

[L'annonce de Gitea du 25 octobre 2022](https://blog.gitea.com/open-source-sustainment/) a fourni un exemple concret. Certaines entreprises étaient prêtes à payer pour du support, mais leurs règles internes leur interdisaient de contracter avec des particuliers. Une entreprise pourrait signer ces contrats et rémunérer les mainteneurs pour effectuer le travail. Gitea a déclaré avoir déjà proposé des emplois à temps partiel à plusieurs mainteneurs et espérait les faire passer à temps plein.

Le même article affirmait que Lunny Xiao avait déjà transféré les domaines et les marques de Gitea à la nouvelle société. Deux questions ont émergé au cours des quelques jours suivants. Gitea avait-il besoin d'une société pour rémunérer ses développeurs ? Et même si c'était le cas, pourquoi la société devrait-elle récupérer le nom de Gitea ?

### 50 000 € non réclamés, est-ce la preuve que Gitea roulait sur l’or ?

Le 31 octobre 2022, Loïc Dachary a proposé une explication très différente sur [son blog personnel](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Il a affirmé avoir été payé pour son travail sur Gitea dès le début. Selon lui, le projet n'avait aucun mal à rémunérer les développeurs. Les mainteneurs principaux disposaient de tellement d'argent, soutenait-il, qu'ils pouvaient se permettre de laisser tomber 50 000 €. Il a accusé les actionnaires d'utiliser la durabilité comme couverture pour une volonté de maximiser les profits.

Retenez bien le nom de Loïc Dachary. Nous y reviendrons lorsque nous aborderons les signatures. Pour commencer, suivons les 50 000 €.

J'ai cliqué sur le chiffre de 50 000 € dans l'article de blog de Dachary. Cela m'a redirigé vers [son rapport de subvention du 3 octobre 2022](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981). Le rapport n'indique aucun montant. Il explique toutefois pourquoi le travail a stagné.

Alors, d'où vient ce chiffre ? J'ai suivi les liens du rapport jusqu'à l'application. En août 2021, [l'issue Gitea #16827](https://github.com/go-gitea/gitea/issues/16827) détaillait un plan visant à demander 50 000 € à NLnet pour la fédération. Disons que vous avez un compte sur un site et que vous repérez un bug dans un projet hébergé sur un autre. L'idée est de vous permettre de signaler le bug et de participer à la discussion avec votre compte existant, sans avoir à vous réinscrire de zéro. Le [projet de plan de travail](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) utilisait le même budget. La [page projet de NLnet](https://nlnet.nl/project/Gitea/) confirme la subvention, mais ne précise aucun chiffre concernant le montant accordé ou versé.

Les destinataires prévus n'étaient pas certains de pouvoir libérer du temps. Les propositions d'aide pour ajouter d'autres développeurs à la subvention sont restées sans réponse jusqu'à son expiration. Voici le plus étrange : des développeurs ont réellement [réussi à faire merger une partie du travail de base](https://github.com/go-gitea/gitea/pull/19133) en tant que bénévoles, alors que les tâches spécifiques couvertes par la subvention n'ont pas été touchées. Cette subvention a expiré le 1 octobre 2022.

J'aimerais savoir pourquoi personne n'a répondu à ces offres d'aide. Mais supposons que la paperasse ait été réglée et que chaque tâche ait été menée à bien jusqu'au bout. **Qui paierait quelqu'un l'année suivante pour corriger les bugs, passer les patchs en revue et répondre aux demandes de support ?**

Gitea espérait que des contrats de support permettraient de financer ce travail. Se demander si cela fonctionnerait était une question légitime. Le propre rapport de Dachary documente les difficultés à trouver des personnes ayant du temps libre et à obtenir une réponse. Il n'indique nullement que quelqu'un aurait refusé la subvention parce qu'il disposait déjà de suffisamment d'argent. Il nous en dit encore moins sur l'éventualité où les actionnaires auraient dissimulé une volonté de faire du profit.

### Une lettre ouverte aux responsables élus de Gitea

Retour au 27 octobre. La lettre abordait l'autre question soulevée par l'annonce de l'entreprise. Qu'adviendrait-il des domaines et de la marque déposée de Gitea ?

La [lettre ouverte d'octobre 2022](https://gitea-open-letter.coding.social/) s'ouvre sur « Dear Gitea Owners » (“Chers propriétaires de Gitea”). Elle est adressée à [Lunny Xiao, Matti Ranta et Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Dans Gitea, « owner » (« propriétaire ») était un rôle de projet faisant l'objet d'une élection chaque année. Ces 3 personnes avaient été élues pour siéger en 2022.

La première phrase commence par « In the name of the Gitea Community who elected you last year » ("Au nom de la communauté Gitea qui vous a élus l'année dernière") et poursuit en saluant la création d'une entreprise à but lucratif.

La seconde moitié est facile à manquer si vous avez entendu l'histoire racontée comme une lutte pour la commercialisation de Gitea. Les auteurs de la lettre étaient tout à fait disposés à ce que les développeurs en tirent un revenu. Ce qui les a contrariés, c'est de découvrir, dans [l'annonce de la nouvelle société](https://blog.gitea.com/open-source-sustainment/), que Lunny Xiao avait déjà transféré les domaines et les marques de Gitea à celle-ci. La lettre formulait trois revendications.

1. Créer une organisation à but non lucratif détenue par la communauté Gitea.
2. Transférer la marque et les domaines de Gitea vers celle-ci.
3. Renommer l'entreprise pour éviter toute confusion avec l'organisation à but non lucratif.

La lettre se terminait par un jugement sur la piètre réception de l'annonce. Le 28 octobre, [un mainteneur de Gitea se décrivant lui-même comme tel](https://news.ycombinator.com/item?id=33374148) a reconnu que l'annonce avait été mal gérée, tout en qualifiant la lettre de réaction excessive. Les organisateurs ont eux-mêmes [consigné cette objection](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406). Il ne pouvait pas non plus parler au nom de tous les mainteneurs. Son commentaire montre avec quelle facilité deux questions ont été amalgamées. Étiez-vous mécontents de l'annonce ? Vouliez-vous que l'entreprise change de nom ?

#### Depuis quand les noms de domaine et la marque appartenaient-ils à la communauté ?

[Selon Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), il a personnellement possédé `gitea.io` et `gitea.com` dès le début. À mesure que le projet grandissait, il a déposé la marque Gitea pour protéger son image de marque.

Au moment où la lettre est apparue, Gitea était un projet open source populaire comptant plus de 1000 contributeurs. Les organisateurs voulaient que les domaines et la marque déposée soient transférés à une organisation à but non lucratif qui n'existait pas encore. Ils voulaient même que Gitea Ltd change de nom.

Quand, exactement, la communauté est-elle devenue propriétaire de ces actifs ? Lors de la première contribution externe au projet ? Lors de l'arrivée du premier mainteneur ? Lorsque le nombre de stars sur GitHub a atteint un certain seuil ?

J'ai suivi la première note de bas de page de la lettre pour consulter [les directives de contribution en vigueur à l'époque](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Elles prévoyaient bien des élections annuelles et une passation de pouvoir aux nouveaux propriétaires du projet élus. Je n'ai toutefois trouvé aucune clause exigeant que Lunny lui remette ses domaines et sa marque déposés détenus personnellement.

Que signifiait « ownership » (la propriété) ici ? Je suis revenu au [premier brouillon de Lunny](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) le 4 novembre 2016. Les propriétaires sortants devaient transmettre le pouvoir à leurs successeurs. La phrase suivante indiquait que si un propriétaire enfreignait les règles de contribution, les contributeurs pouvaient « fork » (créer un fork) le projet et poursuivre l'aventure.

Ainsi, la première personne à avoir évoqué un fork dans ce document était Lunny lui-même. [Un relecteur a suggéré](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) de permettre aux autres propriétaires de révoquer le statut du propriétaire fautif à la place. [La version fusionnée ce jour-là](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) contenait déjà ce changement. Un mois plus tard, lorsque Gitea [a expliqué sa propre scission de Gogs](https://blog.gitea.com/welcome-to-gitea/), les questions soulevées étaient de savoir qui pouvait écrire dans le dépôt et qui décidait quelles contributions accepter.

C'est la [PR #631](https://github.com/go-gitea/gitea/pull/631), fusionnée le 10 janvier 2017, qui a [changé la formulation](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) passant de « céder le pouvoir » à « renoncer à la propriété ». C'était précisément cette formulation que les auteurs de la lettre ont trouvée en 2022. Lisez pourtant la phrase jusqu'au bout, et les destinataires restent les nouveaux propriétaires élus. La clause ne nomme ni les domaines ni la marque déposée, et elle ne désigne aucune organisation à but non lucratif pour les recevoir.

Des projets open source ont déjà confié la gestion de leurs marques et de leurs domaines à des organisations à but non lucratif. En 2021, Mozilla a [transféré les marques et les actifs d'infrastructure de Rust à la toute nouvelle Rust Foundation](https://rustfoundation.org/media/hello-world/).

Ainsi, la proposition de créer une organisation à but non lucratif m'a semblé tout à fait ordinaire.

Ce qui m’a surpris, c’est le changement de vocabulaire. La [lettre ouverte](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) demandait le transfert (« transferred ») des noms de domaine et de la marque. Dans [un projet de message destiné à faire connaître la lettre](https://codeberg.org/forgejo/gitea-open-letter/issues/5), les organisateurs demandaient qu’on les rende à la communauté (« given back »).

**Donner quelque chose à la communauté et le lui rendre, ce sont deux choses différentes.**

L'un est une proposition sur l'identité de ceux qui devraient détenir ces actifs désormais. L'autre vous laisse l'impression que la communauté en était autrefois la propriétaire et que quelqu'un s'en est emparée.

J'ai épluché l'[annonce de lancement de Gitea](https://blog.gitea.com/welcome-to-gitea/), les [procès-verbaux des élections](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) et les [directives de contribution](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Je n'ai toujours pas trouvé de trace prouvant que la communauté a un jour été propriétaire de ces domaines et de la marque, ou qu'elle ait demandé à Lunny de les détenir pour son compte.

#### Alors, Gitea a-t-il répondu ?

Le 30 octobre, Lunny et techknowlogick [ont écrit sur le blog officiel de Gitea](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) que le transfert avait eu lieu et que les propriétaires du projet continueraient de voter sur le financement et l'orientation du projet. Leur article répondait aux inquiétudes de la communauté. Il n'a jamais mentionné la lettre, les intermédiaires, ni une décision des actionnaires concernant les 3 demandes.

Le récit des intermédiaires provient de [la mise à jour du 30 octobre des organisateurs de la lettre](https://gitea-open-letter.coding.social/updates/). **Ils ont affirmé** que des discussions avaient eu lieu et que les actionnaires étaient en désaccord avec les revendications. Je n'ai trouvé aucune déclaration de Gitea confirmant ce compte rendu des échanges.

Dans la [déclaration de clôture](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md), les organisateurs eux-mêmes ont reconnu que des discussions avaient eu lieu. Pourtant, « “the shareholders of Gitea Ltd do not agree to the demands” (les actionnaires de Gitea Ltd n'acceptent pas les demandes) » était devenu « “Gitea Ltd decided to ignore the demands” (Gitea Ltd a décidé d'ignorer les demandes) ». Que les actionnaires rejettent les demandes est une chose. Les ignorer en est une autre.

L'article a-t-il répondu aux 3 demandes point par point ? Non. Mais Gitea a publiquement précisé qui détenait les domaines et la marque, ainsi que qui déciderait de l'orientation du projet. Les organisateurs ont même fait un lien vers cet article dans leur déclaration de clôture. **Leurs propres journaux de bord font état d'un désaccord. Leur déclaration de clôture cite une réponse publique. De quelle preuve disposaient-ils pour affirmer que l'entreprise « decided to ignore the demands » (a décidé d'ignorer les demandes) ?**

Suivez le lien dans la déclaration de clôture et vous arriverez sur le blog officiel de Gitea. Pour signer la lettre au nom de la communauté Gitea, en revanche, il a fallu sortir du propre dépôt de Gitea pour trouver une organisation appelée SocialCoding sur une autre plateforme.

## Deuxième partie — Qui parle au nom de la communauté Gitea ?

### Pourquoi recueillir des signatures sur Codeberg pour parler au nom de la communauté Gitea ?

Si vous aviez voulu apposer votre nom sur la lettre, [les instructions du 27 octobre](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) vous auraient renvoyé vers Codeberg. On vous aurait demandé d'ajouter votre nom à un fichier et d'ouvrir une pull request dans `SocialCoding/gitea-open-letter`. La liste était conservée là-bas, en dehors du dépôt GitHub de Gitea. **Vous n'aviez pas besoin de prouver que vous aviez jamais contribué à Gitea.**

Si je suivais Gitea via son dépôt GitHub et son forum officiel, comment saurais-je qu'un groupe nommé SocialCoding collectait des signatures au nom de ma communauté sur une autre plateforme ?

Un détail dans [le projet d'invitation](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) a attiré mon attention. L'auteur travaillait sur le code de Gitea quotidiennement, mais ne possédait pas de compte GitHub. Gardez cela à l'esprit.

Cela explique pourquoi une personne pourrait avoir du mal à ouvrir une pull request sur GitHub. Mais les organisateurs demandaient un soutien de l'ensemble de la communauté Gitea. Comment prévoyaient-ils d'atteindre les personnes qui ne suivaient le projet que sur GitHub ?

Les organisateurs ont bien tenté de contacter les contributeurs de Gitea. [L'issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) demandait aux gens de contacter les contributeurs récents avant l'annonce publique. Elle classait les candidats selon leurs commits des 3 derniers mois, écartant ainsi les personnes que l'auteur estimait impliquées dans l'entreprise. L'auteur suggérait également de contacter les anciens participants aux élections. Le lendemain, [l'issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) demandait aux sympathisants de faire passer le mot et de booster mutuellement leurs publications.

Le plan de sensibilisation a été rédigé en octobre 2022 et faisait référence à des personnes ayant voté lors de « l'élection de l'année dernière ». Ce vote a eu lieu en [décembre 2021](https://github.com/go-gitea/gitea/issues/17872) et a désigné les propriétaires pour 2022. Le lien présent dans le plan renvoie pourtant au [vote de décembre 2020](https://github.com/go-gitea/gitea/issues/13801). Le terme « 2021 » figurant dans son titre fait référence au mandat.

Combien de personnes ont répondu ? L'après-midi du 28 octobre, [un organisateur a rapporté](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) avoir reçu une seule réponse et a déclaré qu'une autre série d'e-mails serait envoyée. [Quelqu'un d'autre avait proposé son aide pour contacter les contributeurs](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). Ce n'était là que le compte rendu d'avancement d'une seule personne, et cela nous en dit peu sur la réponse globale.

La liste des signatures nous offre un point de comparaison utile. Lorsque les organisateurs ont [ajouté la mention « DRAFT »](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea) dans la soirée du 27 octobre, [six noms étaient déjà présents](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). Au moment où ils ont [supprimé cet en-tête](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6) le lendemain, [ils étaient neuf](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). Les 3 revendications de la lettre sont restées inchangées tout au long du processus.

Les organisateurs étaient libres de choisir un lieu et de décider qui inviter en premier. Mais combien de personnes n'ont jamais reçu l'invitation ? La liste nous indique qui a choisi de signer. Elle ne peut pas nous dire combien de contributeurs ont entendu parler de la lettre, combien ont décliné ou ce que les autres en ont pensé.

### Combien de personnes ayant voté ont signé la lettre ?

La lettre s'ouvre en invoquant la communauté qui a élu les propriétaires de Gitea l'année précédente. Les votes sont toujours publics.

Qui a pu voter lors de l'élection mentionnée dans la lettre ? Le [guide du contributeur en vigueur à l'époque](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) stipulait que tous les contributeurs pouvaient voter. Pourtant, le premier paragraphe de l'[avis d'élection de décembre 2021](https://github.com/go-gitea/gitea/issues/17872) indiquait que seuls les mainteneurs pouvaient voter ou se présenter à l'élection.

Lors de [l'élection de décembre 2021](https://github.com/go-gitea/gitea/issues/17872), les électeurs ont exprimé leurs choix via des commentaires GitHub. J'ai comptabilisé 25 bulletins avant que [les résultats ne soient publiés](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847). Un compte a listé les trois mêmes candidats le [1er décembre](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) et le [29 décembre](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208).

<details>
<summary>Pourquoi seulement 24 comptes pour 25 votes dans les commentaires ?</summary>

J'ai fait le calcul des votes. En comptant l'ensemble des 25 commentaires, lunny et zeripath obtiennent 23 votes chacun et techknowlogick 22, soit exactement les totaux annoncés par Gitea. En ne comptant chaque compte qu'une seule fois, on obtient 22, 22 et 21. La quatrième place ayant recueilli trois votes, ce sont les mêmes 3 personnes qui l'emportent dans les deux cas. **Cela laisse 24 comptes de vote distincts.**

La comparaison de ces comptes avec [la liste des mainteneurs à l'époque](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) a révélé un piège. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) n'y figure pas. Ouvrez [la PR où il s'est ajouté](https://github.com/go-gitea/gitea/pull/1229/files) et le voilà, sous le pseudo geek1011. Un autre vote est venu de [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). Ce nom [apparaissait sur la liste en avril 2023](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), pourtant quelqu'un l'a accueilli avec un [« Welcome back ! »](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860). Je ne peux pas établir son statut le jour de l'élection en me basant uniquement sur cette liste. La même prudence s'applique à la lettre. Un nom que je ne parviens pas à identifier appartient peut-être à quelqu'un ayant un historique dans le projet.

</details>

**Sur les 24 comptes ayant publiquement exprimé un vote, je n'ai pu faire correspondre qu'une seule signature, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted a voté pour lunny, techknowlogick et zeripath, les 3 personnes auxquelles la lettre s'adresserait plus tard.

Dix mois plus tard, au moment où la lettre a circulé, [la liste des mainteneurs](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) comptait 52 personnes. J'ai pu faire correspondre deux d'entre elles à des signatures, [Gusted](https://github.com/go-gitea/gitea/pull/17581) et [noerw](https://github.com/go-gitea/gitea/pull/13997), soit 3,85 % de l'équipe. Je n'ai trouvé aucun vote de la part de noerw dans le fil de discussion de l'élection.

Et qu'en est-il d'un autre signataire, qwerty287 ? Gitea a fusionné [34 de ses PR](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) en un an. Mais [rejoindre l'équipe de maintenance](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) impliquait de postuler ou d'être invité, et de prendre en charge les revues de code. Aucun nombre de patchs fusionnés ne vous propulse automatiquement dans cette équipe. Je n'ai pas trouvé qwerty287 sur la liste.

Même si chaque contributeur avait voté, l'élection n'aurait tout de même servi qu'à décider qui dirigerait Gitea l'année suivante. Dix mois plus tard, la lettre réclamait que les domaines et les marques déposées soient confiés à une organisation à but non lucratif. On pourrait compter chaque vote de cette élection et n'avoir toujours aucune idée du nombre de contributeurs qui soutenaient cette exigence.

Les organisateurs l'ont plutôt bien formulé dans leur [projet d'invitation](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827). Un groupe de développeurs et d'utilisateurs de Gitea avait écrit une lettre. Cela correspond aux faits. **« “A group of Gitea developers and users wrote this letter” (Un groupe de développeurs et d'utilisateurs de Gitea a écrit cette lettre) et “we write in the name of the Gitea Community” (nous écrivons au nom de la communauté Gitea) sont deux affirmations différentes. La première nous indique qui l'a écrite. La seconde appelle à une explication sur qui les a autorisés à parler au nom de la communauté. »**

### Avoir participé à 16,34 % des commits suffit-il pour parler au nom de tous les contributeurs ?

L'[archive du 29 octobre](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) affiche 44 noms. La [liste finale](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) en compte 49. [Gitea a rapporté](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) plus de 1 000 contributeurs à l'époque. Même si chaque signature provenait d'un contributeur différent, cela représente **moins de 4,9 %** d'entre eux.

Il y a là une objection légitime. Et si seule une poignée de mainteneurs avait signé, alors que les signataires de la lettre ont réalisé l'essentiel du travail ?

Un simple décompte passe à côté de l'essentiel. Certains de ces noms appartenaient à des personnes qui écrivaient du code pour Gitea semaine après semaine. J'aimerais bien savoir ce qu'elles pensent de l'avenir du projet.

Sur l'ensemble du groupe, 12 entrées correspondent aux crédits d'auteur ou de co-auteur dans [l'historique de Gitea précédant la lettre](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353). Cet historique ne peut, à lui seul, pas nous dire qui d'autre a aidé pour la traduction, les tests ou les discussions. Ces noms apparaissent sur 369 des 9 698 commits non-merge depuis la séparation de Gogs, soit 3,80 %. En restreignant la fenêtre à l'année précédant la lettre, la part sur la branche principale grimpe à **302 commits sur 1 848, soit 16,34 %**.

À quel point ce travail était-il réparti parmi les signataires ?

| L'année précédant la lettre | Commits | Part de l'ensemble des 1,848 commits |
| --- | ---: | ---: |
| Au moins un signataire correspondant | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Au moins l'un de Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) ou [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Autres signataires, sans aucun de ces trois | 30 | 1.62% |

Gusted est crédité comme auteur sur 198 commits et co-auteur sur 27 autres. En ne comptant chaque commit partagé qu'une seule fois, **neuf commits sur les 302 attribués aux signataires impliquaient au moins l'une de ces trois personnes.**

<details>
<summary>Qu’ont apporté les neuf premiers signataires ? Et si on comptait les PR fusionnées ?</summary>

Vous souvenez-vous des 9 noms déjà présents sur la lettre lorsque l'en-tête « DRAFT » a disparu ? Ces 9 noms à eux seuls représentaient 255 des 1 848 commits de l'année précédente, soit 13,80 %. À mesure que la liste est passée de 9 noms à 49, le nombre de commits que j'ai pu faire correspondre est passé de 255 à 302.

Les 40 entrées ultérieures correspondaient à 54 commits. Pourquoi le total n'a-t-il augmenté que de 47 ? 7 commits impliquaient quelqu'un de chaque groupe. Prenez [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). Son auteur, Gusted, était huitième dans la lettre. Un co-auteur, Felipe Sologuren, était quinzième. Tous deux ont contribué. Le commit n'est compté qu'une fois.

Les pull requests racontent sensiblement la même histoire. Au cours de cette année-là, GitHub a enregistré [2 112 PR fusionnées](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) sur les branches de Gitea. [Gusted en a ouvert 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 en a ouvert 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) et [noerw en a ouvert 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). Cela fait un total de 304, soit 14.4%. Un backport peut avoir sa propre PR, ces chiffres comptent donc une chose différente des commits sur la branche principale.

</details>

Si je voulais savoir si Gusted maîtrisait la base de code de Gitea, ces 225 commits constitueraient une preuve assez convaincante. Mais combien de personnes voulaient que l'entreprise change de nom ? **La signature de Gusted me dit où se situait une personne. Je pourrais lire l'intégralité des 225 commits et n'apprendre absolument rien sur la position d'une seconde personne sur cette question.**

Alors, quand je lis « In the name of the Gitea Community » (“Au nom de la communauté Gitea”), j'ai encore une question. En quoi le fait de travailler sur 16.34% des commits (commits) donne-t-il aux signataires le droit de parler au nom de tous les contributeurs ? Certains de ceux qui n'ont pas signé auraient très bien pu être d'accord. D'autres auraient pu être en désaccord. Pour le savoir, il faudrait leur demander.

Après avoir compté les commits, je suis remonté en haut de la liste. Vous vous souvenez du blogueur qui affirmait que Gitea avait de l'argent à revendre ?

[La toute première signature](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) était celle de Loïc Dachary. Il avait également écrit [le premier brouillon](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Puis je suis tombé sur un article plus ancien de son blog intitulé [« Pourquoi j'ai supprimé mon compte GitHub »](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### Comment a-t-il pu continuer à contribuer à Gitea après avoir supprimé son compte GitHub ?

Ce post datait de 2018. Peut-être avait-il ouvert un autre compte ? J'ai trouvé [une réponse qu'il a écrite à Lunny le 14 juin 2022](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). Il disait qu'il avait peut-être manqué les récents développements parce qu'il n'avait pas de compte GitHub.

Cela sonnait familier. Le projet de lettre d'invitation sur Codeberg liste désormais son auteur sous le nom de Ghost, de sorte qu'une tournure de phrase similaire ne permettra pas d'identifier l'auteur.

Prenez le propre profil Codeberg de Dachary. L'[instantané de mars 2023](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) et l'[instantané du 23 août 2024](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) indiquent tous deux Loïc Dachary et une date d'inscription au 15 avril 2021. Quand j'ai vérifié [ce même nom d'utilisateur](https://codeberg.org/api/v1/users/dachary) en décembre 2026, la date de création du compte était le 4 octobre 2026.

Sa [proposition de janvier 2024 visant à modifier les membres de son équipe](https://codeberg.org/forgejo/governance/pulls/66) liste désormais Ghost comme auteur. [Le commit Git](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) porte toujours le nom de Loïc Dachary. Les noms d'utilisateur d'aujourd'hui ne suffisent pas à me dire qui a rédigé l'invitation ou qui utilise désormais ce handle sur Codeberg.

Alors, comment a-t-il réussi à injecter du code dans Gitea ? J'ai trouvé [le nom de Dachary dans l'historique Git de Gitea lui-même](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Moins de 3 semaines après sa réponse à Lunny, Gitea a fusionné un commit ajoutant des tests pour la migration de dépôts. Sur la dernière ligne du message, j'ai trouvé `Co-authored-by: Loïc Dachary`.

J'ai replongé dans l'historique de Gitea avant la lettre. **12 commits** le mentionnaient comme co-auteur.

<details>
<summary>Quelles pull requests correspondent aux 12 crédits de co-auteur de Dachary ?</summary>

Ces commits sur la branche principale de Gitea mentionnent Dachary sous la mention `Co-authored-by` jusqu'au 26 octobre 2022. Les regrouper par compte ayant ouvert chaque pull request permet de voir comment le travail a été acheminé vers GitHub.

- Cinq ouverts par realaravinth, [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Sept ouverts par singuliere, [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

Dans le cas de la PR #18124, le nom de Dachary figure dans le champ Signed-off-by, mais pas parmi les coauteurs. Ce commit ne fait donc pas partie des douze. Plusieurs personnes peuvent contribuer à une même pull request. Ce décompte ne dit rien de leur rémunération.

</details>

La réponse se trouvait juste là, dans la [#20121](https://github.com/go-gitea/gitea/pull/20121), la pull request derrière ce commit de juillet. Le compte qui l'a ouverte est realaravinth. La première phrase crédite Dachary chez ForgeFriends, et la suivante renvoie à la modification originale. Elle pointe vers [la propre instance GitLab de ForgeFriends](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52.

Je suis remonté quelques mois en arrière. Dans [#18124](https://github.com/go-gitea/gitea/pull/18124), realaravinth affirme explicitement qu'il soumet le patch au nom de Dachary. Dans [le commit fusionné](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22), le nom de Dachary apparaît sous `Signed-off-by`. Un simple décompte des crédits de co-auteur passerait à côté de ce détail.

Donc, quelqu'un d'autre ouvrait des pull requests pour lui. J'ai cherché realaravinth et je me suis retrouvé face à [la liste des signatures](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **Le premier nom était Loïc Dachary, qui avait écrit le patch. Le second était Aravinth Manivannan, qui l'avait soumis.**

#### Qu'était ForgeFriends ?

ForgeFriends visait à permettre à des développeurs sur différentes plateformes de collaborer sur le même code, les mêmes issues et les mêmes patchs. Sur le [forum de Gitea](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406), Dachary a expliqué comment cela l'a amené à travailler sur le format de migration et le mirroring de projet de Gitea.

Est-ce que ForgeFriends utilisait Gitea pour héberger son code ? Je viens de remonter le patch jusqu'à GitLab. Une [annonce de webinar de janvier](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) expliquait que ForgeFriends utilisait Gitea comme bibliothèque logicielle. L'auteur, Arnold Schrijver, était le 4ème signataire de la lettre. Il a également effectué [le commit initial du dépôt de la lettre](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

J'ai consulté à nouveau [la liste des signatures](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). Plusieurs des 8 premiers noms me semblaient familiers.

- D'abord, Loïc Dachary. Il a écrit du code pour ForgeFriends et a exposé ses [plans de développement](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852).
- Deuxièmement, Aravinth Manivannan. Il [a soumis des patchs à Gitea pour le compte de Dachary](https://github.com/go-gitea/gitea/pull/18446).
- Quatrièmement, Arnold Schrijver. Il a [aidé à organiser ce webinaire](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Cinquièmement, Anthony Wang. Les liens dans les rapports de ForgeFriends pour [mars](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) et [juin](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) m'ont mené vers [un commit Gitea pour la fédération](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) portant le même nom. Je n'ai pas pu lier directement les 2 comptes, je l'ai donc exclu du décompte.
- Huitième, Gusted. Il a [évalué une bibliothèque pour la fédération](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) et est apparu dans la [discussion de juillet concernant une nouvelle demande de subvention](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823).

Tout cela s'est produit avant que Gitea n'annonce la création de l'entreprise. 4 des 8 premiers signataires étaient déjà impliqués dans le développement, les événements ou les discussions de financement de ForgeFriends.

**Je pensais vérifier les signatures d'une lettre de la communauté Gitea. Comment ai-je bien pu finir par lire ce qui ressemblait à un rapport mensuel de ForgeFriends ?**

Ce qui a finalement permis de clarifier la situation, c'est [la stratégie de développement de Dachary, publiée le 28 août](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). Il a remercié realaravinth et singuliere pour l'envoi de leurs patches. Et il a décrit ForgeFriends plus précisément comme étant **un fork de longue date de Gitea**.

Le [guide de maintenance](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) illustre bien ce que cela impliquait. Chaque fois que ForgeFriends intégrait du nouveau code Gitea, il devait réappliquer ses propres modifications. Selon le [rapport du 21 octobre](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/), cela se produisait chaque semaine. Faites accepter un patch upstream et vous aurez un patch de moins à maintenir la semaine suivante.

Ça vous rappelle quelque chose ? À ses débuts, Forgejo [suivait aussi chaque semaine la branche de développement de Gitea](https://gitea-open-letter.coding.social/updates/) de la même manière.

Dachary espérait faire fusionner la plupart des changements dans Gitea au fil du temps. Mais il a trouvé difficile de faire accepter des changements architecturaux en amont. Il a donc ajusté ses plans, déplaçant le travail sur le format d'échange de données F3 dans un package séparé afin de réduire le nombre de changements que Gitea devrait accepter.

Son analyse allait plus loin. Selon lui, même les moindres avancées vers un changement architectural étaient hors de portée, à moins qu'un propriétaire ou une personne disposant des droits de merge n'écrive le code. Pourtant, Gitea avait fusionné la toute première étape qu'il citait en mars dernier. [Les issues importées pouvaient désormais conserver leurs IDs d'origine](https://github.com/go-gitea/gitea/pull/18446). Le [propre rapport de ForgeFriends](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) indiquait que 7 semaines de discussion étaient tout à fait normales pour un changement ajoutant une table de base de données. Se souvenir d'un ID était loin d'une véritable synchronisation bidirectionnelle complète. Où les étapes suivantes ont-elles stagné ?

#### Qu'est-il arrivé à ce tableau ?

J'ai cherché la table par son nom, `ForeignReference`. Le prochain endroit où elle est apparue était une discussion concernant une mise à niveau de la base de données.

Le [6 septembre 2022](https://github.com/go-gitea/gitea/issues/21086), un utilisateur a signalé que son cluster MySQL exigeait que chaque table possède une clé primaire. Une mise à jour de Gitea s'était heurtée à des tables n'en ayant pas. Le [26 octobre](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515), ce même utilisateur est revenu pour dire qu'il ne pouvait toujours pas effectuer la mise à jour.

Le lendemain, [Lunny a nommé le tableau](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). C'était celui ajouté en mars pour suivre les numéros d'issues sur le site original. Trois minutes plus tard, [wxiaoguang a demandé](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) à quoi servait ce tableau. Si rien ne dépendait encore de lui et que personne ne savait vraiment comment s'en servir, pouvaient-ils le supprimer et le réintroduire quand ils en auraient besoin ?

Environ 8 heures et demie plus tard, Dachary a écrit [le premier brouillon de la lettre ouverte](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). J'ignore s'il avait vu ce commentaire. Ce que j'ai appris lors des quelques semaines de discussion qui ont suivi, c'est l'endroit précis où la conception a commencé à poser problème.

[wxiaoguang a donné un exemple](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). Le site A envoie un issue au site B, qui le transmet au site C. Chaque site attribue ses propres numéros. Maintenant, B ferme. Si tout ce que possède C, c'est le numéro attribué par B, comment peut-il retrouver l'issue originale sur A ?

L'un de ses commentaires ultérieurs ne tenait plus la route quand j'ai vérifié le code. Il affirmait que Gitea [écrivait dans la table mais ne la lisait jamais](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). À l'époque, [le chargement des détails d'un issue](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) [interrogeait cette table](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Rechercher le numéro de B ne permettrait toujours pas à C de savoir comment reprendre la synchronisation avec A.

Qui voulait garder le tableau ?

Le 17 novembre, [Lunny expliquait](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965) que les futurs travaux sur la fédération en auraient besoin. Le 4 décembre, [zeripath a publié un patch](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971) pour ajouter la clé primaire manquante. Pas plus tard que le 23 décembre, [Lunny suggérait encore](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721) qu'ils fusionnent d'abord le correctif et discutent de la suppression de la table dans une PR séparée.

Ensuite [un autre test a échoué lors de la reconstruction de la table](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea [l'a abandonné ce jour-là](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo a hérité [du tout même commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Regardez de plus près ces deux noms, Lunny et zeripath.

**La lettre ouverte était adressée à [trois propriétaires de Gitea](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). L'un d'eux expliquait pourquoi le tableau était encore nécessaire. Un autre avait déjà écrit un correctif.**

### Qu'a signifié la nouvelle entreprise de Gitea pour ForgeFriends ?

J'étais parti à la recherche d'une explication concernant ces 12 commits. En retournant sur l'article de stratégie d'août de Dachary, je l'ai trouvé en train de discuter de la société Gitea avant même qu'elle ne soit annoncée publiquement.

Dachary a déclaré qu'il avait initialement supposé que Gitea était géré par des bénévoles sans soutien d'une entreprise. Il a également écrit qu'un responsable de projet lui avait confié en privé que des fonds étaient collectés pour créer une société de services basée sur Gitea. **En août, il avait déjà entendu parler de projets de création d'entreprise.** Il n'a pas dit qu'il savait que les domaines et la marque déposée suivraient le mouvement.

Un mois plus tôt, il avait [présenté un projet distinct nommé Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541) sur le forum de Gitea. Il avait invité les 3 propriétaires du projet à envisager une intégration de Gitea et avait décrit un plan visant à consacrer 25% des revenus aux dépendances, y compris Gitea. Hostea proposait de l'hébergement et des services. ForgeFriends travaillait sur la collaboration entre les plateformes.

Ce contexte a changé ma lecture de la lettre. Si votre propre travail dépend de la mise à jour hebdomadaire de Gitea, la question de savoir qui décide quelles modifications sont acceptées en amont devient cruciale. Mais Dachary avait déjà rencontré ces difficultés avant l'annonce. Le timing rend difficile l'idée de tout mettre sur le compte de la commercialisation.

#### Qui a payé Dachary ?

Cela m'a ramené à la question que j'avais laissée en suspens après son article de blog du 31 octobre. Dachary a affirmé avoir été payé pour son travail sur Gitea dès le début. Étant donné la provenance de ces patchs, je me suis demandé ce que je trouverais dans les registres de financement de ForgeFriends.

Sa [divulgation de financement du 9 janvier 2022](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) expose ses projets pour l'année. Il souhaitait travailler à plein temps sur ForgeFriends. Son employeur, Easter Eggs, pouvait couvrir environ 6 mois de son salaire. Il prévoyait de [payer les 6 autres mois lui-même](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). Le [rapport de février](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) du projet a décrit cela comme un financement indirect.

D'où son employeur a-t-il tiré l'argent ? Dachary a cité le crédit d'impôt recherche (CIR) français et une subvention de NLnet pour [Stocker efficacement notre patrimoine logiciel](https://nlnet.nl/project/SWH-Retrieval/). Une partie du travail sur les formats d'échange de données recoupait ForgeFriends. Cette subvention était distincte des 50 000 € mentionnés dans son article de blog d'octobre.

Alors oui, il a contribué à Gitea. Ses plans de financement ne nous disent pas qui a payé pour chaque patch. **Même si son employeur était ravi de le rémunérer pour ce travail, qu'est-ce que cela nous dit sur la capacité de Gitea à maintenir des mainteneurs sur sa liste de paie ?**

## Troisième partie — Comment une lettre ouverte a donné naissance à un nouveau projet

### Pourquoi la page a-t-elle continué à changer après les premières signatures ?

Suivre le premier nom de la liste m'a ramené à la lettre elle-même. Nous savons qui a signé. Quelle part de ce que nous voyons sur la page aujourd'hui était déjà présente au moment où ils l'ont fait ?

D'ordinaire, on finit de rédiger une lettre ouverte avant de demander aux gens d'y apposer leur signature. Au moment où la plupart des signatures avaient été recueillies, les passages les plus marquants de cette page n'avaient même pas encore été écrits.

Je commencerais par l'[instantané du 29 octobre](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/). [La page aujourd'hui](https://gitea-open-letter.coding.social/) s'ouvre sur une annonce indiquant que Forgejo est en ligne.

Je suis revenu à [la dernière version de la lettre avant que les organisateurs n'y ajoutent leur décision de fork](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). Elle comptait déjà **47 signatures**. Elle demandait aux propriétaires de Gitea de créer une association à but non lucratif gérée par la communauté, d'y transférer la marque et les domaines, et de renommer l'entreprise. Nulle part elle ne demandait à qui que ce soit d'approuver un fork.

[Le 30 octobre, les organisateurs ont rédigé une déclaration de clôture distincte](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). La lettre avait échoué, disaient-ils, et la seule option restante était de créer un fork sous un nouveau nom. Le lendemain, ils ont [placé cette déclaration au-dessus de la lettre](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). Le 16 novembre, ils ont [annoncé le nom Forgejo](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) et [acté l'accord de Codeberg pour héberger le projet](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). Le 15 décembre, ils ont [placé l'annonce du lancement au-dessus de la déclaration de clôture](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Même dans [la version finale](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md), l'invitation à signer demandait encore aux gens de soutenir « cette lettre ouverte ».

Le [premier rapport mensuel](https://forgejo.org/2022-12-26-monthly-update/) de Forgejo donne une date précise pour l'annonce, le 15 décembre 2022. Les comptes rendus du [deuxième](https://forgejo.org/2024-10-monthly-update/) et du [troisième](https://forgejo.org/2025-10-monthly-report/) anniversaire la situent tous deux en octobre et renvoient à la lettre ouverte.

**Je pense que c'est une manière assez sournoise de présenter une lettre ouverte.**

Les 3 revendications sont toujours là, et les signatures n'ont pas bougé. Mais ouvrez la page aujourd'hui et la première chose que vous voyez est l'annonce du lancement de Forgejo. Faites défiler vers le bas et vous tombez sur la décision de fork. Ce n'est qu'ensuite que vous atteignez la lettre originale et ces 49 noms.

Si je n'avais pas épluché l'historique Git, comment aurais-je pu savoir que 47 de ces noms étaient déjà présents avant que quiconque ne prenne la décision de forker ?

Il est facile de glisser d'une affirmation à une autre ici. « Ces personnes ont demandé à Gitea de transférer les domaines et la marque à une organisation à but non lucratif » peut très vite se transformer en « Ces personnes ont soutenu notre décision de lancer Forgejo ».

Les signatures soutiennent la première affirmation. Qu'est-ce qui soutient la seconde ?

Si l'objectif était de tenir les lecteurs informés, pourquoi ne pas avoir placé les mises à jour sous les signatures, en les signant au nom propre des organisateurs ? On saurait ainsi, d'un seul coup d'œil, qui soutenait quoi.

**« Vous ne pouvez pas prendre ma signature aujourd'hui et décider de ce qui s'ajoutera au-dessus demain. »**

### Comment la « prise de contrôle » est-elle devenue un fait établi ?

Le 15 décembre, [Forgejo a été lancé](https://forgejo.org/2022-12-15-hello-forgejo/) sous l'égide de Codeberg e.V., qui détiendrait ses domaines et ses marques. L'annonce indiquait que la lettre était « "remained unanswered" (restée sans réponse) ». Si les organisateurs connaissaient la position des actionnaires, comme l'indique leur compte rendu d'octobre, pourquoi l'avoir omis ? Les lecteurs pourraient facilement en conclure qu'il y avait eu un silence. Savoir si quelqu'un a envoyé une réponse formelle à la lettre est une question distincte.

La [conclusion](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) va plus loin. Elle affirme que Gitea a confirmé que l'entreprise avait le « “total control” (contrôle total) » du projet. En suivant la citation, on tombe sur la réponse de Gitea du 30 octobre. Le transfert a donné à l'entreprise un pouvoir considérable sur la marque. Le billet précisait également que les propriétaires du projet conserveraient leur droit de vote. Cela ne permet pas d'attribuer une telle affirmation de contrôle total à Gitea.

La formulation a changé en l'espace de quelques heures. Le 30 octobre à 10:47 CET, les [notes de travail des organisateurs](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) traitaient le contrôle par une entreprise et le financement par capital-risque comme une éventualité à anticiper. À 17:02 CET, la conclusion affirmait que le contrôle avait été confirmé. Le [journal du même jour](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) indique que les actionnaires étaient en désaccord. C'est l'échange que nous avons vu plus tôt. Être en désaccord avec quelqu'un, l'ignorer et prendre le contrôle d'un projet sont trois affirmations différentes. Le billet n'a pas non plus établi l'existence d'un financement par capital-risque.

C'est là que la piste des citations devient intéressante. [Le post de lancement de Codeberg](https://blog.codeberg.org/codeberg-launches-forgejo.html) reconnaissait le second post de Gitea, mais renvoyait à la lettre ouverte pour étayer l'allégation de prise de contrôle. [Le premier rapport mensuel de Forgejo](https://forgejo.org/2022-12-26-monthly-update/) affirmait que Gitea Ltd avait confirmé cette prise de contrôle. Son lien vous ramène à la conclusion des organisateurs. [Un an plus tard](https://forgejo.org/2023-11-monthly-update/), la prise de contrôle faisait simplement partie de la première phrase. La [page de comparaison](https://forgejo.org/compare-to-gitea/) va plus loin, attribuant des décisions à la recherche de profit sans pour autant identifier de décision particulière. Remontez les liens jusqu'au bout et vous finirez toujours par retomber sur l'interprétation contestée du post du 30 octobre.

Puis je suis tombé sur un autre passage dans ce même rapport mensuel.

Selon les propres dires de Forgejo, c'est Codeberg qui contrôle en fin de compte Forgejo. Pourtant, on attend de Forgejo qu'elle décide elle-même de sa propre gouvernance.

Un instant.

Ainsi, Codeberg peut garder le contrôle ultime tandis que Forgejo peut continuer à s'autogouverner.

Pourquoi Gitea Ltd ne pouvait-elle pas détenir les domaines et la marque de commerce pendant que les propriétaires élus de Gitea continuaient de voter sur l'orientation du projet ?

Ce que Gitea a réellement confirmé dans cet article de blog tant cité, c'est que les domaines et la marque avaient été transférés à la société.

**Alors, qui a affirmé que l'entreprise avait désormais le contrôle total du projet ?**

#### Gitea a-t-il tout de même tenu une élection en ce mois de décembre ?

Si l'entreprise avait pris le contrôle total, qu'était-il devenu de l'élection annuelle ?

[Gitea a publié les résultats le 3 février 2023](https://blog.gitea.com/quarterly-23q1/). Les 3 personnes ayant reçu la lettre avaient de nouveau dominé le sondage en décembre 2022. techknowlogick a obtenu 16 votes, Lunny 13 et zeripath 10. Pourtant, sur [la nouvelle liste](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491), les 2 premiers apparaissent sous la catégorie des nominations par entreprise.

L'explication se trouve dans la moitié inférieure du [résultat du premier tour](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Outre le choix des personnes, les votants ont répondu à deux questions. La nouvelle proposition de gouvernance doit-elle être adoptée ? 18 pour, un contre, cinq abstentions. Si des sièges devenaient vacants à la suite de l'élection, les candidats suivants sur la liste devaient-ils les occuper ? 20 pour, un contre, trois abstentions.

Les 3 propriétaires élus ont cédé la place à un Technical Oversight Committee de 6 personnes. La communauté a élu 3 membres et l'entreprise en a nommé 3. Lunny et techknowlogick ont rejoint les sièges de l'entreprise. zeripath a conservé un siège communautaire. Le suivant sur la liste était 6543 avec 9 voix. 2 candidats étaient à égalité avec 6 voix pour le dernier siège. [Lors du second tour](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png), jolheiser l'a emporté 12 à 5 avec 1 abstention.

Cette fois, le vote était secret. Gitea a affirmé qu'un observateur avait ajouté des votes tardifs aux totaux du premier tour. Nous pouvons vérifier l'arithmétique dans les tableaux, mais nous ne pouvons pas recompter les bulletins individuels comme nous aurions pu le faire l'année précédente. Plus important encore, **ces 18 votes ont approuvé la proposition de gouvernance. Rien dans ce décompte ne demandait aux électeurs d'approuver le transfert des domaines et de la marque.**

Considérons maintenant la [page de comparaison de Forgejo](https://forgejo.org/compare-to-gitea/), qui affirme que l'entreprise contrôle le projet grâce à sa propriété des domaines et de la marque. L'entreprise a certainement obtenu 3 sièges garantis. Mais la [règle de vote de Gitea pour la roadmap](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) accordait un poids légèrement supérieur aux sièges de la communauté. Selon cette règle, les 3 votes de l'entreprise ne pouvaient pas faire passer une proposition malgré l'opposition des 3 membres de la communauté. C'est ce que la règle implique. Je n'ai pas trouvé d'appel nominal publié montrant un vote sur la roadmap divisé à 3 contre 3 selon ces modalités. Qui détient la marque et qui peut faire adopter une proposition de roadmap sont deux questions distinctes.

<details>
<summary>Quand deux candidats ont-ils obtenu le même nombre de voix pour la première fois chez Gitea ?</summary>

[L'annonce de l'élection de Gitea pour 2026](https://blog.gitea.com/toc-election-2026/) affirme qu'il s'agit de la première fois que deux candidats arrivent à égalité. Pourtant, [le rapport trimestriel précédent](https://blog.gitea.com/quarterly-23q1/) mentionne un second tour suite à une égalité. Il y a une distinction. L'élection précédente désignait des propriétaires, tandis que la nouvelle charte a transformé le résultat en une compétition pour des sièges au sein du comité. En 2026, les candidats se sont présentés pour le comité dès le départ.

Une fois de plus, deux candidats ont obtenu 6 voix chacun. Cette fois, un script a tranché l'égalité. Dans [la session postée par delvh](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), TheFox apparaissait avant Christopher dans la liste. TheFox a gagné. Comme l'a souligné delvh, la règle du tri alphabétique a été ajoutée après le tirage au sort.

J'ai refait le tirage avec la même graine. L'ordre sur la capture d'écran désigne TheFox. Si l'on place ChristopherHX en premier, comme [la règle écrite ensuite](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198) l'exige, alors ChristopherHX gagne. [Une deuxième capture d'écran](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) montre ChristopherHX acceptant le résultat. En lisant les 2 enregistrements ensemble, on comprend pourquoi le fait de suivre les instructions publiées aujourd'hui donne un vainqueur différent.

</details>

### Quand ont-ils commencé à planifier le fork ?

La déclaration de clôture a présenté une chronologie des événements. Gitea n'ayant pas accepté les revendications, un fork était la seule option restante. Quand les organisateurs avaient-ils commencé à en discuter ?

Dans [l'un des fils de discussion de planification de Forgejo](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949), quelqu'un avait aimablement listé les propositions par date. L'introduction de [la toute première ébauche](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) indique que Loïc Dachary a écrit la majeure partie du plan de fork hard le **29 octobre**, avant que Gitea ne publie son deuxième article de blog. Le lendemain matin, [la page de statut de la lettre ouverte](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) indiquait encore que les organisateurs étaient en attente d'une réponse.

Avoir un plan de secours n'a rien d'inhabituel. En fait, [la mise à jour du 31 octobre](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5) indique qu'ils mettraient de côté la proposition de hard fork du 29. Ce qu'ils ont [demandé à Codeberg d'héberger le 3 novembre](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea), c'était un soft fork qui continuerait à suivre Gitea.

Ce qui a attiré mon attention, c'est [un document de planification partagé](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download) lié depuis [la mise à jour du soir du 30 octobre](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872). Je me demandais à quel point les besoins de ForgeFriends avaient pesé dans la décision de créer un fork. Quelqu'un avait posé une question plus directe.

> Quel est votre objectif avec ce fork ?

Dans [la version sauvegardée à 23:03 CET](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095), l'entrée signée « loic » exprime le souhait d'un projet actif doté d'une gouvernance saine, où il pourrait faire progresser la fédération. Il maintenait un fork de Gitea au sein de ForgeFriends pour lui-même et une poignée d'autres personnes, en grande partie parce qu'il ne pouvait pas utiliser GitHub. Il a conclu par cette phrase.

> « Mon objectif a toujours été de déplacer le développement en amont, et je peux le faire avec le fork de Gitea. »

Quelques lignes plus bas, [le plan de recrutement](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) prévoit que loic consacrerait 2,5 jours par semaine à passer de ForgeFriends au nouveau fork. Plus loin, le projet de plan inscrivait l'intégration des fonctionnalités de fédération au calendrier pour le 3 décembre. C'était le plan. Mais quand est-ce que quelqu'un pourrait réellement s'en servir ?

### Où sont passés le travail et le financement après le fork ?

Commençons par le code. En octobre, ForgeFriends faisait encore ses comptes sur sa synchronisation hebdomadaire avec Gitea. Dès le [16 novembre](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/), l'équipe discutait d'un passage à Forgejo. Le rapport avançait 2 raisons. Les contributeurs rencontreraient moins de frictions avec des services comme GitHub, Crowdin et Discord. Et Forgejo accordait à la fédération la priorité que ForgeFriends réclamait.

[La rétrospective de juin suivant](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) date ce passage en décembre 2022.

Le 7 juin 2023, quelqu'un s'est enquis de l'avancement du forum français CHATONS. [Dachary a répondu](https://forum.chatons.org/t/federation-de-forges/1869/40) qu'il n'y avait encore rien d'utilisable. Il a estimé que le lancement de Forgejo avait détourné environ 9 mois d'efforts. Selon lui, le détour en valait la peine. Il a estimé que s'ils étaient restés sur Gitea, de nombreuses autres fonctionnalités auraient pris le pas sur la fédération. Désormais, il y avait un projet qui en faisait une priorité, et il pensait que cela ferait gagner des années.

Je pensais devoir éplucher le code de Forgejo pour trouver des traces de ForgeFriends. Puis j'ai lu le [rapport de Forgejo de mai 2024](https://forgejo.org/2024-05-monthly-update/). À ce moment-là, Forgejo hébergeait même le site web de ForgeFriends. Le projet avait mis en place des organisations distinctes pour ForgeFriends et F3, et avait alloué des machines aux deux pour exécuter des tâches automatisées. Le 14 juin, Forgejo a [fusionné le premier driver F3](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Cette fois, j'ai vérifié les crédits. En janvier, [Dachary a écrit](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) qu'il prévoyait de se concentrer sur F3 et d'aider à l'implémentation du driver Forgejo. Quand [le driver a été fusionné en juin](https://codeberg.org/forgejo/forgejo/pulls/3590), [le champ auteur Git](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) affichait Earl Warren.

Où apparaissait le nom de Dachary ? À la deuxième ligne du [fichier qui gère les tickets](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). Les 43 fichiers Go du [répertoire du pilote](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) portaient les mentions de copyright des deux hommes. Ces lignes ne me disaient pas quelle part du code chacun avait écrite. Elles montraient en revanche à quel point on pouvait passer à côté d’un nom en se fiant au seul champ auteur de Git.

<details>
<summary>Comment le code circulait-il entre ForgeFriends et Forgejo ?</summary>

Qu'est-il arrivé au dépôt ForgeFriends ? En janvier 2025, [ForgeFriends disposait d'une API pour miroiter localement une archive F3 distante](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). Le 18 mars, [Forgejo a mis à jour gof3 vers la version 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). Dans la [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258), Earl Warren a déclaré qu'il avait récupéré le changement de ForgeFriends mais qu'il avait laissé de côté l'API de mirroring. Il a estimé que son intégration était trop risquée.

Le commit original vers lequel Warren a pointé n'est plus disponible à cette adresse. Mais regardez l'ordre des événements sur une branche ForgeFriends survivante. Elle contient le commit même que Forgejo venait de fusionner, suivi quelques commits plus tard par [l'API de mirroring du côté de ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac), puis par [une mise à jour de 3.10.6 à 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). Les projets ont partagé la mise à jour tout en prenant des décisions différentes concernant l'intégration de la fonctionnalité.

En juin, Warren [a mis à jour les outils en ligne de commande](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) et a de nouveau crédité ForgeFriends comme étant la source.

</details>

En janvier 2026, un développeur identifié sous le pseudonyme limiting-factor [travaillait sur le miroir des changements vers la forge d'origine dans ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). Le 18 août, ce même nom est apparu sur [le commit supprimant gof3 et le code associé de Forgejo](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). L'explication était limpide. Le code n'était pas prêt pour la production. Le travail pouvait se poursuivre dans une pull request séparée jusqu'à ce qu'une raison de le déployer se présente.

Cela m'a ramené à l'évaluation de Dachary concernant Gitea. Même Forgejo, qui a fait de la fédération une priorité, a retenu une partie de ce travail avant sa publication. **Quels changements chez Gitea ont stagné parce que le code nécessitait plus de travail, et lesquels ont stagné à cause de leur auteur ?**

#### Encore 50 000 €

Sur [la page des mises à jour du 2 décembre de la lettre ouverte](https://gitea-open-letter.coding.social/updates/), je suis encore tombé sur les 50 000 €. Même financeur, NLnet. Même objectif, la fédération. Cette fois, les lecteurs étaient redirigés vers les branches de fonctionnalités de Forgejo pour suivre l'avancement des travaux.

Attendez une minute. La subvention n'était-elle pas arrivée à échéance le 1er octobre ? Comment aurait-elle pu ne commencer qu'en décembre ?

Je suis retourné au rapport de subvention de Dachary. L'indice se trouvait dans un commentaire de suivi. Avant l'expiration de la première subvention, l'équipe avait déposé une demande pour une seconde. En suivant le lien dans sa réponse, j'ai obtenu le nouveau numéro de projet, **2022-08-067**.

La [discussion sur la demande du 28 juillet](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) portait encore sur l'ajout de la fédération à Gitea. Dachary a cité Gusted, Dodecahedron, 6543 et lui-même. Nous avions déjà rencontré Gusted dans le fil de l'élection et dans la lettre. L'[avis du 24 octobre](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) indiquait que le projet avait passé la phase d'examen. Le montant était encore sujet à discussion. Le lendemain, Gitea annonçait sa création en tant que société et Dachary [partageait la nouvelle de l'acceptation de la demande](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) sur le forum. Deux jours plus tard, la lettre ouverte commençait à recueillir des signatures.

Regardez les dates. Le 16 novembre, ForgeFriends discutait publiquement d'un passage vers Forgejo. Le 30 novembre, le [mémorandum d'entente](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) signé par Dachary pour le groupe portant toujours le nom de Gitea. [Le 1er décembre, il a rapporté avoir reçu le document contresigné de la part de NLnet](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). Le lendemain, le site web de la lettre liait ce travail à Forgejo.

J'ai cherché le numéro du projet pour voir comment une application au nom de Gitea était liée à Forgejo. [Lorsque Forgejo a publié le mémorandum](https://codeberg.org/forgejo/sustainability/pulls/50), il liait à la fois la discussion originale sur l'application et la page du projet NLnet. Le mémorandum appelait à la fédération dans Gitea. Les livrables pourraient inclure des changements fusionnés dans Gitea, ses dépendances et les outils tiers, ou de nouveaux packages Go. En tant que signataire du groupe, Dachary était responsable de notifier NLnet des changements.

Le propre site web de NLnet a également changé. [En septembre 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/), il mentionnait encore Gitea. [En février 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/), il mentionnait Forgejo. L'[ancienne adresse du projet](https://nlnet.nl/project/Federated-Gitea/) redirige désormais vers [la page de Forgejo](https://nlnet.nl/project/Federated-Forgejo/). Je n'ai pas trouvé d'avenant écrit distinct précisant ce que les parties ont convenu et à quelle date. Le simple changement de nom ne me donne aucun motif pour alléguer un détournement de fonds.

#### Qu'est-il advenu des autres 47 500 € ?

[NLnet réserve le financement](https://nlnet.nl/entrust/faq/) et paie sur demande une fois les jalons convenus atteints. Selon le [rapport de clôture de Forgejo](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md), 2 500 € ont été versés pour une partie du travail sur les outils de modération. **Les 47 500 € restants, soit 95 %, n'ont jamais été réclamés.** Cet argent n'est de toute façon jamais parvenu à Forgejo. [L'explication de clôture](https://codeberg.org/forgejo/sustainability/pulls/68) indique que NLnet était libre de l'utiliser pour d'autres projets. Je n'ai pas trouvé de ventilation indiquant où cet argent est passé ensuite.

Qui a reçu les 2 500 € ? Le résumé ne donne aucun nom, mais il renvoie vers [la PR qui a permis aux utilisateurs de bloquer d'autres comptes](https://codeberg.org/forgejo/forgejo/pulls/540). Cela m'a ramené vers Gusted, le huitième signataire. En janvier 2024, [Gusted écrivait](https://codeberg.org/forgejo/sustainability/pulls/34) que la majeure partie du travail était bénévole et que NLnet avait payé pour la fonctionnalité de modération. [Cette même modification](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) en a précisé le montant. 2 500 €.

Est-ce que laisser 47 500 € sur la table signifie que Forgejo avait plus d'argent qu'elle ne pouvait en dépenser ?

Je ne pense pas. Une subvention non réclamée nous en dit peu sur la capacité d'un projet à payer les salaires de l'année prochaine. **Dès lors, pourquoi les 50 000 € non utilisés lors du premier tour étaient-ils considérés comme la preuve que les mainteneurs de Gitea avaient de l'argent en trop ?**

<details>
<summary>Pourquoi y a-t-il une autre demande de 50 000 € ?</summary>

[Une discussion distincte sur la demande](https://codeberg.org/forgejo/sustainability/issues/1) différencie la subvention pour la fédération, qui avait déjà passé l'examen, d'une nouvelle proposition visant à soutenir le développement de Forgejo. La date limite était le 1er décembre. La demande révisée a été [soumise de nouveau le 25 novembre](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) sous la référence 2022-12-035. [Ce projet possède sa propre page](https://nlnet.nl/project/Forgejo/). Le financement que Dachary a décrit pour son employeur, les 2 cycles de financement pour la fédération et cette demande ne peuvent pas être additionnés pour constituer son revenu personnel.

</details>

### L'article de blog sur les 50 000 € était également au programme.

Je suis revenu sur [le projet de plan d'action de la soirée du 30 octobre](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093). Il y avait l'ébauche d'un article de blog que j'avais déjà lu.

Le premier rendez-vous de l'agenda, le 31 octobre, consistait à publier un article sur la pérennité passée, présente et future de Gitea. L'un des points de discussion était que plus de 50 000 € avaient été levés pour des salaires et s'étaient volatilisés faute de disponibilité de quiconque. Le plan fournissait même la conclusion. Gitea avait les moyens de s'offrir du personnel à plein temps. Ce qui lui manquait, c'étaient des personnes prêtes à accepter ces postes.

Le lendemain, Dachary a publié [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). [L'actualisation du jour](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) renvoyait également vers l'article. Vous vous souvenez des 50 000 € non dépensés au début de cet article ? La veille de la publication du post, le projet de plan d'action des organisateurs pour le fork les citait déjà comme preuve que Gitea disposait de fonds suffisants.

Loïc Dachary a écrit [le premier brouillon de la lettre](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) et [la déclaration finale](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c) qui affirmait qu'il n'y avait aucune alternative à un fork. Le 2 décembre, il a [orienté les lecteurs vers les branches de fonctionnalités de Forgejo](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf) pour suivre l'avancement de la subvention de 50 000 €. Le 15 décembre, il a [placé l'annonce du lancement de Forgejo au-dessus de la lettre](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

Les [règles de NLnet](https://nlnet.nl/entrust/faq/) permettaient aux entreprises de participer. Je n'ai trouvé aucune indication suggérant que NLnet prévoyait de retirer son financement parce que Gitea avait constitué une société. Quant à ce que Dachary espérait accomplir avec le fork, il l'avait déjà mis par écrit.

Cela me ramène à la lettre ouverte. **Lorsque les organisateurs ont formulé leurs revendications au nom de la communauté Gitea, au nom de quels intérêts s'exprimaient-ils ?**

## Quatrième partie — Après le lancement de Forgejo

### Fallait-il céder ses droits d’auteur pour contribuer ?

En octobre 2023, un nouveau désaccord entre les deux projets a débuté avec un commentaire en haut d'un fichier source.

L'équipe de Forgejo a envoyé un correctif de sécurité à Gitea. Trois fichiers du patch s'ouvraient avec deux mentions de copyright, l'une créditant les auteurs de Gitea et l'autre les auteurs de Forgejo. Un mainteneur de Gitea, techknowlogick, a demandé la suppression de la seconde ligne.

Ensuite, il a expliqué pourquoi. Dans la [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833), il a déclaré qu'il demandait une « “copyright assignment” (cession de droits d'auteur) ». Si j'avais envoyé ce patch, j'aurais eu la même question que le contributeur. Depuis quand corriger un bug signifie-t-il céder le copyright de mon code ? Où cette règle était-elle inscrite ?

[Le 5 octobre, techknowlogick a répondu sur Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Il a déclaré qu'il avait peut-être utilisé le mauvais terme. Il tentait d'expliquer pourquoi Gitea utilisait un avis standard pour les nouveaux fichiers. Si chaque personne ayant modifié un fichier ajoutait une ligne, a-t-il précisé, certains fichiers pourraient commencer par plus de 1000 lignes de commentaires.

Le 9 octobre, [le contributeur a confirmé](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) que l'auteur original, Gusted, avait donné son autorisation pour supprimer la mention Forgejo. Le contributeur l'a fait sous la protestation. [Le commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) a appliqué la même modification dans les 3 fichiers. Seule la ligne marquée d'un signe moins a été supprimée.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

Cela nous indique quel nom est resté inscrit dans le fichier. Pour savoir si l'auteur a cédé certains de ses droits, nous devons savoir ce qu'il a accepté en contribuant au code.

[Le guide de Gitea à l'époque](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) exigeait une mention de copyright Gitea sur les nouveaux fichiers. Le [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) demandait aux contributeurs de confirmer qu'ils détenaient le droit de soumettre le code sous la licence applicable. Aucun des 2 documents ne leur imposait de transférer la propriété à Gitea.

À peine 18 jours après que le mainteneur a expliqué ce qu'il entendait par son malheureux choix de mots, Forgejo a solennellement annoncé dans son [rapport mensuel](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment) que toute contribution de code à Gitea nécessitait désormais une cession de droits d'auteur.

Le rapport a détaillé les raisons pour lesquelles le contributeur a supprimé la mention de copyright de Forgejo. Il n'a pas dit un mot sur la clarification du mainteneur.

Le plus curieux, c’est que si l’on suit le lien placé par Forgejo sur les mots « require a copyright assignment » (exigent une cession des droits d’auteur), on tombe justement sur la discussion où figure [la mise au point du mainteneur lui-même](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428).

**Les propos du mainteneur ont donné de bonnes raisons aux contributeurs de se demander si Gitea avait changé de politique. Le rapport de Forgejo a traité cette question comme étant tranchée.** La [page de comparaison](https://forgejo.org/compare-to-gitea/) répète cette affirmation. S'il s'agit de la politique de Gitea, quelle clause des [conditions de contribution](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) exige des auteurs qu'ils cèdent leurs droits d'auteur ?

### Comment est-on passé de « en priorité » à « réservé aux clients » ?

Sur la [page de comparaison de Forgejo](https://forgejo.org/compare-to-gitea/), une autre phrase a retenu mon attention.

> Advance notice of security releases is for **customers only**.

Seuls les clients sont avertis à l’avance de la sortie des mises à jour de sécurité.

Heureusement, là encore, il y avait une source. J’ai ouvert [la page des tarifs de Gitea archivée le 24 novembre 2023](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) et retrouvé le service en question.

> Priority security bug fix notifications

Notification en priorité des correctifs de sécurité.

**« Priority », en priorité. « Customers only », réservé aux clients.**

Je crois pouvoir me dispenser d’expliquer la différence.

Tout le monde peut consulter [les avis de sécurité de Gitea](https://github.com/go-gitea/gitea/security/advisories) sur GitHub et [s’abonner aux notifications de sortie des versions](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Trois jours après l’archivage de cette page, Gitea [publiait les versions 1.21.1 et 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) avec la liste des correctifs de sécurité.

Avec, au passage, un merci à l’équipe de Forgejo.

Bien sûr, être prévenu le jour de la sortie et l’être à l’avance, ce sont deux choses différentes. De quelle avance bénéficiaient les clients payants ? Les autres n’avaient-ils vraiment aucun moyen de le savoir à l’avance ? Je n’ai trouvé ni l’une ni l’autre de ces réponses sur la page des tarifs citée par Forgejo.

### Un pouce levé vaut-il toujours accord quand la proposition change ?

Vous vous souvenez de la lettre ouverte, où les noms restaient immobiles alors que le texte s'accumulait au-dessus d'eux ? Lorsque Forgejo a dû décider s'il fallait effectuer un fork, quelqu'un a réellement posé la question de savoir s'il fallait revenir vers les personnes qui avaient déjà donné leur accord. C'était Earl Warren, qui avait [rédigé la proposition](https://codeberg.org/forgejo/governance/issues/58).

Le 14 janvier 2024, Warren a demandé aux gens de donner un pouce levé à la proposition s'ils étaient d'accord, et de laisser un commentaire en cas d'inquiétudes. [Un contributeur de Shields.io](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) a expliqué que le même code pourrait récupérer les données pour les badges aussi bien sur Gitea que sur Forgejo. Finiraient-ils par devoir maintenir deux intégrations ? Le 21 janvier, Warren [a ajouté un engagement à essayer de maintenir la compatibilité des API](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) et a fait le point avec la personne qui avait soulevé le problème. [Cela a répondu à leur inquiétude](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

Qu'en est-il des personnes qui avaient déjà donné leur feu vert ? [Warren a dit à deux autres développeurs](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) que, pour l'instant, ils seraient les 3 seuls à devoir tenir cet engagement. Tous les autres allaient en bénéficier, il n'a donc pas jugé nécessaire de demander aux soutiens de la première heure de relire la proposition. Il a invité les 2 développeurs à dire s'ils n'étaient pas d'accord.

Le [guide de prise de décision](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) de Forgejo suggère de demander à tout le monde si la proposition révisée est acceptable en l'état. Il [précise d'emblée](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12) que la procédure est facultative. Heureusement, Warren a consigné les ajouts au bas de la proposition. Nous pouvons faire correspondre ces dates avec les [horodatages des réactions](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50).

Sur les 41 pouces levés que j'ai pu voir, 10 étaient antérieurs à l'engagement du 21 janvier. Au moment où Warren [a ajouté des projets pour suivre les commits de Gitea le 26 janvier](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), le compte était monté à 14, en incluant ces 10 premiers. Ces premiers soutiens ont très bien pu lire et approuver chaque modification. **Mais combien de personnes ont lu la version finale avant de dire oui ? Compter les pouces levés ne vous le dira pas.**

Il y avait un autre changement que vous auriez pu manquer, même en revenant lire l'intégralité de la proposition.

L' [instantané du 18 janvier](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) distinguait la pratique de l'implémentation. Les développeurs pouvaient tester le nouveau workflow dès le 14 janvier. L'accord ne serait documenté qu'à partir du 14 février au plus tôt. La fusion finale de toutes les branches de fonctionnalités attendrait la prochaine version majeure ou le 1er mars, selon la première échéance atteinte. L' [instantané du 9 février](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) maintenait toujours le même calendrier.

Faites défiler cette même page. Dans un [commentaire du 6 février](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115), Warren a affirmé avoir posé la question sur le chat de développement et n'avoir reçu aucune objection. Il considérait l'accord comme définitif. L'implémentation pouvait commencer immédiatement, le calendrier étant laissé à la discrétion de ceux qui effectuaient le travail. Quatre jours plus tard, la [PR #2319 fusionnait toutes les branches de fonctionnalités](https://codeberg.org/forgejo/forgejo/pulls/2319). Le 1er mars était encore à des semaines de distance. La prochaine version majeure a été [publiée le 23 avril](https://forgejo.org/2024-04-release-v7-0/).

**Imaginez lire la proposition le 9 février et vous dire que vous aviez jusqu'à la semaine suivante pour donner votre avis. Le code a été fusionné dès le lendemain matin.**

### Gitea n'a-t-il accepté que les correctifs les plus triviaux de la part de Forgejo ?

Sous la section [« Timing » de la proposition de hard fork](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58), Warren a soutenu qu'il y avait peu de coopération à perdre. Seules les corrections de bugs les plus triviales de Forgejo avaient été intégrées à Gitea, a-t-il écrit. Les fonctionnalités étaient soit bloquées, soit réécrites, soit rejetées.

Son lien de support renvoyait vers [ses propres pull requests sur Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). Je l'ai suivi et j'y ai trouvé une fonctionnalité qu'il avait lui-même écrite.

Le 10 septembre 2023, Warren a ouvert [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). Son exemple montrait qu'une recherche sur un compte système, celui qui publie au nom des tâches automatisées, retournait 83 utilisateurs. Il voulait que les applications externes puissent interroger ce compte directement. [L'historique du ticket](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) montre que Warren a appliqué le label `enhancement/feature` le jour même. Quatre jours plus tard, Forgejo a clôturé le ticket avec [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

Le 13 novembre, Gitea a fusionné [la PR #28013 de Warren](https://github.com/go-gitea/gitea/pull/28013). Il y avait inclus l'ID du commit qu'il avait cherry-pické depuis Forgejo. J'ai téléchargé les patchs de [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) et de [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) pour les comparer. Les deux sites ont abrégé les ID d'objets Git dans les en-têtes de diff avec des longueurs différentes. Les modifications apportées aux deux fichiers, tests inclus, étaient identiques. Le 12 décembre, les [notes de version 1.21.2 de Gitea](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) l'ont répertorié sous la rubrique « Enhancements ».

On pourrait raisonnablement qualifier cela de correction de bug également. Mais les deux projets l'ont classé comme une amélioration, et Gitea a accepté le patch tel quel pour l'intégrer. Le 3 février, Warren [a réitéré sa déclaration concernant les correctifs triviaux](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) lors d'une discussion portant spécifiquement sur la coopération entre les deux projets.

C'est la question de savoir qui est allé chercher le code qui importe ici. Warren a apporté le patch à Gitea lui-même. Cet exemple ne nous dit absolument rien sur la question de savoir si les mainteneurs de Gitea sont allés chercher des patchs dans Forgejo. Mais la proposition prévoyait également 3 issues possibles pour les fonctionnalités envoyées en amont. **Laquelle décrit sa propre contribution ? Stagnante, réécrite ou rejetée ?**

### Comment un correctif commun a-t-il pu se transformer en 2 pull requests ?

Est-ce que quelqu'un a réellement eu des problèmes à travailler avec un mainteneur de Gitea à cause de liens avec Forgejo ? Dans cette même discussion, [algernon a décrit ce qui lui est arrivé](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Il a affirmé avoir passé un temps considérable à rechercher un problème de base de données, pour finalement voir son travail réécrit sans aucune mention de son nom sous prétexte qu'il était sous contrat avec Codeberg.

Git vous permet d'avoir deux branches dont les noms ne diffèrent que par leur casse. Certaines bases de données traitent ces noms comme étant identiques. Le 29 décembre 2023, le mainteneur de Gitea wxiaoguang [a demandé s'il pouvait travailler sur le correctif aux côtés d'algernon](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon a accepté](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Quelques heures plus tard, [il a dit à wxiaoguang dans la PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) que l'invitation était en route et qu'il pouvait modifier le code comme bon lui semblait.

Plus tard dans la journée, la conversation a pris une tournure différente sur un autre site. Dans [une copie archivée du fil de discussion Forgejo](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048), la réponse d'algernon cite quelqu'un qui se plaint que ses commentaires ne cessent d'être supprimés. Si celui-ci disparaissait lui aussi, il y verrait un refus de coopérer. algernon lui a demandé de travailler avec lui sur GitHub pour apporter le correctif approprié à Gitea. Il s'occuperait, de son côté, de la partie Forgejo.

Le lendemain, [wxiaoguang a écrit sur GitHub](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) que son commentaire avait encore été supprimé et qu'il ne toucherait pas au patch. [Il a précisé plus tard](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431) son souhait de garder ses distances avec Forgejo, en soulignant qu'il parlait en son nom propre et ne pouvait s'exprimer au nom de la communauté Gitea. La citation subsistante ne peut pas nous dire qui a supprimé quels commentaires. Son propre compte nous indique toutefois que les seuls désaccords techniques n'expliquent pas pourquoi les deux ont pris des chemins séparés.

Le 10 janvier, algernon a fermé lui-même la [#28651](https://github.com/go-gitea/gitea/pull/28651). Un peu plus de quatre heures plus tard, Lunny a fusionné la [#28662 de wxiaoguang](https://github.com/go-gitea/gitea/pull/28662). Le commit de merge ne mentionnait pas algernon comme co-auteur. Les implémentations différaient également. Par exemple, algernon excluait explicitement Microsoft SQL Server du périmètre, tandis que la seconde proposition l'incluait.

Alors, quelle version Forgejo a-t-il fini par utiliser ? Le 21 janvier, [algernon a fait un retour](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) indiquant que la solution de Gitea semblait résoudre le problème, bien qu'il gardât des réserves quant à la couverture des tests. Le jour du fork, les [vérifications de collation de la base de données de Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) étaient strictement identiques, octet par octet, au [fichier que Gitea avait fusionné](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Deux développeurs se sont mis d'accord pour écrire un seul correctif ensemble. Ils ont fini par en écrire 2. Et les 2 projets ont fini par utiliser le même.**

### Où est passée l'autre réponse ?

Il y a un autre échange concernant les commentaires supprimés dans la proposition de hard fork. Pour le suivre, vous aurez besoin de deux onglets ouverts.

Le 3 février 2024, [CactiChameleon9 a demandé à Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) si l'affirmation selon laquelle Gitea n'acceptait que des correctifs triviaux était une exagération. La plupart des pull requests fermées qu'il avait examinées semblaient comporter des explications raisonnables. [Warren a donné deux exemples](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) et a renvoyé les lecteurs vers une discussion distincte concernant la coopération entre les projets.

CactiChameleon9 l'a suivi là-bas. Dans [leur réponse dans le second fil](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741), ils ont reconnu ne pas avoir vérifié chaque PR. Ensuite, ils ont renvoyé vers une réponse dans le fil d'origine en affirmant qu'elle correspondait à ce qu'ils avaient constaté. Une modification ultérieure a précisé que la réponse avait été modérée. Suivez ce lien et [la proposition archivée](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) affiche un avis de suppression là où l'on s'attendrait à trouver la réponse.

Un autre participant, [KN4CK3R, a résumé le problème](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Quelqu'un a posé une question. Warren a répondu A, quelqu'un d'autre a répondu B, puis B a disparu. [Cyborus a répondu](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029) que le message avait été supprimé parce que son auteur était banni, peu importe le contenu du message. Le lendemain, [Codeberg a signalé d'autres suppressions](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) dues à la publication répétée du même message en dépit d'un bannissement du projet. L'équipe de modération de Forgejo en a reçu une copie.

[Dans le second thread, Warren a écrit](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) qu'un mainteneur de Gitea banni fin 2023 avait posté dans les deux endroits. Pour lui, c'était en soi un signe de l'ampleur de la rupture de la coopération. Mais revenons à la personne qui a posé la question. **Avec quoi était-elle d'accord ?** Entre les 2 onglets, vous pouvez lire leur approbation et la raison du retrait. La seule chose que vous ne pouvez pas lire est la réponse qu'ils ont approuvée.

### Qu’entendait Forgejo par « développé de manière indépendante » (developed independently) ?

Avant d'[annoncer le hard fork en février 2024](https://forgejo.org/2024-02-forking-forward/), Forgejo [suivait la branche de développement de Gitea chaque semaine](https://gitea-open-letter.coding.social/updates/). Ce qui a changé, c'est la manière de procéder. Auparavant, Forgejo réappliquait ses changements par-dessus le code plus récent de Gitea. Désormais, il sélectionne des changements individuels pour les intégrer. Qui choisit les patchs et qui les a écrits sont deux questions bien distinctes.

Voici comment Forgejo se décrivait sur sa [page de comparaison du 2 décembre 2024](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> Début 2024, Forgejo est développé indépendamment de Gitea, en tant que « hard-fork ».

Faites défiler cette même page jusqu'à une question concernant l'endroit où soumettre un patch. La réponse indique que les contributeurs de Forgejo vérifient régulièrement Gitea pour y trouver des commits à importer.

À quelle fréquence ? [Le rapport de mars](https://forgejo.org/2024-03-monthly-update/) était assez précis. **Chaque semaine. Deux personnes se partageaient la tâche, et l'équipe avait conçu un outil pour en automatiser une partie.**

J'ai pensé que la deuxième phrase avait pu être ajoutée plus tard. [L'historique du site](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) montre qu'elles ont été écrites ensemble. Le 8 février était la date de l'auteur. La modification [a été fusionnée sur la branche principale du site le 15 février](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). Sur [cette version de la page](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73), la ligne 57 indiquait que le développement était indépendant. La ligne 73 précisait que les contributeurs vérifiaient régulièrement Gitea pour récupérer des commits.

Dix mois plus tard, [le 11 décembre](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), un lecteur l'a cité et a suggéré d'expliciter les deux volets de l'histoire. Forgejo était un projet indépendant et fusionnait sélectivement des changements provenant de Gitea. [La réponse de ce jour-là](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) définissait le développement indépendant comme la liberté de décider comment modifier le code sans demander la permission à qui que ce soit.

Si l'argument était « we make our own technical decisions » (« nous prenons nos propres décisions techniques »), pourquoi le site affichait-il « developed independently of Gitea » (« développé indépendamment de Gitea ») ? Pour s'informer sur le flux constant de patches provenant de Gitea, les lecteurs ont dû en arriver à se demander où soumettre une pull request.

Deux jours plus tard, Forgejo [a supprimé la phrase](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). L'[explication de cette modification](https://codeberg.org/forgejo/website/pulls/514) cite explicitement [cette discussion](https://codeberg.org/forgejo/discussions/issues/251) et explique que l'utilisation du même terme pour la gouvernance technique et les dépendances de code pourrait induire les lecteurs en erreur. Au [14 décembre](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/), la page indiquait que les bases de code avaient commencé à diverger.

**Il serait faux de dire que Forgejo n'a jamais divulgué la provenance des patchs. Mais si ces 2 affirmations étaient présentes sur la page dès le départ, pourquoi laisser les lecteurs faire le lien eux-mêmes ? Forgejo a décidé par elle-même quels changements intégrer de Gitea chaque semaine.**

<details>
<summary>Pourquoi dater le hard fork de février 2024 ?</summary>

Le [compte-rendu du deuxième anniversaire](https://forgejo.org/2024-10-monthly-update/) situe le hard fork en mars 2023, le [troisième](https://forgejo.org/2025-10-monthly-report/) en mars 2024. J'utilise **février 2024** car [le rapport de ce mois-là](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) décrivait la transition comme terminée et [les notes de version de la v7](https://forgejo.org/2024-04-release-v7-0/) la datent également de février.

</details>

### Les mêmes huit lignes. Pourquoi un autre auteur ?

Pour voir ce qu'il est advenu d'un patch lors de son passage de Gitea à Forgejo, j'en ai choisi un, assez petit pour être vérifié à l'œil nu.

En mars 2024, wxiaoguang a écrit un petit utilitaire en travaillant sur un test de webhook pour Gitea. Il s'appelle `IfZero`. Il renvoie une valeur par défaut lorsque la valeur fournie est égale à zéro. 8 lignes, commentaire inclus.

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

Voici [le commit original de Gitea](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Ouvrez [le commit de septembre de Forgejo](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) et vous y trouverez ces 8 mêmes lignes, jusqu'à la ponctuation dans le commentaire. Le commit de Gitea a également modifié un test. Forgejo n'a repris que la fonction.

Regardez maintenant les 2 enregistrements Git.

| | Gitea | Forgejo |
|---|---|---|
| Auteur | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

Le message de commit de Forgejo inclut `43de021…`, l'ID du commit original de wxiaoguang. Vous pouvez remonter jusqu'à la source. Mais si l'on compte les contributions par auteur et co-auteur, comme je l'ai fait au début de cet article, **Earl Warren reçoit le crédit pour le commit Forgejo. La personne qui a écrit les 8 lignes ne reçoit rien dans ce décompte.**

C'était la deuxième fois que la fonction faisait son apparition dans Forgejo. En mars, [le message de commit du premier portage](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) désignait wxiaoguang comme l'auteur original. Ce changement avait été [rapidement annulé](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Lorsque la fonction est réapparue en septembre, le message indiquait l'ID du commit upstream à la place du nom. La fonction a été [supprimée à nouveau plus tard](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Est-ce que porter un patch signifie changer l'auteur ?

Git dispose de champs distincts pour l'auteur d'une modification et la personne qui l'a commitée dans le dépôt. Lorsqu'une personne écrit le code et qu'une autre l'importe, il y a de la place pour les 2 noms.

Forgejo a fait exactement cela. Dans [un autre portage de Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d), Eric Hawicz est l'auteur et Michael Jerger est le committer. Même le crédit de co-auteur pour wxiaoguang issu du [commit original](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) a survécu.

Qu'en est-il des signatures numériques ? [Le rapport de Forgejo de décembre 2024](https://forgejo.org/2024-12-monthly-update/) explique que la personne qui porte un patch peut signer le nouveau commit avec sa propre clé. Une signature couvre un commit spécifique. On ne peut pas la transférer sur un autre commit et espérer qu'elle soit vérifiée. Git peut toujours enregistrer séparément l'auteur de la fonction et la personne ayant signé le nouveau commit. **Cela explique le changement de signature. Cela laisse le changement d'auteur inexpliqué.**

<details>
<summary>Deux autres portages et un identifiant qui renvoie au mauvais commit</summary>

Deux autres ports ont fait preuve de plus de jugement. Lorsque [le changement de nom d'utilisateur réservé](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) est arrivé sur [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc), le porteur a abandonné les modifications d'un fichier de test car les projets avaient des règles différentes concernant les points dans les noms d'utilisateur. Pour [les changements d'avatar](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f), [le port Forgejo](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) a laissé de côté le refactoring et a récupéré un test provenant d'une autre PR. Les deux ont conservé l'ID du commit upstream. Les deux sont passés de wxiaoguang dans le champ auteur à Earl Warren. Dans ces cas précis, le porteur a effectué un travail supplémentaire et les patchs diffèrent.

Et parfois, même le hash est faux. [Un correctif de sous-module Forgejo](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) pointe vers le bon [commit Gitea combiné](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa), puis affirme n'avoir pris que le premier patch, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e). Ce lien vous mène à une modification concernant la connexion via un token, le parent du commit combiné. La [série de cinq patches](https://github.com/go-gitea/gitea/pull/32571.patch) commence réellement avec [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). C'est là que se trouve le correctif du sous-module.

</details>

Vous vous souvenez des 2 avis de copyright dans le pilote F3 ? J'avais raté le nom de Dachary dans le champ auteur de Git, mais j'ai pu le trouver simplement en ouvrant le fichier.

Revenons à ces 8 lignes. La personne qui a repéré une fonction utile pour la transposer mérite d'en recevoir le crédit. **Pourquoi devrais-je devoir emporter un ID de commit dans un autre dépôt pour découvrir qui l'a écrit ?**

#### Qui a récolté les lauriers pour ces 500 commits ?

Vous vous souvenez de la subvention pour la fédération qui n'a versé que 2 500 € ? [Le rapport de clôture](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) mentionnait également une fonctionnalité qui avait été intégrée au code. On mettait un dépôt en étoile sur un site, et un autre site pouvait détecter l'activité. Le lien m'a mené à [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), ouvert par Michael Jerger.

Quelques mois plus tôt, alors qu'il discutait de la manière de scinder la pull request, Jerger avait [demandé comment préserver les informations d'auteur originales](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

Le 6 juin 2024, Earl Warren [a approuvé la PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) et l'a fusionnée dans la branche de développement. Plus de 500 commits sont arrivés d'un coup. Comme il l'[a expliqué ce jour-là](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), il avait choisi la mauvaise option de merge et le résultat rendait l'historique difficile à lire. Il a temporairement désactivé la protection de branche, a déplacé la branche là où elle se trouvait avant le merge, a poussé les changements en un seul commit et a rétabli la protection.

Warren lui-même avait [annoncé ces protections quatre mois plus tôt](https://codeberg.org/forgejo/discussions/issues/119). Il a également [ouvert une discussion distincte](https://codeberg.org/forgejo/discussions/issues/173) pour informer les gens du rollback. J'ai comparé la version approuvée avec la version finale. Les hashs de l'arbre Git correspondaient exactement. Le code n'avait pas changé. Au moment où [la discussion s'est clôturée](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), aucun contributeur n'avait signalé avoir été affecté.

Qu'est-il advenu des noms dont Jerger avait fait la demande ?

[Le commit qui est resté sur la branche](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) liste Earl Warren à la fois comme auteur et comme committer. En développant le message, on peut encore lire 527 entrées de l'historique original. Si l'on met de côté 21 merges, les 506 entrées restantes portent cinq noms. Michael Jerger en compte 253. Le nom de Warren apparaît sur deux merges.

Appliquez la méthode que j'ai utilisée au début de cet article, en ne comptant chaque commit qu'une seule fois par auteur ou co-auteur, et Warren obtient 1 crédit pour ce changement. Les 5 autres n'en obtiennent aucun. Leurs noms figurent dans le corps du message, mais aucun n'apparaît dans un trailer `Co-authored-by`. Lorsque Forgejo a plus tard [ajouté les co-auteurs à ses statistiques de contributeurs](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), voici ce que le champ affichait.

Un détail importe ici. Warren a refait ce merge manuellement en ligne de commande. L' [interface web](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) de Forgejo pouvait déjà remplir les noms des co-auteurs, bien que [les paramètres par défaut](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) ne couvraient que 50 commits. Un historique aussi long aurait tout de même nécessité une vérification manuelle.

Un an plus tard, je suis retombé sur les deux mêmes noms dans [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) et [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070). Cette fois, Jerger était l'auteur des 3 commits et Warren le committer. J'ai vérifié les 8 commits Gitea explicitement marqués comme cherry-picked dans ces messages. Chaque auteur original apparaissait bien dans la liste des co-auteurs correspondante.

Je comprends pourquoi quelqu'un voudrait écraser plus de 500 commits en un seul. **Mais s'il y avait assez de place dans le message pour inclure 527 entrées de l'historique d'origine, pourquoi n'y a-t-il pas eu de ligne de crédit pour chacune de ces 5 personnes ?**

### La mention de licence disparue

Un lecteur peut tracer un patch via Git. Quelqu'un qui télécharge une archive source peut ne jamais ouvrir le journal des commits. Quelles mentions de copyright et d'autorisation accompagnent réellement le code ?

Il y a une raison pour laquelle le changement s'est produit à ce moment-là. En [juin 2023](https://forgejo.org/2023-06-copyleft/), Forgejo a déclaré que chaque fichier conserverait sa propre licence lors du passage du projet dans son ensemble. [L'accord adopté en octobre](https://codeberg.org/forgejo/governance/pulls/24) a tranché pour la GPLv3 ou ultérieure, le basculement devant s'opérer dès qu'une contribution l'exigerait.

Le 26 juillet 2024, Warren a soumis [une modification pour nettoyer les images de conteneurs](https://codeberg.org/forgejo/forgejo/pulls/4698). [Il a indiqué à un relecteur](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755) que cela dépendait du changement de licence. Si cela prenait trop de temps, il repasserait en MIT. Le 22 août, [le changement de licence](https://codeberg.org/forgejo/forgejo/pulls/4737) est passé en premier. Le code de nettoyage a suivi un peu plus d'une minute plus tard.

En août 2024, [Forgejo a annoncé le passage à la licence GPLv3 ou ultérieure](https://forgejo.org/2024-08-gpl/). Ses propres [notes de mise à jour de la version 9](https://forgejo.org/2024-10-release-v9-0/) indiquaient que la majeure partie du code était encore sous licence MIT. Cela mérite de se demander ce qu'une personne ayant téléchargé la version 9 a réellement reçu.

[La licence MIT de Gitea](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) autorise la modification et la sous-licence. Elle stipule également que les avis de copyright et de permission **doivent être inclus** dans les copies ou les parties substantielles du logiciel. Le maintien de ces avis est une condition de la licence.

[L'ancien fichier racine](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) plaçait les noms des auteurs de Forgejo, Gitea et Gogs directement au-dessus des termes MIT. [Le commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) a remplacé ce fichier par la GPL. L'[archive source de Forgejo 9.0.0](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) contient encore **1,119 fichiers Go** portant des avis de copyright Gitea qui sont strictement identiques, octet par octet, aux fichiers situés aux mêmes chemins dans [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz). Parmi ceux-ci, 1,115 mentionnent explicitement MIT.

La licence MIT ne stipule pas que les mentions doivent figurer dans le fichier `LICENSE` à la racine du dépôt. Forgejo aurait pu adopter la GPL et conserver les mentions originales de copyright et de permission MIT regroupées dans un fichier séparé, accompagné d'une note expliquant quel code elles couvrent.

J'ai téléchargé les releases officielles des sources pour la [version 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) et la [version 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz). Les deux incluent un fichier que l'on n'obtient pas en téléchargeant le tag du dépôt, `public/assets/licenses.txt`. C'est là que vous mène le [lien Licenses dans le pied de page](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28). L'ancienne notice y a-t-elle été déplacée ?

Cherchez « The Gitea Authors » (Les auteurs de Gitea) dans ce fichier de la version 9 et vous obtiendrez trois résultats. Regardez les titres qui les précèdent. L'un concerne actions-proto-go, l'autre le Gitea SDK et le dernier un package dans nektos/act. La version 8 comportait une quatrième entrée, pour le [module LFS de Gitea](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

Pourquoi l'un d'eux a-t-il disparu ? Le même commit qui a modifié la licence a ajouté `--ignore code.gitea.io/gitea` à [la commande qui collecte les licences](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) et a [placé le texte GPL de Forgejo en premier](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren a expliqué](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) que l'outil rencontrait des difficultés avec deux projets utilisant le même nom de package Go sous des licences différentes. [Le fichier de licence LFS lui-même](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) crédite toujours à la fois Gitea et les contributeurs de LFS. Il est strictement identique, octet par octet, dans les deux versions. Ce qui a disparu, c'est son entrée dans la liste.

<details>
<summary>De la version 8 à la 17.0.3, dans quelles archives ai-je cherché la mention d’origine ?</summary>

J'ai ensuite cherché l'avis complet à partir de la racine du dépôt de Gitea, en ignorant les espaces, la ponctuation et la casse. Dans la version 8, la seule correspondance était le fichier `LICENSE` à la racine. Dans la version 9, je n'ai trouvé aucune correspondance, ni dans l'archive des tags, ni dans la release officielle des sources avec la liste générée.

Est-ce que quelqu'un l'a remis ? J'ai effectué le même test sur deux versions officielles publiées le 10 décembre 2026, [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) et [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Aucune ne contenait une copie intacte de l'avis original. Les 2 versions de la page mentionnaient « The Gitea Authors » (Les auteurs de Gitea) deux fois, sous actions-proto et le SDK.

</details>

**Alors, où se trouve exactement l'avis de licence MIT propre à Gitea ?**

Il existe un exemple plus petit dans [un test Gitea](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). Forgejo [a copié le test dans un fichier existant](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc) sans reporter la ligne de copyright de Gitea provenant du fichier source. Cette fois, le crédit de l'auteur Git a survécu.

**Forgejo peut adopter la licence GPL pour son propre projet. Tant qu'il distribue des copies ou des parties substantielles de Gitea, il doit toujours inclure les avis de copyright originaux et les mentions de permission MIT.**

Il y a moins de place pour l'interprétation dans les étiquettes de licence. Dans [un arbre Forgejo ultérieur](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4), 62 fichiers Go utilisent des identifiants absents de la [liste SPDX](https://spdx.org/licenses/). Soixante indiquent [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), un indique [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go), et [un autre ajoute un point](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). L'orthographe standard pour la version 3 ou ultérieure est [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### Comment une bibliothèque peut-elle disparaître de la liste des licences ?

En décembre 2025, le développeur de Forgejo Gusted [a soulevé une question pratique](https://codeberg.org/forgejo/discussions/issues/431). Certains fichiers de Forgejo étaient passés entre les mains de développeurs de Gogs, de Gitea et de Forgejo. Chaque lecteur devrait-il devoir fouiller dans l'historique Git pour déterminer quel code il lisait et quelle licence s'appliquait ?

Six mois plus tard, en examinant la licence d'une bibliothèque sans rapport, il a découvert une lacune dans la liste générée automatiquement.

Ouvrez la [liste des dépendances de Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) aux côtés de [son inventaire de licences Go](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Cherchez exif-terminator, une bibliothèque utilisée pour supprimer les métadonnées des photos d'avatar. Elle figure dans le premier fichier mais est absente du second. J'ai vérifié les versions 13.0.0 à 13.0.5, 14.0.0 à 14.0.5 et 15.0.0 à 15.0.3. **Ces 16 versions présentaient la même omission.**

<details>
<summary>La bibliothèque manque dans 16 listes de licences. Pourquoi la compilation n’a-t-elle pas fait apparaître l’avertissement de l’outil ?</summary>

[La commande de build](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) ignorait les messages d'erreur de l'outil et laissait la compilation se poursuivre même en cas d'échec de la commande. Ce comportement [était déjà présent avant le passage à la GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). Le 16 juin 2026, [Gusted a réactivé l'affichage des sorties](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). L'outil a reconnu la bibliothèque et l'a répertoriée comme interdite. Le lendemain, Forgejo [a fusionné un changement supprimant la fonctionnalité](https://codeberg.org/forgejo/forgejo/pulls/13105). Dès la version [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod), la bibliothèque avait également disparu de la liste des dépendances.

J'ai également décompressé les releases officielles de la source pour [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) et [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz). Les 3 incluaient le propre fichier de licence AGPL de la bibliothèque. Aucune ne mentionnait le nom de la bibliothèque sur la page des licences.

</details>

Est-ce qu'un outil signalant une bibliothèque comme interdite tranche la question juridique ? [L'article 13 de la GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) autorise expressément la combinaison d'une œuvre avec du code sous AGPLv3, sous réserve des exigences applicables en matière d'interaction réseau. **Ce que nous pouvons vérifier, c'est que les lecteurs ne trouvaient pas la bibliothèque sur la page des licences, et que le build maintenait l'avertissement de l'outil hors de vue des développeurs.**

## Cinquième partie — À la même enseigne

Ce qui a contrarié les auteurs de la lettre en 2022, c'est de découvrir ce qu'était devenu le nom Gitea seulement une fois le transfert terminé. Je pense qu'ils marquent un point. J'aimerais que le même soin soit apporté aux noms associés au code. Quelqu'un qui télécharge Forgejo devrait pouvoir ouvrir un fichier et voir le travail de qui il a reçu et à quelles conditions.

La lettre demandait à Gitea de respecter la communauté et d'expliquer ouvertement ses décisions importantes. J'aimerais que les organisateurs nous disent qui leur a demandé de parler au nom de la communauté. Combien de personnes ont signé les déclarations ajoutées au-dessus de leurs noms ?

De la lettre ouverte aux archives sources, ce qui m'importe, c'est de savoir quel nom est associé à quels mots et à quel travail. Les personnes qui signent une lettre devraient savoir sous quel nom elles vont apparaître. Les personnes qui écrivent du code devraient pouvoir trouver leur nom à côté de celui-ci.

**Si cette exigence était légitime envers Gitea en 2022, pourquoi ne pas en demander autant à Forgejo aujourd’hui ?**

---

**Post-scriptum**

J’ai largement fait appel à GPT et à d’autres outils d’IA pour l’enquête, l’analyse, la rédaction et la traduction de cet article. Ces outils ont eux-mêmes repéré et suivi une bonne partie des pistes présentées ici, mis au jour des éléments de preuve et soulevé bon nombre des questions abordées dans cet article.

Si vous contribuez à Forgejo et envisagez de modifier le code, la documentation, les annonces ou la page de comparaison à la suite de cette lecture, pensez à relire d’abord votre propre [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md).

Le premier point, surtout.

> This includes content that you authored but was motivated by a suggestion of AI.

Même si vous avez tout rédigé vous-même, vous devez signaler qu’une suggestion de l’IA vous en a donné l’idée.

**N’oubliez pas.**
