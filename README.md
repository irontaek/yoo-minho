<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="유민호 — 사람들이 재지 않고 논쟁만 하는 것들을 재는 작은 도구를 만듭니다. JS/TS · 정적 분석 · 오픈소스 성능 개선." src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://fixearly.m1k.app"><img alt="fixearly" src="https://img.shields.io/badge/npx-fixearly-2563eb?style=flat-square&logo=npm&logoColor=white"></a>
  <a href="https://m1k.app"><img alt="m1k.app" src="https://img.shields.io/badge/m1k.app-workshop-0f1723?style=flat-square"></a>
  <a href="https://github.com/m1kapp"><img alt="@m1kapp" src="https://img.shields.io/badge/org-%40m1kapp-7c8899?style=flat-square&logo=github"></a>
</p>

---

## 🧰 [M1K Projects](https://github.com/m1kapp)

만드는 것은 전부 한 org 에 모아두고, 지도는 **[m1k.app](https://m1k.app)** 에 있습니다.
있었으면 해서 만든 작은 도구들이고, 아래는 전부 지금 돌아갑니다.

| | 주소 | 하는 일 |
|---|---|---|
| **[fixearly](https://github.com/m1kapp/fixearly)** | [fixearly.m1k.app](https://fixearly.m1k.app) | JS/TS 를 *변경 비용*으로 채점 · 오픈소스 74곳 기준선 |
| **핫컷 / ytcc** <sub>(비공개)</sub> | [ytcc-next.vercel.app](https://ytcc-next.vercel.app) | 영상의 최고 순간을 댓글이 찾아줍니다 |
| **[Claude Run](https://github.com/m1kapp/claude-rank)** | [claude-rank](https://claude-rank-theta.vercel.app) | 제출된 usage-report 로 만드는 Claude 구독 가성비 랭킹 |
| **[PromptWing](https://github.com/m1kapp/promptwing)** | [promptwing.vercel.app](https://promptwing.vercel.app) | AI 이미지 프롬프트 스튜디오 |
| **[logodown](https://github.com/m1kapp/logodown)** | [logodown.vercel.app](https://logodown.vercel.app) | 마크다운 쓰듯 로고 만들기 |
| **[kit](https://github.com/m1kapp/kit)** | [kit-inky.vercel.app](https://kit-inky.vercel.app) | 위 것들이 공유하는 UI 킷 |
| **[m1kskills](https://github.com/m1kapp/m1kskills)** | — | 어느 AI 도구에나 붙여 쓰는 마크다운 스킬 |

<sub>그 외: [중위소득 계산기](https://median-income-calc.vercel.app) ·
formychildren(비공개) — 아이 생일 선물로 만든 게임이고, 여기서 유일하게 진짜 사용자가 있습니다.</sub>

<details>
<summary><b>fixearly 자세히</b> — 나중에 이 코드를 고칠 때 드는 비용을 재는 JS/TS 분석기</summary>

<br>

스타일도, 커버리지도 아닙니다. 100% 로컬, 업로드 없음, 설정 없음:

```bash
npx fixearly
```

요점은 등급이 아니라 그 등급이 **반증 가능해야 한다**는 겁니다. 그래서 자를 실제 코드에 댑니다 —
배너에 있는 **오픈소스 74곳**이 그 기준선이고, 채점축은 하나의 바를 넘어야만 들어옵니다.

> [!NOTE]
> 축은 **점수를 움직여야 하고**, 동시에 **메인테이너가 실제로 머지하는 PR 이 나와야** 합니다.
> 통계는 통과했는데 들고 갈 게 안 나와서 잘라낸 후보 축이 네 개 있습니다.

**머지된 것** — 도구가 찾고, 손으로 검증하고, 벤치마크를 붙여 보냈습니다.

<!-- auto:impact -->
| 머지 | 내용 |
|---|---|
| [taro#19758](https://github.com/NervJS/taro/pull/19758) · 37.8k★ | RN 저장 파일 목록이 항상 비어 있음 |
| [compiler-explorer#10034](https://github.com/compiler-explorer/compiler-explorer/pull/10034) · 19.2k★ | 실행 파일을 못 띄우면 컴파일 결과 전체가 내부 오류로 바뀜 |
| [compiler-explorer#9909](https://github.com/compiler-explorer/compiler-explorer/pull/9909) · 19.2k★ | 이미 있는 파일 여러 개를 드롭하면 마지막 것만 덮어씀 |
| [react-router#15591](https://github.com/remix-run/react-router/pull/15591) · 56.7k★ | 검증 에러가 dev 서버를 죽임 |
| [tailwindcss#20525](https://github.com/tailwindlabs/tailwindcss/pull/20525) · 99.2k★ | Vite 입력 CSS 의존성 기록 경합 |
| [Node.js#66647](https://github.com/nodejs/node/pull/66647) · 122.6k★ | 벤치마크가 잘못된 type 을 받아도 실패하지 않고 엉뚱한 값을 잼 |
| [compiler-explorer#9609](https://github.com/compiler-explorer/compiler-explorer/pull/9609) · 19.2k★ | SPIR-V LLVM IR 창이 항상 에러 |
| [astro#18149](https://github.com/withastro/astro/pull/18149) · 64.7k★ | sitemap 청크 URL 분류 O(n²) |
| [kiss-translator#1287](https://github.com/fishjar/kiss-translator/pull/1287) · 13.8k★ | 입력 중 Alt+B가 숨긴 플로팅 버튼을 호출 |
| [kiss-translator#1281](https://github.com/fishjar/kiss-translator/pull/1281) · 13.8k★ | 늦은 번역 응답이 입력창 포커스를 빼앗음 |
| [orval#4441](https://github.com/orval-labs/orval/pull/4441) · 6.7k★ | 재사용 Zod 스키마의 기본값 타입이 넓어짐 |
| [semi-design#3428](https://github.com/DouyinFE/semi-design/pull/3428) · 10.8k★ | range 슬라이더가 끝값이 숫자가 아니어도 통과시킴 |
| [compromise#1262](https://github.com/spencermountain/compromise/pull/1262) · 12.2k★ | 인용문 텍스트 출력에서 양 끝 따옴표가 잘림 |
| [compromise#1260](https://github.com/spencermountain/compromise/pull/1260) · 12.2k★ | 결합 문자가 단어 끝에서 잘려 나감 |
| [compromise#1258](https://github.com/spencermountain/compromise/pull/1258) · 12.2k★ | 동사 정규화가 선택한 단어 대신 문장 전체를 반환 |
| [compiler-explorer#9461](https://github.com/compiler-explorer/compiler-explorer/pull/9461) · 19.2k★ | Windows 함수 이름이 필터에서 사라짐 |
| [framework7#4405](https://github.com/framework7io/framework7/pull/4405) · 18.8k★ | index.html 이 없는 경로에서도 browserHistoryRoot 를 추측해 딥링크가 '/' 로 |
| [ghost#31677](https://github.com/TryGhost/Ghost/pull/31677) · 56.1k★ | 댓글 스레드 그래프의 깊이 Map 쓰기만 함 |
| [angular#71389](https://github.com/angular/angular/pull/71389) · 101.6k★ | ICU 를 한 번 잡은 뒤 다음 속성 번역의 ICU 를 놓침 |
| [LaTeX-Workshop#5007](https://github.com/James-Yu/LaTeX-Workshop/pull/5007) · 12.5k★ | outline 설정을 바꿔도 캐시된 매크로 인자가 안 붙음 |
| [ag-ui#3118](https://github.com/ag-ui-protocol/ag-ui/pull/3118) · 23k★ | 비동기 onNewMessage·onNewToolCall 훅을 기다리지 않음 |
| [wp-calypso#115382](https://github.com/Automattic/wp-calypso/pull/115382) · 12.6k★ | Google Workspace 첫해 할인 안내가 4년째 안 뜸 |
| [SponsorBlock#2572](https://github.com/ajayyy/SponsorBlock/pull/2572) · 14.4k★ | 끝만 다른 미리 불러온 구간을 중복으로 보고 건너뜀 |
| [Trilium#11949](https://github.com/TriliumNext/Trilium/pull/11949) · 39.5k★ | 불리언 라벨 저장을 기다리지 않음 |
| [compiler-explorer#9241](https://github.com/compiler-explorer/compiler-explorer/pull/9241) · 19.2k★ | clang-query 도구 옵션이 compile_flags.txt 에 안 들어간다 |
| [cytoscape.js#3527](https://github.com/cytoscape/cytoscape.js/pull/3527) · 11.3k★ | cose 레이아웃이 간선마다 노드 전체를 훑음 |
| [strapi#27893](https://github.com/strapi/strapi/pull/27893) · 73.6k★ | try/catch 안 릴리즈 정리를 await 안 함 |
| [react#37855](https://github.com/facebook/react/pull/37855) · 251.5k★ | gh 가 없어도 릴리즈 스크립트가 attestation 검증을 실행함 |
| [angular#71267](https://github.com/angular/angular/pull/71267) · 101.6k★ | output 마이그레이션 ID 의 .d.ts 정규화 결과를 버림 |
| [Babylon.js#18990](https://github.com/BabylonJS/Babylon.js/pull/18990) · 26.7k★ | 인스펙터 v2 애니메이션 창이 자식 애니메이션을 버림 |
| [burn-my-windows#583](https://github.com/Schneegans/Burn-My-Windows/pull/583) · 3.1k★ | v26 설정 이전에서 flame·claw 키 이름 변경이 버려짐 |
| [super-productivity#10607](https://github.com/super-productivity/super-productivity/pull/10607) · 24.7k★ | 채우기만 하고 읽지 않는 Map 3개 |
| [tegaki#77](https://github.com/gkurt/tegaki/pull/77) · 3.5k★ | 손글씨 획 생성기의 쓰기만 하는 Map·Set |
| [cline#14974](https://github.com/cline/cline/pull/14974) · 72.2k★ | 보내는 쪽이 사라진 구독 스트림 |
| [jupyterlab#20008](https://github.com/jupyterlab/jupyterlab/pull/20008) · 15.5k★ | 설정 검색이 중첩 속성을 못 찾는다 |
| [readest#6687](https://github.com/readest/readest/pull/6687) · 27.4k★ | RAG 색인 상태 Map 쓰기만 함 |
| [cherry-studio#21363](https://github.com/CherryHQ/cherry-studio/pull/21363) · 54.5k★ | 채우기만 하고 읽지 않는 Map 3개 |
| [turborepo#14433](https://github.com/vercel/turborepo/pull/14433) · 31.5k★ | 중복 검사 Set 을 안 읽어 codemod 가 중복 이름을 만듦 |
| [promptfoo#11464](https://github.com/promptfoo/promptfoo/pull/11464) · 28.5k★ | 실패 테스트 재실행이 추출 테스트마다 전부 다시 직렬화 |
| [ghost#31019](https://github.com/TryGhost/Ghost/pull/31019) · 56.1k★ | 댓글 신고 이메일의 조회 3회 직렬 |
| [Babylon.js#18980](https://github.com/BabylonJS/Babylon.js/pull/18980) · 26.7k★ | 채우기만 하고 읽지 않는 Map |
| [rollup#6534](https://github.com/rollup/rollup/pull/6534) · 26.3k★ | ES 청크 재내보내기 이름 반복 검색 |
| [angular#71119](https://github.com/angular/angular/pull/71119) · 101.6k★ | ::ng-deep 감지 정규식 lastIndex 누수 |
| [mikro-orm#8393](https://github.com/mikro-orm/mikro-orm/pull/8393) · 9.3k★ | upsertMany 재조회 행을 엔티티마다 전부 비교 |
| [mikro-orm#8392](https://github.com/mikro-orm/mikro-orm/pull/8392) · 9.3k★ | M:N 소유 측 populate 가 부모마다 자식 전체를 다시 훑고 indexOf 로 정렬 |
| [orval#4254](https://github.com/orval-labs/orval/pull/4254) · 6.7k★ | 읽지 않는 Set 이 리팩터 뒤에 남음 |
| [mikro-orm#8391](https://github.com/mikro-orm/mikro-orm/pull/8391) · 9.3k★ | M:N 역방향 populate 가 부모마다 자식 전체를 다시 훑음 |
| [n8n#40103](https://github.com/n8n-io/n8n/pull/40103) · 214.4k★ | credential 삭제 완료 전 명령 종료 |
| [angular#70977](https://github.com/angular/angular/pull/70977) · 101.6k★ | signal 입력 마이그레이션의 쓰기만 하는 Set |
| [react#37699](https://github.com/facebook/react/pull/37699) · 251.5k★ | React 컴파일러 패스의 쓰기만 하는 컬렉션 |
| [astro#17987](https://github.com/withastro/astro/pull/17987) · 64.7k★ | 빌드에서 쓰기만 하는 페이지 입력 집합 |
| [angular#70690](https://github.com/angular/angular/pull/70690) · 101.6k★ | 템플릿 파이프라인의 쓰기만 하는 컬렉션 |
| [rollup#6506](https://github.com/rollup/rollup/pull/6506) · 26.3k★ | watch 재실행 결과를 안 기다림 |
| [openstatus#2583](https://github.com/openstatusHQ/openstatus/pull/2583) · 9.3k★ | 페이지 monitor 검증 뒤 중복 조회 |
| [mongoose#16474](https://github.com/Automattic/mongoose/pull/16474) · 27.4k★ | bulkSave 오류 문서 반복 매칭 |
| [pnpm#14032](https://github.com/pnpm/pnpm/pull/14032) · 37.3k★ | 의존성 분할 안 미사용 Set |
| [rollup#6482](https://github.com/rollup/rollup/pull/6482) · 26.3k★ | 청크 렌더 안 미사용 Map |
| [typebot#2572](https://github.com/baptisteArno/typebot.io/pull/2572) · 10.8k★ | in-depth analytics 순차 await |
| [ghost#29831](https://github.com/TryGhost/Ghost/pull/29831) · 56.1k★ | member 통계 안 미사용 Map |
| [medusa#16233](https://github.com/medusajs/medusa/pull/16233) · 37.7k★ | cart variant lookup O(n²) |
| [medusa#16188](https://github.com/medusajs/medusa/pull/16188) · 37.7k★ | translations batch match O(n²) |
| [ghost#29704](https://github.com/TryGhost/Ghost/pull/29704) · 56.1k★ | growth stats 집계 3회 직렬 |
| [vite#23114](https://github.com/vitejs/vite/pull/23114) · 84.5k★ | pure CSS 청크 선형 조회 |
| [n8n#34899](https://github.com/n8n-io/n8n/pull/34899) · 214.4k★ | resource-mapper schema validation O(n²) |
| [nocodb#14309](https://github.com/nocodb/nocodb/pull/14309) · 65.7k★ | user field validation O(n²) |
| [outline#13117](https://github.com/outline/outline/pull/13117) · 41.6k★ | markdown import merge O(n²) |

**닫힌 것 33건.**
<!-- /auto:impact -->

이긴 것과 진 것 전부는 [IMPACT.md](https://github.com/m1kapp/fixearly/blob/main/IMPACT.md) 에 있습니다.
GitHub API 로 생성되기 때문에 안 된 것만 조용히 빼는 게 불가능합니다.

> 주장이 아니라 확인 가능합니다 —
> [nocodb](https://github.com/nocodb/nocodb/graphs/contributors) 와
> [outline](https://github.com/outline/outline/graphs/contributors) 의 컨트리뷰터 목록에 있습니다.

</details>

---

## 📊 활동

스트릭과 1년치 잔디.

<p align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=irontaek&hide_border=true&background=0D1117&ring=2563EB&fire=2563EB&currStreakLabel=2563EB&sideNums=E6EDF3&sideLabels=8B949E&dates=8B949E&stroke=30363D" alt="streak stats" />
</p>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=irontaek&bg_color=0D1117&color=8B949E&line=2563EB&point=58A6FF&area=true&area_color=2563EB&hide_border=true&radius=8" alt="contribution activity graph" />

---

## 그 밖에

**[nuxt-seo](https://github.com/harlan-zw/nuxt-seo)** 기여자.
예전에 만들었고 지금은 접은 것: [teamlog](https://github.com/irontaek/teamlog-front)(팀 블로그) ·
[cutin](https://github.com/irontaek/cutin)(농구 영상 편집).
글은 [uminoh.tistory.com](https://uminoh.tistory.com/) 에 씁니다.

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-black?style=flat-square&logo=typescript&logoColor=3178C6">
  <img alt="Nuxt" src="https://img.shields.io/badge/Nuxt-black?style=flat-square&logo=nuxt.js&logoColor=00DC82">
  <img alt="Vue" src="https://img.shields.io/badge/Vue-black?style=flat-square&logo=vue.js&logoColor=4FC08D">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-black?style=flat-square&logo=nestjs&logoColor=E0234E">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-black?style=flat-square&logo=prisma&logoColor=2D3748">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-black?style=flat-square&logo=postgresql&logoColor=4169E1">
</p>
