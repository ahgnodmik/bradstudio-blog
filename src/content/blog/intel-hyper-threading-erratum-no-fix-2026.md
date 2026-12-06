---
contentId: "bs-20261207-002"
title: "인텔 12~14세대 CPU 하이퍼스레딩 결함 '수정 계획 없음' — 보안 취약점 아닌 기능 오류, 하이퍼스레딩 끌 필요 있나"
description: "인텔이 12~14세대 코어와 메테오레이크 등 여러 CPU에 하이퍼스레딩 관련 오류(에라타)를 문서에 올리고 '수정 계획 없음(No Fix)'으로 표시했다. 해당 CPU, 실제 영향, BIOS 완화 가능성, 하이퍼스레딩을 꺼야 하는지, 국내 PC 사용자가 할 일을 정리했다."
pubDate: 2026-12-07
thumbnail:
  url: "https://images.unsplash.com/photo-1739168283356-d1b9bd1c0954?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&q=80&w=1080"
  alt: "CPU 칩 근접 사진(일반 자료 사진, 이번 오류 대상 제품이 아님)"
  creditName: "Thorium"
  creditUrl: "https://unsplash.com/@232_038t"

status: published

category: world
tags:
  - "해외난리"
  - "인텔"
  - "하이퍼스레딩"
  - "CPU결함"
  - "랩터레이크"
  - "BIOS업데이트"

primaryKeyword: "인텔 하이퍼스레딩 버그"
secondaryKeywords:
  - "인텔 하이퍼스레딩 결함 수정 불가"
  - "13세대 14세대 인텔 오류"
  - "RPL081"
  - "하이퍼스레딩 끄기"
intent: informational
funnelStage: awareness
cluster: "world-issue"
clusterRole: supporting

evergreen: false
reviewAfter: 2026-12-21
author: "Brad Studio"

internalLinks: []

sources:
  - title: "Intel finds Hyper-Threading bug affecting multiple Core CPU generations — but has no fix for it — Notebookcheck"
    url: "https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html"
    accessedAt: 2026-12-07
  - title: "Intel confirms Hyper-Threading bug affecting 12th, 13th, 14th Gen Core and Core Ultra CPUs, no fix planned — VideoCardz"
    url: "https://videocardz.com/newz/intel-confirms-hyper-threading-bug-affecting-12th-13th-14th-gen-core-and-core-ultra-cpus-no-fix-planned"
    accessedAt: 2026-12-07
  - title: "Intel Lists A Hyper-Threading Bug Hitting 12th, 13th, 14th Gen And Core Ultra 200U CPUs As \"No Fix\", But BIOS Mitigation Remains Possible — Wccftech"
    url: "https://wccftech.com/intel-discovers-hyper-threading-bug-that-affected-multiple-cpu-generations/"
    accessedAt: 2026-12-07
  - title: "Intel says its new hyper-threading bug won't be fixed, and it hits multiple CPU generations — MakeUseOf"
    url: "https://www.makeuseof.com/intel-finds-a-new-hyper-threading-bug-affecting-several-cpu-generations-but-admits-it-has-no-fix/"
    accessedAt: 2026-12-07
  - title: "Intel Lists a Hyper-Threading Erratum for Raptor Lake, With \"No Fix\" on Every Affected Chip — Hardware Busters"
    url: "https://hwbusters.com/news/intel-lists-a-hyper-threading-erratum-for-raptor-lake-with-no-fix-on-every-affected-chip/"
    accessedAt: 2026-12-07
  - title: "Intel Labels Hyper-Threading Bug Affecting 12th–14th Gen and Core Ultra CPUs as \"No Fix\" — PC Central"
    url: "https://pccentral.net/intel-hyper-threading-erratum-no-fix-12th-14th-gen-core-ultra/"
    accessedAt: 2026-12-07
  - title: "Intel Hyper-Threading Erratum: No Silicon Fix Planned for 12th–14th Gen Core and Some Core Ultra CPUs — WindowsForum"
    url: "https://windowsforum.com/news/intel-hyper-threading-erratum-no-silicon-fix-planned-for-12th-14th-gen-core-and-some-core-ultra-cpus.455539/"
    accessedAt: 2026-12-07
  - title: "Intel Hyper-Threading bug: what \"No Fix\" means — NeoTeo"
    url: "https://www.neoteo.com/en/intel-hyper-threading-bug-what-no-fix-means"
    accessedAt: 2026-12-07
  - title: "Intel finally announces a solution for CPU crashing errors, claims elevated voltages are the root cause — Tom's Hardware (2024)"
    url: "https://www.tomshardware.com/uk/pc-components/cpus/intel-finally-announces-a-solution-for-cpu-crashing-errors-claims-elevated-voltages-are-the-root-cause-fix-coming-by-mid-august"
    accessedAt: 2026-12-07
  - title: "Intel's Skylake and Kaby Lake CPUs have nasty hyper-threading bug — The Register (2017)"
    url: "https://www.theregister.com/2017/06/25/intel_skylake_kaby_lake_hyperthreading/"
    accessedAt: 2026-12-07
  - title: "Intel Hyperthreading Bug Unearthed In Kaby Lake And Skylake Processors — Tom's Hardware (2017)"
    url: "https://www.tomshardware.com/news/hyperthreading-kaby-lake-skylake-skylake-x,34876.html"
    accessedAt: 2026-12-07

monetization:
  methods:
    - "adsense"
  affiliateDisclosure: false

faq:
  - question: "어떤 CPU가 해당하나요?"
    answer: "보도에 따르면 12세대 코어(앨더레이크, 문서 번호 ADL095), 13·14세대 코어와 랩터레이크 리프레시(RPL081), 코어 울트라 시리즈 1(메테오레이크, MTL085), 일부 코어 울트라 200U입니다(노트북체크·비디오카즈·WCCF테크). 하이퍼스레딩이 없는 애로우레이크-S/H/HX와 루나레이크는 해당하지 않습니다(비디오카즈·노트북체크)."
  - question: "보안 취약점인가요?"
    answer: "보도는 이 항목을 보안 취약점이 아닌 기능 오류(에라타)로 다룹니다. 12월 7일 기준 검색에서 이 건의 CVE 번호나 인텔 보안 권고(INTEL-SA) 번호는 찾지 못했습니다."
  - question: "하이퍼스레딩을 꺼야 하나요?"
    answer: "인텔 문서는 하이퍼스레딩 끄기를 해결책으로 적지 않았습니다(하드웨어버스터즈·노트북체크). 실제 성능 영향도 확인되지 않았습니다. 일반 사용자가 지금 끌 근거는 약합니다. 메인보드·노트북 제조사의 BIOS 업데이트 공지를 지켜보는 편이 현실적입니다."
  - question: "고칠 방법이 전혀 없나요?"
    answer: "'No Fix'는 인텔이 칩 자체를 고칠 계획이 없다는 뜻입니다. 인텔 문서에는 BIOS로 완화할 수 있을 가능성이 적혀 있습니다(노트북체크·WCCF테크). 구체적인 BIOS 버전이나 설정은 발표되지 않아 미확정입니다."

seo:
  noindex: false
---

인텔 12~14세대 PC를 쓰는데 "하이퍼스레딩 결함은 못 고친다"는 소식에 불안하다면, 먼저 알아야 할 것은 "보안 구멍도, 성능 폭락 확정도 아니다"라는 점이다. 인텔이 여러 세대 CPU에 걸친 하이퍼스레딩 오류를 공식 문서에 올리고 '수정 계획 없음(No Fix)'으로 표시했다(노트북체크·비디오카즈). 다만 실제 영향은 아직 확인되지 않았다. BIOS로 완화할 여지도 남아 있다.

## 핵심 정리

<table style="table-layout:fixed;width:100%;word-break:keep-all;">
  <colgroup>
    <col style="width:19%;" />
    <col style="width:81%;" />
  </colgroup>
  <thead>
    <tr><th>항목</th><th>내용</th></tr>
  </thead>
  <tbody>
    <tr><td>문서 제목</td><td>Unexpected System Software Behavior on Systems With Intel Hyper-Threading Technology Enabled</td></tr>
    <tr><td>문서 번호</td><td>ADL095(12세대 앨더레이크), RPL081(13·14세대 랩터레이크·리프레시), MTL085(메테오레이크)</td></tr>
    <tr><td>추가 대상</td><td>일부 코어 울트라 200U</td></tr>
    <tr><td>게시 시점</td><td>2026년 11월자 인텔 사양 업데이트 문서</td></tr>
    <tr><td>상태</td><td>No Fix(인텔이 칩 수정 계획 없음)</td></tr>
    <tr><td>완화책</td><td>BIOS로 완화 가능할 수 있음. 구체적 버전·설정 미확정</td></tr>
    <tr><td>분류</td><td>기능 오류(에라타). CVE·보안 권고 번호 확인되지 않음</td></tr>
    <tr><td>실제 영향</td><td>확인되지 않음</td></tr>
  </tbody>
</table>

## 무엇이 문제인가

하이퍼스레딩은 CPU 코어 하나를 논리 스레드 두 개처럼 쓰게 하는 인텔 기술이다. 두 스레드는 같은 물리 코어의 자원을 나눠 쓴다.

인텔 문서에 따르면 특정 조건에서 한 논리 스레드가 같은 코어를 쓰는 다른 스레드의 명령 실행을 늦출 수 있다(노트북체크·비디오카즈). 처리 시간이 긴 명령과 특정 마이크로아키텍처 조건이 겹칠 때다. 그 결과 운영체제 같은 시스템 소프트웨어가 예상과 다르게 동작할 수 있다는 것이 문서 제목의 뜻이다.

인텔은 어떤 명령이 문제를 일으키는지, 얼마나 자주 생기는지, 지연이 얼마나 큰지는 밝히지 않았다(노트북체크·PC센트럴). 이 오류는 하이퍼스레딩이 켜져 있을 때만 해당한다.

## 해당 CPU는

보도가 일치하는 범위는 아래와 같다(노트북체크·비디오카즈·WCCF테크·메이크유즈오브).

- **12세대 코어(앨더레이크)**: 문서 번호 ADL095
- **13·14세대 코어(랩터레이크·랩터레이크 리프레시)**: RPL081
- **코어 울트라 시리즈 1(메테오레이크)**: MTL085
- **일부 코어 울트라 200U**

일부 매체는 코어 시리즈 1·2(울트라가 아닌 제품), 서버·워크스테이션용 제온 E-2400·6300도 RPL081 대상이라고 적었다. 이 범위는 확인 필요다. 코어 울트라 200U가 어느 문서 번호에 속하는지도 매체마다 달라 확인 필요다.

해당하지 않는 제품도 있다. 애로우레이크-S/H/HX(코어 울트라 200S·200H·200HX)와 루나레이크는 하이퍼스레딩이 없어 대상이 아니다(비디오카즈·노트북체크).

## 원본 소문과 다른 점

일부 SNS 요약은 "인텔이 결함을 영구 미해결로 선언했다", "현 고객은 하이퍼스레딩을 끄는 방법밖에 없다"고 전했다. 확인된 내용과 다르다.

**'No Fix'의 뜻.** 인텔 사양 문서에서 No Fix는 "이 오류를 고칠 계획이 없다"는 표준 표기다(하드웨어버스터즈·PC센트럴). 이미 만든 칩의 회로를 바꾸지 않겠다는 의미다. 소프트웨어 대응이 불가능하다는 선언은 아니다.

**BIOS 완화 가능성.** 인텔 문서에는 "BIOS로 이 오류를 완화할 수 있을 가능성이 있다"는 문구가 있다(노트북체크·WCCF테크·하드웨어버스터즈). 어느 BIOS 버전에, 어떤 설정으로 들어가는지는 밝히지 않았다.

**하이퍼스레딩 끄기.** 인텔은 하이퍼스레딩 끄기를 해결책으로 적지 않았다(하드웨어버스터즈·네오테오). 끄라는 권고는 일부 논평의 의견이다.

**성능 저하.** 일상 앱이나 게임에서 눈에 띄는 영향이 있다는 근거는 아직 없다(PC센트럴·노트북체크). 노트북체크는 대부분의 사용자는 알아채지 못할 수 있다고 봤다.

## 2017년에도 비슷한 일이 있었다

하이퍼스레딩 오류는 처음이 아니다. 2017년 6월 6·7세대(스카이레이크·카비레이크) CPU에서 하이퍼스레딩 관련 오류가 알려졌다(더레지스터·톰스하드웨어). 당시 리눅스 배포판 데비안은 하이퍼스레딩을 끄라고 권했다. 그 뒤 마이크로코드와 BIOS 업데이트로 대응이 이뤄졌다(더레지스터·톰스하드웨어).

이번 건은 다르다. 인텔은 처음부터 "칩 수정 계획 없음"으로 표시했다. 대응 경로로는 BIOS 쪽만 남겨 뒀다.

## 2024년 13·14세대 불안정 문제와는 별개

13·14세대라는 말에 2024년 일을 떠올리는 사람이 많다. 당시 일부 고성능 모델에서 게임이 튕기는 불안정 문제가 있었다. 인텔은 전압 관련 원인을 밝히고 마이크로코드를 배포했다(톰스하드웨어 등 다수 보도).

이번 하이퍼스레딩 오류는 그 문제와 다른 문서 항목이다. 인텔은 두 문제의 관련성을 밝히지 않았다. 2024년 마이크로코드를 적용했다고 이번 오류가 해결된 것도 아니다.

## 국내 사용자에게 의미

12~14세대 코어는 국내 조립 PC, 게이밍 PC, 사무용 데스크톱, 노트북에 널리 쓰인 제품군이다. 메테오레이크는 2024년 전후 출시된 코어 울트라 노트북에 많이 들어갔다. 국내 판매 대수 통계는 공개된 것을 찾지 못했다.

12월 7일 기준 인텔코리아나 국내 PC 제조사의 별도 공지는 찾지 못했다. 국내 제조사 BIOS 업데이트 일정은 미확정이다.

## 지금 할 일

**1. 내 CPU 확인.** 윈도우에서 설정 → 시스템 → 정보로 들어가 '프로세서' 줄을 본다. 'Core i5-13400'처럼 숫자 첫머리가 12·13·14면 12~14세대다. 'Core Ultra 5 125H'처럼 100번대 코어 울트라면 메테오레이크 계열이다.

**2. 하이퍼스레딩은 그대로.** 인텔이 끄기를 해결책으로 내지 않았다. 하이퍼스레딩을 끄면 멀티스레드 작업 성능이 떨어질 수 있다. 근거 없이 끄면 손해만 볼 수 있다.

**3. BIOS 업데이트 공지 확인.** 조립 PC라면 메인보드 제조사 지원 페이지에서 내 보드 모델을 검색한다. 노트북이라면 제조사 업데이트 앱이나 지원 페이지를 본다. 업데이트 설명에 'RPL081', 'ADL095', 'MTL085' 같은 문서 번호나 '하이퍼스레딩' 문구가 있는지 살핀다.

**4. 서버·가상화 운영자는 별도 점검.** 제온 E-2400·6300 서버를 쓰거나 시간에 민감한 작업을 돌린다면 서버 제조사 공지를 따로 확인하자. 해당 여부는 확인 필요 상태다.

## 아직 모르는 것

- **실제 영향**: 어떤 작업에서 얼마나 느려지는지 밝혀지지 않았다.
- **BIOS 완화책**: 버전, 설정, 성능 비용 모두 미확정이다.
- **정확한 대상 범위**: 제온·코어 시리즈 1·2·코어 울트라 200U의 문서 번호 배정은 확인 필요다.
- **보안 관련성**: 이 건이 보안 문제로 이어진다는 발표는 없다.

오늘 할 일은 하나다. 설정 → 시스템 → 정보에서 프로세서 이름을 확인하고, 12~14세대나 메테오레이크라면 메인보드·노트북 제조사 지원 페이지를 즐겨찾기해 두자. BIOS 업데이트에 이번 문서 번호가 보이면 그때 적용하면 된다.

<p style="font-size:0.8rem;color:#888;line-height:1.5;margin-top:2.5rem;">이 글은 2026년 12월 7일 기준으로 노트북체크·비디오카즈·WCCF테크·메이크유즈오브·하드웨어버스터즈·PC센트럴·윈도우즈포럼 보도와 2017년 더레지스터·톰스하드웨어 보도를 검색 결과로 대조해 정리했습니다. 인텔 사양 업데이트 원문은 직접 열람하지 못했습니다. 톰스하드웨어·더레지스터·블리핑컴퓨터·포로닉스의 이번 건 보도는 검색에서 찾지 못했습니다. 두 곳 이상에서 확인되지 않은 내용은 확인 필요로, 발표되지 않은 내용은 미확정으로 표시했습니다.</p>
