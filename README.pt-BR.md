Em outubro de 2022, o Gitea anunciou a criação de uma empresa. Dias depois, os autores de uma carta aberta começaram a coletar assinaturas em nome da comunidade do Gitea. Dois meses depois, nasceu o Forgejo. Essa é provavelmente a história que a maioria conhece. Nos comunicados e nas publicações do blog dos anos seguintes, o Forgejo apresentou sua criação como a resposta da comunidade à comercialização do Gitea e ao que chamou de tomada de controle do projeto por uma empresa. Destacou a gestão pela comunidade, a transparência, a liberdade do software e um rumo próprio para o desenvolvimento, independente do Gitea.

Eu queria saber até que ponto essa história se sustentava. Fui reler a carta aberta, os registros das eleições, a lista de signatários e os comunicados dos dois projetos. Também vasculhei o histórico do Git de cada um. O que descobri foi bem diferente da história que a maioria conhece. Vamos começar do começo.

## Parte I — Como tudo começou

### Por que o Gitea abriu uma empresa?

Ao seu sexto ano, o Gitea já havia tentado bounties, doações e grants. Onde mais ele poderia encontrar uma renda estável para as pessoas que mantêm o software?

[O anúncio da Gitea em 25 de outubro de 2022](https://blog.gitea.com/open-source-sustainment/) trouxe um exemplo prático. Algumas empresas estavam dispostas a pagar por suporte, mas possuíam regras internas contra a contratação de indivíduos. Uma empresa poderia assinar esses contratos e pagar mantenedores para realizar o trabalho. A Gitea disse que já havia oferecido empregos de meio período para vários mantenedores e esperava torná-los em tempo integral.

O mesmo post dizia que Lunny Xiao já havia transferido os domínios e as marcas registradas do Gitea para a nova empresa. Duas perguntas surgiram nos dias seguintes. O Gitea precisava de uma empresa para pagar seus desenvolvedores? E, mesmo que precisasse, por que a empresa deveria ficar com o nome Gitea?

### Deixar de solicitar 50.000 € significa que o Gitea tinha dinheiro de sobra?

Em 31 de outubro de 2022, Loïc Dachary ofereceu uma explicação bem diferente em [seu blog pessoal](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). Ele disse que foi pago pelo seu trabalho no Gitea desde o início. Da forma como ele via, o projeto não tinha dificuldades para pagar desenvolvedores. Os mantenedores principais tinham tanto dinheiro, argumentou ele, que poderiam se dar ao luxo de abrir mão de €50.000. Ele acusou os acionistas de usarem a sustentabilidade como cobertura para uma campanha de maximização de lucros.

Lembre-se do nome Loïc Dachary. Voltaremos a ele quando chegarmos às assinaturas. Primeiro, vamos seguir os €50.000.

Cliquei no valor de €50.000 no post do blog de Dachary. Isso me levou ao [seu relatório de subvenção de 3 de outubro de 2022](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981). O relatório não informa nenhum valor. Ele explica por que o trabalho estagnou.

Então, de onde veio esse valor? Segui os links do relatório até a aplicação. Em agosto de 2021, o [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827) detalhou um plano para solicitar €50.000 à NLnet para federação. Digamos que você tenha uma conta em um site e encontre um bug em um projeto hospedado em outro. A ideia é permitir que você reporte o bug e participe da discussão usando sua conta existente, sem precisar se cadastrar tudo de novo. O [rascunho do plano de trabalho](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924) utilizou o mesmo orçamento. A [página do projeto no site da NLnet](https://nlnet.nl/project/Gitea/) confirma a subvenção, mas não apresenta valores sobre a quantia concedida ou paga.

Os destinatários pretendidos não tinham certeza se poderiam dedicar tempo a isso. Ofertas para ajudar a incluir outros desenvolvedores na subvenção ficaram sem resposta até que ela expirasse. Aqui está a parte estranha. Desenvolvedores de fato [conseguiram mesclar parte do trabalho de base](https://github.com/go-gitea/gitea/pull/19133) como voluntários, enquanto as tarefas específicas cobertas pela subvenção permaneceram intocadas. Esta subvenção expirou em 1 de outubro de 2022.

Eu gostaria de saber por que ninguém respondeu àquelas ofertas de ajuda. Mas suponhamos que a papelada tivesse sido aprovada e cada uma das tarefas tivesse sido concluída. **Quem pagaria a alguém, no ano seguinte, para corrigir bugs, revisar patches e responder a solicitações de suporte?**

A Gitea esperava que contratos de suporte ajudassem a custear esse trabalho. Se isso funcionaria era uma pergunta justa. O próprio relatório de Dachary documenta problemas em encontrar pessoas com tempo disponível e em obter uma resposta. Ele não dá nenhuma indicação de que alguém tenha recusado a subvenção por já ter dinheiro suficiente. Ele nos diz ainda menos sobre se os acionistas estavam escondendo um interesse lucrativo.

### Uma carta aberta aos responsáveis eleitos pelo projeto Gitea

Voltando para 27 de outubro. A carta abordou a outra questão levantada pelo anúncio da empresa. O que aconteceria com os domínios e a marca registrada da Gitea?

A [carta aberta de outubro de 2022](https://gitea-open-letter.coding.social/) começa com “Dear Gitea Owners” (“Prezados Proprietários do Gitea”). Ela é endereçada a [Lunny Xiao, Matti Ranta e Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). No Gitea, “owner” (“proprietário”) era um papel do projeto que passava por eleição todo ano. Esses 3 haviam sido eleitos para atuar em 2022.

A primeira frase começa com “In the name of the Gitea Community who elected you last year” (“Em nome da Comunidade Gitea que elegeu vocês no ano passado”) e prossegue dando as boas-vindas à criação de uma empresa com fins lucrativos.

A segunda metade é fácil de passar despercebida se você ouviu a história contada como uma briga sobre a comercialização do Gitea. As pessoas que escreveram a carta estavam perfeitamente felizes que os desenvolvedores tirassem o sustento de lá. O que as deixou revoltadas foi descobrir, no [anúncio da nova empresa](https://blog.gitea.com/open-source-sustainment/), que Lunny Xiao já havia transferido os domínios e as marcas registradas do Gitea para ela. A carta fez 3 exigências.

1. Crie uma organização sem fins lucrativos de propriedade da comunidade Gitea.
2. Transfira a marca registrada e os domínios do Gitea para ele.
3. Renomear a empresa para evitar confusão com a organização sem fins lucrativos.

A carta encerrou com um julgamento sobre o quão mal o anúncio havia sido recebido. Em 28 de outubro, [um mantenedor do Gitea que se autodenomina como tal](https://news.ycombinator.com/item?id=33374148) concordou que o anúncio foi mal conduzido e chamou a carta de uma reação exagerada. Os organizadores [registraram essa objeção](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406) eles mesmos. Ele também não poderia falar por todos os mantenedores. Seu comentário mostra com que facilidade duas perguntas foram agrupadas. Você ficou insatisfeito com o anúncio? Você queria que a empresa fosse renomeada?

#### Desde quando os domínios e a marca pertenciam à comunidade?

[De acordo com Lunny](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), ele foi o proprietário pessoal tanto do `gitea.io` quanto do `gitea.com` desde o início. Conforme o projeto cresceu, ele registrou a marca Gitea para proteger sua marca.

Quando a carta apareceu, o Gitea já era um projeto open source popular com mais de mil contribuidores. Os organizadores queriam que os domínios e a marca fossem transferidos para uma organização sem fins lucrativos que ainda nem existia. Eles queriam até que a Gitea Ltd mudasse seu nome.

Quando, exatamente, a comunidade passou a ser dona desses ativos? Quando o projeto recebeu sua primeira contribuição externa? Quando o primeiro mantenedor se juntou ao time? Quando a contagem de estrelas no GitHub atingiu um certo número?

Segui a primeira nota de rodapé da carta até as [diretrizes de contribuição vigentes na época](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Elas de fato previam eleições anuais e uma transição para os novos proprietários do projeto eleitos. Não consegui encontrar nenhuma cláusula que exigisse que Lunny fizesse a entrega de seus domínios e marca registrados pessoalmente junto com isso.

O que significava “ownership” (propriedade) aqui? Eu voltei ao [primeiro rascunho de Lunny](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62) em 4 de novembro de 2016. Os proprietários que estavam saindo tinham que passar o poder para seus sucessores. A frase seguinte dizia que, se um proprietário quebrasse as regras de contribuição, os contribuidores poderiam fazer um fork do projeto e seguir em frente.

Então, a primeira pessoa a mencionar um fork neste documento foi o próprio Lunny. [Um revisor sugeriu](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) que os outros proprietários revogassem o status do proprietário infrator em vez disso. [A versão mesclada naquele dia](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96) já continha essa alteração. Um mês depois, quando a Gitea [explicou sua própria separação do Gogs](https://blog.gitea.com/welcome-to-gitea/), as questões levantadas foram quem poderia escrever no repositório e quem decidia quais contribuições aceitar.

Foi o [PR #631](https://github.com/go-gitea/gitea/pull/631), mesclado em 10 de janeiro de 2017, que [mudou a redação](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5) de "entregar o poder" para "renunciar à propriedade". Essa foi a redação que os signatários da carta encontraram em 2022. Leia até o fim da frase, porém, e os destinatários continuam sendo os novos proprietários eleitos. A cláusula não nomeia nem os domínios nem a marca registrada, e não designa nenhuma organização sem fins lucrativos para recebê-los.

Projetos de código aberto já colocaram organizações sem fins lucrativos no comando de suas marcas e domínios anteriormente. Em 2021, a Mozilla [transferiu as marcas e os ativos de infraestrutura do Rust para a recém-formada Rust Foundation](https://rustfoundation.org/media/hello-world/).

Então, a proposta de criar uma organização sem fins lucrativos me pareceu perfeitamente comum.

O que me chamou a atenção foi a mudança de verbo. A [carta aberta](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md) pedia que os domínios e a marca fossem transferidos (“transferred”). Já em [um rascunho da mensagem de divulgação da carta](https://codeberg.org/forgejo/gitea-open-letter/issues/5), os organizadores pediam que fossem devolvidos (“given back”).

**Entregar algo à comunidade e devolver algo a ela são duas coisas diferentes.**

Uma é uma proposta sobre quem deve deter esses ativos de agora em diante. A outra deixa você com a impressão de que a comunidade um dia os possuiu e alguém os tomou de nós.

Eu analisei o [anúncio de lançamento do Gitea](https://blog.gitea.com/welcome-to-gitea/), os [registros das eleições](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399) e as [diretrizes de contribuição](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Ainda não encontrei nenhum registro de que a comunidade tenha sequer sido dona desses domínios e da marca registrada, ou de que tenha pedido ao Lunny para mantê-los em seu nome.

#### Afinal, o Gitea respondeu?

Em 30 de outubro, Lunny e techknowlogick [escreveram no blog oficial da Gitea](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) que a transferência havia ocorrido e que os proprietários do projeto continuariam votando sobre o financiamento e a direção do projeto. O post deles abordou as preocupações da comunidade. Em nenhum momento mencionaram a carta, intermediários ou uma decisão dos acionistas sobre as 3 demandas.

O relato sobre intermediários vem da [atualização de 30 de outubro dos organizadores da carta](https://gitea-open-letter.coding.social/updates/). **Eles disseram** que ocorreram discussões e que os acionistas discordaram das exigências. Não encontrei nenhuma declaração da Gitea confirmando esse relato das conversas.

Na [declaração de encerramento](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md), os próprios organizadores reconheceram que conversas haviam ocorrido. No entanto, “the shareholders of Gitea Ltd do not agree to the demands” (“os acionistas da Gitea Ltd não concordam com as exigências”) tornou-se “Gitea Ltd decided to ignore the demands” (“a Gitea Ltd decidiu ignorar as exigências”). Os acionistas rejeitarem as exigências é uma coisa. Ignorá-las é outra.

O post respondeu a todas as 3 exigências ponto a ponto? Não. Mas a Gitea abordou publicamente quem detinha os domínios e a marca registrada e quem decidiria o rumo do projeto. Os organizadores até linkaram para esse post em sua declaração de encerramento. **Os próprios registros de log deles indicam discordância. A declaração de encerramento cita uma resposta pública. Que evidências eles tinham de que a empresa “decided to ignore the demands” (“decidiu ignorar as exigências”)?**

Siga o link na declaração de encerramento e você cairá no blog oficial da Gitea. Para assinar a carta em nome da comunidade Gitea, no entanto, era necessário sair do próprio repositório da Gitea e encontrar uma organização chamada SocialCoding em outra plataforma.

## Parte II — Quem fala em nome da comunidade do Gitea?

### Por que coletar assinaturas no Codeberg para falar em nome da comunidade do Gitea?

Se você quisesse assinar a carta, [as instruções de 27 de outubro](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md) o direcionariam para o Codeberg. Foi solicitado que você adicionasse seu nome a um arquivo e abrisse um pull request em `SocialCoding/gitea-open-letter`. A lista era mantida lá, fora do repositório do GitHub da Gitea. **Você não precisava provar que já havia contribuído para a Gitea.**

Se eu acompanhasse o Gitea através do seu repositório no GitHub e do fórum oficial, como eu saberia que um grupo chamado SocialCoding estava coletando assinaturas em nome da minha comunidade em outra plataforma?

Um detalhe no [rascunho do convite](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) me chamou a atenção. O autor trabalhava com o código do Gitea todos os dias, mas não tinha uma conta no GitHub. Tenham isso em mente.

Isso explica por que alguém poderia ter dificuldade em abrir um pull request no GitHub. Mas os organizadores estavam pedindo apoio de toda a comunidade Gitea. Como eles planejavam alcançar as pessoas que acompanhavam o projeto apenas pelo GitHub?

Os organizadores tentaram contatar os contribuidores do Gitea. A [Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7) pediu que as pessoas entrassem em contato com contribuidores recentes antes do anúncio público. Ela classificou os candidatos por 3 meses de commits, deixando de fora pessoas que o autor acreditava estarem envolvidas na empresa. O autor também sugeriu contatar participantes de eleições passadas. No dia seguinte, a [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19) pediu aos apoiadores que espalhassem a notícia e impulsionassem os posts uns dos outros.

O plano de divulgação foi escrito em outubro de 2022 e referia-se a pessoas que haviam votado na “eleição do ano passado”. Aquela votação ocorreu em [dezembro de 2021](https://github.com/go-gitea/gitea/issues/17872) e escolheu os proprietários para 2022. O link no plano, no entanto, leva à [votação de dezembro de 2020](https://github.com/go-gitea/gitea/issues/13801). O “2021” em seu título refere-se ao mandato.

Quantas pessoas responderam? Na tarde de 28 de outubro, [um organizador relatou](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) ter recebido uma única resposta e disse que outro lote de e-mails seria enviado. [Outra pessoa se ofereceu para ajudar a contatar os contribuidores](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828). Esse foi o relatório de progresso de apenas uma pessoa, e ele nos diz muito pouco sobre a resposta geral.

A lista de assinaturas nos oferece um ponto de comparação útil. Quando os organizadores [adicionaram “DRAFT”](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea) na noite de 27 de outubro, [6 nomes já estavam lá](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). No momento em que eles [removeram esse título](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6) no dia seguinte, [havia 9](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). As 3 exigências da carta permaneceram as mesmas durante todo o tempo.

Os organizadores tiveram liberdade para escolher o local e decidir quem convidar primeiro. Mas quantas pessoas nunca viram o convite? A lista nos diz quem escolheu assinar. Ela não pode nos dizer quantos contribuidores ouviram falar da carta, quantos recusaram ou como o restante se sentiu.

### Quantas pessoas que votaram também assinaram a carta?

A carta começa invocando a comunidade que elegeu os proprietários da Gitea no ano anterior. As votações ainda são públicas.

Quem pôde votar na eleição a que a carta se refere? O [guia de contribuidores em vigor na época](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282) dizia que todos os contribuidores podiam votar. Mas o primeiro parágrafo do [aviso de eleição de dezembro de 2021](https://github.com/go-gitea/gitea/issues/17872) dizia que apenas mantenedores podiam votar ou se candidatar.

Nas [eleições de dezembro de 2021](https://github.com/go-gitea/gitea/issues/17872), os eleitores indicaram suas escolhas em comentários no GitHub. Eu contei 25 votos antes de [os resultados serem publicados](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847). Uma conta listou os mesmos 3 candidatos em [1 de dezembro](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395) e [29 de dezembro](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208).

<details>
<summary>Por que 25 comentários de votação correspondem a apenas 24 contas?</summary>

Eu somei os votos. Contando todos os 25 comentários, lunny e zeripath ficam com 23 votos cada e techknowlogick com 22, exatamente os totais que a Gitea anunciou. Contando cada conta apenas uma vez, temos 22, 22 e 21. O quarto lugar teve três votos, então as mesmas 3 pessoas venceriam de qualquer maneira. **Isso deixa 24 contas de votação distintas.**

Cruzar essas contas com [a lista de mantenedores da época](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS) revelou uma armadilha. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636) não está nela. Abra [o PR onde ele se adicionou](https://github.com/go-gitea/gitea/pull/1229/files) e lá está ele, sob geek1011. Outro voto veio de [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068). Esse nome [apareceu na lista em abril de 2023](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), mas alguém o cumprimentou com [“Welcome back!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860) Não consigo estabelecer o status dele no dia da eleição apenas por essa lista. A mesma cautela se aplica à carta. Um nome que eu não consiga identificar pode pertencer a alguém com histórico no projeto.

</details>

**Das 24 contas que votaram publicamente, consegui relacionar apenas uma às assinaturas, [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795).** Gusted votou em lunny, techknowlogick e zeripath, as 3 pessoas a quem a carta posteriormente se dirigiria.

Dez meses depois, quando a carta circulou, [a lista de mantenedores](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS) listava 52 pessoas. Consegui associar duas delas a assinaturas, [Gusted](https://github.com/go-gitea/gitea/pull/17581) e [noerw](https://github.com/go-gitea/gitea/pull/13997), ou seja, 3.85% da equipe. Não encontrei nenhum voto de noerw na thread da eleição.

E quanto a outro signatário, qwerty287? A Gitea mergeou [34 dos seus PRs](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) em um ano. Mas [entrar para o time de mantenedores](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers) envolvia se candidatar ou ser convidado e assumir code reviews. Nenhum número de patches mergeados coloca você nesse time automaticamente. Eu não consegui encontrar qwerty287 na lista.

Mesmo que cada colaborador tivesse votado, a eleição teria decidido apenas quem administraria o Gitea no ano seguinte. Dez meses depois, a carta exigia que os domínios e as marcas registradas passassem para uma organização sem fins lucrativos. Você poderia contar cada voto naquela eleição e ainda assim não teria ideia de quantos colaboradores apoiavam essa demanda.

Os organizadores colocaram o [rascunho do convite](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827) de uma forma bem acertada. Um grupo de desenvolvedores e usuários do Gitea havia escrito uma carta. Isso se ajusta às evidências. **“A group of Gitea developers and users wrote this letter” (“Um grupo de desenvolvedores e usuários do Gitea escreveu esta carta”) e “we write in the name of the Gitea Community” (“escrevemos em nome da Comunidade Gitea”) são duas afirmações diferentes. A primeira nos diz quem a escreveu. A segunda exige uma explicação sobre quem os autorizou a falar em nome da comunidade.**

### Participar de 16,34% dos commits dá o direito de falar por todos os colaboradores?

O [arquivo de 29 de outubro](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/) mostra 44 nomes. A [lista final](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) tem 49. A [Gitea relatou](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) mais de 1.000 contribuidores na época. Mesmo que cada assinatura viesse de um contribuinte diferente, isso representa **menos de 4,9%** deles.

Há uma objeção justa aqui. E se apenas um punhado de mantenedores tivesse assinado, mas as pessoas na carta tivessem feito a maior parte do trabalho?

Uma contagem de cabeças deixa passar algo importante. Alguns daqueles nomes pertenciam a pessoas que escreviam código para o Gitea semana após semana. Eu gostaria de ouvir o que elas pensam sobre o futuro do projeto.

Em todo o grupo, doze entradas coincidem com créditos de autor ou coautor no [histórico do Gitea anterior à carta](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353). Esse histórico, por si só, não pode nos dizer quem mais ajudou com tradução, testes ou discussões. Esses nomes aparecem em 369 de 9.698 commits que não são de merge desde o split do Gogs, ou 3,80%. Ao estreitar a janela para o ano anterior à carta, a participação na branch principal sobe para **302 de 1.848 commits, ou 16,34%**.

Quão amplamente esse trabalho foi distribuído entre os signatários?

| No ano anterior à carta | Commits | Participação de todos os 1.848 commits |
| --- | ---: | ---: |
| Pelo menos um signatário correspondente | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Pelo menos um de Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) ou [qwerty287](https://github.com/go-gitea/gitea/pull/18002) | 272 | 14.72% |
| Outros signatários, sem nenhum dos três | 30 | 1.62% |

Gusted foi creditado como autor em 198 commits e coautor em outros 27. Contando cada commit compartilhado apenas uma vez, **nove de cada dez dos 302 commits creditados aos signatários envolveram pelo menos uma dessas três pessoas.**

<details>
<summary>Quanto contribuíram os nove primeiros signatários? E se contarmos os PRs aceitos?</summary>

Lembra daqueles 9 nomes que já estavam na carta quando o cabeçalho “DRAFT” sumiu? Só esses 9 foram responsáveis por 255 dos 1.848 commits do ano anterior, ou 13.80%. Conforme a lista crescia de 9 para 49 nomes, o número de commits que eu conseguia associar subia de 255 para 302.

As 40 entradas posteriores corresponderam a 54 commits. Por que o total subiu apenas 47? Sete commits tinham alguém de cada grupo. Veja o [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a). Seu autor, Gusted, era o oitavo na carta. Um coautor, Felipe Sologuren, era o décimo quinto. Ambos contribuíram. O commit é contado apenas uma vez.

Os pull requests contam uma história bem semelhante. Durante aquele ano, o GitHub registrou [2.112 PRs mesclados](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26) entre as branches do Gitea. [Gusted abriu 248](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287 abriu 34](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287) e [noerw abriu 22](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw). Juntos, isso soma 304, ou 14.4%. Um backport pode ter seu próprio PR, portanto, esses números contam algo diferente dos commits na branch principal.

</details>

Se eu quisesse saber se Gusted conhecia bem o codebase do Gitea, esses 225 commits seriam evidências bem convincentes. Mas quantas pessoas queriam que a empresa mudasse de nome? **A assinatura de Gusted me diz onde uma pessoa se posicionava. Eu poderia ler todos os 225 commits e ainda assim não aprender nada sobre o posicionamento de uma segunda pessoa em relação a essa questão.**

Então, quando leio “In the name of the Gitea Community” (“Em nome da Comunidade Gitea”), ainda fico com uma dúvida. Como trabalhar em 16.34% dos commits dá aos signatários o direito de falar por todos os contribuidores? Algumas das pessoas que não assinaram podem muito bem ter concordado. Outras podem ter discordado. Para descobrir, teríamos que perguntar a elas.

Depois de contar os commits, voltei ao topo da lista. Lembram daquele blogger que disse que a Gitea tinha dinheiro sobrando?

[A primeiríssima assinatura](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449) foi a de Loïc Dachary. Ele também havia escrito [o primeiro rascunho](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Então, me deparei com um post mais antigo no blog dele chamado [“Why I deleted my GitHub account”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/).

### Como ele continuou contribuindo para o Gitea após deletar sua conta no GitHub?

Aquele post era de 2018. Talvez ele tivesse aberto outra conta? Encontrei [uma resposta que ele escreveu para Lunny em 14 de junho de 2022](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3). Ele disse que talvez tivesse perdido os desenvolvimentos recentes porque não tinha uma conta no GitHub.

Isso soou familiar. O rascunho do convite no Codeberg agora lista seu autor como Ghost, então uma construção de frase semelhante não pode identificar o escritor.

Pegue o próprio perfil do Codeberg de Dachary. O [snapshot de março de 2023](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary) e o [snapshot de 23 de agosto de 2024](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) mostram tanto Loïc Dachary quanto uma data de adesão em 15 de abril de 2021. Quando verifiquei [o mesmo username](https://codeberg.org/api/v1/users/dachary) em dezembro de 2026, a data de criação da conta era 4 de outubro de 2026.

Sua [proposta de janeiro de 2024 para alterar os membros de sua equipe](https://codeberg.org/forgejo/governance/pulls/66) agora lista Ghost como autora. [O commit do Git](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) ainda traz o nome de Loïc Dachary. Apenas os nomes de usuário de hoje não podem me dizer quem escreveu o convite ou quem usa esse handle no Codeberg agora.

Então, como ele conseguiu colocar código no Gitea? Eu encontrei o [nome de Dachary no próprio histórico Git do Gitea](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d).

Menos de 3 semanas após sua resposta a Lunny, o Gitea realizou o merge de um commit adicionando testes para migração de repositórios. Na última linha da mensagem, encontrei `Co-authored-by: Loïc Dachary`.

Eu revi o histórico do Gitea antes da carta. **Doze commits** o listavam como coautor.

<details>
<summary>Quais pull requests correspondem aos 12 créditos de coautor de Dachary?</summary>

Estes commits da branch principal do Gitea listaram Dachary sob `Co-authored-by` até 26 de outubro de 2022. Agrupá-los pela conta que abriu cada pull request mostra como o trabalho chegou ao GitHub.

- Cinco abertos por realaravinth, [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- Sete abertos por singuliere, [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

No caso do PR #18124, o nome de Dachary aparece no campo Signed-off-by, mas não na lista de coautores. Esse commit ficou fora dos doze. Várias pessoas podem contribuir para um mesmo pull request, e a contagem não diz nada sobre quanto cada uma recebeu.

</details>

A resposta estava bem ali na [#20121](https://github.com/go-gitea/gitea/pull/20121), o pull request por trás daquele commit de julho. A conta que o abriu era realaravinth. A primeira frase dá o crédito a Dachary, da ForgeFriends, e a seguinte faz o link para a alteração original. Ela aponta para a [própria instância GitLab da ForgeFriends](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends), merge request 52.

Eu voltei alguns meses no tempo. Em [#18124](https://github.com/go-gitea/gitea/pull/18124), realaravinth diz explicitamente que está enviando o patch em nome de Dachary. [No commit mesclado](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22), o nome de Dachary aparece sob `Signed-off-by`. Uma contagem apenas de créditos de coautoria deixaria esse passar.

Então, outra pessoa vinha abrindo pull requests para ele. Procurei por realaravinth e me vi de volta à [lista de assinaturas](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md). **O primeiro nome era Loïc Dachary, que escreveu o patch. O segundo era Aravinth Manivannan, que o submeteu.**

#### O que era o ForgeFriends?

O ForgeFriends visava permitir que desenvolvedores em diferentes plataformas trabalhassem juntos no mesmo código, issues e patches. No [fórum do Gitea](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406), Dachary explicou como isso o levou a trabalhar no formato de migração e no espelhamento de projetos do Gitea.

O ForgeFriends usou o Gitea para hospedar seu código? Eu acabei de rastrear o patch de volta para o GitLab. Um [anúncio de webinar de janeiro](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225) explicou que o ForgeFriends usava o Gitea como uma biblioteca de software. O autor, Arnold Schrijver, foi o quarto signatário da carta. Ele também realizou o [commit inicial no repositório da carta](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15).

Abri [a lista de assinaturas](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md) novamente. Vários dos primeiros 8 nomes pareciam familiares.

- Primeiro, Loïc Dachary. Ele escreveu código para o ForgeFriends e delineou seus [planos de desenvolvimento](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852).
- Segundo, Aravinth Manivannan. Ele [enviou patches para o Gitea em nome de Dachary](https://github.com/go-gitea/gitea/pull/18446).
- Quarto, Arnold Schrijver. Ele [ajudou a organizar aquele webinar](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- Quinto, Anthony Wang. Os links nos relatórios da ForgeFriends de [março](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) e [junho](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) me levaram a [um commit do Gitea para federação](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666) com o mesmo nome. Não consegui vincular as duas contas diretamente, então o deixei fora da contagem.
- Oitavo, Gusted. Ele [avaliou uma biblioteca para federação](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md) e surgiu na [discussão de julho sobre um novo pedido de subvenção](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823).

Tudo isso aconteceu antes de a Gitea anunciar a empresa. Quatro dos primeiros 8 signatários já haviam se envolvido no desenvolvimento, eventos ou discussões de financiamento do ForgeFriends.

**Eu achei que estava conferindo assinaturas em uma carta da comunidade Gitea. Como eu acabei lendo algo que parecia um relatório mensal do ForgeFriends?**

O que finalmente deixou a relação clara foi a [estratégia de desenvolvimento de Dachary, publicada em 28 de agosto](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852). Ele deu o crédito a realaravinth e singuliere por enviarem patches para ele. E descreveu o ForgeFriends de forma mais precisa como **um fork de longa duração do Gitea**.

O [guia de manutenção](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429) mostra o que isso significava. Toda vez que o ForgeFriends puxava código novo do Gitea, precisava reaplicar suas próprias alterações. De acordo com o [relatório de 21 de outubro](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/), isso acontecia toda semana. Consiga um patch aceito upstream e você terá um patch a menos para manter na semana seguinte.

Parece familiar? Em seus primeiros dias, o Forgejo também [acompanhava o branch de desenvolvimento do Gitea toda semana](https://gitea-open-letter.coding.social/updates/) da mesma forma.

Dachary esperava conseguir mesclar a maioria das mudanças no Gitea ao longo do tempo. Mas ele achou difícil fazer com que mudanças arquiteturais fossem aceitas upstream. Ele ajustou seus planos, movendo o trabalho no formato de intercâmbio de dados F3 para um pacote separado para reduzir as mudanças que o Gitea teria que aceitar.

Sua avaliação foi além. Em sua visão, mesmo pequenos passos em direção a mudanças arquiteturais estavam fora de alcance, a menos que um proprietário ou alguém com direitos de merge escrevesse o código. No entanto, a Gitea havia feito o merge do primeiríssimo passo que ele citou lá em março. [Issues importadas agora podiam manter seus IDs originais](https://github.com/go-gitea/gitea/pull/18446). O [próprio relatório da ForgeFriends](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) dizia que 7 semanas de discussão era algo bastante normal para uma mudança que adicionava uma tabela ao banco de dados. Lembrar um ID estava longe de uma sincronização total bidirecional. Onde os próximos passos travaram?

#### O que aconteceu com aquela tabela?

Busquei pela tabela pelo nome, `ForeignReference`. O próximo lugar onde ela apareceu foi em uma discussão sobre um upgrade de banco de dados.

Em [6 de setembro de 2022](https://github.com/go-gitea/gitea/issues/21086), um usuário relatou que seu cluster MySQL exigia que cada tabela tivesse uma chave primária. Uma atualização do Gitea havia encontrado tabelas sem uma. Em [26 de outubro](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515), o mesmo usuário voltou para dizer que ainda não conseguia atualizar.

No dia seguinte, [Lunny nomeou a tabela](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). Era aquela adicionada em março para acompanhar os números de issues no site original. Três minutos depois, [wxiaoguang perguntou](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) o que a tabela estava fazendo. Se nada dependia dela ainda e ninguém sabia exatamente como usá-la, poderiam descartá-la e trazê-la de volta quando precisassem?

Cerca de 8 horas e meia depois, Dachary escreveu [o primeiro rascunho da carta aberta](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab). Não sei se ele tinha visto aquele comentário. O que eu aprendi com as discussões das semanas seguintes foi onde o design encontrou problemas.

[wxiaoguang deu um exemplo](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). O Site A envia uma issue para o Site B, que a repassa para o Site C. Cada site atribui seus próprios números. Agora o B desliga. Se tudo o que o C tem é o número que o B atribuiu, como ele encontra a issue original no A?

Um de seus comentários posteriores não se sustentou quando verifiquei o código. Ele disse que o Gitea [escrevia na tabela, mas nunca a lia](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931). Na época, [carregar os detalhes de uma issue](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) [consultava aquela tabela](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348). Procurar o número de B ainda não diria a C como retomar a sincronização com A.

Quem queria manter a tabela?

Em 17 de novembro, [Lunny explicou](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965) que o trabalho futuro em federação precisaria disso. Em 4 de dezembro, [zeripath postou um patch](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971) para adicionar a chave primária que faltava. Ainda em 23 de dezembro, [Lunny ainda sugeria](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721) que eles fizessem o merge da correção primeiro e discutissem a exclusão da tabela em um PR separado.

Então [outro teste falhou durante a reconstrução da tabela](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). A Gitea [o descartou naquele dia](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). A Forgejo herdou [exatamente o mesmo commit](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed).

Dê mais uma olhada nesses dois nomes, Lunny e zeripath.

**A carta aberta foi endereçada aos [três proprietários da Gitea](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners). Um deles estava explicando por que a tabela ainda era necessária. Outro já havia escrito uma correção.**

### O que a nova empresa da Gitea significou para o ForgeFriends?

Eu tinha saído em busca de uma explicação para aqueles 12 commits. Quando voltei ao post de estratégia de agosto do Dachary, o encontrei discutindo a empresa Gitea antes mesmo de ela ter sido anunciada publicamente.

Dachary disse que começou assumindo que o Gitea era gerido por voluntários sem apoio de nenhuma empresa. Ele também escreveu que um proprietário do projeto lhe disse, em particular, que pessoas estavam arrecadando fundos para abrir uma empresa de serviços baseada no Gitea. **Em agosto, ele já tinha ouvido falar de planos para uma empresa.** Ele não disse que sabia que os domínios e a marca registrada iriam junto.

Um mês antes, ele havia [apresentado um projeto separado chamado Hostea](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541) no fórum do Gitea. Ele convidou os 3 proprietários do projeto a considerarem a adesão do Gitea e descreveu um plano para dedicar 25% da receita às dependências, incluindo o Gitea. O Hostea oferecia hospedagem e serviços. O ForgeFriends trabalhava na colaboração entre plataformas.

Esse contexto mudou a forma como li a carta. Se o seu próprio trabalho depende de acompanhar o Gitea toda semana, quem decide quais mudanças são aceitas upstream importa demais. Mas Dachary já havia enfrentado essas dificuldades antes do anúncio. O timing torna difícil culpar tudo apenas à comercialização.

#### Quem pagou Dachary?

Isso me trouxe de volta à pergunta que deixei pendente sobre o post de blog dele de 31 de outubro. Dachary disse que foi pago pelo seu trabalho no Gitea desde o início. Dado de onde vieram aqueles patches, eu me perguntei o que encontraria nos registros de financiamento do ForgeFriends.

Sua [divulgação de financiamento de 9 de janeiro de 2022](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573) detalha seus planos para o ano. Ele queria trabalhar em tempo integral no ForgeFriends. Seu empregador, Easter Eggs, poderia cobrir cerca de 6 meses de seu salário. Ele planejava pagar pelos [outros 6 meses por conta própria](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473). O [relatório de fevereiro](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/) do projeto descreveu isso como financiamento indireto.

De onde veio o dinheiro do empregador dele? Dachary citou o crédito de imposto para pesquisa (CIR) da França e uma subvenção da NLnet para [Armazenar Eficientemente Nosso Patrimônio de Software](https://nlnet.nl/project/SWH-Retrieval/). Parte do trabalho sobre formatos de intercâmbio de dados coincidiu com o ForgeFriends. Essa subvenção era separada dos €50.000 mencionados em seu post de blog de outubro.

Então sim, ele contribuiu para o Gitea. Seus planos de financiamento não nos dizem quem pagou por cada patch. **Mesmo que o empregador dele estivesse disposto a pagá-lo por esse trabalho, o que isso nos diz sobre a capacidade do Gitea de manter mantenedores na folha de pagamento?**

## Parte III — Como uma carta aberta deu origem a um novo projeto

### Por que a página continuou mudando depois das primeiras assinaturas?

Seguir o primeiro nome da lista me trouxe de volta à própria carta. Sabemos quem assinou. Quanto do que vemos na página hoje estava lá quando eles o fizeram?

Geralmente, você termina de escrever uma carta aberta antes de pedir para as pessoas assinarem. Quando a maioria das assinaturas já havia sido coletada, os trechos mais proeminentes desta página sequer tinham sido escritos.

Eu começaria pelo [snapshot de 29 de outubro](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/). [A página hoje](https://gitea-open-letter.coding.social/) abre com um anúncio de que o Forgejo está no ar.

Eu voltei para [a última versão da carta antes de os organizadores adicionarem sua decisão de fazer um fork](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md). Ela já tinha **47 assinaturas**. Pedia aos proprietários da Gitea que estabelecessem uma organização sem fins lucrativos gerida pela comunidade, transferissem a marca e os domínios para ela e renomeassem a empresa. Em nenhum momento ela pedia que alguém endossasse um fork.

[Em 30 de outubro, os organizadores escreveram uma declaração de encerramento separada](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). A carta havia falhado, disseram eles, e a única opção restante era fazer um fork sob um novo nome. No dia seguinte, eles [colocaram essa declaração acima da carta](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). Em 16 de novembro, eles [anunciaram o nome Forgejo](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644) e [registraram o acordo do Codeberg para hospedar o projeto](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). Em 15 de dezembro, eles [colocaram o anúncio de lançamento acima da declaração de encerramento](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). Mesmo na [versão final](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md), o convite para assinar ainda pedia às pessoas que apoiassem “esta carta aberta”.

O [primeiro relatório mensal](https://forgejo.org/2022-12-26-monthly-update/) do Forgejo fornece uma data precisa para o anúncio, 15 de dezembro de 2022. Os relatos do [segundo](https://forgejo.org/2024-10-monthly-update/) e do [terceiro](https://forgejo.org/2025-10-monthly-report/) aniversário situam o evento em outubro e linkam para a carta aberta.

**Acho que essa é uma maneira astuta de apresentar uma carta aberta.**

As 3 exigências continuam lá, e as assinaturas estão exatamente onde estavam. Mas abra a página hoje e a primeira coisa que você vê é o anúncio do lançamento do Forgejo. Role para baixo e você encontrará a decisão de fazer o fork. Só então você chega à carta original e àqueles 49 nomes.

Se eu não tivesse vasculhado o histórico do Git, como eu saberia que 47 daqueles nomes já estavam lá antes de alguém adicionar a decisão de fazer um fork?

É fácil escorregar de uma afirmação para outra aqui. “Essas pessoas pediram à Gitea para transferir os domínios e a marca para uma organização sem fins lucrativos” pode facilmente se transformar em “Essas pessoas apoiaram nossa decisão de iniciar o Forgejo”.

As assinaturas sustentam a primeira afirmação. O que sustenta a segunda?

Se o objetivo era manter os leitores atualizados, por que não colocar as atualizações abaixo das assinaturas e assiná-las com os próprios nomes dos organizadores? Assim, saberíamos num relance quem defendeu o quê.

**Você não pode pegar minha assinatura hoje e decidir o que mais será colocado acima dela amanhã.**

### Como a “tomada de controle” virou fato consumado?

Em 15 de dezembro, o [Forgejo foi lançado](https://forgejo.org/2022-12-15-hello-forgejo/) sob os cuidados da Codeberg e.V., que deteria seus domínios e marcas registradas. O anúncio afirmou que a carta “remained unanswered” (“permaneceu sem resposta”). Se os organizadores sabiam da posição dos acionistas, como diz o relato de outubro deles, por que omitir isso? Os leitores poderiam facilmente sair com a impressão de que houve silêncio. Se alguém enviou uma resposta formal à carta é uma questão à parte.

A [declaração de encerramento](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md) vai além. Ela diz que a Gitea confirmou que a empresa tinha “total control” (“controle total”) do projeto. Siga a citação e você chegará à resposta da Gitea de 30 de outubro. A transferência deu à empresa um poder considerável sobre a marca. O post também disse que os proprietários do projeto continuariam votando. Isso não sustenta a atribuição de uma afirmação de controle total à Gitea.

A redação mudou em questão de horas. Às 10:47 CET de 30 de outubro, as [notas de trabalho dos organizadores](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636) tratavam o controle corporativo e o financiamento de capital de risco como uma contingência a ser planejada. Às 17:02 CET, a conclusão dizia que o controle havia sido confirmado. O [log do mesmo dia](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md) afirma que os acionistas discordaram. Essa é a troca que vimos anteriormente. Discordar de alguém, ignorá-lo e assumir o controle de um projeto são três alegações diferentes. O post também não estabeleceu o financiamento de capital de risco.

É aqui que o rastro de citações fica interessante. O [post de lançamento do Codeberg](https://blog.codeberg.org/codeberg-launches-forgejo.html) reconheceu o segundo post do Gitea, mas linkou para a carta aberta para sustentar a alegação de takeover. O [primeiro relatório mensal do Forgejo](https://forgejo.org/2022-12-26-monthly-update/) disse que a Gitea Ltd havia confirmado o takeover. Seu link te leva de volta à conclusão dos organizadores. [Um ano depois](https://forgejo.org/2023-11-monthly-update/), o takeover era simplesmente parte da frase de abertura. A [página de comparação](https://forgejo.org/compare-to-gitea/) vai além, atribuindo decisões à busca pelo lucro sem identificar uma decisão específica ali. Siga os links de volta até o fim e você ainda acabará na interpretação contestada do post de 30 de outubro.

Então me deparei com outro trecho naquele mesmo relatório mensal.

Segundo o próprio relato do Forgejo, o Codeberg acaba controlando o Forgejo. No entanto, espera-se que o Forgejo decida por si mesmo como será governado.

Espera aí.

Então o Codeberg pode ter o controle total e o Forgejo ainda pode se autogovernar.

Por que a Gitea Ltd não poderia deter os domínios e a marca registrada enquanto os proprietários eleitos da Gitea continuavam votando no direcionamento do projeto?

O que o Gitea realmente confirmou naquele post de blog tão citado foi que os domínios e a marca registrada haviam sido transferidos para a empresa.

**Então, quem disse que a empresa agora tem o controle total do projeto?**

#### A Gitea ainda realizou uma eleição naquele dezembro?

Se a empresa tivesse assumido o controle total, o que teria acontecido com a eleição anual?

[A Gitea publicou os resultados em 3 de fevereiro de 2023](https://blog.gitea.com/quarterly-23q1/). As 3 pessoas que receberam a carta lideraram a votação novamente em dezembro de 2022. techknowlogick obteve 16 votos, Lunny 13 e zeripath 10. No entanto, na [nova lista](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491), os 2 primeiros aparecem sob indicações de empresas.

A explicação está na metade inferior da [contagem da primeira rodada](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png). Além de escolher pessoas, os eleitores responderam a duas perguntas. A nova proposta de governança deve ser aprovada? 18 a favor, um contra, cinco abstenções. Se vagas de eleitos surgissem como resultado, os próximos candidatos na fila deveriam preenchê-las? 20 a favor, um contra, três abstenções.

Os 3 proprietários eleitos deram lugar a um Comitê de Supervisão Técnica de 6 pessoas. A comunidade elegeu 3 membros e a empresa nomeou 3. Lunny e techknowlogick ocuparam as cadeiras da empresa. zeripath manteve uma cadeira da comunidade. O próximo da lista foi 6543, com 9 votos. Dois candidatos empataram com 6 para a última vaga. [No segundo turno](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png), jolheiser venceu por 12 a 5, com uma abstenção.

Desta vez, a votação foi secreta. A Gitea afirmou que um observador adicionou votos tardios aos totais do primeiro turno. Podemos conferir a aritmética nas tabelas, mas não podemos recontar os votos individuais da mesma forma que poderíamos ter feito no ano passado. Mais importante ainda, **aqueles 18 votos aprovaram a proposta de governança. Nada naquela contagem pedia aos eleitores que aprovassem a transferência dos domínios e da marca registrada.**

Agora considere a [página de comparação do Forgejo](https://forgejo.org/compare-to-gitea/), que afirma que a empresa controla o projeto por meio da propriedade dos domínios e da marca registrada. A empresa certamente garantiu 3 assentos garantidos. Mas a [regra de votação da Gitea para o roadmap](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531) dava um peso ligeiramente maior aos assentos da comunidade. Sob essa regra, os 3 votos da empresa não poderiam aprovar uma proposta contra as objeções dos 3 membros da comunidade. É o que a regra implica. Eu não consegui encontrar uma chamada nominal publicada mostrando uma votação de roadmap dividida em 3 a 3 nesses termos. Quem detém a marca registrada e quem pode aprovar uma proposta de roadmap são questões distintas.

<details>
<summary>Quando ocorreu o primeiro empate numa eleição do Gitea?</summary>

[O anúncio da eleição de 2026 do Gitea](https://blog.gitea.com/toc-election-2026/) afirma ser a primeira vez que dois candidatos empataram. No entanto, [o relatório trimestral anterior](https://blog.gitea.com/quarterly-23q1/) descreve um segundo turno após um empate. Há uma distinção. A eleição anterior escolheu proprietários, e o novo estatuto transformou o resultado em uma disputa por assentos no comitê. Em 2026, os candidatos estavam concorrendo ao comitê desde o início.

Mais uma vez, dois candidatos tiveram 6 votos cada. Desta vez, um script desempatou. Na [sessão que delvh postou](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802), TheFox apareceu antes de Christopher na lista. TheFox venceu. Como delvh apontou, a regra de ordenação alfabética foi adicionada após o sorteio.

Repeti o sorteio com a mesma seed. A ordem no screenshot resulta em TheFox. Coloque ChristopherHX primeiro, como [a regra escrita subsequente](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198) exige, e ChristopherHX vence. [Um segundo screenshot](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266) mostra ChristopherHX aceitando o resultado. Leia os dois registros juntos e você verá por que seguir as instruções publicadas hoje resulta em um vencedor diferente.

</details>

### Quando eles começaram a planejar o fork?

A declaração de encerramento apresentou uma sequência de eventos. A Gitea não havia concordado com as exigências, então um fork era a única opção restante. Quando os organizadores começaram a discutir isso?

Em [um dos threads de planejamento do Forgejo](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949), alguém gentilmente listou as propostas por data. A introdução de [o rascunho mais antigo](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download) diz que Loïc Dachary escreveu a maior parte do plano de hard fork em **29 de outubro**, antes de a Gitea publicar seu segundo post no blog. Na manhã seguinte, [a página de status da carta aberta](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57) ainda dizia que os organizadores estavam aguardando uma resposta.

Não há nada de incomum em ter um plano de contingência. Na verdade, [a atualização de 31 de outubro](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5) diz que eles deixariam de lado a proposta de hard fork do dia 29. O que eles [pediram ao Codeberg para hospedar em 3 de novembro](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea) foi um soft fork que continuaria acompanhando o Gitea.

O que me chamou a atenção foi [um documento de planejamento compartilhado](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download) vinculado à [atualização da noite de 30 de outubro](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872). Eu vinha me perguntando o quanto as necessidades do ForgeFriends pesaram na decisão de fazer um fork. Alguém fez uma pergunta mais direta.

> Qual é o seu objetivo com o fork?

Na [versão salva às 23:03 CET](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095), a entrada assinada por “loic” descreve o desejo de um projeto ativo com uma governança saudável, onde ele pudesse avançar a federação. Ele vinha mantendo um fork do Gitea no ForgeFriends para si e para mais alguns poucos, em grande parte porque não conseguia usar o GitHub. Ele encerrou com esta frase.

"> Meu objetivo sempre foi mover o desenvolvimento para o upstream e eu consigo fazer isso com o fork do Gitea."

Algumas linhas abaixo, [o plano de pessoal](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095) lista dois dias e meio por semana em que loic migraria de ForgeFriends para o novo fork. Mais adiante, o rascunho colocava a integração de recursos de federação no calendário para 3 de dezembro. Esse era o plano. Quando alguém realmente seria capaz de usá-los?

### Para onde foram o trabalho e o financiamento após o fork?

Comece pelo código. Em outubro, o ForgeFriends ainda relatava seu sync semanal com o Gitea. Por volta de [16 de novembro](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/), a equipe discutia uma mudança para o Forgejo. O relatório apresentou 2 motivos. Os contribuidores enfrentariam menos fricção com serviços como GitHub, Crowdin e Discord. E o Forgejo dava à federação a prioridade que o ForgeFriends desejava.

[A retrospectiva do junho seguinte](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/) data a mudança para dezembro de 2022.

Em 7 de junho de 2023, alguém perguntou sobre o progresso do fórum francês CHATONS. [Dachary respondeu](https://forum.chatons.org/t/federation-de-forges/1869/40) que ainda não havia nada que as pessoas pudessem usar. Ele estimou que tirar o Forgejo do papel consumiu cerca de 9 meses de esforço. Na visão dele, o desvio valeu a pena. Ele calculou que, se tivessem permanecido no Gitea, muitas outras funcionalidades teriam tido prioridade sobre a federação. Agora havia um projeto que tornava isso uma prioridade, e ele achava que isso economizaria anos.

Eu achei que teria que vasculhar o código do Forgejo para encontrar vestígios do ForgeFriends. Então li o [relatório de maio de 2024 do Forgejo](https://forgejo.org/2024-05-monthly-update/). Naquela altura, o Forgejo já estava até hospedando o site do ForgeFriends. Ele havia configurado organizações separadas para o ForgeFriends e para o F3, e disponibilizado máquinas para ambos executarem jobs automatizados. Em 14 de junho, o Forgejo [fez o merge do primeiro driver do F3](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

Desta vez eu conferi os créditos. Em janeiro, [Dachary escreveu](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) que planejava focar no F3 e ajudar na implementação do driver do Forgejo. Quando [o driver chegou em junho](https://codeberg.org/forgejo/forgejo/pulls/3590), o [campo de autor do Git](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26) exibia Earl Warren.

Onde estava o nome de Dachary? Na segunda linha do [arquivo que gerencia issues](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go). Todos os 43 arquivos Go no [diretório do driver](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver) traziam avisos de copyright para ambos os homens. Aquelas linhas não podiam me dizer o quanto cada um havia escrito. Elas mostraram, porém, o quão fácil era deixar um nome passar ao olhar apenas para o campo de autor do Git.

<details>
<summary>Como o código circulou entre o ForgeFriends e o Forgejo?</summary>

O que aconteceu com o repositório ForgeFriends? Em janeiro de 2025, [o ForgeFriends tinha uma API para espelhar um arquivo F3 remoto localmente](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). Em 18 de março, [o Forgejo atualizou o gof3 para 3.10.6](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). No [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258), Earl Warren disse que havia selecionado a alteração do ForgeFriends, mas deixou de fora a API de espelhamento. Ele considerou arriscado demais trazê-la.

O commit original que Warren linkou não está mais disponível naquele endereço. Mas observe a ordem dos eventos em um branch sobrevivente do ForgeFriends. Ele contém exatamente o commit que o Forgejo tinha acabado de fazer o merge, seguido alguns commits depois pela [API de espelhamento do lado do ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac) e então uma [atualização da 3.10.6 para a 3.10.7](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd). Os projetos compartilharam a atualização enquanto tomavam decisões diferentes sobre o lançamento da funcionalidade.

Em junho, Warren [atualizou as ferramentas de linha de comando](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627) e, novamente, deu o crédito à ForgeFriends como a fonte.

</details>

Em janeiro de 2026, um desenvolvedor identificado como limiting-factor estava [trabalhando para espelhar as mudanças de volta para a forge original no ForgeFriends](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f). Em 18 de agosto, o mesmo nome apareceu [no commit que removeu o gof3 e o código relacionado do Forgejo](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b). A explicação foi direta. O código não estava pronto para produção. O trabalho poderia continuar em um pull request separado até que houvesse um motivo para lançá-lo.

Isso me fez revisitar a avaliação de Dachary sobre o Gitea. Mesmo o Forgejo, que tornou a federação uma prioridade, reteve parte desse trabalho para o lançamento. **Quais mudanças no Gitea estagnaram porque o código precisava de mais trabalho e quais estagnaram por causa de quem as escreveu?**

#### Mais €50.000

Na [página de atualizações de 2 de dezembro da carta aberta](https://gitea-open-letter.coding.social/updates/), dei de cara com os €50.000 novamente. Mesmo financiador, NLnet. Mesmo objetivo, federação. Desta vez, os leitores foram direcionados para as feature branches do Forgejo para acompanhar o trabalho.

Espere um minuto. O subsídio não havia expirado em 1 de outubro? Como ele pôde ter acabado de começar em dezembro?

Eu voltei ao relatório de subvenção de Dachary. A pista estava em um comentário de acompanhamento. Antes que a primeira subvenção expirasse, a equipe havia solicitado uma segunda. Seguir o link em sua resposta me deu o novo número do projeto, **2022-08-067**.

A [discussão sobre a proposta de 28 de julho](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823) ainda era sobre adicionar federação ao Gitea. Dachary listou Gusted, Dodecahedron, 6543 e ele mesmo. Já tínhamos encontrado o Gusted no tópico da eleição e na carta. O [aviso de 24 de outubro](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30) dizia que o projeto havia passado pela revisão. O valor ainda estava aberto para discussão. No dia seguinte, o Gitea anunciou sua empresa e Dachary [compartilhou a notícia do sucesso da proposta](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2) no fórum. Dois dias depois, a carta aberta começou a coletar assinaturas.

Observe as datas. Em 16 de novembro, o ForgeFriends estava discutindo publicamente uma mudança para o Forgejo. Em 30 de novembro, o [memorando de entendimento](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt) que Dachary assinou pelo grupo ainda chamado Gitea. [Em 1 de dezembro, ele relatou ter recebido o documento contraassinado da NLnet](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). No dia seguinte, o site da carta vinculou aquele trabalho ao Forgejo.

Eu procurei o número do projeto para ver como uma aplicação em nome da Gitea se conectava à Forgejo. [Quando a Forgejo publicou o memorando](https://codeberg.org/forgejo/sustainability/pulls/50), ela vinculou tanto a discussão original da aplicação quanto a página do projeto da NLnet. O memorando pedia federação na Gitea. Os entregáveis poderiam incluir mudanças mescladas na Gitea, em suas dependências e ferramentas de terceiros, ou novos pacotes Go. Como signatário do grupo, Dachary era o responsável por notificar a NLnet sobre as mudanças.

O próprio site da NLnet também mudou. [Em setembro de 2023](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/) ainda citava o Gitea. [Em fevereiro de 2024](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/) já citava o Forgejo. O [antigo endereço do projeto](https://nlnet.nl/project/Federated-Gitea/) agora redireciona para [a página do Forgejo](https://nlnet.nl/project/Federated-Forgejo/). Eu não consegui encontrar uma emenda escrita separada detalhando o que as partes acordaram e quando. A mudança de nome, por si só, não me dá fundamentos para alegar uso indevido de fundos.

#### O que aconteceu com os outros €47.500?

[A NLnet reserva o financiamento](https://nlnet.nl/entrust/faq/) e paga mediante solicitação assim que os marcos acordados são atingidos. De acordo com o [relatório de encerramento da Forgejo](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md), €2.500 foram pagos por parte do trabalho em ferramentas de moderação. **Os €47.500 restantes, ou 95%, não foram reivindicados.** Esse dinheiro, para começo de conversa, nunca chegou à Forgejo. [A explicação de encerramento](https://codeberg.org/forgejo/sustainability/pulls/68) diz que a NLnet estava livre para utilizá-lo em outros projetos. Não encontrei um detalhamento de para onde ele foi em seguida.

Quem recebeu os €2.500? O resumo não fornece nenhum nome, mas faz um link para [o PR que permitiu aos usuários bloquear outras contas](https://codeberg.org/forgejo/forgejo/pulls/540). Isso me levou de volta a Gusted, o oitavo signatário. Em janeiro de 2024, [Gusted escreveu](https://codeberg.org/forgejo/sustainability/pulls/34) que a maior parte do trabalho era voluntária e que a NLnet havia pago pelo recurso de moderação. [A mesma alteração](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1) indicou um valor. €2.500.

Deixar €47.500 na mesa significa que o Forgejo tinha mais dinheiro do que sabia como usar?

Não acho. Uma subvenção não reivindicada nos diz pouco sobre a capacidade de um projeto de pagar os salários do próximo ano. **Por que, então, os €50.000 não utilizados na primeira rodada foram evidência de que os mantenedores do Gitea tinham dinheiro sobrando?**

<details>
<summary>Por que há outro pedido de €50.000?</summary>

[Uma discussão de aplicação separada](https://codeberg.org/forgejo/sustainability/issues/1) distingue a subvenção para federação, que já havia passado por revisão, de uma nova proposta para apoiar o desenvolvimento do Forgejo. 1 de dezembro era o prazo final. A aplicação revisada foi [reencaminhada em 25 de novembro](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) como 2022-12-035. [Esse projeto tem sua própria página](https://nlnet.nl/project/Forgejo/). O financiamento que Dachary descreveu para seu empregador, as duas rodadas de financiamento para federação e esta aplicação não podem ser somados como sua renda pessoal.

</details>

### O post do blog sobre €50.000 também estava nos planos.

Eu voltei ao [esboço do plano de ação da noite de 30 de outubro](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093). Havia um roteiro para um post de blog que eu já tinha lido.

O primeiro item do calendário, 31 de outubro, era publicar um texto sobre a sustentabilidade passada, presente e futura da Gitea. Um dos pontos de discussão era que mais de €50,000 haviam sido arrecadados para salários e foram desperdiçados porque ninguém estava disponível. O esboço até já fornecia a conclusão. A Gitea poderia arcar com funcionários em tempo integral. O que lhe faltavam eram pessoas dispostas a aceitar os cargos.

No dia seguinte, Dachary publicou [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/). [A atualização daquele dia](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md) também linkava para o post. Lembram daqueles €50.000 não gastos no início deste artigo? No dia anterior ao post aparecer, o rascunho do plano de ação dos organizadores para o fork já o listava como evidência de que a Gitea tinha dinheiro suficiente.

Loïc Dachary escreveu [o primeiro rascunho da carta](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab) e a [declaração de encerramento](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c) que declarou não haver alternativa a um fork. Em 2 de dezembro, ele [direcionou os leitores para as branches de recursos do Forgejo](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf) para acompanhar o trabalho sobre a subvenção de €50.000. Em 15 de dezembro, ele [colocou o anúncio de lançamento do Forgejo acima da carta](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

As [regras da NLnet](https://nlnet.nl/entrust/faq/) permitiam a participação de empresas. Não encontrei nenhuma indicação de que a NLnet planejava retirar o financiamento porque a Gitea havia formado uma empresa. Quanto ao que Dachary esperava alcançar com o fork, ele já havia deixado isso registrado por escrito.

Isso me traz de volta à carta aberta. **Quando os organizadores fizeram suas exigências em nome da comunidade Gitea, em nome de quais interesses eles estavam falando?**

## Parte IV — Depois do lançamento do Forgejo

### Era preciso ceder os direitos autorais para contribuir?

Em outubro de 2023, outro desentendimento entre os dois projetos começou com um comentário no topo de um arquivo de código-fonte.

A equipe do Forgejo enviou uma correção de segurança para o Gitea. Três arquivos no patch foram abertos com dois avisos de copyright, um creditando os autores do Gitea e outro creditando os autores do Forgejo. Um mantenedor do Gitea, techknowlogick, pediu para que a segunda linha fosse removida.

Então ele explicou o porquê. No [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833), ele disse que estava pedindo por “copyright assignment” (“cessão de direitos autorais”). Se eu tivesse enviado aquele patch, teria tido a mesma dúvida que o contribuidor teve. Desde quando corrigir um bug significa transferir os direitos autorais do meu código? Onde essa regra estava escrita?

[Em 5 de outubro, techknowlogick respondeu no Codeberg](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). Ele disse que pode ter usado o termo errado. Ele estava tentando explicar por que o Gitea usava um aviso padrão para novos arquivos. Se cada pessoa que editasse um arquivo adicionasse uma linha, disse ele, alguns arquivos poderiam começar com mais de mil linhas de comentários.

Em 9 de outubro, [o colaborador confirmou](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) que o autor original, Gusted, havia dado permissão para remover o aviso do Forgejo. O colaborador o fez sob protesto. [O commit](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) realizou a mesma alteração nos 3 arquivos. Apenas a linha marcada com um sinal de menos foi removida.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

Isso nos diz de quem é o nome que permaneceu no arquivo. Para descobrir se o autor renunciou a quaisquer direitos, precisamos saber o que o autor concordou ao contribuir com o código.

O [guia da Gitea na época](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright) exigia um aviso de copyright da Gitea em novos arquivos. O [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO) pedia que os contribuidores confirmassem que tinham o direito de submeter o código sob a licença aplicável. Nenhum dos dois documentos exigia que eles transferissem a propriedade para a Gitea.

Apenas 18 dias depois de o mantenedor explicar o que quis dizer com sua infeliz escolha de palavras, o Forgejo anunciou solenemente em seu [relatório mensal](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment) que contribuir com código para o Gitea agora exigia a cessão de direitos autorais.

O relatório detalhou por que o colaborador removeu o aviso de copyright do Forgejo. Não disse uma única palavra sobre o esclarecimento do mantenedor.

Aqui está a parte curiosa. Siga o link que o Forgejo colocou nas palavras “require a copyright assignment” (exigem uma cessão de direitos autorais) e você encontrará [o próprio esclarecimento do mantenedor](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428) bem ali na discussão.

**As palavras do mantenedor deram aos contribuidores bons motivos para questionar se a Gitea havia mudado sua política. O relatório da Forgejo tratou essa questão como resolvida.** A [página de comparação](https://forgejo.org/compare-to-gitea/) repete a afirmação. Se esta for a política da Gitea, qual cláusula nos [termos de contribuição](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco) exige que os autores cedam seus direitos autorais?

### Como “prioridade” virou “só para clientes”?

Na [página de comparação do Forgejo](https://forgejo.org/compare-to-gitea/), outra frase me chamou a atenção.

> Advance notice of security releases is for **customers only**.

Só os clientes recebem avisos antecipados sobre o lançamento de atualizações de segurança.

Ainda bem que, dessa vez, também indicaram a fonte. Abri a [página de preços do Gitea arquivada em 24 de novembro de 2023](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/) e encontrei o serviço em questão.

> Priority security bug fix notifications

Notificação prioritária de correções de segurança.

**“Priority”, com prioridade. “Customers only”, só para clientes.**

Acho que dispensa explicação.

Qualquer pessoa pode ler [os avisos de segurança do Gitea](https://github.com/go-gitea/gitea/security/advisories) no GitHub e [assinar as notificações de novas versões](https://github.blog/changelog/2020-11-19-custom-notification-controls/). Três dias depois do arquivamento da página de preços, o Gitea [lançou as versões 1.21.1 e 1.20.6](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/) e publicou a lista das correções de segurança.

E ainda agradeceu à equipe do Forgejo.

Claro que receber uma notificação no dia do lançamento é diferente de receber um aviso prévio. Com quanta antecedência os clientes pagantes eram avisados? Será que ninguém mais tinha como ficar sabendo antes? Não encontrei resposta para nenhuma das duas perguntas na página de preços citada pelo Forgejo.

### Uma curtida continua valendo quando a proposta muda?

Lembra da carta aberta, onde os nomes permaneciam estáticos enquanto mais texto surgia acima deles? Quando o Forgejo teve que decidir se faria um fork, alguém de fato levantou a questão de se deveriam voltar para as pessoas que já haviam concordado. Foi Earl Warren, que [escreveu a proposta](https://codeberg.org/forgejo/governance/issues/58).

Em 14 de janeiro de 2024, Warren pediu que as pessoas dessem um "thumbs-up" na proposta se estivessem de acordo e deixassem um comentário caso tivessem preocupações. [Um colaborador do Shields.io](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731) explicou que o mesmo código poderia buscar dados para badges tanto do Gitea quanto do Forgejo. Eles acabariam mantendo duas integrações? Em 21 de janeiro, Warren [adicionou um compromisso de tentar manter as APIs compatíveis](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970) e consultou a pessoa que havia levantado a questão. [Isso sanou a preocupação dela](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

E quanto às pessoas que já tinham dado um joinha? [Warren disse a outros 2 desenvolvedores](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) que, por enquanto, apenas os 3 teriam que cumprir esse compromisso. Todos os outros sairiam ganhando, então ele não viu necessidade de pedir aos apoiadores anteriores que lessem a proposta novamente. Ele convidou os 2 desenvolvedores a dizerem se discordavam.

O [guia de tomada de decisão](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92) do Forgejo sugere perguntar a todos se eles podem conviver com a proposta revisada. Ele [diz logo de cara](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12) que o procedimento é opcional. Felizmente, Warren registrou as adições no final da proposta. Podemos alinhar essas datas com os [timestamps das reações](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50).

Dos 41 thumbs-up que consegui ver, 10 foram anteriores ao compromisso de 21 de janeiro. No momento em que Warren [adicionou planos para rastrear commits do Gitea em 26 de janeiro](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558), a contagem já era de 14, incluindo aqueles primeiros 10. Esses apoiadores iniciais podem muito bem ter lido e concordado com cada mudança. **Mas quantas pessoas leram a versão final e disseram sim? Contar thumbs-ups não vai te dizer isso.**

Houve outra mudança que você poderia deixar passar, mesmo que voltasse e lesse a proposta inteira novamente.

O [snapshot de 18 de janeiro](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58) distinguiu prática de implementação. Os desenvolvedores poderiam testar o novo workflow a partir de 14 de janeiro. O acordo seria documentado, no mais cedo, em 14 de fevereiro. O merge final de todos os feature branches aguardaria até o próximo major release ou 1 de março, o que ocorresse primeiro. O [snapshot de 9 de fevereiro](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58) ainda apresentava o mesmo cronograma.

Role a mesma página. Em um [comentário de 6 de fevereiro](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115), Warren disse que havia perguntado no chat de desenvolvimento e não ouviu objeções. Ele considerou o acordo final. A implementação poderia começar imediatamente, ficando o cronograma a critério de quem estivesse executando o trabalho. Quatro dias depois, o [PR #2319 mesclou todos os branches de feature](https://codeberg.org/forgejo/forgejo/pulls/2319). 1 de março ainda estava a semanas de distância. O próximo grande release [foi lançado em 23 de abril](https://forgejo.org/2024-04-release-v7-0/).

**Imagine ler a proposta em 9 de fevereiro e pensar que você tinha até a semana seguinte para opinar. O código foi mesclado na manhã seguinte.**

### A Gitea aceitou apenas as correções mais triviais do Forgejo?

Sob [“Timing” na proposta de hard fork](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58), Warren argumentou que havia pouca cooperação a se perder. Apenas as correções de bugs mais triviais do Forgejo haviam chegado ao Gitea, escreveu ele. Funcionalidades ficavam estagnadas, eram reescritas ou rejeitadas.

O link de suporte dele levava aos [seus próprios pull requests no Gitea](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren). Eu o segui e encontrei uma funcionalidade que ele mesmo havia escrito.

Em 10 de setembro de 2023, Warren abriu o [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403). Seu exemplo mostrava uma busca por uma conta de sistema, aquela que posta em nome de jobs automatizados, retornando 83 usuários. Ele queria que aplicações externas fossem capazes de consultar essa conta diretamente. [A linha do tempo da issue](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50) mostra Warren aplicando a label `enhancement/feature` no mesmo dia. Quatro dias depois, o Forgejo fechou a issue com o [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405).

Em 13 de novembro, a Gitea mergeou o [PR #28013 do Warren](https://github.com/go-gitea/gitea/pull/28013). Ele havia incluído o ID do commit que fez o cherry-pick do Forgejo. Eu baixei os patches do [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff) e da [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff) e os comparei. Os dois sites abreviaram os IDs dos objetos Git nos headers do diff com comprimentos diferentes. As alterações em ambos os arquivos, incluindo os testes, eram idênticas. Em 12 de dezembro, as [notas de lançamento da versão 1.21.2 da Gitea](https://github.com/go-gitea/gitea/releases/tag/v1.21.2) listaram isso em “Enhancements”.

Você poderia razoavelmente chamar isso de correção de bug também. Mas ambos os projetos classificaram como uma melhoria, e o Gitea aceitou o patch sem alterações e o lançou. Em 3 de fevereiro, Warren [repetiu a afirmação sobre correções triviais](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631) em uma discussão especificamente sobre a cooperação entre os dois projetos.

Quem foi atrás do código é o que importa aqui. Warren levou o patch para o Gitea pessoalmente. Esse exemplo não nos diz nada sobre se os mantenedores do Gitea foram atrás de patches no Forgejo. Mas a proposta também apresentou 3 resultados possíveis para funcionalidades enviadas upstream. **Qual deles descreve a própria contribuição dele? Travada, reescrita ou rejeitada?**

### Como uma correção conjunta se transformou em 2 pull requests?

Alguém realmente teve problemas para trabalhar com um mantenedor do Gitea por causa de vínculos com o Forgejo? Na mesma discussão, [algernon descreveu o que aconteceu com ele](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). Ele disse que passou um tempo considerável pesquisando um problema de banco de dados, apenas para ver seu trabalho ser reescrito sem crédito porque ele estava sob contrato com o Codeberg.

O Git permite que você tenha duas branches cujos nomes diferem apenas na capitalização. Alguns bancos de dados tratam esses nomes como idênticos. Em 29 de dezembro de 2023, o mantenedor do Gitea, wxiaoguang, [perguntou se poderia trabalhar na correção junto com algernon](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon concordou](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). Algumas horas depois, [ele disse a wxiaoguang no PR #28651](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) que o convite estava a caminho e que ele poderia editar o código como achasse melhor.

Mais tarde naquele dia, a conversa tomou um rumo diferente em outro site. Em [uma cópia arquivada da thread do Forgejo](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048), a resposta de algernon cita alguém reclamando que seus comentários continuavam sendo deletados. Se este também desaparecesse, a pessoa interpretaria isso como uma recusa em cooperar. algernon pediu para que trabalhassem com ele no GitHub para acertar a correção para o Gitea. Ele cuidaria do lado do Forgejo.

No dia seguinte, [wxiaoguang escreveu no GitHub](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) que seu comentário havia sido deletado novamente e que não tocaria no patch. [Mais tarde, ele detalhou](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431) seu desejo de manter distância do Forgejo, enfatizando que estava falando por si mesmo e não poderia falar pela comunidade Gitea. A citação sobrevivente não pode nos dizer quem deletou quais comentários. Sua própria conta nos diz que divergências técnicas, por si só, não explicam por que os dois seguiram caminhos separados.

Em 10 de janeiro, algernon fechou o [#28651](https://github.com/go-gitea/gitea/pull/28651) pessoalmente. Pouco mais de quatro horas depois, Lunny realizou o merge do [#28662 de wxiaoguang](https://github.com/go-gitea/gitea/pull/28662). O commit de merge não listou algernon como coautor. As implementações também divergiam. Por exemplo, algernon explicitamente deixou o Microsoft SQL Server fora do escopo. A segunda proposta o incluía.

Então, qual versão o Forgejo acabou usando? Em 21 de janeiro, [algernon relatou](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) que a solução da Gitea parecia resolver o problema, embora ele ainda tivesse ressalvas quanto à cobertura de testes. No dia do fork, as [verificações de collation do banco de dados do Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go) estavam byte a byte idênticas ao [arquivo que a Gitea havia mesclado](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go).

**Dois desenvolvedores concordaram em escrever um único fix juntos. Acabaram escrevendo dois. E ambos os projetos acabaram usando o mesmo.**

### Onde foi parar a outra resposta?

Há outra troca de mensagens sobre comentários deletados na proposta de hard fork. Para acompanhá-la, você precisará de duas abas abertas.

Em 3 de fevereiro de 2024, [CactiChameleon9 perguntou a Warren](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) se a afirmação de que a Gitea aceitava apenas correções triviais era um exagero. A maioria dos pull requests fechados que eles haviam analisado parecia ter explicações razoáveis. [Warren deu dois exemplos](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) e direcionou os leitores para uma discussão separada sobre a cooperação entre os projetos.

CactiChameleon9 o seguiu até lá. Em [sua resposta no segundo tópico](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741), eles admitiram que não haviam verificado cada PR. Então, linkaram de volta para uma resposta no tópico original e disseram que ela correspondia ao que haviam visto. Uma edição posterior observou que a resposta havia sido moderada. Siga esse link de volta e [a proposta arquivada](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756) apresenta um aviso de remoção onde você esperaria encontrar a resposta.

Outro participante, [KN4CK3R, resumiu o problema](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). Alguém fez uma pergunta. Warren respondeu A, outra pessoa respondeu B, e então B desapareceu. [Cyborus respondeu](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029) que o post foi removido porque seu autor foi banido, independentemente do que a mensagem dizia. No dia seguinte, o [Codeberg relatou novas remoções](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549) por postar repetidamente a mesma mensagem em desafio a um banimento do projeto. A equipe de moderação do Forgejo recebeu uma cópia.

[No segundo tópico, Warren escreveu](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) que um mantenedor do Gitea banido no final de 2023 havia postado em ambos os lugares. Para ele, isso já era um sinal de quão mal a cooperação havia se deteriorado. Mas voltemos à pessoa que fez a pergunta. **Com o que exatamente eles concordaram?** Entre as duas abas, você pode ler o endosso deles e o motivo da remoção. A única coisa que você não consegue ler é a resposta que eles endossaram.

### O que o Forgejo quis dizer com “desenvolvido de forma independente” (developed independently)?

Antes de [anunciar o hard fork em fevereiro de 2024](https://forgejo.org/2024-02-forking-forward/), o Forgejo [acompanhava o branch de desenvolvimento do Gitea toda semana](https://gitea-open-letter.coding.social/updates/). O que mudou foi a forma como isso era feito. Anteriormente, o Forgejo reaplicava suas alterações sobre o código mais recente do Gitea. Agora, ele selecionava mudanças individuais para trazer para si. Quem tem o direito de escolher os patches e quem os escreveu são duas questões diferentes.

Eis como o Forgejo se descreveu em sua [página de comparação de 2 de dezembro de 2024](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/).

> No início de 2024, o Forgejo é desenvolvido independentemente do Gitea, como um "hard-fork".

Role a mesma página até uma pergunta sobre onde enviar um patch. A resposta diz que os contribuidores do Forgejo verificam regularmente o Gitea em busca de commits para trazer para cá.

Com que frequência? [O relatório de março](https://forgejo.org/2024-03-monthly-update/) foi bem específico. **Toda semana. Duas pessoas dividiam o trabalho, e a equipe tinha construído uma ferramenta para automatizar parte dele.**

Achei que a segunda frase pudesse ter sido adicionada depois. [O histórico do site](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea) mostra que ambas foram escritas juntas. 8 de fevereiro foi a data do autor. A alteração [foi integrada à branch principal do site em 15 de fevereiro](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). [Naquela versão da página](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73), a linha 57 dizia que o desenvolvimento era independente. A linha 73 dizia que os contribuidores verificavam regularmente o Gitea em busca de commits para trazer para cá.

Dez meses depois, [em 11 de dezembro](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270), um leitor citou o texto e sugeriu detalhar as duas partes da história. O Forgejo era um projeto independente e mesclava mudanças do Gitea de forma seletiva. [A resposta naquele dia](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350) definiu desenvolvimento independente como ter a liberdade de decidir como alterar o código sem pedir permissão a ninguém.

Se o ponto era “we make our own technical decisions” (“nós tomamos nossas próprias decisões técnicas”), por que o site dizia “developed independently of Gitea” (“desenvolvido independentemente do Gitea”)? Para saber sobre o fluxo constante de patches vindos do Gitea, os leitores tiveram que chegar até uma pergunta sobre onde submeter um pull request.

Dois dias depois, o Forgejo [removeu a frase](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). A [explicação para a edição](https://codeberg.org/forgejo/website/pulls/514) atribui explicitamente o crédito [àquela discussão](https://codeberg.org/forgejo/discussions/issues/251) e descreve como usar a mesma palavra para governança técnica e dependências de código poderia confundir os leitores. Em [14 de dezembro](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/), a página dizia que as bases de código haviam começado a divergir.

**Seria errado dizer que o Forgejo nunca revelou de onde os patches vinham. Mas, se ambas as afirmações estavam na página desde o início, por que deixar que os leitores as conectassem? O Forgejo decidiu por conta própria quais mudanças absorver do Gitea a cada semana.**

<details>
<summary>Por que datar o hard fork em fevereiro de 2024?</summary>

O [relato do segundo aniversário](https://forgejo.org/2024-10-monthly-update/) situa o hard fork em março de 2023, o [terceiro](https://forgejo.org/2025-10-monthly-report/) em março de 2024. Eu utilizo **fevereiro de 2024** porque o [relatório daquele mês](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork) descreveu a transição como concluída e as [notas de lançamento da v7](https://forgejo.org/2024-04-release-v7-0/) também a datam em fevereiro.

</details>

### As mesmas oito linhas. Por que o autor é outro?

Para ver o que aconteceu com um patch em seu caminho de Gitea para Forgejo, escolhi um pequeno o suficiente para conferir a olho nu.

Em março de 2024, wxiaoguang escreveu um pequeno utilitário enquanto trabalhava em um teste de webhook para o Gitea. Chama-se `IfZero`. Ele retorna um valor padrão quando o valor fornecido é zero. 8 linhas, incluindo o comentário.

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

Aqui está o [commit original do Gitea](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c). Abra o [commit de setembro do Forgejo](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8) e você encontrará essas mesmas 8 linhas, até mesmo a pontuação no comentário. O commit do Gitea também alterou um teste. O Forgejo pegou apenas a função.

Agora observe os dois registros do Git.

| | Gitea | Forgejo |
|---|---|---|
| Autor | wxiaoguang | Earl Warren |
| Committer | GitHub | Earl Warren |

A mensagem de commit do Forgejo inclui `43de021…`, o ID do commit original de wxiaoguang. Você pode rastreá-lo até a fonte. Mas, se contar as contribuições por autor e coautor, como fiz no início deste artigo, **Earl Warren recebe o crédito pelo commit do Forgejo. A pessoa que escreveu todas as 8 linhas não recebe nada nessa contagem.**

Esta foi a segunda vez que a função chegou ao Forgejo. Em março, [a mensagem de commit da primeira porta](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c) nomeou wxiaoguang como o autor original. Essa alteração foi [rapidamente revertida](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). Quando a função retornou em setembro, a mensagem forneceu o ID do commit upstream em vez do nome. A função foi [removida novamente mais tarde](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### Portar um patch significa mudar o autor?

O Git possui campos distintos para a pessoa que escreveu uma alteração e a pessoa que a commitou no repositório. Quando uma pessoa escreve o código e outra o porta, há espaço para ambos os nomes.

O Forgejo fez exatamente isso. Em [outro port do Gitea](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d), Eric Hawicz é o autor e Michael Jerger é o committer. Até mesmo o crédito de coautor para wxiaoguang [do commit original](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915) sobreviveu.

E quanto às assinaturas digitais? O [relatório de dezembro de 2024 do Forgejo](https://forgejo.org/2024-12-monthly-update/) explica que a pessoa que está portando um patch pode assinar o novo commit com sua própria chave. Uma assinatura cobre um commit específico. Você não pode transferi-la para um commit diferente e esperar que ela seja verificada. O Git ainda pode registrar quem escreveu a função separadamente de quem assinou o novo commit. **Isso explica a mudança de assinatura. Deixa a mudança de autor sem explicação.**

<details>
<summary>Mais duas adaptações e um identificador que aponta para o commit errado</summary>

Outras duas portas envolveram mais julgamento. Quando [as mudanças no nome de usuário reservado](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) chegaram ao [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc), o porter descartou as alterações em um arquivo de teste porque os projetos tinham regras diferentes sobre pontos em nomes de usuário. Para [as mudanças no avatar](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f), [a porta do Forgejo](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15) deixou de fora o refactoring e pegou um teste de outro PR. Ambos mantiveram o ID do commit upstream. Ambos mudaram de wxiaoguang no campo de autor para Earl Warren. Nesses casos, o porter realizou trabalho adicional e os patches diferem.

E, às vezes, até o hash está errado. [Um ajuste de submódulo do Forgejo](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b) aponta para o [commit combinado do Gitea](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa) correto, mas depois diz que pegou apenas o primeiro patch, [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e). Esse link te leva para uma alteração sobre login com token, o pai do commit combinado. A [série de cinco patches](https://github.com/go-gitea/gitea/pull/32571.patch) na verdade começa com [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2). É lá que está o ajuste do submódulo.

</details>

Lembra dos dois avisos de copyright no driver F3? Eu deixei passar o nome do Dachary no campo de autor do Git, mas consegui encontrá-lo simplesmente abrindo o arquivo.

Voltando àquelas 8 linhas. A pessoa que selecionou uma função útil e a trouxe merece o crédito. **Por que eu deveria ter que levar um ID de commit para outro repositório para descobrir quem a escreveu?**

#### Quem levou o crédito por aqueles 500 commits?

Lembra daquela subvenção de federação que pagou apenas €2.500? [O relatório de encerramento](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md) também listava um recurso que havia sido integrado ao código. Você dá uma estrela em um repositório em um site e outro site poderia captar a atividade. O link me levou para [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680), aberto por Michael Jerger.

Meses antes, enquanto discutia como dividir o pull request, Jerger tinha [perguntado como preservar as informações de autoria originais](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

Em 6 de junho de 2024, Earl Warren [aprovou o PR](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50) e o mesclou na branch de desenvolvimento. Mais de 500 commits caíram de uma vez. Como ele [explicou naquele dia](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), ele havia escolhido a opção de merge errada e o resultado tornou o histórico difícil de ler. Ele desabilitou temporariamente a proteção da branch, moveu a branch de volta para onde estava antes do merge, enviou as alterações como um único commit e restaurou a proteção.

O próprio Warren tinha [anunciado essas proteções quatro meses antes](https://codeberg.org/forgejo/discussions/issues/119). Ele também [abriu uma discussão separada](https://codeberg.org/forgejo/discussions/issues/173) para informar as pessoas sobre o rollback. Comparei a versão aprovada com a final. Os hashes da árvore Git batiam exatamente. O código não havia mudado. No momento em que [a discussão foi encerrada](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020), nenhum contribuidor havia relatado ter sido afetado.

O que aconteceu com os nomes que Jerger havia perguntado?

[O commit que permaneceu no branch](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557) lista Earl Warren tanto como autor quanto como committer. Se você expandir a mensagem, ainda consegue ler 527 entradas do histórico original. Desconsiderando 21 merges, as 506 entradas restantes trazem cinco nomes. Michael Jerger responde por 253 delas. O nome de Warren aparece em 2 merges.

Aplique o método que usei no início deste artigo, contando cada commit apenas uma vez por autor ou coautor, e Warren recebe 1 crédito por essa alteração. Os outros 5 não recebem nenhum. Os nomes deles estão no corpo da mensagem, mas nenhum aparece em um trailer `Co-authored-by`. Quando o Forgejo posteriormente [adicionou coautores às suas estatísticas de contribuidor](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204), era esse o campo que ele lia.

Um detalhe importa aqui. Warren refez esse merge manualmente via linha de comando. A [interface web](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835) do Forgejo já conseguiria preencher os nomes dos coautores, embora as [configurações padrão](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235) cobrissem apenas 50 commits. Um histórico tão longo ainda exigiria uma conferência manual.

Um ano depois, me deparei com os mesmos dois nomes em [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) e [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070). Desta vez, Jerger era o autor de todos os 3 commits e Warren o committer. Verifiquei os 8 commits do Gitea explicitamente marcados como cherry-picked nessas mensagens. Cada autor original aparecia na respectiva lista de co-authors.

Eu consigo entender por que alguém iria querer fazer o squash de mais de 500 commits em um só. **Mas se havia espaço na mensagem para 527 entradas do histórico original, por que não houve uma linha de crédito para cada uma daquelas cinco pessoas?**

### O aviso de licença que sumiu

Um leitor consegue rastrear um patch através do Git. Alguém que baixa um arquivo de código-fonte pode nunca abrir o log de commits. Quais avisos de copyright e permissão realmente acompanham o código?

Há uma razão para a mudança ter ocorrido quando ocorreu. Em [junho de 2023](https://forgejo.org/2023-06-copyleft/), o Forgejo afirmou que cada arquivo manteria sua própria licença quando o projeto como um todo mudasse. [O acordo adotado em outubro](https://codeberg.org/forgejo/governance/pulls/24) definiu a GPLv3 ou posterior, com a transição ocorrendo quando uma contribuição assim o exigisse.

Em 26 de julho de 2024, Warren enviou [uma alteração para limpar as imagens de container](https://codeberg.org/forgejo/forgejo/pulls/4698). [Ele disse a um revisor](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755) que estava aguardando a mudança de licença. Se isso demorasse demais, ele voltaria para a MIT. Em 22 de agosto, [a mudança de licença](https://codeberg.org/forgejo/forgejo/pulls/4737) entrou primeiro. O código de limpeza veio logo mais de 1 minuto depois.

Em agosto de 2024, o [Forgejo anunciou a mudança para GPLv3 ou posterior](https://forgejo.org/2024-08-gpl/). Suas próprias [notas de lançamento da versão 9](https://forgejo.org/2024-10-release-v9-0/) diziam que a maior parte do código ainda era licenciada sob MIT. Isso faz com que valha a pena perguntar o que alguém que baixou a versão 9 realmente recebeu.

[A licença MIT do Gitea](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE) permite modificação e sublicenciamento. Ela também estabelece que os avisos de copyright e de permissão **devem ser incluídos** em cópias ou partes substanciais do software. Manter esses avisos é uma condição da licença.

[O arquivo raiz antigo](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE) colocava os nomes dos autores do Forgejo, Gitea e Gogs diretamente acima dos termos MIT. [O commit 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a) substituiu esse arquivo pela GPL. O [arquivo fonte do Forgejo 9.0.0](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz) ainda contém **1.119 arquivos Go** com avisos de copyright do Gitea que são byte a byte idênticos a arquivos nos mesmos caminhos no [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz). Destes, 1.115 dizem explicitamente MIT.

A licença MIT não diz que os avisos precisam estar no arquivo `LICENSE` na raiz do repositório. O Forgejo poderia ter adotado a GPL e mantido os avisos originais de copyright e de permissão MIT juntos em um arquivo separado, com uma nota explicando qual código eles cobrem.

Eu baixei os releases oficiais de código-fonte para a [versão 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz) e a [versão 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz). Ambos incluem um arquivo que você não obtém ao baixar a tag do repositório, `public/assets/licenses.txt`. É para lá que o [link de Licenças no rodapé da página](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28) te leva. O antigo aviso foi movido para lá?

Pesquise por “The Gitea Authors” (Os Autores do Gitea) nesse arquivo na versão 9 e você encontrará três ocorrências. Observe os cabeçalhos acima delas. Uma é para o actions-proto-go, uma para o Gitea SDK e uma para um pacote em nektos/act. A versão 8 tinha uma quarta entrada, para o [módulo LFS do Gitea](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26).

Por que um desapareceu? O mesmo commit que alterou a licença adicionou `--ignore code.gitea.io/gitea` ao [comando que coleta licenças](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597) e [colocou o texto GPL do Forgejo primeiro](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren explicou](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) que a ferramenta teve problemas com dois projetos usando o mesmo nome de pacote Go sob licenças diferentes. [O próprio arquivo de licença do LFS](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE) ainda dá crédito tanto ao Gitea quanto aos contribuidores do LFS. Ele é byte a byte idêntico em ambos os releases. O que desapareceu foi sua entrada na lista.

<details>
<summary>Da versão 8 à 17.0.3, em quais pacotes de código-fonte procurei o aviso original?</summary>

Em seguida, procurei pelo aviso completo a partir da raiz do repositório do Gitea, ignorando espaçamento, pontuação e capitalização. Na versão 8, a única correspondência foi o `LICENSE` na raiz. Na versão 9, não encontrei nenhuma correspondência nem no arquivo de tags, nem na release oficial da fonte com a lista gerada.

Alguém colocou de volta? Eu executei a mesma verificação em dois lançamentos oficiais de código-fonte publicados em 10 de dezembro de 2026, [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz) e [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz). Nenhum continha uma cópia intacta do aviso original. Ambas as versões da página listavam “The Gitea Authors” (Os Autores do Gitea) duas vezes, sob o actions-proto e o SDK.

</details>

**Então, onde exatamente está o próprio aviso da licença MIT do Gitea?**

Há um exemplo menor em [um teste do Gitea](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5). O Forgejo [copiou o teste para um arquivo existente](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc) sem transferir a linha de copyright do Gitea do arquivo de origem. Desta vez, o crédito do autor do Git sobreviveu.

**O Forgejo pode adotar a GPL para seu próprio projeto. Desde que distribua cópias ou partes substanciais do Gitea, ele ainda precisará incluir os avisos originais de direitos autorais e as permissões MIT.**

Há menos margem para interpretação nos rótulos de licença. Em [uma árvore posterior do Forgejo](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4), 62 arquivos Go usam identificadores ausentes na [lista SPDX](https://spdx.org/licenses/). Sessenta dizem [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go), um diz [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go) e [um adiciona um ponto](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). A grafia padrão para a versão 3 ou posterior é [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html).

### Como uma biblioteca desaparece da lista de licenças?

Em dezembro de 2025, o desenvolvedor do Forgejo, Gusted, [levantou uma questão prática](https://codeberg.org/forgejo/discussions/issues/431). Alguns arquivos no Forgejo haviam passado pelas mãos de desenvolvedores do Gogs, do Gitea e do Forgejo. Será que cada leitor deveria ter que vasculhar o histórico do Git para descobrir de quem era o código que estava lendo e qual licença se aplicava?

Seis meses depois, enquanto investigava a licença de uma biblioteca sem relação com o assunto, ele descobriu uma lacuna na lista gerada automaticamente.

Abra a [lista de dependências do Forgejo 15.0.3](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod) junto com o seu [inventário de licenças Go](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json). Procure por exif-terminator, uma biblioteca usada para remover metadados de fotos de avatar. Ela está no primeiro arquivo e ausente no segundo. Eu verifiquei da 13.0.0 até a 13.0.5, da 14.0.0 até a 14.0.5 e da 15.0.0 até a 15.0.3. **Todos os 16 releases apresentaram a mesma omissão.**

<details>
<summary>A biblioteca não apareceu nas listas de 16 versões. Por que o aviso da ferramenta não apareceu durante a compilação?</summary>

[O comando de build](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627) descartava a saída de erro da ferramenta e permitia que a compilação continuasse mesmo se o comando falhasse. Esse comportamento [antecedera a mudança para a GPL](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597). Em 16 de junho de 2026, [Gusted reativou a saída](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). A ferramenta reconheceu a biblioteca e a listou como proibida. No dia seguinte, o Forgejo [mesclou uma alteração removendo o recurso](https://codeberg.org/forgejo/forgejo/pulls/13105). Na versão [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod), a biblioteca também havia sumido da lista de dependências.

Eu também descompactei as releases oficiais de código-fonte para [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz) e [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz). As 3 vieram com o próprio arquivo de licença AGPL da biblioteca. Nenhuma delas nomeou a biblioteca na página de licenças.

</details>

Uma ferramenta que sinaliza uma biblioteca como proibida resolve a questão jurídica? A [Seção 13 da GPLv3](https://spdx.org/licenses/GPL-3.0-only.html) permite expressamente a combinação de uma obra com código AGPLv3, sujeita aos requisitos de interação de rede aplicáveis. **O que podemos verificar é que os leitores não conseguiram encontrar a biblioteca na página de licenças, e o build manteve o aviso da ferramenta fora do alcance dos desenvolvedores.**

## Parte V — O mesmo critério para os dois

O que incomodou os signatários da carta em 2022 foi descobrir o que havia acontecido com o nome Gitea apenas após a transferência estar concluída. Acho que eles tinham razão. Eu gostaria que o mesmo cuidado fosse demonstrado com os nomes vinculados ao código. Alguém baixando o Forgejo deveria ser capaz de abrir um arquivo e ver o trabalho de quem recebeu e sob quais termos.

A carta pedia que a Gitea respeitasse a comunidade e explicasse decisões importantes abertamente. Eu gostaria que os organizadores nos dissessem quem pediu para que eles falassem em nome da comunidade. Quantas pessoas assinaram as declarações adicionadas acima de seus nomes?

Da carta aberta ao arquivo de código-fonte, o que me importa é de quem são as palavras e o trabalho associados a cada nome. Pessoas que assinam uma carta devem saber sob quais nomes elas aparecerão. Pessoas que escrevem código devem ser capazes de encontrar seus nomes ao lado dele.

**Se era justo cobrar isso do Gitea em 2022, por que não cobrar o mesmo do Forgejo hoje?**

---

**Pós-escrito**

Usei bastante o GPT e outras ferramentas de IA na investigação, na análise dos dados, na redação e na tradução deste artigo. Durante a investigação, essas ferramentas identificaram e seguiram por conta própria boa parte das pistas, encontraram evidências e levantaram muitas das questões discutidas aqui.

Se você contribui para o Forgejo e pretende alterar o código, a documentação, os comunicados ou a página de comparação por causa de algo que leu aqui, leia primeiro o [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md) do próprio projeto.

Em especial o primeiro item.

> This includes content that you authored but was motivated by a suggestion of AI.

Mesmo que você tenha escrito tudo de próprio punho, precisa informar se a ideia veio de uma sugestão da IA.

**Não se esqueça.**
