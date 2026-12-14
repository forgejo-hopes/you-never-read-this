2022년 10월, Gitea는 회사를 설립했다고 발표했다. 며칠 뒤 Gitea 커뮤니티의 이름으로 공개서한에 서명을 받기 시작했다. 두 달 뒤에는 Forgejo가 출범했다. 아마 대부분이 아는 이야기는 여기까지일 것이다. 이후 몇 년 동안 Forgejo는 공지와 블로그에서 자신들의 탄생을 Gitea의 상업화와 이른바 ‘기업의 프로젝트 장악’에 대한 커뮤니티의 대응으로 설명했다. 커뮤니티 주도의 운영, 투명성, 소프트웨어의 자유, Gitea로부터 독립적인 개발 방향을 강조했다.

이 이야기를 어디까지 확인할 수 있을지 궁금했다. 그래서 공개서한과 선거 기록, 서명자 명단, 두 프로젝트의 발표와 Git 기록을 다시 살펴봤다. 확인해 보니 실제로 벌어진 일은 대부분의 사람들이 알고 있는 이야기와 전혀 달랐다. 처음부터 짚어 보자.

## 제1부 — 일의 발단

### Gitea는 왜 회사를 세웠을까?

6년 차에 접어든 Gitea는 바운티, 기부, 그리고 보조금까지 시도해 보았습니다. 소프트웨어를 유지 관리하는 사람들을 위한 안정적인 수입원을 그 어디에서 더 찾을 수 있을까요?

[Gitea의 2022년 10월 25일 공지](https://blog.gitea.com/open-source-sustainment/)에는 구체적인 예가 나옵니다. 기술 지원에 비용을 낼 의향은 있지만 사내 규정상 개인과 계약할 수 없는 기업들이 있었습니다. Gitea가 법인을 세우면 그런 기업들과 계약을 맺고 실제 업무를 맡을 메인테이너에게 보수를 지급할 수 있습니다. Gitea는 이미 몇몇 메인테이너에게 시간제 일자리를 제안했고 장차 전일제로 전환하기를 바란다고 밝혔습니다.

같은 포스트에서는 Lunny Xiao가 이미 Gitea 도메인과 상표권을 신설 법인으로 이전했다고 밝혔다. 이후 며칠 동안 두 가지 의문이 제기되었다. Gitea가 개발자들에게 급여를 지급하기 위해 법인이 필요한가? 그리고 설령 필요하다 하더라도, 왜 그 법인이 Gitea라는 이름을 가져야 하는가?

### 50,000유로를 청구하지 않았으니 Gitea에 돈이 넉넉했다는 뜻일까?

2022년 10월 31일, Loïc Dachary는 [자신의 개인 블로그](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/)를 통해 매우 다른 설명을 내놓았습니다. 그는 처음부터 Gitea에서의 작업에 대해 보수를 받아왔다고 말했습니다. 그가 보기에 프로젝트는 개발자들에게 비용을 지불하는 데 아무런 문제가 없었습니다. 그는 핵심 메인테이너들이 €50,000를 포기하고 떠날 수 있을 만큼 충분한 돈을 가지고 있었다고 주장했습니다. 또한 그는 주주들이 수익 극대화를 위한 움직임을 지속 가능성이라는 명분으로 은폐하고 있다고 비난했습니다.

Loïc Dachary라는 이름을 기억해 두세요. 서명 부분을 다룰 때 다시 언급하겠습니다. 우선, €50,000의 행방부터 쫓아보죠.

Dachary의 블로그 포스트에 적힌 €50,000라는 숫자를 클릭해 보았습니다. 그러자 [그의 2022년 10월 3일 자 지원금 보고서](https://web.archive.org/web/20221102020154/https://discourse.gitea.io/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981)로 연결되더군요. 그런데 정작 보고서에는 금액이 명시되어 있지 않았습니다. 다만 왜 작업이 중단되었는지는 설명하고 있더군요.

그렇다면 그 수치는 어디서 나온 걸까요? 저는 보고서의 링크를 따라 해당 애플리케이션까지 거슬러 올라가 보았습니다. 2021년 8월, [Gitea issue #16827](https://github.com/go-gitea/gitea/issues/16827)에는 연합(federation) 기능을 위해 NLnet에 50,000유로를 요청하겠다는 계획이 상세히 명시되어 있었습니다. 예를 들어, 여러분이 한 사이트에 계정을 가지고 있는데 다른 사이트에 호스팅된 프로젝트에서 버그를 발견했다고 가정해 봅시다. 핵심 아이디어는 다시 가입할 필요 없이 기존 계정을 사용하여 버그를 보고하고 토론에 참여할 수 있게 하는 것입니다. [초안 작업 계획](https://github.com/go-gitea/gitea/issues/16827#issuecomment-913792924)에서도 동일한 예산이 사용되었습니다. [NLnet의 프로젝트 페이지](https://nlnet.nl/project/Gitea/)는 보조금 지급 사실은 확인해주지만, 실제 승인되거나 지급된 금액에 대한 수치는 제공하지 않습니다.

수신인들은 시간을 낼 수 있을지 확신하지 못했습니다. 보조금 대상에 다른 개발자들을 추가할 수 있도록 돕겠다는 제안은 만료될 때까지 아무런 응답을 받지 못했습니다. 이상한 점은 이겁니다. 보조금이 다루는 특정 작업들은 전혀 손도 대지 않은 반면, 개발자들이 자원봉사로서 실제로 [일부 기초 작업을 머지했다](https://github.com/go-gitea/gitea/pull/19133)는 사실입니다. 이 보조금은 2022년 10월 1일에 만료되었습니다.

왜 그 도움의 손길들에 대해 아무도 응답하지 않았는지 알고 싶습니다. 하지만 서류 작업이 모두 통과되고 마지막 남은 과업까지 완수되었다고 가정해 봅시다. **그다음 해에 버그를 수정하고, 패치를 리뷰하며, 지원 요청에 답변할 사람에게 비용을 지불할 사람은 과연 누가 될까요?**

Gitea는 지원 계약이 해당 작업을 충당하는 데 도움이 되기를 희망했습니다. 그것이 실제로 통할지는 타당한 의문이었습니다. Dachary의 보고서 자체에도 여유 시간이 있는 사람을 찾고 응답을 받는 데 어려움이 있다는 점이 기록되어 있습니다. 누군가가 이미 충분한 자금을 가지고 있어서 보조금을 거절했다는 징후는 전혀 나타나지 않습니다. 주주들이 수익 동기를 숨기고 있었는지에 대해서는 더욱 알 길이 없습니다.

### Gitea 프로젝트 책임자들에게 보낸 공개서한

다시 10월 27일로 돌아가 봅시다. 해당 서한은 회사의 발표에서 제기된 또 다른 의문, 즉 Gitea의 도메인과 상표권이 어떻게 될 것인가라는 문제를 다루었습니다.

[2022년 10월 공개서한](https://gitea-open-letter.coding.social/)은 “Dear Gitea Owners(친애하는 Gitea 소유자분들께)”라는 문구로 시작합니다. 이 서한은 [Lunny Xiao, Matti Ranta, Andrew Thornton](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)을 수신인으로 하고 있습니다. Gitea에서 “owner(소유자)”는 매년 선거를 통해 결정되는 프로젝트 역할이었습니다. 이 세 사람은 2022년 임기를 수행하기 위해 선출된 상태였습니다.

첫 문장은 “In the name of the Gitea Community who elected you last year” (“지난해 여러분을 선출한 Gitea 커뮤니티의 이름으로”)로 시작하여, 영리 기업의 설립을 환영하는 내용으로 이어집니다.

만약 이 이야기가 Gitea의 상업화에 관한 싸움으로 전해졌다면, 뒷부분은 놓치기 쉽습니다. 서한을 작성한 사람들은 개발자들이 생계를 꾸리는 것에 대해 전혀 반대하지 않았습니다. 그들을 화나게 한 것은 [새로운 회사의 설립 발표](https://blog.gitea.com/open-source-sustainment/)를 통해 Lunny Xiao가 이미 Gitea의 도메인과 상표권을 해당 회사로 이전했다는 사실을 알게 된 것이었습니다. 서한에는 3가지 요구 사항이 담겨 있었습니다.

1. Gitea 커뮤니티가 소유하는 비영리 단체를 설립하라.
2. Gitea의 상표권과 도메인을 그곳으로 이전하십시오.
3. 비영리 단체와의 혼동을 피하기 위해 회사 이름을 변경하십시오.

그 서한은 이번 발표가 얼마나 형편없이 받아들여졌는지에 대한 판단을 내리며 끝을 맺었습니다. 10월 28일, [스스로를 Gitea maintainer라고 밝힌 인물](https://news.ycombinator.com/item?id=33374148)은 발표가 잘못 처리되었다는 점에는 동의하면서도, 서한 자체는 과잉 대응이라고 불렀습니다. 주최 측은 [해당 이의 제기를 직접 기록](https://codeberg.org/forgejo/gitea-open-letter/issues/19#issuecomment-661406)해 두었습니다. 그 역시 모든 maintainer를 대변할 수는 없었을 것입니다. 그의 발언은 두 가지 질문이 얼마나 쉽게 하나로 묶여버리는지를 보여줍니다. 당신은 발표가 불만스러웠습니까? 아니면 회사의 이름을 바꾸고 싶었습니까?

#### 도메인과 상표는 언제부터 커뮤니티의 소유였을까?

[Lunny에 따르면](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/), 그는 처음부터 `gitea.io`와 `gitea.com`을 개인적으로 소유해 왔습니다. 프로젝트가 성장함에 따라, 그는 브랜드 보호를 위해 Gitea 상표를 등록했습니다.

그 서한이 등장했을 무렵, Gitea는 이미 1,000명이 넘는 기여자를 보유한 인기 오픈 소스 프로젝트였습니다. 주최 측은 도메인과 상표권을 아직 존재하지도 않는 비영리 단체로 이전하기를 원했습니다. 심지어 Gitea Ltd의 사명까지 변경하려 했습니다.

커뮤니티가 정확히 언제 그 자산들을 소유하게 된 걸까요? 프로젝트가 첫 외부 기여를 받았을 때일까요? 첫 메인테이너가 합류했을 때일까요? 아니면 GitHub의 star 수가 특정 수치에 도달했을 때일까요?

저는 서문의 첫 번째 각주를 따라 [당시 시행 중이던 기여 가이드라인](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)을 확인해 보았습니다. 거기에는 매년 선거를 실시하고 새로 선출된 프로젝트 소유자에게 권한을 이양해야 한다는 규정이 있었습니다. 하지만 Lunny가 개인 소유의 도메인과 상표권까지 함께 이양해야 한다는 조항은 찾을 수 없었습니다.

여기서 “ownership” (“소유권”)은 무엇을 의미했을까요? 저는 2016년 11월 4일자 [Lunny의 초안](https://github.com/go-gitea/gitea/blob/a90b25226a4dae41c439f4d4919ef07e21b2ad43/CONTRIBUTING.md#L58-L62)를 다시 살펴보았습니다. 물러나는 소유자들은 그 권한을 후임자들에게 넘겨주어야 했습니다. 바로 다음 문장에서는 만약 소유자가 기여 규칙을 어길 경우, 기여자(contributors)들이 프로젝트를 fork하여 계속 이어 나갈 수 있다고 명시되어 있었습니다.

이 문서에서 포크(fork)를 처음 언급한 사람은 Lunny 본인이었습니다. [한 리뷰어는](https://github.com/go-gitea/gitea/pull/62#discussion_r86495612) 대신 다른 소유자들이 문제의 소유자 권한을 박탈하도록 제안했습니다. [그날 병합된 버전](https://github.com/go-gitea/gitea/blob/4fdca026c794d637abba689bb99cbd95ab360019/CONTRIBUTING.md#L92-L96)에는 이미 해당 변경 사항이 포함되어 있었습니다. 한 달 후, Gitea가 [Gogs로부터 분리된 경위](https://blog.gitea.com/welcome-to-gitea/)를 설명했을 때, 그 과정에서 제기된 질문은 누가 저장소에 쓰기 권한을 가질 수 있는지, 그리고 어떤 기여를 수락할지 누가 결정하는지에 관한 것이었습니다.

2017년 1월 10일에 머지된 [PR #631](https://github.com/go-gitea/gitea/pull/631)이 권력을 양도하는 것에서 소유권을 포기하는 것으로 [문구를 변경](https://github.com/go-gitea/gitea/commit/f2931468ecdfc710403581e9be6c2c94c2adbdd5)했습니다. 서한 작성자들이 2022년에 발견한 문구가 바로 그것이었죠. 하지만 문장의 끝까지 읽어보면, 수신자는 여전히 새로 선출된 소유자들입니다. 해당 조항은 도메인이나 상표를 명시하지 않으며, 이를 물려받을 비영리 단체 또한 지정하고 있지 않습니다.

오픈 소스 프로젝트가 비영리 단체에 상표권과 도메인 관리를 맡긴 전례는 이전에도 있었습니다. 2021년, Mozilla는 [Rust의 상표권과 인프라 자산을 새로 설립된 Rust Foundation으로 이전했습니다](https://rustfoundation.org/media/hello-world/).

그래서 비영리 단체를 설립하자는 제안은 제게 지극히 평범하게 느껴졌습니다.

내 눈길을 끈 건 표현이 달라진 대목이다. [공개서한](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md)에서는 도메인과 상표를 ‘이전해 달라’(transferred)고 했다. 그런데 [서명을 독려하는 홍보 문안 초안](https://codeberg.org/forgejo/gitea-open-letter/issues/5)에서는 ‘돌려 달라’(given back)고 했다.

**커뮤니티에 넘겨주는 것과 돌려주는 건 전혀 다른 얘기다.**

하나는 앞으로 누가 이 자산들을 보유해야 하는지에 대한 제안입니다. 다른 하나는 커뮤니티가 한때 그것들을 소유했으나 누군가 그것을 빼앗아 갔다는 인상을 남깁니다.

[Gitea의 출시 공지](https://blog.gitea.com/welcome-to-gitea/), [선거 기록](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#L374-L399), 그리고 [기여 가이드라인](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)을 모두 살펴보았습니다. 하지만 커뮤니티가 해당 도메인과 상표권을 소유했다거나, Lunny에게 이를 대신 보유해 달라고 요청했다는 기록은 여전히 찾지 못했습니다.

#### 그래서 Gitea는 답변을 했을까?

10월 30일, Lunny와 techknowlogick은 [Gitea의 공식 블로그에 글을 올려](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) 이관이 완료되었으며 프로젝트 소유자들이 자금 조달 및 프로젝트 방향성에 대해 계속 투표를 진행할 것이라고 밝혔습니다. 그들의 포스트는 커뮤니티의 우려 사항들을 다루었습니다. 하지만 해당 글에서 공개 서한이나 중재자, 혹은 3가지 요구 사항에 대한 주주들의 결정에 대해서는 단 한 번도 언급하지 않았습니다.

중재자들에 관한 설명은 [서한 주최 측의 10월 30일 업데이트](https://gitea-open-letter.coding.social/updates/)에서 가져왔습니다. **그들은** 논의가 진행되었으며 주주들이 요구 사항에 동의하지 않았다고 말했습니다. 저는 Gitea 측에서 해당 논의 내용을 확인해 주는 어떠한 성명도 찾지 못했습니다.

[맺음말](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)에서 주최 측은 논의가 이루어졌음을 스스로 인정했습니다. 하지만 “the shareholders of Gitea Ltd do not agree to the demands” (“Gitea Ltd의 주주들은 요구 사항에 동의하지 않는다”)라는 문구는 “Gitea Ltd decided to ignore the demands” (“Gitea Ltd는 요구 사항을 무시하기로 결정했다”)로 변질되었습니다. 주주들이 요구 사항을 거부하는 것과, 그것을 무시하는 것은 전혀 별개의 문제입니다.

그 포스트가 세 가지 요구 사항을 하나하나 모두 답변했을까요? 아니요. 하지만 Gitea는 누가 도메인과 상표권을 보유하고 있는지, 그리고 누가 프로젝트의 방향을 결정할 것인지에 대해 공개적으로 언급했습니다. 주최 측은 심지어 그들의 결문(closing statement)에서 해당 포스트로 연결되는 링크까지 걸어두었습니다. **그들 자신의 로그 기록은 의견 불일치(disagreement)를 나타냅니다. 그들의 결문은 공개적인 답변(public response)을 인용하고 있습니다. 해당 회사가 “decided to ignore the demands”(요구 사항을 무시하기로 결정했다)라는 것을 입증할 그들의 증거는 무엇이었을까요?**

맺음말에 있는 링크를 따라가면 Gitea의 공식 블로그로 연결됩니다. 하지만 Gitea 커뮤니티의 이름으로 이 서한에 서명하려면, Gitea 자체 저장소를 벗어나 다른 플랫폼에 있는 SocialCoding이라는 조직을 찾아야만 했습니다.

## 제2부 — 누가 Gitea 커뮤니티를 대표하는가?

### Gitea 커뮤니티를 대표한다면서 왜 서명은 Codeberg에서 받았을까?

만약 이 서한에 이름을 올리고 싶었다면, [10월 27일의 지침](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f1ce4303c2dedf2a13549d8b0341d66e37d66e06/README.md)은 당신을 Codeberg로 안내했을 것입니다. 당신은 파일에 이름을 추가하고 `SocialCoding/gitea-open-letter`에 pull request를 생성하라는 요청을 받게 됩니다. 명단은 Gitea의 GitHub repository 외부인 그곳에 보관되었습니다. **당신이 이전에 Gitea에 기여한 적이 있다는 사실을 증명할 필요는 없었습니다.**

만약 제가 Gitea의 GitHub 저장소와 공식 포럼을 통해서만 소식을 접해왔다면, SocialCoding이라는 그룹이 다른 플랫폼에서 우리 커뮤니티의 이름으로 서명을 모으고 있다는 사실을 어떻게 알 수 있었을까요?

[초안 초대장](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827)에서 눈에 띄는 세부 사항이 하나 있었습니다. 작성자는 매일 Gitea 코드를 다루었지만 GitHub 계정은 없었습니다. 이 점을 염두에 두시기 바랍니다.

그 점은 왜 어떤 사람이 GitHub에서 pull request를 여는 데 어려움을 겪을 수 있는지 설명해 줍니다. 하지만 주최 측은 Gitea 커뮤니티 전반의 지지를 요청하고 있었습니다. 그들이 GitHub에서만 프로젝트를 팔로우하던 사람들에게 어떻게 연락할 계획이었을까요?

주최 측은 Gitea 기여자들에게 연락을 시도했습니다. [Issue #7](https://codeberg.org/forgejo/gitea-open-letter/issues/7)에서는 공개 발표 전에 최근 기여자들에게 연락해 달라고 요청했습니다. 여기서는 최근 3개월간의 commit을 기준으로 후보자를 분류했으며, 작성자가 회사와 연관되어 있다고 판단한 사람들은 제외했습니다. 또한 작성자는 과거 선거 참여자들에게도 연락해 볼 것을 제안했습니다. 다음 날, [issue #19](https://codeberg.org/forgejo/gitea-open-letter/issues/19)에서는 지지자들에게 소문을 퍼뜨리고 서로의 게시물을 홍보해 달라고 요청했습니다.

해당 홍보 계획은 2022년 10월에 작성되었으며, "지난해 선거"에서 투표한 사람들을 언급하고 있었습니다. 그 투표는 [2021년 12월](https://github.com/go-gitea/gitea/issues/17872)에 진행되어 2022년의 소유자들을 선출했습니다. 하지만 계획서에 포함된 링크는 [2020년 12월 투표](https://github.com/go-gitea/gitea/issues/13801)로 연결됩니다. 제목에 적힌 "2021"은 임기를 의미합니다.

답장을 보낸 사람은 몇 명이나 될까요? 10월 28일 오후, [한 주최자는](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-661168) 단 한 건의 답신을 받았다고 보고하며 또 다른 이메일 묶음을 발송할 예정이라고 말했습니다. [또 다른 누군가는 기여자들에게 연락하는 것을 돕겠다고 제안하기도](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659828) 했습니다. 그것은 한 개인의 진행 상황 보고였을 뿐이며, 전체적인 반응이 어떠한지에 대해서는 거의 알려주는 바가 없습니다.

서명 명단은 유용한 비교 지표를 제공합니다. 주최 측이 10월 27일 저녁에 [“DRAFT”라는 문구를 추가했을](https://codeberg.org/forgejo/gitea-open-letter/commit/80dacfd2509e39ba748b936acd18b123c7aee7ea) 당시, [이미 6명의 이름이 적혀 있었습니다](https://codeberg.org/forgejo/gitea-open-letter/src/commit/397261a991b75d2e214ad02cb602e588b5faa401/README.md). 다음 날 그들이 [해당 머리말을 삭제했을](https://codeberg.org/forgejo/gitea-open-letter/commit/365c52760108650e820a82a860799a66a844aea6) 무렵에는 [9명에 달했습니다](https://codeberg.org/forgejo/gitea-open-letter/src/commit/1a1685f9e8a7a164366d2efcd3268edcfa526600/README.md). 서명문의 3가지 요구 사항은 내내 변함이 없었습니다.

주최 측은 장소를 자유롭게 선택할 수 있었고 누구를 먼저 초대할지도 결정할 권한이 있었습니다. 하지만 과연 얼마나 많은 사람이 초대장조차 받지 못했을까요? 명단은 누가 서명하기로 선택했는지는 알려줍니다. 하지만 얼마나 많은 기여자가 이 서한에 대해 들었는지, 얼마나 많은 이가 거절했는지, 혹은 나머지 사람들은 어떻게 느꼈는지는 말해주지 못합니다.

### 투표에 참여한 사람 중 몇 명이 서명했을까?

이 서한은 작년에 Gitea의 소유자들을 선출했던 커뮤니티를 소환하며 시작됩니다. 투표 결과는 여전히 공개 상태입니다.

그 서한이 언급하는 선거에서 투표권은 누구에게 있었을까요? [당시 적용되던 기여자 가이드](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/CONTRIBUTING.md#L278-L282)에 따르면 모든 기여자가 투표할 수 있었습니다. 하지만 [2021년 12월 선거 공지](https://github.com/go-gitea/gitea/issues/17872)의 첫 번째 단락에서는 메인테이너만이 투표하거나 후보로 출마할 수 있다고 명시되어 있었습니다.

[2021년 12월 선거](https://github.com/go-gitea/gitea/issues/17872)에서 투표자들은 GitHub 댓글로 자신의 선택을 밝혔습니다. [결과가 게시되기](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1003652847) 전까지 제가 집계한 투표지는 25장이었습니다. 한 계정은 [12월 1일](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983721395)과 [12월 29일](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002760208)에 동일한 후보 3명을 나열했습니다.

<details>
<summary>투표 댓글은 25개인데 계정은 왜 24개일까?</summary>

투표수를 합산해 보았습니다. 25개의 댓글을 모두 세어보니 lunny와 zeripath가 각각 23표, techknowlogick이 22표로, Gitea가 발표한 수치와 정확히 일치합니다. 각 계정을 중복 없이 1회씩만 계산하면 22표, 22표, 21표가 됩니다. 4위는 3표를 얻었으므로, 어떤 방식으로 계산하든 당선된 3명은 동일합니다. **결과적으로 중복을 제외한 투표 계정은 24개입니다.**

해당 계정들을 [당시의 메인테이너 명단](https://github.com/go-gitea/gitea/blob/3fd502cca81051736014dfe2d62b732975358540/MAINTAINERS)과 대조해 보니 함정이 하나 발견되었습니다. [pgaskin](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983976636)은 명단에 없습니다. [그가 자신을 추가한 PR](https://github.com/go-gitea/gitea/pull/1229/files)을 열어보면 geek1011이라는 이름으로 존재합니다. 또 다른 투표는 [wxiaoguang](https://github.com/go-gitea/gitea/issues/17872#issuecomment-1002846068)으로부터 나왔습니다. 그 이름은 [2023년 4월 명단에 등장했었지만](https://github.com/go-gitea/gitea/commit/3274ab2943ca2cf7e8ac660c9ec505a46385db64), 누군가는 그에게 [“Welcome back!”](https://github.com/go-gitea/gitea/pull/24254#pullrequestreview-1395663860)이라며 인사를 건넸습니다. 해당 명단만으로는 선거 당일 그의 상태를 확정할 수 없습니다. 공개 서한에도 동일한 주의가 필요합니다. 제가 매칭할 수 없는 이름은 프로젝트에 참여 이력이 있는 누군가의 것일 수도 있기 때문입니다.

</details>

**공개적으로 투표권을 행사한 24개의 계정 중, 서명자 명단과 일치하는 것은 [Gusted](https://github.com/go-gitea/gitea/issues/17872#issuecomment-983957795) 단 하나뿐이었습니다.** Gusted는 해당 서한이 나중에 지목하게 될 세 사람인 lunny, techknowlogick, zeripath에게 투표했습니다.

10개월 뒤, 해당 서한이 유포되었을 때 [maintainer 명단](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/MAINTAINERS)에는 52명이 올라와 있었습니다. 그중 서명과 일치하는 인물은 [Gusted](https://github.com/go-gitea/gitea/pull/17581)와 [noerw](https://github.com/go-gitea/gitea/pull/13997) 단 2명, 즉 팀의 3.85%뿐이었습니다. 선거 스레드에서 noerw의 투표 기록은 찾을 수 없었습니다.

또 다른 서명자인 qwerty287은 어떨까요? Gitea는 1년 동안 [그의 PR 34개](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287)를 머지했습니다. 하지만 [메인테이너 팀에 합류하는 것](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#maintainers)은 지원을 하거나 초대를 받아 코드 리뷰를 맡는 과정을 포함합니다. 머지된 패치가 몇 개라고 해서 자동으로 그 팀에 들어갈 수 있는 건 아니죠. 명단에서 qwerty287을 찾을 수 없었습니다.

모든 기여자가 투표에 참여했더라도, 그 선거는 단지 다음 해에 누가 Gitea를 운영할지를 결정했을 뿐입니다. 10개월 후, 해당 서한은 도메인과 상표권을 비영리 단체로 넘길 것을 요구했습니다. 그 선거의 모든 표를 다 세어본다 해도, 얼마나 많은 기여자가 그 요구를 지지했는지는 여전히 알 길이 없습니다.

주최 측의 [초대장 초안](https://codeberg.org/forgejo/gitea-open-letter/issues/7#issuecomment-659827)은 이를 꽤 잘 표현했습니다. Gitea 개발자와 사용자 그룹이 서한을 작성했습니다. 이는 증거와 부합합니다. **“A group of Gitea developers and users wrote this letter” (“Gitea 개발자와 사용자 그룹이 이 서한을 작성했다”)와 “we write in the name of the Gitea Community” (“우리는 Gitea 커뮤니티의 이름으로 글을 쓴다”)는 서로 다른 주장입니다. 전자는 누가 작성했는지를 알려줍니다. 후자는 누가 그들에게 커뮤니티를 대변할 권한을 부여했는지에 대한 설명을 요구합니다.**

### 커밋의 16.34%에 참여하면 기여자 전체를 대표할 수 있을까?

[10월 29일자 아카이브](https://web.archive.org/web/20221029173716/https://gitea-open-letter.coding.social/)에는 44명의 이름이 있습니다. [최종 명단](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)에는 49명이 있군요. 당시 [Gitea는](https://blog.gitea.com/a-message-from-lunny-on-gitea-ltd.-and-the-gitea-project/) 1,000명 이상의 기여자가 있다고 보고했습니다. 설령 모든 서명이 서로 다른 기여자로부터 나왔다 하더라도, 이는 전체의 **4.9% 미만**입니다.

여기에는 타당한 반론이 있습니다. 만약 서명한 메인테이너는 고작 몇 명뿐인데, 정작 서명문에 이름을 올린 사람들이 대부분의 작업을 수행했다면 어떻게 될까요?

단순히 머릿수를 세는 것만으로는 중요한 무언가를 놓치게 됩니다. 그 명단 중 일부는 매주 쉬지 않고 Gitea를 위해 코드를 작성하던 사람들이었습니다. 저는 그들이 프로젝트의 미래에 대해 어떻게 생각하는지 듣고 싶습니다.

그룹 전체를 통틀어, [공개서한 이전 Gitea 커밋 기록](https://github.com/go-gitea/gitea/tree/8430f738e296cd82f318744e2a9ddf74be27c353)에 기재된 저자 또는 공동 저자 정보와 일치하는 항목은 12개입니다. 이 기록만으로는 번역, 테스트 또는 논의에 누가 더 참여했는지 알 수 없습니다. 해당 이름들은 Gogs에서 분리된 이후 발생한 9,698개의 non-merge commit 중 369개, 즉 3.80%에 등장합니다. 조사 범위를 서한 작성 전 1년으로 좁히면, main branch에서의 비중은 **1,848개 commit 중 302개, 즉 16.34%**로 상승합니다.

그 작업이 서명자들 사이에 얼마나 널리 퍼져 있었을까요?

| 서한 작성 전 1년 동안 | 커밋 | 전체 1,848개 커밋 중 비중 |
| --- | ---: | ---: |
| 일치하는 서명자 최소 1명 | 302 | 16.34% |
| [Gusted](https://github.com/go-gitea/gitea/pull/21461) | 225 | 12.18% |
| Gusted, [noerw](https://github.com/go-gitea/gitea/pull/7869) 또는 [qwerty287](https://github.com/go-gitea/gitea/pull/18002) 중 적어도 1명 | 272 | 14.72% |
| 그 외 나머지 서명자(위 3인 제외) | 30 | 1.62% |

Gusted는 198개의 커밋에서 저자로, 또 다른 27개의 커밋에서는 공동 저자로 이름을 올렸습니다. 공유된 커밋을 각각 1번씩만 계산하면, **서명자들에게 귀속된 302개의 커밋 중 10개 중 9개는 이 세 사람 중 적어도 한 명을 포함하고 있었습니다.**

<details>
<summary>처음 서명한 9명의 기여도는? 병합된 PR로 세면 어떨까?</summary>

“DRAFT”라는 머리말이 사라졌을 때, 이미 서명되어 있던 9명의 이름을 기억하시나요? 그 9명만으로도 전년도 총 1,848개의 커밋 중 255개, 즉 13.80%를 차지했습니다. 명단이 9명에서 49명으로 늘어남에 따라, 제가 대조할 수 있었던 커밋 수도 255개에서 302개로 증가했습니다.

나중에 추가된 40개의 항목은 54개의 커밋과 일치했습니다. 그런데 왜 총합은 47개만 늘어난 걸까요? 7개의 커밋에는 각 그룹에서 한 명씩의 인원이 포함되어 있었습니다. [Gitea #20458](https://github.com/go-gitea/gitea/commit/58de07e5fd14c23dd4c4a315b8c5b3fb3219f66a)을 예로 들어보죠. 작성자인 Gusted은 서명문에 8번째로 이름을 올렸고, 공동 작성자인 Felipe Sologuren은 15번째였습니다. 두 사람 모두 기여했습니다. 커밋 횟수는 한 번만 집계됩니다.

Pull request도 비슷한 이야기를 들려줍니다. 그해 GitHub 기록에 따르면 Gitea의 브랜치 전반에 걸쳐 [2,112개의 머지된 PR](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26)이 있었습니다. [Gusted이 248개](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3AGusted), [qwerty287이 34개](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Aqwerty287), [noerw가 22개](https://github.com/go-gitea/gitea/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2021-10-27..2022-10-26%20author%3Anoerw)를 생성했습니다. 이를 합치면 304개, 즉 14.4%에 달합니다. 백포트(backport)는 별도의 PR을 가질 수 있으므로, 이 수치는 메인 브랜치의 커밋과는 다른 것을 집계한 것입니다.

</details>

Gusted가 Gitea 코드베이스를 잘 파악하고 있었는지 알고 싶다면, 그 225개의 commit은 꽤 설득력 있는 증거가 될 것입니다. 하지만 회사의 이름을 바꾸길 원했던 사람은 과연 몇 명이나 되었을까요? **Gusted의 서명은 한 개인의 입장이 어떠했는지를 말해줄 뿐입니다. 225개의 commit을 전부 읽는다 해도, 그 질문에 대한 두 번째 사람의 입장이 어떠했는지는 여전히 알 수 없을 것입니다.**

그래서 “In the name of the Gitea Community,” (“Gitea 커뮤니티의 이름으로”)라는 문구를 읽었을 때, 저는 여전히 의문이 남습니다. 전체 커밋의 16.34%에 참여했다는 사실이 어떻게 서명자들에게 모든 기여자를 대변할 권리를 부여하는 걸까요? 서명하지 않은 사람들 중 일부는 충분히 동의했을 수도 있고, 다른 이들은 동의하지 않았을 수도 있습니다. 이를 확인하려면 그들에게 직접 물어봐야만 할 것입니다.

커밋 수를 모두 세고 나서 다시 목록의 맨 위로 돌아갔습니다. Gitea에 남는 돈이 있다고 말했던 그 블로거를 기억하시나요?

[가장 첫 번째 서명](https://codeberg.org/forgejo/gitea-open-letter/commit/0f54a131e0c5e73043d24508c61a8a023c04b449)은 Loïc Dachary의 것이었습니다. 그는 [첫 번째 초안](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)을 작성하기도 했죠. 그러다 그의 블로그에서 [“Why I deleted my GitHub account”](https://web.archive.org/web/20221206050234/https://blog.dachary.org/2018/07/29/why-i-deleted-my-github-account/)라는 제목의 더 오래된 포스트를 발견했습니다.

### GitHub 계정을 삭제한 후에도 그는 어떻게 Gitea에 계속 기여할 수 있었을까요?

그 포스트는 2018년 것이었습니다. 어쩌면 다른 계정을 만들었을지도 모르죠. 저는 [그가 2022년 6월 14일에 Lunny에게 남긴 답글](https://forum.gitea.com/t/zombie-process-left-by-gitea/5352/3)을 찾아냈습니다. 그는 GitHub 계정이 없어서 최근의 진전 사항들을 놓쳤을 수도 있다고 말했습니다.

어딘가 익숙한 느낌이었습니다. 현재 Codeberg에 올라온 초안 초대장에는 작성자가 Ghost로 표시되어 있어, 비슷한 문구만으로는 작성자를 특정할 수 없습니다.

Dachary의 Codeberg 프로필을 직접 살펴보겠습니다. [2023년 3월 스냅샷](https://web.archive.org/web/20230329233511/https://codeberg.org/dachary)과 [2024년 8월 23일 스냅샷](https://web.archive.org/web/20240823005903/https://codeberg.org/dachary) 모두 Loïc Dachary라는 이름과 2021년 4월 15일이라는 가입 날짜를 보여줍니다. 그런데 제가 2026년 12월에 [동일한 사용자 이름](https://codeberg.org/api/v1/users/dachary)을 확인했을 때, 해당 계정의 생성 날짜는 2026년 10월 4일이었습니다.

그의 [2024년 1월 팀 멤버십 변경 제안](https://codeberg.org/forgejo/governance/pulls/66)에는 이제 Ghost가 작성자로 기재되어 있습니다. [Git commit](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78)에는 여전히 Loïc Dachary의 이름이 남아 있습니다. 오늘날의 사용자 이름만으로는 누가 초대를 보냈는지, 혹은 현재 그 Codeberg 핸들을 사용하는 사람이 누구인지 알 수 없습니다.

그렇다면 그는 어떻게 Gitea에 코드를 반영했을까요? 저는 [Gitea 자체의 Git history에서 Dachary의 이름](https://github.com/go-gitea/gitea/commit/2921d3c8c9ea17941e4da4381e6fb3177cd7d37d)을 발견했습니다.

Lunny에게 답장을 보낸 지 채 3주도 지나지 않아, Gitea는 저장소 마이그레이션 테스트를 추가하는 커밋을 머지했습니다. 메시지의 마지막 줄에서 `Co-authored-by: Loïc Dachary`를 발견했습니다.

서한이 나오기 전 Gitea의 히스토리를 다시 훑어보았습니다. **12개의 커밋**에 그의 이름이 공동 저자로 기재되어 있었습니다.

<details>
<summary>Dachary의 12개 공동 저자 크레딧에 해당하는 pull request는 무엇인가?</summary>

이 Gitea 메인 브랜치 커밋들을 살펴보면 2022년 10월 26일까지 Dachary가 `Co-authored-by`로 기재되어 있습니다. 각 pull request를 생성한 계정별로 이들을 그룹화해 보면, 해당 작업들이 어떤 방식으로 GitHub에 도달했는지 알 수 있습니다.

- realaravinth가 생성한 5개의 이슈: [#20121](https://github.com/go-gitea/gitea/pull/20121), [#18446](https://github.com/go-gitea/gitea/pull/18446), [#18450](https://github.com/go-gitea/gitea/pull/18450), [#18203](https://github.com/go-gitea/gitea/pull/18203), [#18237](https://github.com/go-gitea/gitea/pull/18237).
- singuliere가 생성한 7개의 이슈: [#19656](https://github.com/go-gitea/gitea/pull/19656), [#19598](https://github.com/go-gitea/gitea/pull/19598), [#18806](https://github.com/go-gitea/gitea/pull/18806), [#18752](https://github.com/go-gitea/gitea/pull/18752), [#18621](https://github.com/go-gitea/gitea/pull/18621), [#18604](https://github.com/go-gitea/gitea/pull/18604), [#18506](https://github.com/go-gitea/gitea/pull/18506).

별도로 살펴본 #18124에는 Dachary의 서명만 있고 공동 작성자 표기는 없습니다. 그래서 앞서 센 커밋 12건에는 포함되지 않습니다. 하나의 풀 리퀘스트에 여러 사람이 기여할 수 있고, 그 건수로는 누가 얼마를 받았는지 알 수 없습니다.

</details>

정답은 그 7월 커밋의 바탕이 된 [#20121](https://github.com/go-gitea/gitea/pull/20121) pull request에 바로 나와 있었습니다. 해당 PR을 생성한 계정은 realaravinth였습니다. 첫 문장은 ForgeFriends의 Dachary를 언급하고, 다음 문장은 원래의 변경 사항으로 연결되는 링크를 제공합니다. 이는 [ForgeFriends 자체 GitLab 인스턴스](https://web.archive.org/web/20221022152633/https://lab.forgefriends.org/forgefriends/forgefriends)의 merge request 52를 가리키고 있습니다.

몇 달 전으로 거슬러 올라가 보았습니다. [#18124](https://github.com/go-gitea/gitea/pull/18124)에서 realaravinth는 자신이 Dachary를 대신하여 패치를 제출한다고 명시적으로 밝히고 있습니다. [머지된 커밋](https://github.com/go-gitea/gitea/commit/12ad6dd0e385fea277f5344d52865c9599232c22)의 `Signed-off-by` 항목에도 Dachary의 이름이 나타납니다. 공동 저자(co-author) 크레딧 수치만 세었다면 이 부분은 놓쳤을 것입니다.

그러니까 다른 누군가가 그를 대신해 pull request를 열어주고 있었던 셈이다. realaravinth를 검색해 보니 결국 다시 [서명 목록](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)으로 돌아오게 되었다. **첫 번째 이름은 패치를 작성한 Loïc Dachary였고, 두 번째는 이를 제출한 Aravinth Manivannan였다.**

#### ForgeFriends가 무엇이었나요?

ForgeFriends의 목표는 서로 다른 플랫폼의 개발자들이 동일한 코드와 이슈, 패치에 대해 협업할 수 있도록 하는 것이었습니다. [Gitea의 포럼](https://forum.gitea.com/t/file-format-mirroring-and-federation/4406)에서 Dachary는 이러한 목표가 어떻게 자신을 Gitea의 마이그레이션 포맷과 프로젝트 미러링 작업으로 이끌었는지 설명했습니다.

ForgeFriends는 코드를 호스팅하기 위해 Gitea를 사용했을까요? 방금 패치를 GitLab까지 추적해 보았습니다. [1월의 웨비나 공지](https://socialhub.activitypub.rocks/t/forge-federation-how-forge-friends-want-to-liberate-your-code-webinar/2225)에 따르면 ForgeFriends는 소프트웨어 라이브러리로 Gitea를 사용했다고 합니다. 작성자인 Arnold Schrijver는 해당 서한의 4번째 서명자였습니다. 그는 또한 [서한 저장소에 첫 커밋을 남긴](https://codeberg.org/forgejo/gitea-open-letter/commit/66493962ac6cf5060b286050054d43d9b1ae4e15) 인물이기도 합니다.

[서명자 명단](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)을 다시 확인해 보았다. 처음 8명 중 몇몇 이름은 낯익어 보였다.

- 먼저, Loïc Dachary입니다. 그는 ForgeFriends를 위한 코드를 작성했으며 [개발 계획](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852)을 수립했습니다.
- 둘째로, Aravinth Manivannan입니다. 그는 [Dachary를 대신하여 Gitea에 패치를 제출했습니다](https://github.com/go-gitea/gitea/pull/18446).
- 넷째, Arnold Schrijver입니다. 그는 [그 웨비나를 조직하는 것을 도왔습니다](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-02-report.md).
- 다섯 번째는 Anthony Wang입니다. ForgeFriends 보고서의 [3월](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md) 및 [6월](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-06-report.md) 링크를 따라가 보니 동일한 이름을 가진 [연합(federation) 관련 Gitea 커밋](https://github.com/go-gitea/gitea/commit/e86f18a05a19611c518f6ccb87cc7a1261392666)이 있었습니다. 두 계정을 직접적으로 연결할 수는 없었기에, 집계에서는 제외했습니다.
- 여덟 번째는 Gusted입니다. 그는 [연합을 위한 라이브러리를 검토](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-05-report.md)했으며, [7월에 진행된 새로운 보조금 신청 관련 논의](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823)에서도 언급되었습니다.

이 모든 일은 Gitea가 법인 설립을 발표하기 전에 일어났습니다. 처음 서명한 8명 중 4명은 이미 ForgeFriends의 개발, 이벤트 또는 펀딩 논의에 참여하고 있었습니다.

**Gitea 커뮤니티가 보낸 서한의 서명을 확인하려던 참이었는데, 정신을 차려보니 왜 ForgeFriends 월간 보고서 같은 글을 읽고 있는 걸까요?**

결국 관계를 명확히 해준 것은 [8월 28일에 발표된 Dachary의 개발 전략](https://web.archive.org/web/20221022152656/https://forum.forgefriends.org/t/my-forgefriends-development-strategy-2022-2023/852)이었습니다. 그는 realaravinth와 singuliere가 자신을 위해 패치를 제출해 주었다고 공을 돌렸습니다. 그리고 ForgeFriends를 **Gitea의 장기적인 포크**라고 더 정확하게 정의했습니다.

[유지보수 가이드](https://web.archive.org/web/20221026145625/https://forum.forgefriends.org/t/cheatlist-for-forgefriends-development/429)를 보면 그게 무엇을 의미하는지 알 수 있습니다. ForgeFriends가 새로운 Gitea 코드를 가져올 때마다 자신들이 수정한 내용을 매번 다시 적용해야 했습니다. [10월 21일 보고서](https://web.archive.org/web/20221022152721/https://forgefriends.org/blog/2022/10/21/2022-10-report/)에 따르면, 그런 일이 매주 발생했습니다. 패치 하나를 upstream에 반영시키면, 다음 주에 관리해야 할 패치가 하나 줄어드는 셈입니다.

익숙한 느낌인가요? Forgejo 역시 초기에는 똑같은 방식으로 [매주 Gitea의 development branch를 따라잡곤 했습니다](https://gitea-open-letter.coding.social/updates/).

Dachary는 시간이 흐르면서 대부분의 변경 사항을 Gitea에 머지할 수 있기를 희망했습니다. 하지만 업스트림에서 아키텍처 변경 사항을 수용받는 것이 어렵다는 사실을 깨달았습니다. 그는 Gitea가 수용해야 할 변경 사항을 줄이기 위해, F3 데이터 교환 형식에 관한 작업을 별도의 패키지로 분리하며 계획을 수정했습니다.

그의 평가는 거기서 더 나아갔다. 그의 관점에서는 소유자나 머지 권한을 가진 누군가가 직접 코드를 작성하지 않는 한, 아키텍처 변화를 향한 아주 작은 발걸음조차 불가능해 보였다. 하지만 Gitea는 그가 지난 3월에 언급했던 바로 그 첫 번째 단계를 이미 머지했다. [이제 가져온 이슈들이 원래의 ID를 유지할 수 있게 되었다](https://github.com/go-gitea/gitea/pull/18446). [ForgeFriends의 자체 보고서](https://code.forgejo.org/api/v1/repos/forgefriends/website/raw/content/blog/2022-03-report.md)에 따르면, 데이터베이스 테이블을 하나 추가하는 변경 사항에 7주간의 논의가 소요된 것은 꽤 정상적인 수준이었다. ID를 기억하는 것과 완전한 양방향 동기화 사이에는 아직 큰 간극이 있었다. 그렇다면 다음 단계들은 어디에서 멈춰 섰는가?

#### 그 테이블은 어떻게 된 거죠?

`ForeignReference`라는 이름으로 테이블을 검색해 보았습니다. 그다음으로 해당 이름이 나타난 곳은 데이터베이스 업그레이드에 관한 논의였습니다.

[2022년 9월 6일](https://github.com/go-gitea/gitea/issues/21086), 한 사용자가 자신의 MySQL 클러스터의 모든 테이블에 기본 키(primary key)가 있어야 한다는 보고를 했습니다. Gitea 업그레이드 과정에서 기본 키가 없는 테이블들이 발견된 것이었습니다. [10월 26일](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1291977515), 동일한 사용자가 다시 돌아와 여전히 업그레이드를 할 수 없다고 말했습니다.

다음 날, [Lunny가 해당 테이블의 이름을 명시했습니다](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292920672). 그것은 원래 사이트의 이슈 번호들을 추적하기 위해 3월에 추가된 것이었습니다. 3분 뒤, [wxiaoguang은](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1292922430) 이 테이블이 무엇을 하는 것인지 물었습니다. 만약 아직 아무것도 이 테이블에 의존하고 있지 않고 아무도 정확한 사용법을 모른다면, 일단 삭제했다가 나중에 필요할 때 다시 가져올 수 있겠느냐는 질문이었습니다.

약 8시간 반 뒤, Dachary는 [공개 서한의 초안](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)을 작성했습니다. 그가 해당 댓글을 확인했는지는 모르겠습니다. 다만 이후 몇 주간의 논의를 통해 제가 알게 된 사실은, 설계의 어느 지점에서 문제가 발생했는가 하는 점이었습니다.

[wxiaoguang이 예시를 들었습니다](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318217453). 사이트 A가 사이트 B로 이슈를 보내면, B는 이를 다시 사이트 C로 전달합니다. 각 사이트는 저마다의 번호를 부여하죠. 그런데 이제 B가 폐쇄되었습니다. 만약 C가 가진 것이 B가 부여한 번호뿐이라면, C는 어떻게 A에 있는 원본 이슈를 찾아낼 수 있을까요?

그가 나중에 남긴 코멘트 중 하나는 제가 코드를 확인해 보니 사실이 아니었습니다. 그는 Gitea가 [테이블에 쓰기만 하고 읽지는 않는다](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1338648931)고 말했죠. 당시에는 [이슈의 상세 정보를 불러올](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L413) 때 [해당 테이블을 쿼리](https://github.com/go-gitea/gitea/blob/a08584ee367d42de56c5ba6a0fd36ac1067578dd/models/issues/issue.go#L328-L348)했습니다. B의 번호를 조회한다고 해도 C가 A와 동기화를 어떻게 재개해야 할지 알 수 없는 건 여전할 테니까요.

누가 그 테이블을 유지하고 싶어 했나요?

11월 17일, [Lunny는](https://github.com/go-gitea/gitea/issues/21086#issuecomment-1318137965) 연합(federation)에 관한 향후 작업에 그것이 필요할 것이라고 설명했습니다. 12월 4일, [zeripath는](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1336372971) 누락된 기본 키(primary key)를 추가하는 패치를 게시했습니다. 12월 23일이 되어서도 [Lunny는](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363467721) 수정을 먼저 병합하고 테이블 삭제 논의는 별도의 PR로 진행하자고 제안하고 있었습니다.

그 후 [테이블을 다시 빌드하는 동안 또 다른 테스트가 실패했습니다](https://github.com/go-gitea/gitea/pull/21721#issuecomment-1363652855). Gitea는 [그날 해당 기능을 드롭했습니다](https://github.com/go-gitea/gitea/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed). Forgejo는 [정확히 동일한 커밋](https://codeberg.org/forgejo/forgejo/commit/71ca3067bcc6c7c7772d38fc7590505c8c7148ed)을 상속받았습니다.

Lunny와 zeripath, 이 두 이름을 다시 한번 살펴보시죠.

**해당 공개 서한은 [3명의 Gitea 소유자](https://github.com/go-gitea/gitea/blob/8430f738e296cd82f318744e2a9ddf74be27c353/CONTRIBUTING.md#owners)에게 전달되었습니다. 그중 한 명은 왜 해당 표가 여전히 필요한지 설명하고 있었고, 다른 한 명은 이미 수정 사항을 작성해 둔 상태였습니다.**

### Gitea의 새로운 회사가 ForgeFriends에게 의미하는 바는 무엇이었을까요?

저는 그 12개의 커밋에 대한 설명을 찾아 나섰습니다. Dachary의 8월 전략 포스트로 다시 돌아갔을 때, 저는 그가 Gitea라는 회사가 공개적으로 발표되기 전부터 이에 대해 논의하고 있는 것을 발견했습니다.

Dachary는 처음에 Gitea가 기업의 지원 없이 자원봉사자들에 의해 운영된다고 가정하고 시작했다고 말했습니다. 그는 또한 한 프로젝트 소유자가 자신에게 사람들은 Gitea를 기반으로 서비스 회사를 설립하기 위해 자금을 모으고 있다고 사적으로 말했다고 적었습니다. **8월 무렵, 그는 이미 회사를 설립하려는 계획에 대해 전해 들은 상태였습니다.** 그는 도메인과 상표권까지 함께 넘어갈 것이라는 사실을 알고 있었다고는 말하지 않았습니다.

한 달 전, 그는 Gitea 포럼에 [Hostea라는 별도의 프로젝트를 소개](https://forum.gitea.com/t/hostea-a-gitea-hosting-and-services-provider/5541)한 바 있습니다. 그는 세 명의 프로젝트 소유자에게 Gitea의 합류를 검토해 달라고 요청하며, 수익의 25%를 Gitea를 포함한 의존성 프로젝트에 할당하겠다는 계획을 설명했습니다. Hostea는 호스팅과 서비스를 제공했습니다. ForgeFriends는 플랫폼 간의 협업을 위해 활동했습니다.

그 배경을 알고 나니 서한을 읽는 관점이 달라졌습니다. 만약 여러분의 작업이 매주 Gitea의 업데이트를 따라가는 것에 의존하고 있다면, 어떤 변경 사항이 업스트림에 수용될지를 누가 결정하느냐는 매우 중대한 문제입니다. 하지만 Dachary는 발표 전부터 이미 이러한 어려움에 직면해 있었습니다. 타이밍을 고려하면 이 모든 것을 상업화 탓으로만 돌리기는 어렵습니다.

#### Dachary에게 누가 비용을 지불했는가?

그 덕분에 그의 10월 31일 블로그 포스트에 남겨두었던 질문이 다시 떠올랐습니다. Dachary는 처음부터 Gitea 작업을 위해 보수를 받았다고 말했습니다. 해당 패치들이 어디서 왔는지를 고려할 때, ForgeFriends의 자금 기록에서 무엇을 발견하게 될지 궁금해졌습니다.

그의 [2022년 1월 9일 자 자금 공개 내용](https://web.archive.org/web/20220128163629/https://forum.forgefriends.org/t/declaration-of-interest-funding-my-forgefriends-work-in-2022/573)에는 그해의 계획이 담겨 있습니다. 그는 ForgeFriends에 전념하고 싶어 했습니다. 그의 고용주인 Easter Eggs가 약 6개월 치의 급여를 충당할 수 있었고, 그는 [나머지 6개월은 스스로 부담할](https://web.archive.org/web/20211202004328/https://forum.forgefriends.org/t/funding-my-work-on-fedeproxy-and-the-ongoing-dapsi-grant/473) 계획이었습니다. 프로젝트의 [2월 보고서](https://web.archive.org/web/20221203012424/https://forgefriends.org/blog/2022/02/17/2022-02-report/)는 이를 간접 지원이라고 설명했습니다.

그의 고용주는 그 돈을 어디서 마련했을까요? Dachary는 프랑스의 연구 세액 공제(CIR)와 [Storing Efficiently Our Software Heritage](https://nlnet.nl/project/SWH-Retrieval/)를 위한 NLnet 보조금을 언급했습니다. 데이터 교환 형식에 관한 작업 중 일부는 ForgeFriends와 겹쳤습니다. 해당 보조금은 그의 10월 블로그 포스트에 언급된 50,000유로와는 별개의 것입니다.

네, 맞습니다. 그는 Gitea에 기여했습니다. 그의 자금 조달 계획만으로는 각 패치에 대해 누가 비용을 지불했는지 알 수 없습니다. **설령 그의 고용주가 그 작업에 대해 기꺼이 급여를 지급했다 하더라도, 그것이 유지보수 개발자들에게 급여를 지급하며 붙잡아둘 수 있는 Gitea의 능력에 대해 무엇을 말해줄 수 있을까요?**

## 제3부 — 공개서한 한 통에서 새 프로젝트가 탄생하기까지

### 서명을 받기 시작한 뒤에도 페이지가 계속 바뀐 이유는 뭘까?

목록의 첫 번째 이름을 따라가다 보니 다시 그 서한으로 돌아오게 되었습니다. 누가 서명했는지는 알고 있습니다. 하지만 오늘날 우리가 페이지에서 보고 있는 내용 중, 그들이 서명할 당시에도 존재했던 것은 얼마나 될까요?

보통은 사람들에게 이름을 올려달라고 요청하기 전에 공개 서한 작성을 마치는 법입니다. 하지만 대부분의 서명이 모였을 무렵에도, 이 페이지에서 가장 눈에 띄는 구절들은 아직 작성조차 되지 않은 상태였습니다.

우선 [10월 29일자 스냅샷](https://web.archive.org/web/20221029004550/https://gitea-open-letter.coding.social/)부터 살펴보겠습니다. [오늘 자 페이지](https://gitea-open-letter.coding.social/)는 Forgejo가 출시되었다는 공지로 시작합니다.

[주최 측이 포크(fork) 결정을 추가하기 전의 마지막 서한 버전](https://codeberg.org/forgejo/gitea-open-letter/src/commit/493aa5c162d785f90ed3fe9146f5d5917bee2be7/README.md)을 다시 살펴보았습니다. 거기에는 이미 **47개의 서명**이 있었습니다. 서한은 Gitea의 소유자들에게 커뮤니티 소유의 비영리 단체를 설립하고, 상표권과 도메인을 그곳으로 이전하며, 회사명을 변경할 것을 요청했습니다. 그 어디에도 누군가에게 포크를 지지해달라고 요구하는 내용은 없었습니다.

[10월 30일, 주최 측은 별도의 결문(closing statement)을 작성했습니다](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md). 그들은 서한이 실패했으며, 이제 남은 유일한 선택지는 새로운 이름으로 포크(fork)하는 것이라고 말했습니다. 다음 날 그들은 [해당 성명을 서한 상단에 배치했습니다](https://codeberg.org/forgejo/gitea-open-letter/commit/78035664902662977114e02436fa080990493283). 11월 16일, 그들은 [Forgejo라는 이름을 발표했으며](https://codeberg.org/forgejo/meta/issues/1#issuecomment-688644), [Codeberg가 프로젝트 호스팅에 동의했다는 사실을 기록했습니다](https://codeberg.org/forgejo/meta/issues/3#issuecomment-688648). 12월 15일, 그들은 [런칭 공고를 결문 상단에 올렸습니다](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f). 심지어 [최종 버전](https://codeberg.org/forgejo/gitea-open-letter/src/commit/f66d570156164fe664259c8d4ff9cc252f0a9c1b/README.md)에서도, 서명 요청 문구는 여전히 사람들에게 “이 공개 서한(this open letter)”을 지지해 달라고 요청하고 있었습니다.

Forgejo의 [첫 번째 월간 보고서](https://forgejo.org/2022-12-26-monthly-update/)는 발표 날짜를 2022년 12월 15일로 정확히 명시하고 있습니다. [두 번째](https://forgejo.org/2024-10-monthly-update/)와 [세 번째](https://forgejo.org/2025-10-monthly-report/) 기념 회고록은 모두 이를 10월로 기록하며 공개 서한으로 링크를 연결해 두었습니다.

**그건 공개 서한을 제시하는 아주 교묘한 방식이라고 생각합니다.**

세 가지 요구 사항은 여전히 그대로 남아 있고, 서명들도 원래 있던 자리에 있습니다. 하지만 오늘 페이지를 열면 가장 먼저 보이는 것은 Forgejo 출시 발표입니다. 아래로 스크롤을 내리면 포크 결정 소식이 나옵니다. 그러고 나서야 비로소 원본 서한과 49개의 이름에 도달하게 됩니다.

만약 제가 Git 히스토리를 뒤져보지 않았다면, 그 이름들 중 47개가 포크(fork)를 결정하기 전부터 이미 존재했다는 사실을 어떻게 알 수 있었을까요?

여기서는 한 주장으로부터 다른 주장으로 미끄러지기 쉽습니다. “이 사람들은 Gitea 측에 도메인과 상표권을 비영리 단체로 이전해달라고 요청했다”라는 문장은 어느새 “이 사람들은 우리가 Forgejo를 시작하기로 한 결정을 지지했다”라는 식으로 변질될 수 있습니다.

서명들은 첫 번째 주장을 뒷받침합니다. 그렇다면 두 번째 주장을 뒷받침하는 것은 무엇일까요?

독자들에게 최신 정보를 제공하는 것이 목적이었다면, 왜 업데이트 내용을 서명 아래에 배치하고 주최자들의 이름을 직접 걸어 서명하지 않았을까요? 그랬다면 누가 무엇을 지지했는지 한눈에 알 수 있었을 텐데요.

**"오늘 내 서명을 받아갔다고 해서, 내일 그 위에 무엇을 더 얹을지 당신들이 결정할 권리는 없다."**

### ‘프로젝트 장악’은 어떻게 기정사실이 됐을까?

12월 15일, Codeberg e.V.가 도메인과 상표권을 보유하는 조건으로 [Forgejo가 출범했습니다](https://forgejo.org/2022-12-15-hello-forgejo/). 공지문에 따르면 해당 서한은 “remained unanswered(답변을 받지 못한 상태로 남아 있었다)”라고 합니다. 만약 주최 측이 10월 보고서에 명시된 것처럼 주주들의 입장을 알고 있었다면, 왜 그 사실을 누락했을까요? 독자들은 자칫 아무런 응답이 없었던 것으로 오해하기 쉽습니다. 누군가가 해당 서한에 대해 공식적인 답변을 보냈는지 여부는 별개의 문제입니다.

[맺음말](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/closing.md)은 한 걸음 더 나아갑니다. 해당 문구는 Gitea가 회사가 프로젝트에 대해 “total control” (전적인 통제권)을 가지고 있음을 확인했다고 말합니다. 인용문을 따라가 보면 Gitea의 10월 30일자 답변에 도달하게 됩니다. 이번 이관으로 회사는 브랜드에 대해 상당한 권한을 갖게 되었습니다. 또한 해당 게시물은 프로젝트 소유자들이 계속해서 투표권을 유지할 것이라고 밝혔습니다. 이는 Gitea가 “total control” (전적인 통제권)이라는 주장을 했다고 보기에는 근거가 부족합니다.

문구의 뉘앙스가 불과 몇 시간 만에 바뀌었습니다. 10월 30일 10:47 CET 기준, [주최 측의 작업 기록](https://codeberg.org/forgejo/gitea-open-letter/commit/85ec2d1576acd87d99be43c8b3afd448fc25b636)에서는 기업의 통제와 벤처 캐피털의 자금 조달을 대비해야 할 우발 상황으로 다루었습니다. 하지만 17:02 CET에 이르러 결론에서는 통제권이 확정되었다고 명시했습니다. [같은 날의 로그](https://codeberg.org/forgejo/gitea-open-letter/src/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c/status.md)를 보면 주주들이 이에 동의하지 않았다고 나옵니다. 이것이 우리가 앞서 목격한 교차점입니다. 누군가와 의견이 다르다는 것, 누군가를 무시하는 것, 그리고 프로젝트의 통제권을 장악하는 것은 전혀 다른 세 가지 주장입니다. 해당 포스트는 벤처 캐피털의 자금 조달 여부에 대해서도 확정 짓지 않았습니다.

인용의 흔적을 따라가다 보면 흥미로운 지점이 나타납니다. [Codeberg의 출시 포스트](https://blog.codeberg.org/codeberg-launches-forgejo.html)는 Gitea의 두 번째 포스트를 언급하면서도, 인수(takeover) 주장에 대해서는 공개 서한을 링크했습니다. [Forgejo의 첫 월간 보고서](https://forgejo.org/2022-12-26-monthly-update/)는 Gitea Ltd가 인수를 확인했다고 기술했습니다. 해당 링크를 클릭하면 다시 주최 측의 결론으로 돌아가게 됩니다. [1년 후](https://forgejo.org/2023-11-monthly-update/) 인수 관련 내용은 단순히 첫 문장의 일부가 되어 있었습니다. [비교 페이지](https://forgejo.org/compare-to-gitea/)는 한 걸음 더 나아가, 구체적인 결정을 명시하지 않은 채 모든 결정의 원인을 이윤 추구로 돌리고 있습니다. 링크를 끝까지 역추적해 보아도 결국 10월 30일 자 포스트에 대한 논쟁적인 해석에 도달하게 됩니다.

그러다 그 월간 보고서에서 또 다른 구절을 발견했습니다.

Forgejo의 설명에 따르면, 궁극적으로 Codeberg가 Forgejo를 통제합니다. 하지만 Forgejo는 스스로 거버넌스 방식을 결정해야 하는 상황입니다.

잠깐만요.

결국 Codeberg가 궁극적인 통제권을 가질 수도 있고, Forgejo는 여전히 스스로를 거버넌스할 수도 있다는 뜻입니다.

Gitea의 선출된 소유자들이 프로젝트의 방향성에 대해 계속 투표를 진행하는 동안, 왜 Gitea Ltd가 도메인과 상표권을 보유할 수 없었을까요?

그토록 많이 인용되는 블로그 포스트에서 Gitea가 실제로 확인해 준 내용은 도메인과 상표권이 회사로 이전되었다는 사실뿐이었다.

**그렇다면 대체 누가 회사가 이제 프로젝트를 완전히 통제하고 있다고 말했나요?**

#### Gitea는 그해 12월에도 여전히 선거를 치렀을까요?

만약 회사가 완전한 통제권을 쥐었다면, 연례 선거는 어떻게 되었을까요?

[Gitea는 2023년 2월 3일에 결과를 발표했습니다](https://blog.gitea.com/quarterly-23q1/). 해당 서한을 받은 3명은 2022년 12월 투표에서도 다시 상위권을 차지했습니다. techknowlogick이 16표, Lunny가 13표, zeripath가 10표를 얻었습니다. 그런데 [새로운 명단](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L473-L491)을 보면, 앞의 2명은 기업 임명직으로 분류되어 있습니다.

설명은 [1차 집계 결과](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/first-vote.png)의 하단부에 나와 있습니다. 투표자들은 사람을 뽑는 것 외에도 두 가지 질문에 답했습니다. 새로운 거버넌스 제안이 통과되어야 하는가? 찬성 18, 반대 1, 기권 5. 만약 그 결과로 선출직 좌석이 비게 된다면, 다음 순번의 후보들이 그 자리를 채워야 하는가? 찬성 20, 반대 1, 기권 3.

선출된 3명의 소유자는 6인 규모의 Technical Oversight Committee로 대체되었습니다. 커뮤니티에서 3명을 선출했고, 회사가 3명을 임명했습니다. Lunny와 techknowlogick은 회사 측 의석으로 이동했습니다. zeripath는 커뮤니티 의석을 유지했습니다. 다음 순위는 9표를 얻은 6543이었습니다. 마지막 남은 1자리를 두고 두 후보가 6표로 동률을 기록했습니다. [결선 투표](https://web.archive.org/web/20230203181755/https://blog.gitea.io/quarterly/23q1/second-vote.png)에서 jolheiser가 기권 1표를 포함해 12 대 5로 승리했습니다.

이번 투표는 비밀 투표로 진행되었습니다. Gitea 측은 참관인이 1차 합계에 뒤늦게 투표를 추가했다고 밝혔습니다. 표에 적힌 산술적 계산은 확인할 수 있지만, 작년처럼 개별 투표 용지를 다시 검표할 수는 없습니다. 더 중요한 점은, **그 18표가 거버넌스 제안을 승인했다는 사실입니다. 해당 집계 항목 중 그 어떤 것도 유권자에게 도메인과 상표권 이전을 승인해 달라고 요청하지 않았습니다.**

이제 [Forgejo의 비교 페이지](https://forgejo.org/compare-to-gitea/)를 살펴보면, 해당 회사가 도메인과 상표권을 소유함으로써 프로젝트를 통제한다고 명시되어 있습니다. 그 회사가 3개의 보장된 의석을 확보한 것은 분명합니다. 하지만 [Gitea의 로드맵 투표 규칙](https://github.com/go-gitea/gitea/blob/116066ecfa6ff3c3f14f68172adbd8798b633c3c/CONTRIBUTING.md#L526-L531)은 커뮤니티 의석에 약간 더 많은 가중치를 부여했습니다. 해당 규칙에 따르면, 회사의 3표로는 커뮤니티 구성원 3명 전원의 반대를 무릅쓰고 제안을 통과시킬 수 없습니다. 규칙이 시사하는 바가 바로 그것입니다. 이와 관련하여 로드맵 투표 결과가 3 대 3으로 갈린 공개적인 기명 투표 기록은 찾을 수 없었습니다. 상표권을 누가 보유하느냐와 로드맵 제안을 누가 통과시킬 수 있느냐는 별개의 문제입니다.

<details>
<summary>Gitea 선거에서 처음으로 동수가 나온 건 언제였을까?</summary>

[Gitea의 2026년 선거 결과 발표](https://blog.gitea.com/toc-election-2026/)에서는 두 후보가 동률을 기록한 것이 처음이라고 말합니다. 하지만 [이전 분기 보고서](https://blog.gitea.com/quarterly-23q1/)에서는 동률 발생 후 결선 투표가 있었다고 설명하죠. 여기에는 차이가 있습니다. 이전 선거는 owner를 선출하는 것이었고, 새로운 헌장(charter)은 그 결과를 위원회(committee) 의석을 다투는 경합으로 바꾸어 놓았습니다. 2026년의 후보들은 처음부터 위원회 자리를 두고 출마한 것이었습니다.

이번에도 두 후보가 각각 6표씩 얻었습니다. 이번에는 스크립트가 타이 브레이크를 해결했습니다. [delvh가 게시한 세션](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701911802)에 따르면, 명단에서 TheFox가 Christopher보다 앞에 있었습니다. TheFox가 승리했습니다. delvh가 지적했듯이, 알파벳 순서 규칙은 추첨이 끝난 후에 추가되었습니다.

같은 시드로 다시 추첨을 진행해 보았습니다. 스크린샷의 순서대로라면 TheFox가 당첨됩니다. [뒤따르는 규칙](https://github.com/go-gitea/gitea/blob/b8ef6a91e64f50589f419816376942981d7e36da/docs/community-governance.md#L188-L198)에 따라 ChristopherHX를 첫 번째로 두면 ChristopherHX가 승리합니다. [두 번째 스크린샷](https://github.com/go-gitea/gitea/issues/37551#issuecomment-4701908266)은 ChristopherHX가 그 결과를 수락하는 모습을 보여줍니다. 이 두 기록을 함께 읽어보면, 왜 오늘 공개된 지침을 따랐을 때 다른 승자가 나오는지 알 수 있습니다.

</details>

### 그들은 언제부터 포크를 계획하기 시작했을까요?

맺음말에서는 일련의 사건들이 나열되었습니다. Gitea가 요구 사항에 동의하지 않았기에 포크가 남은 유일한 선택지였습니다. 주최 측은 언제부터 이에 대해 논의하기 시작했을까요?

[Forgejo의 기획 스레드 중 하나](https://codeberg.org/forgejo/meta/issues/3#issuecomment-666949)에서 누군가 친절하게도 제안 사항들을 날짜별로 정리해 두었더군요. [가장 초기 초안](https://pad.gusted.xyz/2t4bPovaQr6kZo9WGNUdlw/download)의 서문을 보면, Gitea가 두 번째 블로그 포스트를 게시하기 전인 **10월 29일**에 Loïc Dachary가 하드 포크 계획의 대부분을 작성했다고 되어 있습니다. 그다음 날 아침에도 [해당 공개 서한의 상태 페이지](https://codeberg.org/forgejo/gitea-open-letter/commit/e4ce3f58e70182d8f09fed25a3748740ef223a57)에는 주최 측이 여전히 답변을 기다리고 있다고 적혀 있었습니다.

컨틴전시 플랜을 세우는 것 자체는 전혀 이상할 게 없습니다. 사실, [10월 31일 업데이트](https://codeberg.org/forgejo/gitea-open-letter/commit/ca4106ba118a7e12cbd59154011b2649bed302b5)에 따르면 그들은 29일에 나온 하드 포크 제안을 보류하기로 했다고 합니다. 그들이 [11월 3일에 Codeberg 측에 호스팅을 요청한](https://codeberg.org/forgejo/gitea-open-letter/commit/f70485940ec0b8f61805bc5aa2d030fd7a8290ea) 것은 Gitea를 계속 추적하는 소프트 포크였습니다.

제 눈길을 끈 것은 [10월 30일 저녁 업데이트](https://codeberg.org/forgejo/gitea-open-letter/commit/16ac46022f58adf07c226d1e14ffba673b2ed872)에 링크된 [공동 계획 문서](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/download)였습니다. 포크를 결정하는 과정에서 ForgeFriends의 요구사항이 얼마나 반영되었는지 궁금하던 참이었는데, 누군가 더 직접적인 질문을 던졌더군요.

> 포크를 통해 달성하려는 목표는 무엇인가요?

[CET 오후 11:03에 저장된 버전](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667167420095)에서 “loic”라는 이름으로 서명된 항목은 자신이 federation을 발전시킬 수 있는 건강한 거버넌스를 갖춘 활발한 프로젝트를 원한다고 기술하고 있습니다. 그는 GitHub를 사용할 수 없었기 때문에, 주로 자신과 소수의 인원을 위해 ForgeFriends에서 Gitea fork를 유지 관리해 왔습니다. 그는 다음과 같은 문장으로 글을 마쳤습니다.

> "제 목표는 언제나 개발을 upstream으로 옮기는 것이었으며, Gitea fork를 통해서도 그것이 가능합니다."

몇 줄 아래로 내려가면, [인력 계획](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667165920095)에는 loic이 일주일에 2.5일 동안 ForgeFriends에서 새로운 fork로 업무를 전환한다는 내용이 명시되어 있습니다. 더 내려가 보면, 초안에는 federation 기능의 병합을 12월 3일로 일정에 잡아두었더군요. 그것이 계획이었습니다. 그런데 도대체 언제쯤이면 사람들이 실제로 그 기능들을 사용할 수 있게 될까요?

### 포크 이후에 작업과 자금은 어디로 흘러갔을까요?

코드부터 살펴보겠습니다. 10월까지만 해도 ForgeFriends는 Gitea와의 주간 싱크 내용을 여전히 보고하고 있었습니다. 하지만 [11월 16일](https://web.archive.org/web/20221203020723/https://forgefriends.org/blog/2022/11/16/2022-11-report/) 무렵, 팀은 Forgejo로의 전환을 논의하기 시작했습니다. 보고서에서는 두 가지 이유를 들었습니다. 기여자들이 GitHub, Crowdin, Discord와 같은 서비스로부터 받는 마찰을 줄일 수 있다는 점, 그리고 Forgejo가 ForgeFriends가 원하던 연합(federation)에 우선순위를 두었다는 점입니다.

[다음 6월 회고록](https://web.archive.org/web/20230703230014/https://forgefriends.org/blog/2023/06/21/2023-06-state-forge-federation/)은 해당 이동이 2022년 12월에 이루어졌다고 기록하고 있습니다.

2023년 6월 7일, 누군가 프랑스의 CHATONS 포럼이 어떻게 진행되고 있는지 물었습니다. [Dachary는 아직 사람들이 사용할 만한 것이 없다](https://forum.chatons.org/t/federation-de-forges/1869/40)고 답했습니다. 그는 Forgejo를 궤도에 올리는 데 약 9개월의 노력이 분산되었다고 추정했습니다. 그의 관점에서 그 우회는 가치 있는 일이었습니다. 만약 Gitea에 계속 머물렀다면, 연방화(federation)보다 다른 수많은 기능이 우선순위를 차지했을 것이라고 그는 계산했습니다. 이제는 연방화를 우선순위로 두는 프로젝트가 생겼고, 그는 이것이 수년의 시간을 아껴줄 것이라고 생각했습니다.

ForgeFriends의 흔적을 찾으려면 Forgejo의 코드를 일일이 뒤져봐야 할 줄 알았습니다. 그러다 [Forgejo의 2024년 5월 보고서](https://forgejo.org/2024-05-monthly-update/)를 읽게 되었죠. 그때쯤 Forgejo는 ForgeFriends 웹사이트까지 호스팅하고 있었습니다. ForgeFriends와 F3를 위한 별도의 조직을 구성하고, 두 머신 모두에 자동화된 작업을 실행할 수 있도록 권한을 부여한 상태였습니다. 그리고 6월 14일, Forgejo는 [첫 번째 F3 드라이버를 머지했습니다](https://codeberg.org/forgejo/forgejo/commit/ab95cc6726e1e4657a34a9d1c9d2855aecaddc92).

이번에는 크레딧을 확인해 보았습니다. 지난 1월, [Dachary는](https://codeberg.org/forgejo/governance/commit/ffd6025f16db547a3e3abc3dae23f42557a59a78) F3에 집중하며 Forgejo 드라이버 구현을 도울 계획이라고 글을 썼습니다. 하지만 [6월에 드라이버가 머지되었을](https://codeberg.org/forgejo/forgejo/pulls/3590) 때, [Git author field](https://codeberg.org/forgejo/forgejo/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26)에는 Earl Warren이라고 적혀 있었습니다.

Dachary의 이름은 어디에 있었을까요? [이슈를 처리하는 파일](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver/issue.go)의 두 번째 줄에 있었습니다. [드라이버 디렉토리](https://codeberg.org/forgejo/forgejo/src/commit/e99d3f7055e7a2495c4f6916e6ae0aff4598bd26/services/f3/driver)에 있는 43개의 Go 파일 모두에 두 사람 모두의 저작권 고지가 포함되어 있었습니다. 그 줄들만으로는 각자가 얼마나 많은 코드를 작성했는지 알 수 없었습니다. 다만 Git author 필드만 확인했을 때 이름을 놓치기가 얼마나 쉬운지는 잘 보여주더군요.

<details>
<summary>ForgeFriends와 Forgejo 사이에서 코드는 어떻게 오갔을까?</summary>

ForgeFriends 저장소에는 무슨 일이 일어난 걸까요? 2025년 1월 기준으로 [ForgeFriends는 원격 F3 아카이브를 로컬로 미러링할 수 있는 API를 보유하고 있었습니다](https://code.forgejo.org/forgefriends/forgefriends/commit/81df71e9e95667691d5ca826e303552cffa80bf4). 3월 18일, [Forgejo는 gof3를 3.10.6 버전으로 업그레이드했습니다](https://codeberg.org/forgejo/forgejo/commit/316682f17b9b1eec83815c26092b82a18407dcea). [PR #7258](https://codeberg.org/forgejo/forgejo/pulls/7258)에서 Earl Warren은 ForgeFriends에서 해당 변경 사항을 가져왔지만 미러링 API는 제외했다고 밝혔습니다. 그는 이를 가져오는 것이 너무 위험하다고 판단했습니다.

Warren이 링크한 원본 커밋은 더 이상 해당 주소에서 확인할 수 없습니다. 하지만 살아남은 ForgeFriends 브랜치의 이벤트 순서를 보십시오. 거기에는 Forgejo가 막 머지했던 바로 그 커밋이 포함되어 있고, 몇 개의 커밋 뒤에는 [ForgeFriends 측의 미러링 API](https://code.forgejo.org/forgefriends/forgefriends/commit/e2ca813d8be8394992c3ee5838971549aded33ac)가, 그 다음에는 [3.10.6에서 3.10.7로의 업그레이드](https://code.forgejo.org/forgefriends/forgefriends/commit/769be0cdc80534f2dc271b9e358a086ce9cdefdd)가 이어집니다. 두 프로젝트는 업그레이드를 공유하면서도, 해당 기능을 배포하는 방식에 대해서는 서로 다른 결정을 내렸습니다.

6월에 Warren은 [명령줄 도구를 업그레이드](https://codeberg.org/forgejo/forgejo/commit/55d89102556ae4d5fb33d5e1940dc33c63cd1627)했으며, 다시 한번 ForgeFriends를 출처로 명시했습니다.

</details>

2026년 1월, limiting-factor라는 이름의 개발자가 [ForgeFriends에서 원본 forge로 변경 사항을 미러링하는 작업](https://code.forgejo.org/forgefriends/forgefriends/commit/fd8349d0bc7d9cdbb2f80d4a8c768f6436ac8c5f)을 진행 중이었습니다. 8월 18일, 동일한 이름이 [Forgejo에서 gof3 및 관련 코드를 제거하는 커밋](https://codeberg.org/forgejo/forgejo/commit/20bdc538991d18d4a317c1c9c9de6fa1e6a3918b)에 등장했습니다. 설명은 간단했습니다. 코드가 프로덕션에 투입될 준비가 되지 않았다는 것이었죠. 배포할 이유가 생길 때까지 별도의 pull request에서 작업을 계속하면 되는 문제였습니다.

그 덕분에 Dachary가 Gitea를 평가했던 내용이 다시 떠올랐습니다. 연합(federation)을 우선순위에 두었던 Forgejo조차도 이러한 작업 중 일부를 릴리스하지 않고 붙잡아 두었습니다. **Gitea에서 지연된 변경 사항 중 코드가 더 필요해서 멈춘 것은 무엇이며, 누가 작성했기 때문에 멈춘 것은 무엇일까요?**

#### 또 다른 €50,000

[해당 공개 서한의 12월 2일 업데이트 페이지](https://gitea-open-letter.coding.social/updates/)에서 저는 또다시 50,000유로를 마주했습니다. 후원자는 동일한 NLnet이었고, 목표 또한 동일한 federation이었습니다. 이번에는 작업 과정을 팔로우할 수 있도록 독자들을 Forgejo의 feature branches로 안내하더군요.

잠깐만요. 보조금은 10월 1일에 만료되지 않았었나요? 어떻게 12월에 막 시작할 수 있었던 거죠?

Dachary의 지원금 보고서를 다시 살펴보았습니다. 단서는 후속 댓글에 있었습니다. 첫 번째 지원금이 만료되기 전, 팀은 두 번째 지원금을 신청했습니다. 그의 답글에 있는 링크를 따라가 보니 새로운 프로젝트 번호인 **2022-08-067**을 확인할 수 있었습니다.

[7월 28일 신청 논의](https://web.archive.org/web/20221022152658/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823)는 여전히 Gitea에 federation 기능을 추가하는 것에 관한 것이었습니다. Dachary는 Gusted, Dodecahedron, 6543 그리고 자신을 명단에 올렸습니다. Gusted은 이미 선거 스레드와 공개 서한에서 만난 적이 있습니다. [10월 24일 공지](https://web.archive.org/web/20230127105921/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823/30)에 따르면 프로젝트는 심사를 통과했습니다. 금액은 여전히 논의 대상이었습니다. 다음 날 Gitea는 법인 설립을 발표했고, Dachary는 포럼에 [신청 성공 소식](https://forum.gitea.com/t/nlnet-grant-for-federation-conclusion-october-2021-october-2022/5981/2)을 공유했습니다. 이틀 뒤, 공개 서한의 서명 받기가 시작되었습니다.

날짜를 보십시오. 11월 16일, ForgeFriends는 Forgejo로의 이전을 공개적으로 논의하고 있었습니다. 11월 30일, Dachary가 여전히 Gitea라는 이름을 유지하고 있던 그룹을 위해 [양해각서](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/2022-08-067-MoU-Federated-software-forges.odt)에 서명했습니다. [12월 1일, 그는 NLnet으로부터 서명이 완료된 문서를 전달받았다고 보고했습니다](https://web.archive.org/web/20230201031102/https://forum.forgefriends.org/t/nlnet-grant-application-for-federation-in-gitea-deadline-august-1st-2022/823?page=3). 바로 다음 날, 해당 서한의 웹사이트는 그 작업물을 Forgejo와 연결 지었습니다.

Gitea의 명의로 된 애플리케이션이 Forgejo와 어떻게 연결되어 있는지 확인하기 위해 프로젝트 번호를 찾아보았습니다. [Forgejo가 회람문을 공개했을](https://codeberg.org/forgejo/sustainability/pulls/50) 당시, 해당 문서에는 기존의 애플리케이션 논의와 NLnet 프로젝트 페이지가 모두 링크되어 있었습니다. 회람문은 Gitea 내에서의 연합(federation)을 촉구했습니다. 결과물로는 Gitea와 그 의존성 및 제3자 도구들에 대한 병합된 변경 사항, 또는 새로운 Go 패키지 등이 포함될 수 있었습니다. 해당 그룹의 서명인으로서, Dachary는 NLnet에 변경 사항을 통지할 책임이 있었습니다.

NLnet의 웹사이트도 바뀌었습니다. [2023년 9월](https://web.archive.org/web/20230930134412/https://nlnet.nl/project/Federated-Gitea/)에는 여전히 Gitea라고 명시되어 있었지만, [2024년 2월](https://web.archive.org/web/20240229150700/https://nlnet.nl/project/Federated-Forgejo/)이 되자 Forgejo로 바뀌어 있었습니다. [기존 프로젝트 주소](https://nlnet.nl/project/Federated-Gitea/)는 이제 [Forgejo 페이지](https://nlnet.nl/project/Federated-Forgejo/)로 리다이렉트됩니다. 양측이 무엇을 언제 합의했는지 상세히 기술한 별도의 서면 수정안은 찾을 수 없었습니다. 단순히 이름이 바뀌었다는 사실만으로는 자금 오용을 주장할 근거가 되지 않습니다.

#### 나머지 €47,500은 어떻게 된 걸까?

[NLnet은 자금을 확보](https://nlnet.nl/entrust/faq/)하며, 합의된 마일스톤이 달성되면 요청에 따라 지급합니다. [Forgejo의 최종 보고서](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md)에 따르면, 중재 도구 작업의 일부에 대해 €2,500가 지급되었습니다. **나머지 €47,500, 즉 95%는 청구되지 않은 채 남았습니다.** 애초에 그 돈은 Forgejo로 흘러 들어가지도 않았습니다. [최종 보고서의 설명](https://codeberg.org/forgejo/sustainability/pulls/68)에서는 NLnet이 해당 자금을 다른 프로젝트에 자유롭게 사용할 수 있다고 명시합니다. 그 돈이 그 이후 어디로 갔는지에 대한 세부 내역은 아직 찾지 못했습니다.

누가 그 €2,500를 받았을까요? 요약본에는 이름이 명시되어 있지 않지만, [사용자가 다른 계정을 차단할 수 있게 만든 PR](https://codeberg.org/forgejo/forgejo/pulls/540)로 연결됩니다. 그 링크를 따라가다 보니 여덟 번째 서명자인 Gusted에게로 돌아오게 되더군요. 2024년 1월, [Gusted은](https://codeberg.org/forgejo/sustainability/pulls/34) 대부분의 작업이 자발적으로 이루어졌으며 NLnet이 중재(moderation) 기능을 위해 비용을 지불했다고 썼습니다. [동일한 변경 사항](https://codeberg.org/forgejo/sustainability/commit/0bda673b29a94cec7b40d436d17470b8097f07e1)에 그 금액이 명시되어 있었습니다. €2,500 말이죠.

€47,500를 그냥 날려버린 것이 Forgejo가 쓸 곳을 모를 정도로 돈이 많았다는 뜻일까요?

그렇게 생각하지 않습니다. 신청되지 않은 보조금만으로는 프로젝트가 내년 급여를 지급할 능력이 있는지에 대해 거의 알 수 없습니다. **그렇다면 왜 1차 라운드에서 사용되지 않은 €50,000가 Gitea 유지 관리자들에게 여유 자금이 있다는 증거로 간주되었을까요?**

<details>
<summary>왜 또 다른 50,000유로 규모의 신청서가 있는 걸까요?</summary>

[별도의 지원금 신청 논의](https://codeberg.org/forgejo/sustainability/issues/1)에서는 이미 심사를 통과한 연합(federation) 지원금과 Forgejo 개발을 지원하기 위한 새로운 제안을 구분하고 있습니다. 마감일은 12월 1일이었습니다. 수정된 신청서는 [11월 25일에](https://codeberg.org/forgejo/sustainability/issues/1#issuecomment-694807) 2022-12-035로 재제출되었습니다. [해당 프로젝트는 자체 페이지를 보유하고 있습니다](https://nlnet.nl/project/Forgejo/). Dachary가 자신의 고용주를 위해 설명한 자금, 두 차례의 연합 지원금, 그리고 이번 신청 건을 그의 개인 소득으로 합산할 수는 없습니다.

</details>

### €50,000에 관한 블로그 포스트도 계획에 있었죠.

[10월 30일 저녁의 초안 액션 플랜](https://pad.gusted.xyz/-NimVEaHT4eBcS9ijr1odw/revision/1667160820093)을 다시 살펴보았습니다. 이미 읽었던 블로그 포스트의 개요가 있었습니다.

일정표의 첫 번째 항목인 10월 31일은 Gitea의 과거, 현재, 그리고 미래의 지속 가능성에 관한 글을 게시하는 것이었습니다. 논점 중 하나는 급여를 위해 모금된 50,000€ 이상의 금액이 정작 일할 사람이 없어서 낭비되었다는 점이었습니다. 개요에는 결론까지 이미 나와 있었습니다. Gitea는 풀타임 직원을 고용할 재정적 여유가 있었습니다. 부족했던 것은 그 자리를 맡으려는 사람들이었습니다.

다음 날, Dachary는 [The Gitea Ltd sustainability smokescreen](https://web.archive.org/web/20221102020152/https://blog.dachary.org/2022/10/31/the-gitea-ltd-sustainability-smokescreen/)을 게시했습니다. [그날의 업데이트](https://codeberg.org/forgejo/gitea-open-letter/src/commit/ca4106ba118a7e12cbd59154011b2649bed302b5/status.md)에도 해당 포스트 링크가 포함되어 있었습니다. 이 글의 서두에서 언급했던 미사용 금액 50,000€를 기억하시나요? 해당 포스트가 올라오기 전날, 포크를 위한 운영진의 초안 액션 플랜에는 이미 이 금액이 Gitea가 충분한 자금을 보유하고 있다는 증거로 명시되어 있었습니다.

Loïc Dachary는 [서신의 초안](https://codeberg.org/forgejo/gitea-open-letter/commit/0f466c45948633756cbbaabff60fbdd73a5ac9ab)과 포크 외에는 대안이 없음을 선언한 [최종 성명](https://codeberg.org/forgejo/gitea-open-letter/commit/e89df7ac66daf96e08bc4670133c5354cf3be74c)을 작성했습니다. 12월 2일, 그는 €50,000 지원금 관련 작업 진행 상황을 확인할 수 있도록 [Forgejo의 feature branches](https://codeberg.org/forgejo/gitea-open-letter/commit/e8ffa3b7b4c03af39d10bf2da802779df0900fcf)를 독자들에게 안내했습니다. 12월 15일, 그는 [Forgejo 출시 공지문을 서명문보다 상단에 배치했습니다](https://codeberg.org/forgejo/gitea-open-letter/commit/84787735ef2d2818792486d2d771314f9ec5309f).

[NLnet의 규칙](https://nlnet.nl/entrust/faq/)은 기업의 참여를 허용했습니다. Gitea가 회사를 설립했다는 이유로 NLnet이 자금 지원을 철회할 계획이라는 징후는 어디에서도 찾을 수 없었습니다. Dachary가 이번 fork를 통해 무엇을 이루고자 했는지에 대해서는, 그는 이미 그것을 글로 써두었습니다.

그 점은 다시 그 공개 서한의 문제로 저를 되돌려 놓습니다. **주최 측이 Gitea 커뮤니티의 이름으로 요구 사항을 전달했을 때, 그들은 과연 누구의 이익을 대변하고 있었던 걸까요?**

## 제4부 — Forgejo 출범 이후

### 코드를 기여하려면 저작권을 양도해야 했을까?

2023년 10월, 소스 파일 상단에 달린 코멘트 하나와 함께 두 프로젝트 사이의 또 다른 불화가 시작되었습니다.

Forgejo 팀이 Gitea에 보안 패치를 보냈습니다. 패치에 포함된 3개의 파일에는 두 개의 저작권 고지가 포함되어 있었는데, 하나는 Gitea 저작자를, 다른 하나는 Forgejo 저작자를 명시하고 있었습니다. Gitea 메인테이너인 techknowlogick은 두 번째 줄을 삭제해 달라고 요청했습니다.

그 후 그는 이유를 설명했습니다. [PR #27455](https://github.com/go-gitea/gitea/pull/27455#discussion_r1347424833)에서 그는 자신이 “copyright assignment” (“저작권 양도”)를 요청하고 있다고 말했습니다. 만약 제가 그 패치를 보냈다면, 기여자(contributor)와 똑같은 의문을 가졌을 것입니다. 버그를 수정하는 것이 언제부터 내 코드의 저작권을 넘겨주는 것을 의미하게 된 걸까요? 그런 규칙이 어디에 명시되어 있었나요?

[10월 5일, techknowlogick은 Codeberg에서 답변을 남겼습니다](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428). 그는 자신이 용어를 잘못 사용했을 수도 있다고 말했습니다. 그는 왜 Gitea가 새 파일에 표준 공지(standard notice)를 사용하는지 설명하려 했던 것이었습니다. 만약 파일을 수정한 모든 사람이 한 줄씩 추가한다면, 어떤 파일은 시작부터 1,000줄이 넘는 주석으로 채워질 수도 있다고 그는 말했습니다.

10월 9일, [기여자는](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1270102) 원작자인 Gusted가 Forgejo 고지 사항을 삭제하는 것에 동의했다고 확인했습니다. 기여자는 이에 항의하며 해당 작업을 수행했습니다. [커밋은](https://github.com/go-gitea/gitea/pull/27455/commits/73573258a5181779b55db99bc60918e3821df729) 3개의 파일 모두에서 동일한 변경 사항을 적용했습니다. 마이너스 기호로 표시된 줄만 삭제되었습니다.

```diff
 // Copyright 2023 The Gitea Authors. All rights reserved.
-// Copyright 2023 The Forgejo Authors. All rights reserved.
 // SPDX-License-Identifier: MIT
```

그것은 파일에 누구의 이름이 남았는지를 알려줄 뿐입니다. 저자가 자신의 권리를 포기했는지 확인하려면, 저자가 코드를 기여할 때 무엇에 동의했는지 알아야 합니다.

[당시 Gitea의 가이드](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/CONTRIBUTING.md#copyright)는 새 파일에 Gitea 저작권 고지를 포함할 것을 요구했습니다. [Developer Certificate of Origin](https://github.com/go-gitea/gitea/blob/fe68bbeea00fae788f66d379a6cce01d61e11906/DCO)은 기여자에게 해당 라이선스에 따라 코드를 제출할 권한이 있음을 확인하도록 요청했습니다. 두 문서 모두 소유권을 Gitea로 이전할 것을 요구하지는 않았습니다.

메인테이너가 자신의 불행한 단어 선택이 무엇을 의미했는지 설명한 지 불과 18일 만에, Forgejo는 [월간 보고서](https://forgejo.org/2023-10-monthly-update/#gitea-copyright-assignment)를 통해 이제 Gitea에 코드를 기여하려면 저작권 양도가 필요하다고 엄숙히 발표했습니다.

해당 보고서는 기여자가 왜 Forgejo의 저작권 고지를 삭제했는지에 대해 상세히 다루었습니다. 하지만 메인테이너가 밝힌 해명에 대해서는 단 한 마디도 언급하지 않았습니다.

더 흥미로운 대목이 있습니다. Forgejo가 “require a copyright assignment”(저작권 양도가 필요하다)라는 문구에 걸어 둔 링크를 클릭하면, 바로 그 토론에서 [메인테이너 본인의 해명](https://codeberg.org/forgejo/discussions/issues/67#issuecomment-1263428)을 읽을 수 있습니다.

**메인테이너의 발언은 기여자들에게 Gitea가 정책을 변경한 것은 아닌지 의구심을 품을 충분한 근거를 제공했다. Forgejo의 보고서는 그 질문이 이미 결론 난 사안인 것처럼 다루었다.** [비교 페이지](https://forgejo.org/compare-to-gitea/)에서도 해당 주장이 반복된다. 만약 이것이 Gitea의 정책이라면, [기여 약관](https://github.com/go-gitea/gitea/blob/dd4b163422088fbb11f1c810889347f0194e67be/CONTRIBUTING.md#developer-certificate-of-origin-dco)의 어느 조항이 저작권을 양도하도록 요구하고 있는가?

### ‘우선’이 어쩌다 ‘고객 전용’이 됐을까?

Forgejo의 [프로젝트 비교 페이지](https://forgejo.org/compare-to-gitea/)에서 또 한 문장이 눈에 띄었습니다.

> Advance notice of security releases is for **customers only**.

보안 업데이트 출시를 사전에 통보받을 수 있는 건 고객뿐이라는 얘기입니다.

다행히 이번에도 출처가 있었습니다. [2023년 11월 24일에 보관된 Gitea 요금 안내 페이지](https://web.archive.org/web/20231124064958/https://about.gitea.com/pricing/)를 열어 해당 서비스 항목을 찾았습니다.

> Priority security bug fix notifications

보안 버그 수정 사항을 우선적으로 알려 준다는 뜻입니다.

**‘Priority’는 ‘우선’, ‘customers only’는 ‘고객 전용’입니다.**

둘의 차이는 굳이 설명할 필요가 없겠죠.

누구나 GitHub에서 [Gitea 보안 공지](https://github.com/go-gitea/gitea/security/advisories)를 읽고 [새 버전 출시 알림을 구독](https://github.blog/changelog/2020-11-19-custom-notification-controls/)할 수 있습니다. 요금 페이지가 보관된 지 사흘 뒤, Gitea는 [1.21.1과 1.20.6을 출시](https://blog.gitea.com/release-of-1.21.1-and-1.20.6/)하면서 보안 수정 내역을 공개했습니다.

Forgejo 팀에 감사 인사까지 전했습니다.

물론 출시 당일에 알림을 받는 것과 미리 예고를 받는 건 별개입니다. 유료 고객은 얼마나 먼저 통보를 받았을까요? 다른 사람들은 사전에 알 방법이 정말 전혀 없었을까요? Forgejo가 인용한 요금 페이지에서는 어느 쪽도 답을 찾을 수 없었습니다.

### 제안이 바뀌어도 예전에 누른 ‘좋아요’는 유효할까?

이름들 위로 텍스트가 계속 추가되면서도 이름들은 그대로 자리를 지키고 있던 그 공개 서한을 기억하시나요? Forgejo가 하드 포크를 할지 말지 결정해야 했던 시점에, 이미 동의했던 사람들에게 다시 돌아가야 하는 것 아니냐는 의문이 실제로 제기되었습니다. 그 [제안서를 작성한](https://codeberg.org/forgejo/governance/issues/58) 사람은 바로 Earl Warren이었습니다.

2024년 1월 14일, Warren은 제안에 동의한다면 thumbs-up를, 우려 사항이 있다면 댓글을 남겨달라고 요청했습니다. [Shields.io 기여자](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1523731)는 동일한 코드로 Gitea와 Forgejo 양쪽 모두에서 배지용 데이터를 가져올 수 있다고 설명했습니다. 그렇다면 결국 두 개의 통합 기능을 유지보수해야 하게 될까요? 1월 21일, Warren은 [API 호환성을 유지하도록 노력하겠다는 약속을 추가](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527970)한 뒤 해당 문제를 제기한 사람에게 확인을 거쳤습니다. [그것으로 그들의 우려는 해소되었습니다](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1528927).

이미 찬성표를 던졌던 사람들은 어떻게 되는 걸까요? [Warren은 다른 2명의 개발자에게](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1527972) 현재로서는 그들 3명만이 그 약속을 이행하면 된다고 말했습니다. 나머지 모두는 혜택을 입게 될 테니, 이전 지지자들에게 제안서를 다시 읽어달라고 요청할 필요는 없다고 본 것이죠. 그는 두 개발자에게 의견이 다르다면 말해달라고 권했습니다.

Forgejo의 [의사결정 가이드](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L56-L92)는 수정된 제안을 모두가 수용할 수 있는지 묻는 방식을 제안합니다. 이 가이드는 해당 절차가 선택 사항임을 [미리 명시하고](https://codeberg.org/forgejo/governance/src/commit/925e69dda68e32734ddf60033d35b7e137862958/DECISION-MAKING.md#L6-L12) 있습니다. 다행히 Warren이 제안서 하단에 추가 사항들을 기록해 두었더군요. 이 날짜들을 [반응의 타임스탬프](https://codeberg.org/api/v1/repos/forgejo/governance/issues/58/reactions?page=1&limit=50)와 대조해 볼 수 있습니다.

제가 확인할 수 있었던 41개의 thumbs-up 중 10개는 1월 21일의 약속보다 앞선 시점의 것이었습니다. Warren이 [1월 26일에 Gitea commit을 추적할 계획을 추가했을](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1536558) 때쯤에는, 앞선 10개를 포함해 그 숫자가 14개까지 올라가 있었습니다. 초기 지지자들은 모든 변경 사항을 읽고 동의했을지도 모릅니다. **하지만 최종 버전을 읽고 "예"라고 답한 사람은 과연 몇 명이나 될까요? thumbs-up 개수를 세는 것만으로는 알 수 없습니다.**

제안서를 처음부터 다시 정독한다 하더라도 놓칠 수 있는 또 다른 변경 사항이 있었습니다.

[1월 18일 스냅샷](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58)은 관행과 구현을 구분했습니다. 개발자들은 1월 14일부터 새로운 워크플로우를 시도해 볼 수 있었습니다. 합의 사항은 빨라야 2월 14일에 문서화될 예정이었습니다. 모든 기능 브랜치의 최종 머지는 다음 메이저 릴리스 또는 3월 1일 중 더 빠른 날짜까지 기다리기로 했습니다. [2월 9일 스냅샷](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58)에서도 여전히 동일한 일정이 제시되었습니다.

그 페이지를 똑같이 아래로 스크롤해 보세요. [2월 6일 댓글](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1552115)에서 Warren은 개발 채팅방에 물어봤을 때 아무런 반대 의견이 없었다고 말했습니다. 그는 합의가 최종적으로 완료되었다고 간주했습니다. 구현은 즉시 시작될 수 있으며, 시점은 실무자들에게 맡겨졌습니다. 4일 후, [PR #2319가 모든 기능 브랜치를 머지했습니다](https://codeberg.org/forgejo/forgejo/pulls/2319). 3월 1일은 여전히 몇 주나 남아있던 때였습니다. 다음 메이저 릴리스는 [4월 23일에 배포되었습니다](https://forgejo.org/2024-04-release-v7-0/).

**2월 9일에 제안서를 읽고 다음 주까지는 의견을 낼 시간이 있다고 생각했다고 상상해 보십시오. 코드는 바로 다음 날 아침에 머지되었습니다.**

### Gitea가 Forgejo로부터 오직 아주 사소한 수정 사항들만 받아들였을까요?

[하드 포크 제안서의 “Timing” 섹션](https://web.archive.org/web/20240118124624/https://codeberg.org/forgejo/governance/issues/58)에서, Warren은 잃을 협력이 거의 없다고 주장했습니다. 그는 Forgejo로부터 Gitea에 반영된 것은 아주 사소한 버그 수정뿐이었다고 적었습니다. 기능들은 중단되거나, 새로 작성되거나, 혹은 거부되었습니다.

그가 제시한 근거 링크는 [Gitea에 올린 본인의 pull request들](https://github.com/go-gitea/gitea/pulls?q=is%3Apr+author%3Aearl-warren)로 연결되었습니다. 링크를 따라가 보니 그가 직접 작성한 기능 하나를 발견할 수 있었습니다.

2023년 9월 10일, Warren은 [Forgejo #1403](https://codeberg.org/forgejo/forgejo/issues/1403)을 오픈했습니다. 그의 예시에서는 자동화된 작업(automated jobs)을 대신해 포스팅하는 시스템 계정 하나를 검색했을 때 83명의 사용자가 반환되는 상황을 보여주었습니다. 그는 외부 애플리케이션이 해당 계정을 직접 조회할 수 있기를 원했습니다. [이슈 타임라인](https://codeberg.org/api/v1/repos/forgejo/forgejo/issues/1403/timeline?limit=50)을 보면 Warren이 같은 날 `enhancement/feature` 라벨을 적용한 것을 확인할 수 있습니다. 4일 후, Forgejo는 [#1405](https://codeberg.org/forgejo/forgejo/pulls/1405)를 통해 해당 이슈를 종료했습니다.

11월 13일, Gitea는 [Warren의 PR #28013](https://github.com/go-gitea/gitea/pull/28013)을 머지했습니다. 그는 Forgejo에서 cherry-pick해 온 커밋 ID를 포함해 두었더군요. 저는 [Forgejo](https://codeberg.org/forgejo/forgejo/commit/dd4d17c159eaf8b642aa9e6105b0532e25972bb7.diff)와 [Gitea](https://github.com/go-gitea/gitea/commit/340055ab6c579fccc9a370527ee2768bfb1466ba.diff)에서 패치를 각각 다운로드하여 비교해 보았습니다. 두 사이트는 diff 헤더에서 Git object ID를 서로 다른 길이로 축약하고 있었습니다. 테스트를 포함하여 두 파일의 변경 사항은 동일했습니다. 12월 12일, [Gitea의 1.21.2 release notes](https://github.com/go-gitea/gitea/releases/tag/v1.21.2)에서는 이를 “Enhancements” 항목에 기재했습니다.

그것을 버그 수정이라고 불러도 무방할 것입니다. 하지만 두 프로젝트 모두 이를 기능 개선(enhancement)으로 분류했고, Gitea는 패치를 수정 없이 그대로 받아들여 배포했습니다. 2월 3일, Warren은 두 프로젝트 간의 협력에 관한 논의에서 [사소한 수정 사항에 대한 주장](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547631)을 다시 한번 반복했습니다.

여기서는 누가 코드를 찾아 나섰는지가 중요합니다. Warren은 Gitea에 직접 패치를 가져왔습니다. 이 사례는 Gitea 메인테이너들이 Forgejo에서 패치를 찾아 나섰는지 여부에 대해서는 아무것도 말해주지 않습니다. 하지만 해당 제안은 업스트림으로 보내진 기능들에 대해 3가지 가능한 결과를 제시하기도 했습니다. **그의 기여는 이 중 어디에 해당할까요? 지연, 재작성, 아니면 거절일까요?**

### 공동 수정 사항이 어떻게 2개의 pull request로 나뉘게 된 걸까요?

Forgejo와의 관계 때문에 실제로 Gitea 메인테이너와 협업하며 문제를 겪은 사람이 있기는 한가요? 같은 논의에서 [algernon은 자신에게 일어난 일을 설명했습니다](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547744). 그는 데이터베이스 문제를 조사하는 데 상당한 시간을 쏟았지만, 자신이 Codeberg와 계약 관계에 있다는 이유로 자신의 작업물이 출처 표기 없이 재작성되는 것을 지켜봐야 했다고 말했습니다.

Git을 사용하면 이름의 대소문자만 다른 두 개의 브랜치를 가질 수 있습니다. 어떤 데이터베이스들은 이 이름들을 동일한 것으로 취급하기도 하죠. 2023년 12월 29일, Gitea 메인테이너인 wxiaoguang은 [algernon과 함께 수정 작업을 진행해도 될지 물었습니다](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872050271). [algernon은 이에 동의했습니다](https://github.com/go-gitea/gitea/pull/28633#issuecomment-1872051976). 몇 시간 후, [그는 PR #28651을 통해 wxiaoguang에게](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872199509) 초대장이 곧 발송될 것이며, 본인이 적절하다고 판단하는 대로 코드를 수정해도 좋다고 말했습니다.

그날 후반, 대화는 다른 사이트에서 새로운 국면을 맞이했습니다. [아카이브된 Forgejo 스레드](https://web.archive.org/web/20240104230310/https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1409048)를 보면, algernon의 답글은 자신의 댓글이 계속 삭제되고 있다고 불평하는 누군가의 말을 인용하고 있습니다. 만약 이번 댓글마저 사라진다면, 그것을 협력 거부로 간주하겠다는 내용이었습니다. algernon은 Gitea를 위한 수정 사항을 제대로 구현할 수 있도록 GitHub에서 자신과 함께 작업하자고 제안했습니다. Forgejo 쪽은 자신이 책임지겠다고 말이죠.

다음 날, [wxiaoguang은 GitHub에](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872454756) 자신의 댓글이 또다시 삭제되었다며 해당 패치에는 손을 대지 않겠다고 [글을 남겼습니다](https://github.com/go-gitea/gitea/pull/28651#issuecomment-1872531431). 그는 이후 Forgejo와 거리를 두고 싶다는 의사를 상세히 밝히며, 본인은 개인의 의견을 말하는 것일 뿐 Gitea 커뮤니티를 대변할 수는 없다고 강조했습니다. 남아 있는 인용문만으로는 누가 어떤 댓글을 삭제했는지 알 수 없습니다. 다만 그의 계정을 통해 알 수 있는 사실은, 기술적 견해 차이만으로는 두 프로젝트가 왜 각자의 길을 걷게 되었는지 설명되지 않는다는 점입니다.

1월 10일, algernon은 [#28651](https://github.com/go-gitea/gitea/pull/28651)을 직접 closed했습니다. 불과 4시간 남짓 지나, Lunny는 [wxiaoguang의 #28662](https://github.com/go-gitea/gitea/pull/28662)를 merge했습니다. 해당 merge commit에는 algernon이 공동 저자(co-author)로 기재되지 않았습니다. 구현 방식 또한 달랐습니다. 예를 들어, algernon은 Microsoft SQL Server를 명시적으로 범위에서 제외했지만, 두 번째 제안은 이를 포함했습니다.

그렇다면 Forgejo는 결국 어떤 버전을 사용하게 되었을까요? 1월 21일, [algernon은 Gitea의 해결책이 문제를 해결한 것으로 보이지만](https://codeberg.org/forgejo/forgejo/pulls/2050#issuecomment-1526079) 테스트 커버리지에 대해서는 여전히 의구심이 남는다는 보고를 남겼습니다. 하드 포크가 발생한 날 기준으로, [Forgejo의 데이터베이스 콜레이션 체크](https://codeberg.org/forgejo/forgejo/src/commit/cf1c57b681a8a53940d35534f75cd1cc0cc3b59f/models/db/collation.go)는 [Gitea가 머지했던 파일](https://github.com/go-gitea/gitea/blob/2df7563f3176aa8c7dcb070f660d53da4bb66e78/models/db/collation.go)과 바이트 단위까지 완전히 일치했습니다.

**두 개발자가 하나의 수정 사항을 함께 작성하기로 합의했습니다. 결과적으로 그들은 두 개의 수정 사항을 작성하게 되었고, 결국 두 프로젝트 모두 동일한 것을 사용하게 되었습니다.**

### 다른 답변은 어디로 갔을까요?

하드 포크 제안과 관련하여 삭제된 댓글에 관한 또 다른 논쟁이 있습니다. 이를 따라가려면 탭 2개를 열어두어야 합니다.

2024년 2월 3일, [CactiChameleon9은 Warren에게](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547575) Gitea가 사소한 수정 사항만 수용한다는 주장이 과장된 것인지 물었습니다. 그가 살펴본 닫힌 pull request 대부분은 합당한 설명을 포함하고 있는 듯 보였습니다. [Warren은 두 가지 사례를 제시하며](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547670) 독자들에게 두 프로젝트 간의 협력에 관한 별도의 논의를 참고하라고 안내했습니다.

CactiChameleon9이 그를 따라 그곳까지 갔습니다. [두 번째 스레드의 답변](https://web.archive.org/web/20240216195846/https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547741)에서 그들은 모든 PR을 확인하지는 않았음을 인정했습니다. 그러고 나서 원래 스레드에 있던 답변으로 다시 링크를 걸며 자신들이 본 내용과 일치한다고 말했습니다. 나중에 수정된 내용을 보면 해당 답변은 운영진에 의해 관리(moderated)되었다고 적혀 있습니다. 그 링크를 따라가 보면, 답변이 있어야 할 자리에 [아카이브된 제안](https://web.archive.org/web/20240209183916/https://codeberg.org/forgejo/governance/issues/58#issuecomment-1547756)의 삭제 공지가 떠 있습니다.

또 다른 참여자인 [KN4CK3R은 문제를 요약했습니다](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548027). 누군가 질문을 던졌습니다. Warren은 A라고 답했고, 다른 누군가는 B라고 답했는데, 그러고 나서 B가 사라졌습니다. [Cyborus는 해당 게시물이 작성자의 메시지 내용과 상관없이 작성자가 차단되었기 때문에 삭제된 것이라고 답했습니다](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548029). 다음 날, [Codeberg는 프로젝트 차단을 무시하고 동일한 메시지를 반복적으로 게시한 것에 대해 추가 삭제가 발생했음을 보고했습니다](https://codeberg.org/forgejo/governance/issues/58#issuecomment-1548549). Forgejo 운영팀도 그 사본을 전달받았습니다.

[두 번째 스레드에서 Warren은](https://codeberg.org/forgejo/discussions/issues/111#issuecomment-1547771) 2023년 말에 차단된 Gitea 메인테이너가 두 곳 모두에 글을 올렸다고 적었습니다. 그에게 있어 그것은 협력이 얼마나 처참하게 무너졌는지를 보여주는 징후 그 자체였습니다. 하지만 질문을 던진 사람으로 다시 돌아가 봅시다. **그들이 동의한 것은 무엇이었을까요?** 두 탭 사이에서 그들의 지지 내용과 삭제 사유를 읽을 수 있습니다. 당신이 읽을 수 없는 단 한 가지는 그들이 지지했던 답변입니다.

### Forgejo가 말한 ‘독립적 개발’(developed independently)이란?

[2024년 2월 하드 포크를 발표](https://forgejo.org/2024-02-forking-forward/)하기 전까지, Forgejo는 [매주 Gitea의 개발 브랜치를 따라갔습니다](https://gitea-open-letter.coding.social/updates/). 달라진 점은 그 방식이었습니다. 이전에는 Forgejo가 최신 Gitea 코드 위에 자신의 변경 사항을 다시 적용하는 식이었죠. 이제는 가져올 개별 변경 사항들을 직접 선택합니다. 어떤 패치를 선택할 것인가와 그 패치를 누가 작성했는가는 서로 다른 문제입니다.

Forgejo가 [2024년 12월 2일 비교 페이지](https://web.archive.org/web/20241202234230/https://forgejo.org/compare-to-gitea/)에서 자신들을 어떻게 설명했는지 소개합니다.

> 2024년 초 기준으로, Forgejo는 Gitea와 독립적으로 개발되는 "하드 포크(hard-fork)"입니다.

같은 페이지를 아래로 내려 패치를 어디에 제출해야 하는지에 대한 질문을 찾아보세요. 답변에는 Forgejo 기여자들이 가져올 커밋이 있는지 Gitea를 정기적으로 확인한다고 되어 있습니다.

얼마나 자주냐고요? [3월 보고서](https://forgejo.org/2024-03-monthly-update/)는 꽤 구체적이었습니다. **매주 말이죠. 두 명이 업무를 분담했고, 팀은 그중 일부를 자동화할 도구까지 만들어 두었습니다.**

두 번째 문장은 나중에 추가된 게 아닐까 생각했습니다. [웹사이트 기록](https://codeberg.org/forgejo/website/commit/45eb214c2d8e9a38dafa9d2818a9dff51839ccea)을 보니 두 문장 모두 함께 작성되었더군요. 작성 날짜는 2월 8일이었습니다. 변경 사항은 [2월 15일에 웹사이트의 main 브랜치에 반영되었습니다](https://codeberg.org/forgejo/website/commit/3939150181c0b7431da261fcea475cf6732af08e). [해당 버전의 페이지](https://codeberg.org/forgejo/website/src/commit/3939150181c0b7431da261fcea475cf6732af08e/src/pages/compare-to-gitea.md#L57-L73) 57행에는 개발이 독립적이라고 명시되어 있었습니다. 73행에는 기여자(contributors)들이 가져올 커밋이 있는지 정기적으로 Gitea를 확인한다고 적혀 있었습니다.

10개월 후, [12월 11일](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509270) 한 독자가 이를 인용하며 이야기의 양면을 모두 자세히 설명해 줄 것을 제안했습니다. Forgejo는 독립적인 프로젝트였으며 Gitea의 변경 사항을 선택적으로 머지했습니다. [그날의 답변](https://codeberg.org/forgejo/discussions/issues/251#issuecomment-2509350)은 독립적인 개발이란 누구의 허락도 구하지 않고 코드를 어떻게 변경할지 스스로 결정할 수 있는 자유를 의미한다고 정의했습니다.

취지가 “기술적 결정은 우리가 직접 내린다”(we make our own technical decisions)는 것이었다면, 웹사이트에는 왜 “Gitea와 독립적으로 개발한다”(developed independently of Gitea)고 썼을까요? Gitea에서 꾸준히 패치를 가져온다는 사실을 알기 위해서는 독자가 풀 리퀘스트를 어디에 제출해야 하느냐는 질문까지 내려가야 했습니다.

이틀 후, Forgejo는 [해당 문장을 삭제했습니다](https://codeberg.org/forgejo/website/commit/bd98f833f2e1f6e591231729696b5496057f12dd). [수정 사항에 대한 설명](https://codeberg.org/forgejo/website/pulls/514)에서는 [해당 논의](https://codeberg.org/forgejo/discussions/issues/251)를 명시적으로 언급하며, 기술 거버넌스와 코드 의존성에 동일한 단어를 사용하는 것이 독자에게 혼란을 줄 수 있다는 점을 설명했습니다. [12월 14일](https://web.archive.org/web/20241214233145/https://forgejo.org/compare-to-gitea/) 무렵, 해당 페이지에는 코드베이스가 분기되기 시작했다고 기록되어 있었습니다.

**Forgejo가 패치 출처를 전혀 공개하지 않았다고 말하는 것은 잘못된 표현일 것입니다. 하지만 두 문장이 처음부터 한 페이지에 나란히 있었다면, 왜 독자들이 직접 이를 연결해 보도록 내버려 두었을까요? Forgejo는 매주 Gitea로부터 어떤 변경 사항을 가져올지 스스로 결정했습니다.**

<details>
<summary>왜 하드 포크(hard fork)의 시점을 2024년 2월로 잡는 걸까요?</summary>

[2주년 회고록](https://forgejo.org/2024-10-monthly-update/)은 하드 포크 시점을 2023년 3월로 기록하고 있고, [3주년 회고록](https://forgejo.org/2025-10-monthly-report/)은 2024년 3월로 기록하고 있습니다. 저는 **2024년 2월**을 사용하는데, 그 이유는 [해당 월의 보고서](https://forgejo.org/2024-02-monthly-update/#implementation-of-the-hard-fork)에서 전환이 완료되었다고 기술했으며, [v7 릴리스 노트](https://forgejo.org/2024-04-release-v7-0/)에서도 그 시점을 2월로 명시하고 있기 때문입니다.

</details>

### 똑같은 여덟 줄인데 왜 작성자가 다를까?

Gitea에서 Forgejo로 넘어가는 과정에서 패치가 어떻게 변했는지 확인하기 위해, 눈으로 직접 검토할 수 있을 만큼 작은 패치 하나를 골라봤습니다.

2024년 3월, wxiaoguang은 Gitea의 webhook 테스트를 작업하던 중 `IfZero`라는 작은 헬퍼 함수를 작성했습니다. 이 함수는 입력된 값이 0일 때 기본값을 반환합니다. 주석을 포함해 단 8줄짜리 코드입니다.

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

[Gitea의 원본 커밋](https://github.com/go-gitea/gitea/commit/43de021ac1ca017212ec75fd88a8a80a9db27c4c)을 보시죠. [Forgejo의 9월 커밋](https://codeberg.org/forgejo/forgejo/commit/1bdf334844f398d0a2adafc4499cef15f95df6d8)을 열어보면 주석의 문장 부호까지 똑같은 8줄의 코드가 그대로 들어있는 것을 확인할 수 있습니다. Gitea 커밋은 테스트 코드도 변경했지만, Forgejo는 해당 함수만 가져갔습니다.

이제 두 Git 기록을 살펴보겠습니다.

| | Gitea | Forgejo |
|---|---|---|
| 저자 | wxiaoguang | Earl Warren |
| 커미터 | GitHub | Earl Warren |

Forgejo의 커밋 메시지에는 wxiaoguang의 원본 커밋 ID인 `43de021…`이 포함되어 있습니다. 이를 통해 소스까지 거슬러 올라갈 수 있죠. 하지만 제가 이 글의 서두에서 했던 것처럼 작성자와 공동 작성자별로 기여도를 집계해 보면, **Earl Warren이 Forgejo 커밋에 대한 공로를 인정받게 됩니다. 정작 8줄 전체를 작성한 사람은 그 집계에서 아무런 점수도 얻지 못하고요.**

해당 기능이 Forgejo에 들어온 것은 이번이 두 번째였습니다. 지난 3월, [첫 번째 포트의 커밋 메시지](https://codeberg.org/forgejo/forgejo/commit/82851f429a590e8a33025ac030413f0b84e8404c)에는 원작자로 wxiaoguang가 명시되어 있었습니다. 하지만 그 변경 사항은 [곧바로 되돌려졌습니다](https://codeberg.org/forgejo/forgejo/commit/a38260aed9df55e3615a1c7388c69696919943fe). 9월에 해당 기능이 다시 돌아왔을 때, 메시지에는 이름 대신 업스트림 커밋 ID가 기재되었습니다. 그 기능은 [이후 다시 삭제되었습니다](https://codeberg.org/forgejo/forgejo/commit/a4642af51a704104c5676be96c0f320fe1086c53).

#### 패치를 포팅하는 것이 작성자를 변경하는 것을 의미하나요?

Git에는 변경 사항을 작성한 사람과 이를 저장소에 커밋한 사람을 구분하는 별도의 필드가 있습니다. 한 사람이 코드를 작성하고 다른 사람이 이를 포팅할 경우, 두 사람의 이름을 모두 남길 수 있는 여지가 생깁니다.

Forgejo는 정확히 그렇게 했습니다. [Gitea로부터의 또 다른 포크](https://codeberg.org/forgejo/forgejo/commit/dec91bd9edfb28303546f5d355dd464829cbe97d)에서 저자는 Eric Hawicz이며 커미터는 Michael Jerger입니다. 심지어 [원본 커밋](https://github.com/go-gitea/gitea/commit/166ec1b4c3971b7e14c4b6456d29b38f93a4e915)에 있던 wxiaoguang의 공동 저자 크레딧까지 그대로 남아 있습니다.

디지털 서명은 어떨까요? [Forgejo의 2024년 12월 월간 보고서](https://forgejo.org/2024-12-monthly-update/)에 따르면, 패치를 포팅하는 사람이 자신의 키로 새로운 커밋에 서명할 수 있습니다. 서명은 특정 커밋을 대상으로 합니다. 서명을 다른 커밋으로 옮긴다고 해서 검증이 될 것이라고 기대할 수는 없습니다. Git은 새로운 커밋에 서명한 사람과 함수를 작성한 사람을 별도로 기록할 수 있습니다. **그것은 서명이 변경된 이유를 설명해 줍니다. 하지만 작성자가 변경된 이유는 여전히 설명되지 않은 채로 남습니다.**

<details>
<summary>두 가지 이식 사례와 엉뚱한 변경을 가리키는 커밋 ID</summary>

다른 두 포트에는 더 많은 판단이 개입되었습니다. [예약된 사용자 이름 변경](https://github.com/go-gitea/gitea/commit/6029d78ab5006e8fb4f42adb5a8c491f19fa7b0a) 사항이 [Forgejo](https://codeberg.org/forgejo/forgejo/commit/7855e4bb56e2379c96e981ab179aec1b9a9ac9fc)로 넘어왔을 때, 포터는 사용자 이름의 마침표(dot)에 대한 프로젝트별 규칙이 다르다는 이유로 테스트 파일 1개에 대한 변경 사항을 누락했습니다. [아바타 변경](https://github.com/go-gitea/gitea/commit/4ffc54f59a7723eb5aef21955129bdd329ee1d4f)의 경우, [Forgejo port](https://codeberg.org/forgejo/forgejo/commit/08175152e05c9eeced214346ec7454b3ee5c4d15)는 리팩터링을 제외하고 다른 PR에서 테스트를 가져왔습니다. 두 경우 모두 upstream commit ID를 유지했습니다. 또한 두 경우 모두 작성자(author) 필드가 wxiaoguang에서 Earl Warren으로 변경되었습니다. 이러한 사례들에서는 포터가 추가 작업을 수행했으므로 패치가 서로 다릅니다.

때로는 해시값조차 틀릴 때가 있습니다. [Forgejo의 서브모듈 수정](https://codeberg.org/forgejo/forgejo/commit/64824290912b6300ede2b2f95ff77d55dde9859b)는 올바른 [Gitea에서 하나로 합친 커밋](https://github.com/go-gitea/gitea/commit/33850a83fe4ebd23a762a7aac81614c42e303bfa)으로 링크를 걸어놓고는, 정작 첫 번째 패치인 [407b6e6](https://github.com/go-gitea/gitea/commit/407b6e6dfc7ee9ebb8a16c7f1a786e4c24d0516e)만 가져왔다고 말합니다. 하지만 그 링크를 따라가면 결합된 커밋의 부모 커밋인 토큰 로그인 관련 변경 사항으로 연결될 뿐입니다. 실제 [패치 5개 묶음](https://github.com/go-gitea/gitea/pull/32571.patch)는 [342dffe](https://github.com/go-gitea/gitea/commit/342dffe3a809350fa3b0eea6bed3ee06340f73b2)부터 시작됩니다. 서브모듈 수정 사항은 바로 거기에 있습니다.

</details>

F3 드라이버에 있던 두 개의 저작권 고지(copyright notice)를 기억하시나요? Git author 필드에서 Dachary의 이름을 놓쳤지만, 파일을 여는 것만으로도 간단히 찾아낼 수 있었습니다.

다시 그 8줄로 돌아가 봅시다. 유용한 함수를 골라내어 옮겨온 사람은 그 공로를 인정받아야 마땅합니다. **누가 작성했는지 알아내기 위해 왜 내가 다른 저장소까지 가서 커밋 ID를 확인해야 하는 걸까요?**

#### 그 500개의 커밋에 대한 공로는 누가 가져갔을까요?

겨우 €2,500만 지급되었던 그 federation 지원금을 기억하시나요? [최종 보고서](https://codeberg.org/forgejo/sustainability/src/commit/def5bd06b2c0dd7cd595e7f2ac909bcbfafd120c/2022-08-01-nlnet/README.md)에는 코드에 반영된 기능 하나가 목록에 올라와 있었습니다. 한 사이트에서 저장소에 star를 누르면 다른 사이트가 그 활동을 감지해 가져오는 기능이었죠. 해당 링크를 따라가니 Michael Jerger가 생성한 [#1680](https://codeberg.org/forgejo/forgejo/pulls/1680) 이슈로 연결되었습니다.

몇 달 전, pull request를 어떻게 나눌지 논의하던 중 Jerger는 [원래의 저자 정보를 어떻게 보존할 것인지 물은 적이 있었다](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-1786866).

2024년 6월 6일, Earl Warren은 [PR을 승인](https://codeberg.org/api/v1/repos/forgejo/forgejo/pulls/1680/reviews?limit=50)하고 이를 development 브랜치에 머지했습니다. 한꺼번에 500개가 넘는 커밋이 반영된 것이죠. 그가 [그날 설명했듯이](https://codeberg.org/forgejo/forgejo/pulls/1680#issuecomment-2004638), 머지 옵션을 잘못 선택하는 바람에 히스토리를 읽기가 매우 어려워진 상태였습니다. 그는 잠시 브랜치 보호(branch protection)를 비활성화한 뒤, 브랜치를 머지 전 상태로 되돌리고, 변경 사항을 하나의 커밋으로 밀어 넣은 다음 다시 보호 설정을 복구했습니다.

Warren 본인이 [4개월 전에 이미 해당 보호 조치들을 발표한 바](https://codeberg.org/forgejo/discussions/issues/119) 있습니다. 그는 또한 롤백에 대해 사람들에게 알리기 위해 [별도의 논의를 시작하기도](https://codeberg.org/forgejo/discussions/issues/173) 했습니다. 저는 승인된 버전과 최종 버전을 비교해 보았습니다. Git 트리 해시가 정확히 일치했습니다. 코드는 변경되지 않았습니다. [논의가 종료될](https://codeberg.org/forgejo/discussions/issues/173#issuecomment-2032020) 때까지 영향을 받았다고 보고한 기여자는 아무도 없었습니다.

Jerger가 물었던 이름들은 어떻게 되었을까요?

[해당 브랜치에 남은 커밋](https://codeberg.org/forgejo/forgejo/commit/dd0cabdaa40b9e4a0e4a606c2fdae11a1b433557)을 보면 Earl Warren이 작성자(author)와 커미터(committer)로 모두 기재되어 있습니다. 메시지를 확장해 보면 원본 히스토리의 527개 엔트리를 여전히 읽을 수 있습니다. 21개의 머지(merge)를 제외한 나머지 506개의 엔트리에는 5명의 이름이 등장합니다. 그중 253개는 Michael Jerger의 것입니다. Warren의 이름은 2개의 머지에 나타납니다.

이 글의 서두에서 사용했던 방식, 즉 저자나 공동 저자당 커밋을 1회씩 계산하는 방식을 적용하면 Warren은 이 변경 사항에 대해 1점의 크레딧을 얻습니다. 나머지 5명은 얻지 못합니다. 그들의 이름은 메시지 본문에 포함되어 있지만, `Co-authored-by` 트레일러에는 아무도 나타나지 않습니다. 나중에 Forgejo가 [기여자 통계에 공동 저자를 추가했을](https://codeberg.org/forgejo/forgejo/src/commit/24febd1b7c34913791f6fd7d9af79408f94ad5ea/services/repository/contributors_graph.go#L138-L204) 때, 해당 필드가 읽어 들인 값은 바로 이것이었습니다.

여기서 한 가지 디테일이 중요합니다. Warren은 이 머지를 커맨드 라인에서 수동으로 다시 진행했습니다. Forgejo의 [웹 화면](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/services/pull/pull.go#L730-L835)가 이미 공동 저자(co-author) 이름을 채워 넣을 수 있었음에도, [기본 설정](https://codeberg.org/forgejo/forgejo/src/commit/c01b10a593088014e9e77ad65e87b16d02e0542d/modules/setting/repository.go#L229-L235)가 단 50개의 커밋만 지원했기 때문입니다. 이 정도로 긴 히스토리라면 여전히 수동 검토가 필요했을 것입니다.

1년 뒤, 나는 [#7909](https://codeberg.org/forgejo/forgejo/commit/aee161ff255f29ce57155fddca944360779c8a36), [#8040](https://codeberg.org/forgejo/forgejo/commit/9ea796b9ab0b3ef80c1fb05e4cc08d42e2be25fe) 그리고 [#8198](https://codeberg.org/forgejo/forgejo/commit/15bb6b7f924600fd1c2ca1ea0c5eb45779a8c070)에서 동일한 두 이름을 발견했다. 이번에는 Jerger가 3개의 커밋 모두를 작성한 author였고, Warren이 committer였다. 나는 해당 메시지들에서 cherry-pick된 것으로 명시적으로 표시된 8개의 Gitea 커밋을 확인했다. 모든 원본 author가 그에 대응하는 co-author 목록에 나타났다.

500개가 넘는 커밋을 하나로 squash하고 싶어 하는 사람이 왜 생기는지는 이해가 갑니다. **하지만 메시지 용량에 원래 히스토리의 527개 항목을 다 넣을 여유가 있었다면, 왜 그 5명의 사람들에게 각각 공로를 인정해 줄 한 줄의 여유는 없었던 걸까요?**

### 사라진 라이선스 고지

독자는 Git을 통해 패치를 추적할 수 있습니다. 하지만 소스 아카이브를 다운로드하는 사람은 커밋 로그를 영영 열어보지 않을 수도 있죠. 그렇다면 어떤 저작권 및 권한 고지 사항이 실제로 코드와 함께 전달될까요?

변화가 하필 그때 일어난 데에는 이유가 있습니다. [2023년 6월](https://forgejo.org/2023-06-copyleft/)에 Forgejo는 프로젝트 전체의 라이선스가 전환되더라도 각 파일은 기존 라이선스를 유지할 것이라고 밝혔습니다. [10월에 채택된 합의](https://codeberg.org/forgejo/governance/pulls/24)에서는 GPLv3 이상으로 결정되었으며, 기여(contribution)가 발생하여 라이선스 변경이 필요할 때 전환하기로 했습니다.

2024년 7월 26일, Warren은 [컨테이너 이미지를 정리하기 위한 변경 사항](https://codeberg.org/forgejo/forgejo/pulls/4698)을 제출했습니다. [그는 리뷰어에게](https://codeberg.org/forgejo/forgejo/pulls/4698#issuecomment-2169755) 라이선스 변경을 기다리는 중이라고 말했습니다. 만약 그 작업이 너무 오래 걸린다면 MIT로 다시 돌아가겠다고 말이죠. 8월 22일, [라이선스 변경](https://codeberg.org/forgejo/forgejo/pulls/4737)이 먼저 반영되었습니다. 정리 코드는 그로부터 1분 남짓 지나서 뒤따라 들어왔습니다.

2024년 8월, [Forgejo는 GPLv3 또는 그 이후 버전으로의 전환을 발표했습니다](https://forgejo.org/2024-08-gpl/). 자체 [버전 9 릴리스 노트](https://forgejo.org/2024-10-release-v9-0/)에 따르면 대부분의 코드는 여전히 MIT 라이선스였습니다. 이 점은 버전 9을 다운로드한 사람이 실제로 무엇을 받았는지 질문해 볼 가치가 있게 만듭니다.

[Gitea의 MIT 라이선스](https://github.com/go-gitea/gitea/blob/v1.22.0/LICENSE)는 수정 및 서브라이선스 부여를 허용합니다. 또한 저작권 및 허가 고지 사항을 소프트웨어의 복제본이나 상당 부분에 **반드시 포함해야 한다**고 명시하고 있습니다. 해당 고지 사항을 계속 유지하는 것은 라이선스의 조건입니다.

[이전 루트 파일](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/LICENSE)은 MIT 약관 바로 위에 Forgejo, Gitea 그리고 Gogs 저자들의 이름을 직접 명시했습니다. [커밋 94631cc](https://codeberg.org/forgejo/forgejo/commit/94631ccef67eb385f416feb9017214f3da99ab3a)는 해당 파일을 GPL로 교체했습니다. [Forgejo 9.0.0 소스 아카이브](https://codeberg.org/forgejo/forgejo/archive/v9.0.0.tar.gz)에는 여전히 [Gitea 1.22.0](https://github.com/go-gitea/gitea/archive/refs/tags/v1.22.0.tar.gz)의 동일한 경로에 있는 파일들과 바이트 단위까지 일치하는, Gitea 저작권 고지가 붙은 **1,119개의 Go 파일**이 포함되어 있습니다. 그중 1,115개는 명시적으로 MIT라고 표기되어 있습니다.

MIT 라이선스는 고지 사항이 반드시 저장소 루트의 `LICENSE` 파일에 있어야 한다고 명시하지 않습니다. Forgejo가 GPL을 채택하면서도, 어떤 코드를 포함하는지 설명하는 노트를 덧붙여 원본 저작권 및 MIT 허가 고지 사항을 별도의 파일에 함께 유지할 수도 있었습니다.

[version 8](https://codeberg.org/forgejo/forgejo/releases/download/v8.0.0/forgejo-src-8.0.0.tar.gz)과 [version 9](https://codeberg.org/forgejo/forgejo/releases/download/v9.0.0/forgejo-src-9.0.0.tar.gz)의 공식 소스 릴리스를 다운로드해 보았습니다. 두 버전 모두 저장소 태그를 다운로드해서는 얻을 수 없는 `public/assets/licenses.txt` 파일을 포함하고 있더군요. [페이지 하단에 있는 라이선스 링크](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/templates/base/footer_content.tmpl#L28)를 클릭하면 이동하게 되는 바로 그 파일입니다. 예전 공지사항이 그곳으로 옮겨진 걸까요?

버전 9에서 해당 파일을 “The Gitea Authors”로 검색하면 3개의 결과가 나옵니다. 각 결과 위에 있는 헤더를 살펴보세요. 하나는 actions-proto-go, 하나는 Gitea SDK, 그리고 나머지 하나는 nektos/act의 패키지입니다. 버전 8에는 [Gitea의 LFS 모듈](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/assets/go-licenses.json#L23-L26)에 해당하는 네 번째 항목이 있었습니다.

왜 하나가 사라졌을까요? 라이선스를 변경한 것과 동일한 커밋에서 [라이선스를 수집하는 명령](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/Makefile#L597)에 `--ignore code.gitea.io/gitea`를 추가했고, [Forgejo의 GPL 텍스트를 맨 앞으로 배치했습니다](https://codeberg.org/forgejo/forgejo/src/commit/94631ccef67eb385f416feb9017214f3da99ab3a/build/generate-go-licenses.go#L79-L93). [Warren은](https://codeberg.org/forgejo/forgejo/pulls/4737#issuecomment-2179780) 해당 도구가 서로 다른 라이선스 하에서 동일한 Go 패키지 이름을 사용하는 두 프로젝트 때문에 문제를 겪었다고 설명했습니다. [LFS 라이선스 파일 자체](https://codeberg.org/forgejo/forgejo/src/tag/v9.0.0/modules/lfs/LICENSE)에는 여전히 Gitea와 LFS 기여자 모두의 이름이 명시되어 있습니다. 두 릴리스 모두 바이트 단위로 완전히 동일합니다. 사라진 것은 목록에 있던 항목뿐입니다.

<details>
<summary>버전 8부터 17.0.3까지 원래 고지를 찾아본 소스 패키지들</summary>

그다음 공백, 문장 부호, 대소문자를 무시하고 Gitea 저장소의 루트에서 전체 공지 사항을 찾아보았습니다. version 8에서는 유일한 일치 항목이 루트의 `LICENSE`뿐이었습니다. version 9에서는 태그 아카이브와 공식 소스 릴리스 모두 생성된 목록에서 일치하는 항목을 찾을 수 없었습니다.

누가 다시 돌려놓기라도 했나요? 저는 2026년 12월 10일에 배포된 두 개의 공식 소스 릴리스인 [15.0.13](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.13/forgejo-src-15.0.13.tar.gz)과 [17.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v17.0.3/forgejo-src-17.0.3.tar.gz)에 대해 동일한 검사를 수행했습니다. 두 버전 모두 원본 공지사항의 온전한 복사본을 포함하고 있지 않았습니다. 페이지의 두 버전 모두 actions-proto와 SDK 아래에 “The Gitea Authors”를 두 번씩 기재하고 있었습니다.

</details>

**그렇다면 Gitea 자체의 MIT 라이선스 고지는 정확히 어디에 있는 걸까요?**

[Gitea의 테스트](https://github.com/go-gitea/gitea/commit/fb1ad920b769799aa1287441289d15477d9878c5)에서 더 작은 사례를 볼 수 있습니다. Forgejo는 소스 파일에 있던 Gitea 저작권 표시를 옮기지 않은 채 [기존 파일로 테스트를 복사했습니다](https://codeberg.org/forgejo/forgejo/commit/5612cf32e5c66d4e7757a4f1c19f6b9edd44b9dc). 이번에는 Git author 정보가 그대로 유지되었습니다.

**Forgejo는 자체 프로젝트에 GPL을 채택할 수 있습니다. Gitea의 복사본이나 상당한 부분을 배포하는 한, 여전히 원본 저작권 및 MIT 허가 고지를 포함해야 합니다.**

라이선스 라벨은 해석의 여지가 더 적습니다. [나중에 생성된 Forgejo 트리](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4)를 보면, 62개의 Go 파일이 [SPDX 목록](https://spdx.org/licenses/)에 없는 식별자를 사용하고 있습니다. 60개는 [GPLv3-or-later](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/modules/process/manager_unix.go)라고 되어 있고, 1개는 [GPLv3](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/api_repo_search_test.go)이며, [1개는 마침표를 추가했습니다](https://codeberg.org/forgejo/forgejo/src/commit/764c11b45e8ea13965507a581094dbd9193449f4/tests/integration/admin_auth_source_test.go). 버전 3 또는 그 이후를 나타내는 표준 표기법은 [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html)입니다.

### 라이선스 목록에서 라이브러리가 어떻게 사라질 수 있는 걸까요?

2025년 12월, Forgejo 개발자인 Gusted은 [실질적인 의문을 제기했습니다](https://codeberg.org/forgejo/discussions/issues/431). Forgejo의 일부 파일들은 Gogs, Gitea, 그리고 Forgejo 개발자들의 손을 거쳐왔습니다. 모든 독자가 자신이 읽고 있는 코드가 누구의 것인지, 그리고 어떤 라이선스가 적용되는지 알아내기 위해 일일이 Git history를 뒤져야만 할까요?

6개월 후, 그는 전혀 상관없는 라이브러리의 라이선스를 조사하던 중 자동으로 생성된 목록에서 누락된 부분이 있다는 사실을 발견했습니다.

[Forgejo 15.0.3의 의존성 목록](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/go.mod)을 [Go 라이선스 인벤토리](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.3/assets/go-licenses.json)와 함께 열어보세요. 아바타 사진에서 메타데이터를 제거하는 데 사용되는 라이브러리인 exif-terminator를 검색해 봅시다. 첫 번째 파일에는 있지만 두 번째 파일에는 없습니다. 13.0.0부터 13.0.5까지, 14.0.0부터 14.0.5까지, 그리고 15.0.0부터 15.0.3까지 확인해 보았습니다. **16개의 릴리스 모두에서 동일한 누락이 발견되었습니다.**

<details>
<summary>16개 버전의 라이선스 목록에서 빠진 라이브러리. 왜 빌드할 때 도구의 경고가 보이지 않았을까?</summary>

[빌드 명령](https://codeberg.org/forgejo/forgejo/src/commit/78d92aafd74a655859850128bf63e694dd9c4490/Makefile#L627)은 도구의 에러 출력을 무시하고 명령이 실패하더라도 빌드가 계속되도록 방치했습니다. 이러한 동작은 [GPL로 전환하기 이전](https://codeberg.org/forgejo/forgejo/src/commit/d30be160c904c68dc89f6fea0797cb45190ebc26/Makefile#L597)부터 존재했습니다. 2026년 6월 16일, [Gusted은 출력을 다시 활성화했습니다](https://codeberg.org/forgejo/forgejo/pulls/13105#issuecomment-17574932). 도구는 해당 라이브러리를 인식하고 금지된 항목으로 나열했습니다. 다음 날, Forgejo는 [해당 기능을 제거하는 변경 사항을 머지했습니다](https://codeberg.org/forgejo/forgejo/pulls/13105). [15.0.4](https://codeberg.org/forgejo/forgejo/src/tag/v15.0.4/go.mod) 버전이 되자, 해당 라이브러리는 의존성 목록에서도 사라졌습니다.

또한 [13.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v13.0.0/forgejo-src-13.0.0.tar.gz), [14.0.0](https://codeberg.org/forgejo/forgejo/releases/download/v14.0.0/forgejo-src-14.0.0.tar.gz), [15.0.3](https://codeberg.org/forgejo/forgejo/releases/download/v15.0.3/forgejo-src-15.0.3.tar.gz)의 공식 소스 릴리스를 압축 해제해 보았습니다. 세 버전 모두 라이브러리 자체의 AGPL 라이선스 파일을 포함하고 있었습니다. 라이선스 페이지에 해당 라이브러리의 이름을 명시한 곳은 단 한 군데도 없었습니다.

</details>

특정 라이브러리를 금지된 것으로 표시하는 도구가 법적 문제를 종결지을 수 있을까요? [GPLv3 제13조](https://spdx.org/licenses/GPL-3.0-only.html)는 해당 네트워크 상호작용 요구 사항을 준수한다는 조건하에, 저작물을 AGPLv3 코드와 결합하는 것을 명시적으로 허용합니다. **우리가 확인할 수 있는 사실은 독자들이 라이선스 페이지에서 해당 라이브러리를 찾을 수 없었다는 점과, 빌드 과정에서 해당 도구의 경고가 개발자들의 눈에 띄지 않게 처리되었다는 점뿐입니다.**

## 제5부 — 같은 잣대로

2022년 당시 서명자들이 분노했던 지점은 Gitea라는 이름이 어떻게 되었는지, 그 이관이 모두 완료된 후에야 알게 되었다는 사실이었습니다. 저는 그들의 주장이 일리가 있다고 생각합니다. 코드에 붙은 이름들에도 그와 같은 세심한 주의가 기울여졌으면 합니다. Forgejo를 다운로드하는 사람이라면 파일을 열었을 때 누구의 작업물을 어떤 조건으로 받았는지 확인할 수 있어야 합니다.

해당 서한은 Gitea 측에 커뮤니티를 존중하고 중요한 결정 사항들을 투명하게 설명할 것을 요구했습니다. 저는 주최 측이 누구의 요청을 받아 커뮤니티를 대변하게 되었는지 밝혀주길 바랍니다. 이름 위에 추가된 성명들에 서명한 사람은 과연 몇 명일까요?

공개 서한부터 소스 아카이브에 이르기까지, 저에게 중요한 것은 누구의 이름이 누구의 말 및 작업과 연결되는가 하는 점입니다. 서한에 서명하는 사람들은 자신의 이름이 어떤 내용과 함께 게시될지 알고 있어야 합니다. 코드를 작성하는 사람들은 자신의 이름을 코드와 함께 찾아낼 수 있어야 합니다.

**2022년에 Gitea에 그렇게 요구하는 게 정당했다면, 지금 Forgejo에도 같은 요구를 할 수 있지 않을까?**

---

**덧붙이는 말**

이 글을 위한 조사와 분석, 집필, 번역 과정에서 GPT를 비롯한 AI 도구를 폭넓게 활용했습니다. 이 글에서 다룬 단서와 증거, 그리고 거기서 비롯된 의문 중 상당수는 조사 과정에서 AI가 스스로 찾아내고 더 깊이 파고든 것입니다.

Forgejo 기여자 여러분, 이 글에서 지적한 문제를 보고 코드나 문서, 공지, 프로젝트 비교 페이지를 수정하실 생각이라면 먼저 여러분이 직접 만든 [AI Agreement](https://codeberg.org/forgejo/governance/src/commit/57bf0779bec61e2facd1679efc9bc5839e631d40/AIAgreement.md)를 읽어 보세요.

특히 첫 번째 항목을요.

> This includes content that you authored but was motivated by a suggestion of AI.

직접 쓴 글이라도 AI의 제안이 계기가 됐다면 그 사실을 밝혀야 합니다.

**잊지 마세요.**
