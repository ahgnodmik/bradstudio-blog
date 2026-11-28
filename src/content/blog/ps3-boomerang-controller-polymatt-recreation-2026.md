---
contentId: "bs-20261129-002"
title: 'PS3 부메랑 컨트롤러가 20년 만에 실물로 — 소니가 아닌 메이커 폴리매트가 만든 오픈소스 게임패드, 직접 만드는 법과 연결 범위'
description: '2005년 E3에서 공개됐다가 사라진 PS3 부메랑 컨트롤러를 유튜버 겸 메이커 폴리매트(Polymatt)가 실제로 작동하는 게임패드로 되살렸다. 판매 제품이 아닌 오픈소스 DIY 프로젝트다. 원본의 역사, 연결 방식, 지원 기기, 직접 만들 때 필요한 것을 정리했다.'
pubDate: 2026-11-29
thumbnail:
  url: 'https://www.yankodesign.com/images/design_news/2026/11/sonys-abandoned-ps3-boomerang-controller-finally-reincarnates-as-a-working-reality-20-years-later/Sony-PlayStation-Boomerang-Gaming-Controller-1.jpg'
  alt: '폴리매트가 다시 만든 PS3 부메랑 모양 게임 컨트롤러'
  creditName: 'Yanko Design'
  creditUrl: 'https://www.yankodesign.com/2026/11/27/sonys-abandoned-ps3-boomerang-controller-finally-reincarnates-as-a-working-gamepad-20-years-later/'

status: published

category: world
tags:
  - '왜이제나옴'
  - 'PS3 부메랑 컨트롤러'
  - '플레이스테이션'
  - '게임패드'
  - '오픈소스 하드웨어'
  - 'DIY'

primaryKeyword: 'PS3 부메랑 컨트롤러'
secondaryKeywords:
  - 'PS3 boomerang controller'
  - 'PSBoomerang'
  - '폴리매트'
  - '오픈소스 게임패드'
intent: informational
funnelStage: awareness
cluster: 'world-product'
clusterRole: supporting

evergreen: false
reviewAfter: 2026-12-29
author: 'Brad Studio'

internalLinks:
  - "bs-20261030-002"
  - "bs-20261016-002"

sources:
  - title: 'Sony’s Abandoned PS3 Boomerang controller finally reincarnates as a working gamepad 20 years later — Yanko Design'
    url: 'https://www.yankodesign.com/2026/11/27/sonys-abandoned-ps3-boomerang-controller-finally-reincarnates-as-a-working-gamepad-20-years-later/'
    accessedAt: 2026-11-29
  - title: 'thepolymatt/psboomerang — GitHub'
    url: 'https://github.com/thepolymatt/psboomerang'
    accessedAt: 2026-11-29
  - title: 'PS3 Boomerang Controller Concept Flies Back Into Your Hands — Hackaday'
    url: 'https://hackaday.com/2026/11/27/ps3-boomerang-controller-concept-flies-back-into-your-hands/'
    accessedAt: 2026-11-29
  - title: 'Gamer Recreates Sony’s Abandoned PS3 Boomerang Controller as a Fully Working Device — TechEBlog'
    url: 'https://www.techeblog.com/sony-ps3-boomerang-controller-replica-functional/'
    accessedAt: 2026-11-29
  - title: 'PS3 Boomerang Controller Returns as a Real Working Gamepad — Console Classics'
    url: 'https://console-classics.com/retrogaming/ps3-boomerang-controller-returns-as-a-real-working-gamepad/'
    accessedAt: 2026-11-29
  - title: 'Sixaxis — Wikipedia'
    url: 'https://en.wikipedia.org/wiki/Sixaxis'
    accessedAt: 2026-11-29
  - title: 'A Potted History Of PlayStation 3 — TheSixthAxis'
    url: 'https://www.thesixthaxis.com/2013/02/14/a-potted-history-of-playstation-3/'
    accessedAt: 2026-11-29
  - title: 'The turbulent times of the PlayStation 3 — Neowin'
    url: 'https://www.neowin.net/editorials/the-turbulant-times-of-the-playstation-3/'
    accessedAt: 2026-11-29
  - title: 'The Evolution of PlayStation Controllers From The Original PlayStation To PS5 — GamingBolt'
    url: 'https://gamingbolt.com/the-evolution-of-playstation-controllers-from-the-original-playstation-to-ps5'
    accessedAt: 2026-11-29

monetization:
  methods:
    - 'adsense'
  affiliateDisclosure: false

faq:
  - question: '소니가 이 컨트롤러를 다시 출시한 건가요?'
    answer: '아닙니다. 메이커 겸 유튜버 폴리매트(Polymatt)가 개인 프로젝트로 만든 것입니다. 깃허브 설명서에는 소니 인터랙티브 엔터테인먼트와 제휴하거나 승인받은 프로젝트가 아니라고 적혀 있습니다.'
  - question: '완제품을 살 수 있나요?'
    answer: '현재 판매 제품이나 크라우드펀딩은 확인되지 않았습니다. 설계 파일과 펌웨어를 공개한 오픈소스 프로젝트라 기판을 주문하고 부품을 사서 직접 조립해야 합니다. 공식 가격도 없습니다.'
  - question: 'PS3나 PS5에서 쓸 수 있나요?'
    answer: '무선으로는 안 됩니다. 들어간 칩이 블루투스 LE만 지원하기 때문입니다. PS3에는 USB-C 유선으로 연결해 쓸 수 있다고 제작자가 밝혔습니다. PS5 같은 최신 콘솔은 인증 절차가 필요해 지원하지 않습니다.'
  - question: '어떤 기기에서 무선으로 쓸 수 있나요?'
    answer: 'PC와 스팀 덱입니다. SInput 게임패드로 인식되며 스팀과 SDL3 기반 게임이 이를 지원합니다.'

seo:
  noindex: false
---

20년 전 사진으로만 본 PS3 '부메랑' 컨트롤러를 실제로 손에 쥘 방법이 없었다. 이제는 있다. 메이커 겸 유튜버 폴리매트(Polymatt)가 이 컨트롤러를 작동하는 게임패드로 다시 만들고 설계를 모두 공개했다. 소니가 만든 제품이 아니다. 판매용 완제품도 아니다. 누구나 파일을 받아 직접 만들 수 있는 오픈소스 프로젝트다. 11월 27일 Hackaday와 Yanko Design이 같은 날 소개했다.

![폴리매트가 다시 만든 PS3 부메랑 컨트롤러](https://www.yankodesign.com/images/design_news/2026/11/sonys-abandoned-ps3-boomerang-controller-finally-reincarnates-as-a-working-reality-20-years-later/Sony-PlayStation-Boomerang-Gaming-Controller-1.jpg)

이미지 출처: Yanko Design ([원문 링크](https://www.yankodesign.com/2026/11/27/sonys-abandoned-ps3-boomerang-controller-finally-reincarnates-as-a-working-gamepad-20-years-later/))

## 2005년 E3, 1년 만에 사라진 디자인

소니는 2005년 E3에서 PS3 시제품과 함께 부메랑 모양 컨트롤러를 공개했다. 양쪽 손잡이가 길게 휘어 있어 붙은 별명이 '부메랑'이다. 반응은 좋지 않았다. 긴 손잡이와 낯선 모양이 자주 놀림거리가 됐다고 위키백과와 Neowin이 전했다.

1년 뒤 2006년 E3에서 소니는 식스액시스(Sixaxis)를 발표했다. 무선에 모션 센서를 넣었고, 모양은 기존 듀얼쇼크와 비슷했다. 부메랑 디자인은 출시된 어떤 컨트롤러에도 쓰이지 않았다. 식스액시스는 진동 기능이 빠진 채 나왔고, 뒤이어 나온 듀얼쇼크 3에서 진동이 돌아왔다.

이 모양을 흉내 낸 서드파티 제품은 예전에도 있었다. 2008년에는 한 개조가가 비슷한 모양의 저가 패드를 키우고 소니 정품 부품을 넣은 사례를 Hackaday가 소개했다. 전시용으로만 쓰는 3D 프린팅 모형도 팔린다. 실제 원본 비율을 살리면서 작동까지 하는 오픈소스 버전은 이번이 눈에 띄는 사례다.

## 누가, 어떻게 만들었나

제작자는 폴리매트다. 깃허브 저장소 'psboomerang'에서 그는 부메랑 디자인을 늘 좋아했고 그래서 직접 만들었다고 밝혔다. 저작권은 2026년 언스크립티드 엔지니어링(Unscripted Engineering, LLC) 명의다. 소니 인터랙티브 엔터테인먼트와 제휴하거나 승인받은 프로젝트가 아니라고 설명서에 적었다.

TechEBlog와 Console Classics에 따르면 그는 옛 사진과 스케치, 특허 도면을 참고해 외형을 복원했다. 얇은 템플릿을 출력해 듀얼쇼크 위에 겹쳐 버튼 간격을 맞췄다고 한다. 깃허브에 올라온 구성은 아래와 같다.

<table style="table-layout:fixed;width:100%;word-break:keep-all;">
<colgroup><col style="width:19%"><col style="width:81%"></colgroup>
<thead><tr><th>항목</th><th>확인된 내용</th></tr></thead>
<tbody>
<tr><td>두뇌</td><td>시드 스튜디오 XIAO ESP32-S3 모듈</td></tr>
<tr><td>무선</td><td>블루투스 LE(블루투스 클래식 미지원)</td></tr>
<tr><td>유선</td><td>USB-C, 연결하면 블루투스 대신 유선으로 전환</td></tr>
<tr><td>인식 방식</td><td>SInput 게임패드, 스팀·SDL3 게임 지원</td></tr>
<tr><td>스틱</td><td>조이콘 교체용 TMR 아날로그 스틱 2개, L3·R3 클릭</td></tr>
<tr><td>버튼</td><td>듀얼쇼크 3 교체용 고무 패드 + 금도금 기판 접점</td></tr>
<tr><td>배터리</td><td>내장 리튬폴리머, USB-C 충전. 용량은 케이스에 맞춰 선택(2,000mAh·약 40시간 보도는 확인 필요)</td></tr>
<tr><td>라이선스</td><td>하드웨어 CERN-OHL-S-2.0, 펌웨어 GPL-3.0 이상</td></tr>
</tbody>
</table>

펌웨어 일부는 lemmingDev의 ESP32-BLE-Gamepad 라이브러리를 바탕으로 했다. 홈 버튼을 1초 누르면 켜지고 3초 누르면 잠든다. 배터리로 쓰다 10분 동안 입력이 없으면 스스로 잠든다.

## 어디에 연결되나: PC·스팀 덱은 무선, PS3는 유선만

무선으로는 PC와 스팀 덱에서 쓴다. Hackaday와 TechEBlog, 깃허브 설명서가 같은 내용을 전했다. PS3에는 USB-C 케이블로 연결해야 한다. 이유는 칩이다. XIAO ESP32-S3는 블루투스 LE만 지원하고, PS3는 블루투스 클래식을 쓴다. PS5 같은 최신 콘솔은 인증 절차가 필요해 무선 연결이 안 된다고 제작자가 밝혔다. 닌텐도 스위치 지원은 어떤 출처에서도 확인되지 않았다.

## 살 수 있나: 판매·펀딩 없음, 직접 만들어야

이 컨트롤러는 판매 제품이 아니다. 크라우드펀딩도 확인되지 않았다. 공식 가격도 없다. 기판 설계와 펌웨어, 3D 프린팅용 케이스 파일은 깃허브에 올라와 있다. TechEBlog는 케이스 파일이 프린터블스(Printables)에도 올라왔다고 전했다. 라이선스상 누구나 만들고 고치고 팔 수 있다. 공유할 때는 같은 라이선스를 따라야 한다. 그래서 앞으로 제3자가 조립품을 파는 경우가 생길 수 있지만, 지금 확인된 판매처는 없다.

직접 만드는 순서는 설명서에 6단계로 나와 있다.

1. 기판 제작 업체에 거버 파일을 보내 메인 기판(ENIG 마감)과 숄더 기판 2장을 주문한다.
2. 부품 목록(BOM)대로 XIAO ESP32-S3, 조이콘 스틱 2개, 듀얼쇼크 3 고무 패드, JST-PH 단자가 달린 1셀 리튬폴리머 배터리를 산다.
3. 설명서를 보며 납땜한다. 열풍기나 리플로 없이 인두로 가능하다.
4. 케이스를 3D 프린터로 출력한다.
5. 아두이노 IDE로 펌웨어를 올린다.
6. 블루투스 목록에서 'PSBoomerang'을 찾아 연결한다.

난도는 낮지 않다. 0.5mm 간격 FPC 커넥터를 납땜해야 하고, 배터리 커넥터 극성이 업체마다 달라 꽂기 전에 확인해야 한다. 기판과 부품, 배터리를 따로 사야 하니 들어가는 비용도 사람마다 다르다.

## 왜 지금 이 이야기인가

옛 게임기를 새 기술로 되살리는 프로젝트가 늘고 있다. 고장 난 PS2 세 대로 만든 [휴대용 PS2 '플레이스테이션 2 듀오'](/blog/playstation-2-duo-foldable-handheld-2026/)도 그런 예다. 컨트롤러 쪽에서는 [주머니에 들어가는 Xbox 나노 컨트롤러](/blog/xbox-nano-controller-pocket-2026/)처럼 크기와 모양을 새로 실험하는 제품이 나온다. 부메랑은 한 번도 팔린 적 없는 디자인이다. 그래서 '그때 나왔으면 어땠을까'를 직접 쥐어 볼 수 있다는 점이 이번 프로젝트의 재미다.

직접 만들어 보고 싶다면 오늘은 깃허브 'thepolymatt/psboomerang' 저장소의 BOM.csv부터 열어 보자. 필요한 부품을 장바구니에 담아 보면 총비용과 난도를 가장 빨리 가늠할 수 있다.

<p style="font-size:0.8rem;color:#888;line-height:1.5;margin-top:2.5rem;">이 글은 11월 29일 기준으로 제작자 폴리매트의 깃허브 저장소 설명서와 부품 목록, Hackaday·Yanko Design·TechEBlog·Console Classics의 보도, 위키백과·TheSixthAxis·Neowin·GamingBolt의 PS3 컨트롤러 역사 자료를 대조해 정리했습니다. 두 곳 이상에서 일치한 내용만 사실로 적었고, 배터리 용량·사용 시간처럼 제작자 자료로 확인되지 않은 내용은 '확인 필요'로 표시했습니다. 소니는 이 프로젝트에 관여하지 않았습니다.</p>
