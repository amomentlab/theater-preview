# 극장 미리보기 — 서울·경기·인천

공연자가 극장에 가기 전에 **온라인 리허설**을 하는 웹 도구 — 도착해서 당황하지 않게.
실제 극장의 공개 도면·기술자료·사진으로 무대·객석·배튼·조명 걸이를 3D로 세우고, 오브제를 올리고, 막을 걸고, 조명을 켜고, 객석을 채워 앉아 보고, 장면을 넘겨 본다.

**바로 써 보기: https://amomentlab.github.io/theater-preview/** — 설치 없이 휴대폰·컴퓨터 브라우저에서 열린다. 만든 것은 그 브라우저에만 저장되고 어디로도 보내지 않는다.

**써 보고 의견 주세요:** [의견 보내기(GitHub 이슈)](https://github.com/amomentlab/theater-preview/issues/new) — 틀린 극장 치수, 없는 극장·악기, 막힌 곳, 바라는 기능 무엇이든.

## 쓰는 법
첫 화면 **«우리 공연 올려 보기»** 를 누르면 다섯 화면이 차례로 묻는다: **극장 → 무대에 설 사람(배우·국악 편성) → 세트 크기 → 빛 → 확인.** 마지막에 «올려 보기»를 누르면 그대로 무대가 서고, 극장에 맞는지(양옆·뒤·위 여유)가 바로 나온다.
그 뒤로는 위쪽 다섯 단계 **1 극장 → 2 무대 → 3 조명 → 4 장면 → 5 점검** 에서 고친다. 처음이면 첫 화면의 «예시 공연»부터 본다.

### 만들어 보기
- **다르게 보기**(무대 오른쪽 아래) — 같은 무대를 대형·분위기·각도를 바꿔 여섯 안으로 보여 준다. 누르면 무대에 올라가고, 고르기 전에는 무대가 그대로다
- **대형**(2 무대) — 한 줄·사선·V자·반원·원진·을자진·오방진 등 14가지로 한 번에 세운다. «다음 장면으로 만들기»를 켜면 걸어서 바뀌는 장면이 된다. 진풀이 5종(원진·을자진·방울진·오방진·장사진)의 자리 모양은 [가정]
- **분위기**(3 조명) — 한낮·달밤·굿판·그림자 등 9가지 빛
- **대본에서 장면 나누기**(4 장면) — 대본을 붙여 넣으면 장면·대사·지문·등장인물로 나눈다. «1장»·«S#1»·«1-1»·«# 제목»·«프롤로그»에서 나누고, 대사는 «이름: 대사»로 읽는다. 대사 시간은 분당 300자 [가정]
- **장면판**(4 장면) — 장면마다 그림·대사·소리·메모. 인쇄/PDF
- **영상으로 저장**(4 장면) — 1080p·초당 30장 MP4. 가로·세로·정사각, 대사 자막, 넣어 둔 음악. 장면마다 각도를 기억시킬 수 있다
- **시안**(맨 위) — 무대를 통째로 40개까지 담아 두고 둘을 나란히 비교한다. 다른 시안·예시·파일을 열 때는 하던 작업이 저절로 담긴다(최근 20개). 이 브라우저에만 저장된다
- **네 자리에서 보기**(1 극장 ▸ 객석에 앉아 보기) — 앞·가운데·뒤·끝자리에서 동시에

### 함께 보기
- **공유**(맨 위 · 좁은 화면은 5 점검 맨 아래) — 무대·객석·평면·점검을 모은 그림 한 장, 보기 전용 링크(장면의 대사는 들어가고 대본 원문·시안·음악·연락처·장면판의 소리와 메모는 빠진다), 무대 파일
- **테크니컬 라이더**(더 보기) — 무대에서 자동으로 채운 한국어·영어 라이더. 워드/PDF

### 단계별로 자세히
- **1 극장** — 극장 선택 (처음엔 아르코 대극장이 열린다 · 목록에 없으면 «치수로 만들기»)
   - **이 공연을 다른 극장으로 옮기기** — 사람·세트·막·조명·장면을 통째로 옮기고 안 맞는 것을 알려 준다. «치수 그대로» / «무대에 맞춰»(간격만 줄임). «이 극장을 옮기기 전으로»로 되돌린다
- **2 무대 ▸ 사람·국악기·세트** 올리기 — 버튼 → 무대 클릭으로 놓고 끌어서 이동, R 돌리기, ⌘D(Ctrl+D) 복제, ⌘Z(Ctrl+Z)·«↶ 되돌리기». 놓은 것을 클릭하면 오른쪽 위 편집 카드
   - 배우: 키(1.0~2.1m)·성별·서기/앉기(책상다리)·옷 색
   - 국악기·전통 오브제·마이크 84종 + «편성 한 번에»(사물놀이 앉은반·판소리·산조·삼현육각·판굿 원진·**부채춤 군무**·**기악합주**). 부채춤은 대형을 바꾸며 춤추고 판굿은 원을 돌며 친다 — 평면도와 고른 사람은 «시작 자리»로 보인다. 움직임은 실제 안무·가락을 옮긴 것이 아니라 [가정]. 자료 `assets/gugak.json` (* = 치수 일부 추정)
   - 악기를 놓으면 **연주자가 바닥에 앉아 함께** 나온다(들고 치거나 메는 악기·큰 틀 북은 서서). 자리 = 방석 / 대나무 돗자리 / 의자, 연주자 없이 악기만 놓기도 된다
   - 병풍(산수·글씨·모란·십장생·일월오봉·책가도·묵죽·흰 무지), 2폭 가리개, 대발, 대자리·화문석·멍석
- **2 무대 ▸ 막·현수막** 무대미술 걸기(배튼 행잉) — 배경막·샤막·머리막·다리막·현수막·걸린 세트 판·매단 소품. 버튼 → 위에서 본 평면에서 배튼(파란 = 막·세트용, 주황 = 조명용) 클릭
   - 편집 카드: «내리기/끝까지 올리기», 아래 끝 높이, 크기, **그림 입히기**(도안·사진을 막에)
   - «끝까지 올리면 객석에서 보임/안 보임» — 가장 불리한 좌석의 눈에서 프로시니엄 윗선·머리막 아래 끝을 지나는 시선으로 계산(좌우는 무시)
   - 배튼 최고 높이는 자료가 없으면 «그리드 아래 1.2m» [가정]
- **3 조명** 켜 보기 — «기본 조명 자동 걸기»(무대 6구역 앞조명 + 뒷조명 3, 45°에 가까운 걸이 자동 선택) 또는 «+ 조명기 걸기»로 한 대씩. 종류·밝기·컬러 필터·포커스 → «공연처럼 보기». 빛 밝기는 화면용 상대값(조도 아님)
   - **워크 라이트**(L 키 · 무대 작업등)와 **객석등**(H 키)을 따로 켜고 끈다 · «공연처럼 보기» · 블랙아웃(B 키)
   - **무빙라이트 6대 걸기** → 모으기·부채꼴·좌우·원 그리기·물결·배우 따라가기·무늬·색·멈추기. 줌·포커스는 편집 카드에서
   - 팔로우 스팟 · 호리존트 · 헤이즈(빛줄기) · 주막 여닫기. 극장 보유 대수와 «보유보다 많이 걸었음» 경고(공개 장비 목록 기준, 분류 일부 [가정])
- **1 극장 ▸ 객석에 앉아 보기** 관객 채우기 — 관객 0~100%(앞줄부터 / 가운데부터 / 고르게). 객석 시점(3)에서 «이 자리 시야 재기» → 무대 바닥(배우 발)·얼굴 높이(1.5m) 표본 35점 중 몇 % 보이는지(앞사람 머리·단·난간·세트 가림 포함, 초록 = 보임 / 빨강 = 가림)
- **4 장면** 넘기기(큐) — 배우·세트 위치, 막 높이, 조명 밝기·색·포커스·줌·무늬·움직임, 워크 라이트·객석등, 주막을 «+ 지금 상태를 장면으로». «GO»(G 키)로 다음 장면까지 정한 초 동안 바뀐다. 장면은 자동저장·내보내기에 포함
   - 장면 사이에 서 있는 배우는 새 자리까지 **걸어서** 간다. 배우를 고르고 «길 찍기»로 지나갈 자리를 찍는다. 너무 빠르거나, 부딪히거나, 무대 밖이면 ⚠️ 가 뜬다
   - **이어서 보기**(P 키) — 처음부터 끝까지 시간대로 돌려 전체 길이를 본다. «음악 넣기» 뒤 «GO 찍기»를 누르고 들으면서 G 를 누르면 장면 길이가 음악에 맞춰진다(음악 파일은 이 브라우저에만 저장, 내보내기에 안 들어감)
- **5 점검** 내 공연에 맞나? — 세트 크기·필요 객석·조명 대수·매달 높이 → 극장별 ✅/⚠️/⛔ + 여유 치수 + 비교표 · **무대 마킹표**(바닥에 테이프 붙일 모서리 좌표와 축척 도면, A4·A3 인쇄)
- **1 극장 ▸ 도면 깔기**(고급): 도면 이미지 → 두 점 축척 → 무대 중앙 찍기
- 화면 아래 보기 단추: 평면(1) · 3D(2) · 객석 시점(3) · 걸어보기(4, W·A·S·D) · 객석 시점 빠른 버튼(맨 앞 가운데·한가운데·맨 뒤·앞쪽 맨 끝·2층 맨 앞)

## 실행
정적 파일이다. 아무 정적 호스팅(GitHub Pages 등)에 폴더째 올리거나, 로컬에서 `열기.command`(맥) 또는
`python3 -m http.server` 후 `http://localhost:8000/index.html`. (GLB 를 읽으므로 `file://` 로 직접 열면 극장 모델이 안 뜬다)

## 극장 (146곳 — 서울 68 · 인천 12 · 경기 63 · 에든버러 프린지 3)
좌석 = 모델 좌석(공식 좌석) · 가정 = 공개 자료에 없어 [가정]으로 둔 값의 수 · 조사 노트 `venues/<id>/조사.md`. 공개 도면·기술자료·사진으로 세운 것이라 실제와 다를 수 있다 — 대관 전 극장 기술팀과 확인한다.
다른 지역: [강원·충청](https://amomentlab.github.io/theater-preview-gangwon-chungcheong/) · [대구·경상·부산·울산](https://amomentlab.github.io/theater-preview-yeongnam/) · [전라·광주](https://amomentlab.github.io/theater-preview-honam/) · [제주](https://amomentlab.github.io/theater-preview-jeju/)

### 서울 (68곳)
- KT&G 상상마당 대치아트홀 · 강남구 — 좌석 416석(공식 422) · 가정 13건 · `sangsang_daechi`
- 강남 오유아트홀 (OU Art Hall) · 강남구 — 좌석 138석(공식 138) · 가정 6건 · `gangnam_oyu`
- 강남씨어터 (Gangnam Theater) · 강남구 — 좌석 232석(공식 232) · 가정 7건 · `gangnam_theater`
- 광림아트센터 BBCH홀 (Kwanglim Arts Center BBCH Hall) · 강남구 — 좌석 998석(공식 998) · 가정 17건 · `kwanglim_bbch`
- 백암아트홀 · 강남구 — 좌석 410석(공식 417) · 가정 4건 · `baekam`
- 코엑스아티움 우리은행홀 · 강남구 — 좌석 994석(공식 1004) · 가정 13건 · `coex_artium`
- 강동아트센터 대극장 한강 (Gangdong Arts Center Hangang) · 강동구 — 좌석 850석(공식 850) · 가정 15건 · `gangdong_hangang`
- 강동아트센터 소극장 드림 (Gangdong Arts Center Dreem) · 강동구 — 좌석 228석(공식 228) · 가정 13건 · `gangdong_dream`
- 강북문화예술회관 강북소나무홀(대공연장) · 강북구 — 좌석 577석(공식 583) · 가정 10건 · `gangbuk_main`
- 꿈의숲아트센터 퍼포먼스홀 (Dream Forest Arts Center Performance Hall) · 강북구 — 좌석 283석(공식 283) · 가정 10건 · `dreamforest`
- LG아트센터 서울 LG SIGNATURE 홀 · 강서구 — 좌석 1335석(공식 1335) · 가정 9건 · `lg_signature`
- LG아트센터 서울 U+ 스테이지 (LG Arts Center Seoul U+ Stage) · 강서구 — 좌석 365석(공식 365) · 가정 14건 · `lg_uplus`
- 관악아트홀 공연장 (Gwanak Art Hall) · 관악구 — 좌석 692석(공식 692) · 가정 7건 · `gwanak_arthall`
- 구로아트밸리 예술극장 (Guro Arts Valley Theater) · 구로구 — 좌석 579석(공식 579) · 가정 5건 · `guro_artvalley`
- 디큐브 링크아트센터 (D-CUBE LINK ARTS CENTER) · 구로구 — 좌석 1234석(공식 1234) · 가정 5건 · `dcube_link`
- 노원문화예술회관 대공연장 은행나무홀 (Nowon Arts Center Main Hall) · 노원구 — 좌석 550석(공식 550) · 가정 35건 · `nowon_main`
- 노원문화예술회관 소공연장 (Nowon Arts Center Small Hall) · 노원구 — 좌석 290석(공식 292) · 가정 2건 · `nowon_small`
- 동작 본동어울마당 아트홀 (Bondong Eoulmadang Art Hall) · 동작구 — 좌석 66석(공식 66) · 가정 10건 · `dongjak_bondong`
- 마포아트센터 아트홀맥 (Mapo Art Center Art Hall Mac) · 마포구 — 좌석 1004석(공식 1004) · 가정 13건 · `mapo_mac`
- 마포아트센터 플레이맥 (Mapo Arts Center PlayMac) · 마포구 — 좌석 197석(공식 201) · 가정 4건 · `mapo_playmac`
- 서강대 메리홀 소극장 (Sogang Univ. Mary Hall Black Box Theatre) · 마포구 — 좌석 94석(공식 94) · 가정 11건 · `maryhall_small`
- 서강대학교 메리홀 대극장 · 마포구 — 좌석 428석(공식 428) · 가정 13건 · `maryhall_main`
- 국립국악원 예악당 (National Gugak Center Yeakdang) · 서초구 — 좌석 658석(공식 658) · 가정 74건 · `gugak_yeakdang`
- 국립국악원 우면당 (National Gugak Center Umyeondang) · 서초구 — 좌석 231석(공식 231) · 가정 10건 · `gugak_umyeondang`
- 국립국악원 풍류사랑방 (National Gugak Center Pungnyu Sarangbang) · 서초구 — 좌석 130석(공식 130) · 가정 17건 · `gugak_pungnyu`
- 예술의전당 CJ 토월극장 (SAC CJ Towol Theater) · 서초구 — 좌석 1004석(공식 1004) · 가정 58건 · `sac_towol`
- 예술의전당 오페라극장 (Seoul Arts Center Opera Theater) · 서초구 — 좌석 2200석(공식 2200) · 가정 99건 · `sac_opera`
- 예술의전당 자유소극장 (Seoul Arts Center Jayu Theater) · 서초구 — 좌석 237석(공식 241) · 가정 23건 · `sac_jayu`
- 성수아트홀 (Seongsu Art Hall) · 성동구 — 좌석 350석(공식 350) · 가정 5건 · `seongsu_arthall`
- 소월아트홀 (Sowol Art Hall) · 성동구 — 좌석 520석(공식 520) · 가정 6건 · `sowol_arthall`
- 성북 꿈빛극장 (Kkumbit Theatre) · 성북구 — 좌석 324석(공식 324) · 가정 7건 · `seongbuk_kkumbit`
- 양천문화회관 대극장 (Yangcheon Cultural Center Main Theater) · 양천구 — 좌석 684석(공식 684) · 가정 5건 · `yangcheon_grand`
- 영등포아트홀 (Yeongdeungpo Art Hall) · 영등포구 — 좌석 526석(공식 526) · 가정 8건 · `ydp_arthall`
- 국립중앙박물관 극장 용 (Theater YONG) · 용산구 — 좌석 805석(공식 805) · 가정 6건 · `museum_yong`
- 노들섬 라이브하우스 (Nodeul Island Live House) · 용산구 — 좌석 456석(공식 456) · 가정 6건 · `nodeul_livehouse`
- 은평문화예술회관 공연장 (Eunpyeong Culture & Arts Center Main Hall) · 은평구 — 좌석 670석(공식 670) · 가정 35건 · `eunpyeong_main`
- CGV 대학로 6관 (조사 기반 모델 v4) · 종로구 — 좌석 141석(공식 141) · 가정 6건 · `cgv_daehakro_6`
- 대학로 TOM 1관 (Daehakro TOM Theater 1) · 종로구 — 좌석 335석(공식 335) · 가정 1건 · `tom_1`
- 대학로예술극장 대극장 (Daehakro Arts Theater Main Hall) · 종로구 — 좌석 458석(공식 458) · 가정 31건 · `daehakro_main`
- 대학로예술극장 소극장 (Daehakro Arts Theater Small Hall) · 종로구 — 좌석 132석(공식 132) · 가정 42건 · `daehakro_small`
- 두산아트센터 Space111 (Doosan Art Center Space111) · 종로구 — 좌석 100석(공식 100) · 가정 9건 · `doosan_space111`
- 두산아트센터 연강홀 (Doosan Art Center Yonkang Hall) · 종로구 — 좌석 620석(공식 620) · 가정 8건 · `doosan_yeongang`
- 상명아트홀 1관 (Sangmyung Art Hall 1) · 종로구 — 좌석 176석(공식 176) · 가정 6건 · `smu_arthall1`
- 서울돈화문국악당 (Seoul Donhwamun Traditional Theater) · 종로구 — 좌석 138석(공식 140) · 가정 12건 · `donhwamun`
- 세종문화회관 세종M씨어터 (Sejong M Theater) · 종로구 — 좌석 609석(공식 609) · 가정 11건 · `sejong_m`
- 세종문화회관 세종S씨어터 (Sejong Center S Theater) · 종로구 — 좌석 328석(공식 328) · 가정 22건 · `sejong_s`
- 세종문화회관 세종대극장 (Sejong Grand Theater) · 종로구 — 좌석 3022석(공식 3022) · 가정 17건 · `sejong_grand`
- 세종체임버홀 (Sejong Chamber Hall) · 종로구 — 좌석 443석(공식 443) · 가정 12건 · `sejong_chamber`
- 아르코꿈밭극장 (ARKO Kkumbat Theater) · 종로구 — 좌석 144석(공식 144) · 가정 7건 · `arko_kkumbat`
- 아르코예술극장 대극장 (ARKO Arts Theater Main Hall) · 종로구 — 좌석 600석(공식 600) · 가정 82건 · `arko_main`
- 아르코예술극장 소극장 (ARKO Arts Theater Small Hall) · 종로구 — 좌석 110석(공식 110) · 가정 24건 · `arko_small`
- 예스24아트원 1관 (구 대학로아트원씨어터 1관) · 종로구 — 좌석 345석(공식 393) · 가정 22건 · `artone_1`
- 예스24아트원 2관 · 종로구 — 좌석 250석(공식 293) · 가정 1건 · `artone_2`
- 예스24아트원 3관 · 종로구 — 좌석 165석(공식 165) · 가정 1건 · `artone_3`
- 홍익대 대학로아트센터 소극장 (Hongik Daehakro Art Center Black Box) · 종로구 — 좌석 150석(공식 150) · 가정 4건 · `hongik_small`
- 홍익대학교 대학로아트센터 대극장 · 종로구 — 좌석 694석(공식 702) · 가정 6건 · `hongik_main`
- 국립극장 달오름극장 (NTOK Daloreum Theater) · 중구 — 좌석 512석(공식 510) · 가정 28건 · `ntok_daloreum`
- 국립극장 하늘극장 (NTOK Haneul Theater) · 중구 — 좌석 621석(공식 627) · 가정 38건 · `ntok_haneul`
- 국립극장 해오름극장 (NTOK Haeoreum Grand Theater) · 중구 — 좌석 1221석(공식 1221) · 가정 54건 · `ntok_haeoreum`
- 국립정동극장 (Jeongdong Theater) · 중구 — 좌석 328석(공식 330) · 가정 5건 · `jeongdong`
- 국립정동극장 세실 (Jeongdong Theater CECIL) · 중구 — 좌석 231석(공식 231) · 가정 5건 · `jeongdong_cecil`
- 명동예술극장 (Myeongdong Theater) · 중구 — 좌석 545석(공식 547) · 가정 16건 · `myeongdong`
- 삼일로창고극장 (Samilro Changgo Theater) · 중구 — 좌석 50석(공식 50) · 가정 6건 · `samilro`
- 서울남산국악당 크라운해태홀 (Seoul Namsan Gugakdang Crown-Haitai Hall) · 중구 — 좌석 302석(공식 306) · 가정 7건 · `namsan_gugakdang`
- 서울영화센터 1관 · 중구 — 좌석 166석(공식 166) · 가정 9건 · `seoul_film_center_1`
- 서울영화센터 2관 · 중구 — 좌석 78석(공식 78) · 가정 6건 · `seoul_film_center_2`
- 충무아트센터 대극장 (Chungmu Arts Center Grand Theater) · 중구 — 좌석 1253석(공식 1253) · 가정 44건 · `chungmu_grand`
- 충무아트센터 중극장 블랙 (Chungmu Arts Center Black) · 중구 — 좌석 332석(공식 332) · 가정 20건 · `chungmu_black`

### 인천 (12곳)
- 남동소래아트홀 소래극장 (대공연장) · 남동구 — 좌석 703석(공식 703) · 가정 11건 · `namdong_sorae`
- 남동소래아트홀 스튜디오 제비 (Namdong Sorae Art Hall Studio Jebi) · 남동구 — 좌석 193석(공식 193) · 가정 9건 · `namdong_jebi`
- 인천문화예술회관 대공연장 (Incheon Culture & Arts Center Grand Hall) · 남동구 — 좌석 1310석(공식 1310) · 가정 25건 · `incheon_arts_grand`
- 인천문화예술회관 소공연장 (Small Hall, Incheon Culture & Arts Center) · 남동구 — 좌석 481석(공식 486) · 가정 8건 · `incheon_arts_small`
- 학산소극장 (Haksan Little Theater) · 미추홀구 — 좌석 114석(공식 114) · 가정 10건 · `michuhol_haksan`
- 부평아트센터 달누리극장 (Bupyeong Art Center Dalnuri Theater) · 부평구 — 좌석 323석(공식 323) · 가정 14건 · `bupyeong_dalnuri`
- 부평아트센터 해누리극장 (Bupyeong Arts Center Haenuri Theater) · 부평구 — 좌석 868석(공식 868) · 가정 15건 · `bupyeong_haenuri`
- 서해구문화회관 대공연장 (구 인천서구문화회관) · 서해구 — 좌석 742석(공식 742) · 가정 15건 · `seohae_main`
- 서해구문화회관 소공연장 (Seohae-gu Culture Center Small Hall) · 서해구 — 좌석 200석(공식 200) · 가정 26건 · `seohae_small`
- 청라블루노바홀 (Cheongna Blue Nova Hall) · 서해구 — 좌석 480석(공식 480) · 가정 15건 · `cheongna_bluenova`
- 아트센터인천 다목적홀 (Art Center Incheon Multipurpose Hall) · 연수구 — 좌석 338석(공식 338) · 가정 9건 · `artcenter_incheon_multi`
- 아트센터인천 콘서트홀 · 연수구 — 좌석 1727석(공식 1727) · 가정 16건 · `artcenter_incheon_concert`

### 경기 (63곳)
- 고양 어울림누리 별모래극장 · 고양시 — 좌석 366석(공식 366) · 가정 12건 · `goyang_eoulim_byeolmorae`
- 고양아람누리 새라새극장 (Goyang Aram Nuri Saerasae Theater) · 고양시 — 좌석 300석(공식 300) · 가정 15건 · `goyang_aram_saerasae`
- 고양아람누리 아람극장 (Goyang Aram Nuri Aram Theater) · 고양시 — 좌석 1887석(공식 1887) · 가정 19건 · `goyang_aram_theater`
- 고양아람누리 아람음악당 · 고양시 — 좌석 1449석(공식 1449) · 가정 14건 · `goyang_aram_concert`
- 고양어울림누리 어울림극장 (Goyang Oulim Nuri Oulim Theater) · 고양시 — 좌석 1279석(공식 1290) · 가정 59건 · `goyang_eoulim_theater`
- 과천시민회관 대극장 (Grand Hall, Gwacheon Citizens' Hall) · 과천시 — 좌석 929석(공식 929) · 가정 25건 · `gwacheon_grand`
- 과천시민회관 소극장 (Little Theater, Gwacheon Citizens' Hall) · 과천시 — 좌석 380석(공식 380) · 가정 19건 · `gwacheon_small`
- 광주시문화예술의전당 남한산성홀 (Gwangju Arts Center Namhansanseong Hall) · 광주시 — 좌석 1026석(공식 1038) · 가정 19건 · `gwangju_namhansanseong`
- 광주시문화예술의전당 맹사성홀 (Gwangju Arts Center Maengsasung Hall) · 광주시 — 좌석 270석(공식 270) · 가정 12건 · `gwangju_maengsasung`
- 구리아트홀 유채꽃소극장 (Guri Art Hall Yuchaekkot Small Theater) · 구리시 — 좌석 280석(공식 280) · 가정 2건 · `guri_yuchae`
- 구리아트홀 코스모스대극장 (Guri Art Hall Cosmos Grand Theater) · 구리시 — 좌석 600석(공식 600) · 가정 54건 · `guri_cosmos`
- 김포 통진두레문화센터 두레홀 (Tongjin Dure Culture Center Dure Hall) · 김포시 — 좌석 214석(공식 217) · 가정 7건 · `gimpo_tongjin`
- 김포아트홀 (Gimpo Art Hall) · 김포시 — 좌석 503석(공식 503) · 가정 10건 · `gimpo_arthall`
- 남양주 다산아트홀 (Dasan Arts Hall) · 남양주시 — 좌석 492석(공식 496) · 가정 22건 · `namyangju_dasan`
- 복사골문화센터 판타지아극장 (Bucheon Fantasia Theatre) · 부천시 — 좌석 202석(공식 181) · 가정 16건 · `bucheon_fantasia`
- 부천 복사골문화센터 아트홀 (Boksagol Cultural Center Arts Hall) · 부천시 — 좌석 531석(공식 531) · 가정 17건 · `bucheon_boksagol`
- 부천 오정아트홀 (Ojeong Art Hall) · 부천시 — 좌석 398석(공식 404) · 가정 11건 · `bucheon_ojeong`
- 부천시민회관 대공연장 (Bucheon Citizen's Hall Grand Performance Hall) · 부천시 — 좌석 1029석(공식 1041) · 가정 19건 · `bucheon_civic_grand`
- 부천시민회관 소공연장 (Bucheon Citizen’s Hall Small Hall) · 부천시 — 좌석 212석(공식 214) · 가정 12건 · `bucheon_civic_small`
- 부천아트센터 소공연장 (Bucheon Arts Center Arts Theater) · 부천시 — 좌석 304석(공식 304) · 가정 5건 · `bucheon_ac_small`
- 성남아트리움 대극장 (대강당) · 성남시 — 좌석 644석(공식 645) · 가정 14건 · `seongnam_atrium_grand`
- 성남아트리움 소극장 (Seongnam Atrium Small Theater) · 성남시 — 좌석 232석(공식 218) · 가정 8건 · `seongnam_atrium_small`
- 성남아트센터 앙상블시어터 (Seongnam Arts Center Ensemble Theater) · 성남시 — 좌석 384석(공식 378) · 가정 10건 · `seongnam_ensemble`
- 성남아트센터 오페라하우스 · 성남시 — 좌석 1808석(공식 1808) · 가정 20건 · `seongnam_opera`
- 경기아트센터 대극장 (Gyeonggi Arts Center Grand Theater) · 수원시 — 좌석 1539석(공식 1544) · 가정 12건 · `gg_artcenter_grand`
- 경기아트센터 소극장 (Gyeonggi Arts Center Small Theater) · 수원시 — 좌석 496석(공식 502) · 가정 14건 · `gg_artcenter_small`
- 수원SK아트리움 대공연장 (Suwon SK Atrium Grand Theater) · 수원시 — 좌석 950석(공식 950) · 가정 20건 · `suwon_sk_grand`
- 수원SK아트리움 소공연장 (Suwon SK Atrium Small Theater) · 수원시 — 좌석 296석(공식 300) · 가정 29건 · `suwon_sk_small`
- 안산문화예술의전당 별무리극장 (블랙박스) · 안산시 — 좌석 140석(공식 140) · 가정 14건 · `ansan_byeolmuri`
- 안산문화예술의전당 소극장 보노마루 (Ansan Bonomaru) · 안산시 — 좌석 149석(공식 149) · 가정 14건 · `ansan_bonomaru`
- 안성맞춤아트홀 대공연장 (Anseong Machum Art Hall Grand Theater) · 안성시 — 좌석 935석(공식 945) · 가정 13건 · `anseong_grand`
- 안성맞춤아트홀 소공연장 (Anseong Art Hall Small Theater) · 안성시 — 좌석 300석(공식 303) · 가정 7건 · `anseong_small`
- 안양아트센터 관악홀 · 안양시 — 좌석 1126석(공식 1126) · 가정 56건 · `anyang_gwanak`
- 안양아트센터 수리홀 (Anyang Art Center Suri Hall) · 안양시 — 좌석 382석(공식 382) · 가정 9건 · `anyang_suri`
- 여주 세종국악당 (Yeoju Sejong Gugakdang) · 여주시 — 좌석 392석(공식 392) · 가정 53건 · `yeoju_sejong_gugak`
- 연천수레울아트홀 대공연장 (Yeoncheon Sureul Art Hall Main) · 연천군 — 좌석 560석(공식 560) · 가정 10건 · `yeoncheon_grand`
- 오산문화예술회관 대공연장 (Osan Culture & Arts Center Grand Hall) · 오산시 — 좌석 800석(공식 800) · 가정 15건 · `osan_grand`
- 오산문화예술회관 소공연장 (Osan Culture & Arts Center Small Theater) · 오산시 — 좌석 207석(공식 207) · 가정 19건 · `osan_small`
- 경기아트센터 경기국악원 국악당 · 용인시 — 좌석 426석(공식 426) · 가정 14건 · `gg_gugakwon`
- 용인 처인홀 (용인시문예회관 처인홀, Cheoin Hall) · 용인시 — 좌석 626석(공식 626) · 가정 24건 · `yongin_cheoin`
- 용인문화재단 큰어울마당 (용인시평생학습관) · 용인시 — 좌석 542석(공식 542) · 가정 15건 · `yongin_keun`
- 용인문화재단 평생학습관 작은어울마당 (Yongin Jageun Eoulmadang) · 용인시 — 좌석 162석(공식 162) · 가정 5건 · `yongin_jageun`
- 용인포은아트홀 (Yongin Poeun Art Hall) · 용인시 — 좌석 1525석(공식 1525) · 가정 34건 · `yongin_poeun`
- 의정부예술의전당 소극장 (Uijeongbu Arts Center Small Theater) · 의정부시 — 좌석 218석(공식 218) · 가정 8건 · `uijeongbu_small`
- 파주 문산행복센터 대공연장 (Paju Munsan Community Center Arthall) · 파주시 — 좌석 429석(공식 429) · 가정 43건 · `paju_munsan`
- 파주 솔가람아트홀 (Paju Solgaram Art Hall) · 파주시 — 좌석 300석(공식 300) · 가정 13건 · `paju_solgaram`
- 파주 운정행복센터 공연장 (Unjeong Culture & Community Center Concert Hall) · 파주시 — 좌석 536석(공식 536) · 가정 13건 · `paju_unjeong`
- 평택 남부문화예술회관 대공연장 (Pyeongtaek South Arts Center Grand Hall) · 평택시 — 좌석 606석(공식 610) · 가정 62건 · `pyeongtaek_south_grand`
- 평택 남부문화예술회관 소공연장 (Pyeongtaek Southern Arts Center Small Hall) · 평택시 — 좌석 198석(공식 198) · 가정 26건 · `pyeongtaek_south_small`
- 평택 북부문화예술회관 대공연장 (Pyeongtaek North Art Center Grand Hall) · 평택시 — 좌석 631석(공식 638) · 가정 9건 · `pyeongtaek_north_grand`
- 평택 북부문화예술회관 소공연장 (Pyeongtaek North Arts Center Small Hall) · 평택시 — 좌석 256석(공식 259) · 가정 28건 · `pyeongtaek_north_small`
- 평택 서부문화예술회관 대공연장 (Pyeongtaek Seobu Arts Center Grand Hall) · 평택시 — 좌석 776석(공식 776) · 가정 16건 · `pyeongtaek_west_grand`
- 평택아트센터 대공연장 (Pyeongtaek Arts Center Grand Theater) · 평택시 — 좌석 1318석(공식 1318) · 가정 15건 · `pyeongtaek_artcenter_grand`
- 평택아트센터 소공연장 (Pyeongtaek Arts Center Small Theater) · 평택시 — 좌석 301석(공식 305) · 가정 15건 · `pyeongtaek_artcenter_small`
- 한국소리터 지영희홀 (Ji Yeong-Hee Hall, Korea SORITER Arts Center) · 평택시 — 좌석 551석(공식 557) · 가정 10건 · `pyeongtaek_soriter_jiyounghee`
- 포천반월아트홀 대극장 (Pocheon Banweol Art Hall Main Theater) · 포천시 — 좌석 910석(공식 910) · 가정 10건 · `pocheon_banwol_grand`
- 포천반월아트홀 소극장 (Pocheon Banweol Art Hall Little Theater) · 포천시 — 좌석 224석(공식 227) · 가정 8건 · `pocheon_banwol_small`
- 하남문화예술회관 검단홀 · 하남시 — 좌석 911석(공식 911) · 가정 16건 · `hanam_geomdan`
- 하남문화예술회관 아랑홀 (Hanam Arts Center Arang Hall) · 하남시 — 좌석 355석(공식 355) · 가정 14건 · `hanam_arang`
- 동탄복합문화센터 반석아트홀 (Banseok Art Hall) · 화성시 — 좌석 537석(공식 545) · 가정 7건 · `hwaseong_banseok`
- 유앤아이센터 화성아트홀 (Hwaseong Art Hall) · 화성시 — 좌석 678석(공식 678) · 가정 16건 · `hwaseong_arthall`
- 화성 모두누림센터 누림아트홀 (Nurim Art Hall) · 화성시 — 좌석 360석(공식 360) · 가정 8건 · `hwaseong_nurim`
- 화성예술의전당 대공연장 동탄아트홀 (Hwaseong Art Center Grand Performance Hall) · 화성시 — 좌석 1449석(공식 1450) · 가정 17건 · `hwaseong_hac_dongtan`

### 에든버러 프린지 (3곳)
- 댄스베이스 1 (Assembly @ Dance Base, Dance Base One) — 좌석 72석(공식 72) · 가정 13건 · `edin_dancebase1`
- 더스페이스 니드리 로어 (theSpace @ Niddry St, Lower Theatre) — 좌석 121석(공식 120) · 가정 29건 · `edin_niddry_lower`
- 플레전스 킹 돔 (Pleasance KingDome, Edinburgh) — 좌석 174석(공식 174) · 가정 15건 · `edin_kingdome`

- 에든버러 3곳은 **8월 프린지 임시 배치** 기준이다. 해마다 바뀔 수 있다.

## ⚠️ 고지
- 모델은 **실측이 아니다.** 공개 자료로 만든 추정 모델이며, 화면의 **(가정)·\*** 는 출처 없는 추정치다.
- 대관 결정 전 반드시 극장 대관·기술 담당에게 최신 도면·장비 목록을 받아 확인할 것.
- 극장 이름·자료의 권리는 각 극장에 있다. 이 도구는 비공식이며 극장과 무관하다.

## 출처·라이선스
- **코드**(index.html 등): MIT — `LICENSE`
- **직접 만든 모델·극장 모델·그림**: CC BY 4.0 — `LICENSE-ASSETS.md`. **AI로 만든 에셋은 예외**(아래 표시한 것): 이 앱과 함께 쓰는 것만 허용, AI 학습에 쓰기 금지
- 텍스처: Poly Haven·ambientCG — CC0 (`textures/CREDITS.md`). **예외: CGV 6관 모델 내장 이미지는 제작자가 Higgsfield 로 생성한 AI 이미지, 좌석은 Meshy 생성 메시 (CC0 아님)**
- 국악기·오브제 모델: 직접 제작(블렌더). **탈 3종·어·나각 모델과 병풍(글씨 제외)·북 용 그림은 AI 생성(Higgsfield) — 실존 유물의 복제가 아님, CC0 아님**
- 공연자 모델 5종: **AI 생성(참고 그림 Higgsfield, 입체 Meshy) 뒤 블렌더에서 뼈대 작업 — 실존 인물이 아님, CC0 아님.** 복색 세부와 장단 움직임은 가정
- 3D 라이브러리: three.js r160 (MIT, `vendor/three/LICENSE`) — 묶음에 포함, 인터넷 없이 동작
- 극장 자료: 각 극장 공식 기술자료·도면(대관 안내 공개본), 공식 사진 — `venues/<극장>/조사.md` 에 항목별 출처
- 품질 기준·검증 기록은 공개 저장소에 넣지 않았다(내부 작업 문서)
