# 스포츠산업연구소 공식 홈페이지 (GitHub Pages 이전용 새 버전)

기존 닷홈 사이트(`https://sportslab.dothome.co.kr`)의 메뉴와 실제 내용을 승계하고, `downloads/aquatika-brand-landing`의
디자인 톤(오프화이트 `#f7f3ec` · 딥 오션 네이비 `#0f2d46` · 제주 아쿠아 틸 `#1d8a99` · 샌드 앰버 `#d99b43`)과
Pretendard Variable 자체 서브셋 폰트를 계승한 **단일 정적 페이지**입니다.
프레임워크·외부 CDN·외부 스크립트 없이 이 폴더만 그대로 올리면 동작합니다.

**배포 위치**: https://myounguk.github.io/sportslab-official/ (GitHub 공개 저장소 `myounguk/sportslab-official`, `main` 브랜치 루트, GitHub Pages). 커스텀 도메인 `sports-lab.kr` 연결됨(`CNAME`, HTTPS 강제).

## 구성

```
sportslab-official/
├── index.html                  # 전체 페이지 (HTML + CSS + JS 인라인, 약 225KB)
├── robots.txt                  # Sitemap: https://sports-lab.kr/sitemap.xml
├── sitemap.xml                 # https://sports-lab.kr/ (lastmod 2026-12-24)
├── fonts/
│   └── PretendardVariable.woff2   # 페이지에 등장하는 모든 문자 + ASCII·기호 서브셋(663자, 약 132KB, OFL)
├── images/
│   ├── logo-sportslab.png      # 공식 로고 ① 스포츠산업연구소(Sports Industry Lab) — 512×512, 투명 PNG
│   ├── logo-underwater.png     # 공식 로고 ② AQUATIKA · Under Water LAB — 512×512, 투명 PNG(물개 몸통 흰색 유지)
│   ├── logo-padi.png           # PADI 공식 로고(IMG_0653) — 512×555, 투명 PNG(바깥 흰 배경만 투명화)
│   ├── logo-padi-60.png        # PADI 60주년 엠블럼(IMG_0654, 1966–2026) — 512×503, 투명 PNG
│   ├── logo-scubaholic.png     # 공식 로고 ③ SCUBAHOLIC Diving — 512×512, 투명 PNG(물개 몸통 흰색 유지)
│   ├── favicon.png             # 64×64 (logo-sportslab 파생)
│   ├── apple-touch-icon.png    # 180×180 흰 배경 풀블리드 정사각 패딩
│   ├── aquatika-video-poster.jpg  # 동적 수중운동 영상 포스터 (1280×720)
│   ├── current-video-poster.jpg   # 수중 조류발생기 영상 포스터 (1280×720)
│   ├── scuba-pool-video-poster.jpg # 수영장(제한수역) 스쿠버 교육 포스터 (1280×720)
│   ├── scuba-video-poster.jpg     # 제주 바다(개방수역) 스쿠버 교육 포스터 (1280×720)
│   ├── scuba-sardine-video-poster.jpg # 스쿠버홀릭 대표영상(정어리 떼·하트 포즈) 포스터 (1280×720, 13.6초 영상의 4.6초 장면)
│   ├── aquatika-hero-bar-poster.jpg # AQUATIKA 대표영상(부력 바 2개 수중운동) 포스터 (1280×720, 8.7초 영상의 3.5초 장면)
│   ├── tour-global-short-poster.jpg # 해외 투어 숏폼(리조트 풀장 도미노 점프) 세로 포스터 (720×1280)
│   ├── scuba-sign-short-poster.jpg # 수중 수어 숏폼(물속에서 양손으로 수어 대화) 세로 포스터 (406×720)
│   ├── dome-exterior.jpg       # 서귀포 본점 야외 아치형 돔 풀 3D 도면 외관 (1200×960) — 히어로·3D 갤러리
│   ├── dome-cutaway.jpg        # 지붕을 연 컷어웨이 3D 도면 (1200×960)
│   ├── dome-inside.jpg         # 수조 내부·입수 사다리·수중 조류발생기 3D 도면 (1200×960)
│   ├── real-dome-pool.jpg      # 실제 본점 투명 아치형 돔·수조 사진 (2026-12-24 사용자 제공 IMG_5217 크롭, 1200×675)
│   ├── real-dome-gear.jpg      # 실제 본점 데크 입구·POOL RULES·부력 도구 사진 (IMG_6073 크롭, 1200×675)
│   ├── real-dome-night.jpg     # 실제 본점 조명 아래 맑은 수조 사진 (IMG_7040 크롭, 1200×675)
│   ├── real-lounge.jpg         # 실제 본점 상담·라운지 사진 (기존 닷홈 /umap, 1200×676) — 현재 페이지 미사용·보관
│   ├── program-child.jpg       # 아동 수중운동 사진 (기존 닷홈 /under1 업로드, 600×400)
│   ├── program-adult.jpg       # 성인 재활 운동 사진 (기존 닷홈 /under1 업로드, 600×400)
│   ├── scuba-pool.jpg          # 스쿠버 연습 현장 사진 (기존 닷홈 /company3 업로드, 550×534)
│   ├── tour-beomseom.jpg       # 서귀포 범섬 펀다이빙 대표 사진 (사용자 제공 IMG_9623, 협곡 빛줄기·다이버, 세로 원본을 16:9로 크롭·1200×675 최적화)
│   ├── tour-wreck.jpg          # 제주 난파선 투어 대표 사진 (사용자 제공 IMG_9624, 선체 옆 다이버 2인, 1200×675)
│   ├── tour-bali.jpg           # 발리 다이빙 대표 사진 (사용자 제공 IMG_7329, 야자수 리조트 풀장 단체 뒷모습, 얼굴 미노출, 1200×675)
│   ├── tour-bali-map.jpg       # 발리 뚤람벤 U.S.A.T. Liberty 난파선 수심도 안내판 (사용자 제공 IMG_7293, 1200×675)
│   └── partner.jpg             # 파트너 모집 연출 이미지 (aquatika-brand-landing에서 복사)
├── videos/
│   ├── aquatika-motion.mp4     # AQUATIKA 동적 수중운동 쇼케이스 (1280×720, 9.0초, 무음 루프)
│   ├── aquatika-current.mp4    # 수중 조류발생기 트레이닝 쇼케이스 (1280×720, 13.9초, 무음 루프)
│   ├── aquatika-hero-bar.mp4   # AQUATIKA 대표영상 — 부력 바 2개 수중운동 (1280×720, 8.7초, 무음 루프, 2.54MB)
│   ├── scuba-pool.mp4          # 수영장(제한수역) 스쿠버 교육 쇼케이스 (1280×720, 9.9초, 무음 루프)
│   ├── scuba-ocean.mp4         # 제주 바다(개방수역) 스쿠버 교육 쇼케이스 (1280×720, 12.1초, 무음 루프)
│   ├── scuba-sardine.mp4       # 스쿠버홀릭 대표영상 — 정어리 떼 한가운데 하트 포즈 (1280×720, 13.6초, 무음 루프, 3.69MB)
│   ├── tour-global-short.mp4   # 해외 투어 숏폼 — 리조트 풀장 도미노 점프 (720×1280 세로 9:16, 10.4초, 무음 루프, 3.26MB)
│   └── scuba-sign-short.mp4    # 수중 수어 숏폼 — 물속에서 양손으로 수어 대화 (406×720 세로 9:16, 17.4초, 무음 루프, 1.14MB)
└── README.md
```

## 페이지 구성 (메뉴 100% 승계)

- **고정 헤더**: 공식 로고 `logo-sportslab.png` + `스포츠산업연구소` 워드마크(서브 `SPORTS LAB · SCUBAHOLIC JEJU`) · `연구소 소개` · `AQUATIKA` · `스쿠버홀릭` · `파트너 모집` · `찾아오는 길` · `카톡 상담` 버튼 · 모바일 햄버거 메뉴 · 헤더 하단 3px 스크롤 진행 바
- **브랜드 탭 바(고정 `nav.brand-tabs#brandTabs`)**: 헤더 아래 sticky로 붙는 큰 3개 탭 — `🤿 스쿠버홀릭`(기본) · `💧 AQUATIKA` · `🏛️ 연구소`. 누른 탭의 구역만 표시하고 나머지는 `hidden`(DOM 유지), 히어로·찾아오는 길/문의(`#map`)·푸터는 공통. URL 해시 `#scuba` · `#aqua` · `#lab` 연동.
- **Hero**: `물속에서 찾는 새로운 삶의 가능성, 스포츠산업연구소` + `dome-exterior.jpg` + 신뢰 배지 4개(`25℃ 돔형 히팅풀` · `수중 조류발생기` · `스포츠바우처 가맹` · `민간자격 발급기관`) + CTA(`카카오톡 상담하기`, `프로그램 둘러보기`)
- **연구소 소개 `#company`**
  - **브랜드 패밀리 3종 스트립(BRAND FAMILY)**: `스포츠산업연구소`(Sports Industry Lab · 본원·연구·민간자격) / `AQUATIKA · Under Water LAB`(수중운동·발달장애·수중재활) / `SCUBAHOLIC Diving`(PADI 교육·투어·제주점) — 각 카드 클릭 시 `#company` / `#aquatika` / `#scubaholic`으로 이동
  - 소개 · 팩트 4 · 대표 카드(이명욱, PADI #491930 · 연구·활동 포함) · 미션·비전·핵심가치 · 두 센터 · 회사 연혁(2019~2026) · 강사 소개(`이명욱 대표 직강` 안내 + JIHYO HYEON, 김종윤 2장) · 스포츠강좌이용권 2종
  - **민간자격 발급기관(PQI)**: 수중운동지도사 — `제2023-000139호` / 심리운동지도사 — `제2024-000051호` + 각주(`자격기본법` 제17조, 한국직업능력연구원 정식 등록, 국가공인자격 아님) + **인증서·e-card 예시(SAMPLE) 카드 2장**(원본 사진·이름·생년월일·발급번호·직인 미사용, HTML/CSS 목업 + 대각선 `SAMPLE` 워터마크)
- **AQUATIKA `#aquatika`**: 공식 로고 원형 배지 + 섹션 헤드 → 상단 서브 링크 8개(… `교육 프로그램` · `실시간 예약` · `시설·안전 안내` · `예약·상담 신청`) → **2열 영상 쇼케이스**(`AQUATIKA 동적 수중운동` / `수중 조류발생기 트레이닝`, 모바일 1열, 재생·일시정지 토글) → 수중운동 소개 · 실제 시설(핵심 특징 4 + 3D 갤러리 3 + 실제 사진 3) · 동적 수중운동·재활 4카드 · 영유아·아동 3단계 · 교육 프로그램 6종 → 진행 4단계 · 시설·안전 안내 → **`예약 · 상담 신청` 통합 카드 `#aquatika-booking`**(카드 1개: 배지 `스포츠강좌이용권 · 장애인스포츠강좌이용권 회원 전용 (1:1 단독 / 1:3 소그룹)` · 제목 `회당 50분 · 평가–맞춤 설계–기록 기반 피드백으로 안전하게 진행합니다` · 버튼 3개 `실시간 예약하기 →` https://myounguk.github.io/aqua/ 새 탭(앰버 강조) → `카톡 상담하기` → `전화 · 문자 상담 신청`(모달) · 아래 안내 1줄 · `상담 시 알려 주시면 좋은 항목` 칩 19개). 상단 서브 링크 8개(`실시간 예약` → `#aquatika-booking` 통합 카드 직행 · `예약·상담 신청` → `#aquatika-reserve`)
- **스쿠버홀릭 `#scubaholic`** — 방문자 시선 순서: 공식 로고 원형 배지 + 섹션 헤드 → 상단 서브 링크 6개 → **대표영상 `#scubaSardineVideo`**(정어리 떼 한가운데 하트 포즈, 16:9 카드 · `자동재생·무한루프·무음·playsinline`, 재생/일시정지 토글 `#scubaSardineVideoToggle`) → **2열 영상 쇼케이스**(`수영장(제한수역) 스쿠버 교육` / `제주 바다(개방수역) 스쿠버 교육`, 모바일 1열) → **① 스쿠버홀릭 제주는 어떤 곳인가요?**(Safety First·Expertise·Experience 3카드 · `scuba-pool.jpg` · 신뢰 포인트 4 · 서비스 4) → **② PADI란? 그리고 교육 과정**(PADI·60주년 엠블럼 배지 2종 + `PADI 공식 교육 커리큘럼 · #491930` + PADI 소개 패널 + 통계 4(아이콘·카운트업) + 흐름 화살표 로드맵 + 스페셜티 4종 + 장애인 스킨스쿠버) → **③ 국내·외 투어**(대표 사진 3장: 서귀포 범섬 펀다이빙 · 제주 난파선 투어 · 발리 다이빙) & **세로 숏폼 2열(`.tour-short-grid`)**(PC 2열 중앙 대칭 · ≤767px 1열 스택: `해외 투어 숏폼 #tourShortVideo` `리조트 풀장, 도미노 점프` + `수중 수어 숏폼 #scubaSignShortVideo` `수중 수어, 손으로 대화`) & **장비 렌탈 및 안내** → **④ 「등록·예약 후 바로 쓰는 스쿠버홀릭 도구」** 컴팩트 3칩 → 상담 안내
  - `PADI 학생기록·동의서` → https://myounguk.github.io/padi-student/ (KO/EN)
  - `SCUBA 투어 동의서` → https://myounguk.github.io/scuba-tour/ (KO/EN)
  - `제주 바람·파도·물때` → https://myounguk.github.io/jeju-wind/
- **AQUATIKA 창립 파트너 1기 `#partner`**: 네이비 핵심 섹션 — 본점(25℃ 돔형 히팅풀) vs 지역 파트너(대관 시설 수온 예: 실내 온수풀 30~33℃ 등) 구분, 모집 대상 3유형, 필수 자격 4, 창립 1기 멤버십 구조 안내(금액 미표시 · 상담 후 개별 안내), 법률 검토 각주
- **찾아오는 길 & 문의 `#map`**: 주소 `제주 서귀포시 막숙포로 42-4 1층`, 전화/문자 `010-2103-0966`(`tel:`/`sms:` + 복사 모달), 카카오톡 상담, 네이버지도/카카오맵, FAQ 7문항, 공식 채널, 하단 CTA 밴드
- **푸터**: **흰 라운드 배지 안 공식 로고 3종 가로 배치**(스포츠산업연구소 · AQUATIKA · Under Water LAB · SCUBAHOLIC Diving) + 사이트맵 · 연락처 · 운영 정보

### 공식 로고 3종 처리 (2026-12-24)
- 원본은 흰 배경 JPG/PNG. **가장자리에서 flood-fill로 바깥 흰 배경만 투명화**하고, 경계 안티앨리어싱은 white→alpha 언프리멀티플라이로 부드럽게 처리 → 물개 몸통·원형 내부의 흰색은 원본 그대로 유지.
- AQUATIKA 수중운동 로고는 사용자 최종 선택에 따라 **새 물개 시안(`downloads/aquatika-seal-logo-draft.png`, 보존)**을 원본으로 사용.
- 배치: 헤더(logo-sportslab) · `#company` 브랜드 패밀리 3종 · `#aquatika`/`#scubaholic` 원형 배지 · 푸터 3종 · favicon/apple-touch-icon.
- 생성 스크립트: `work/sportslab-official-source/make_logos.py` (원본 `attachments/`는 사이트 폴더에 복사하지 않음).

### PADI 엠블럼 · 시각 요소 (2026-12-24)
- **`images/logo-padi.png`** ← `attachments/2026-12-24/IMG_0653-790e8222ee2e4925a0b5b31964d14e42.jpg`(IMG_0652 체크무늬 스크린샷은 사용 안 함): 바깥 흰 배경만 가장자리 flood-fill 투명화, 지구본 내부 흰 격자·다이버 윤곽은 불투명 유지 → 512×555 RGBA.
- **`images/logo-padi-60.png`** ← `IMG_0654-c2fb36a239534cf9b1b544efd3a0607f.jpg`(PADI 60 · 1966–2026 · SEEK ADVENTURE · SAVE THE OCEAN): 바깥 흰 배경만 transparent, 지구본 흰 격자선이 배경과 닿아 투명화되지 않도록 지구본 보호 원(중심 602,919 · 반지름 167px) 내부 흰색 불투명 유지 → 512×503 RGBA.
- 생성 스크립트: `work/sportslab-official-source/make_padi_logo.py` (3종 배경 프리뷰 `padi-logo-preview.png`).
- `#scubaholic-courses` 제목: 흰 라운드 배지 2개(PADI·60주년)를 나란히 두고 그 옆에 `PADI 공식 교육 커리큘럼 · #491930` 칩 + 제목 + 부제. 모바일(≤640)은 배지 위·제목 아래.
- 통계 4카드: 미니멀 SVG 아이콘(`i-pin` 센터·리조트 / `i-users` 전문 회원 / `i-award` 공인 다이버 / `i-shield` 교육 표준).
- 로드맵: STEP 카드 사이 흐름 화살표 배지(PC 가로 `→`, ≤1080px 세로 `↓`), STEP 01/02/03 배지 색상 계단(틸→딥틸→네이비).

### 강사 소개 3인 (2026-12-24)
- **이명욱**: 기존 약력 유지 + `겸직`에 영남대학교 사범대 특수체육교육학과 겸임교수 · 제주특별자치도 체육회 이사 추가(대표 소개 카드에도 반영).
- **김종윤**(`KIM JONG YOON`) 신규 — 스포츠산업연구소 매니저 · 영남대학교 석사(특수체육전공) · 스포츠테이핑 1급 · 수중운동지도사 1급 · 수중심리운동지도사 1급 · 스포츠마사지사.
- 카드 상단 이니셜 아바타 배지(ML · JH · KJY)로 통일. PC 3열 / ≤1080px 태블릿 2열(세 번째 카드 한 줄 전체) / ≤640px 모바일 1열.

### 문구·치수·중복·비용 정리 (2026-12-25)
- **수온 `약` 제거**: `약 25℃` / `25℃ 안팎`을 메타·JSON-LD·히어로 배지·오비·시설 설명·시설 특징 카드·파트너·찾아오는 길·FAQ·푸터에서 모두 `25℃`로 통일 (`약 25`·`25℃ 안팎`·`안팎` 0건).
- **수영장 세부 치수 제거**: `7.5×4.0×1.5m` · `9.0×5.0×5.0m`를 시설 리드·스펙 카드·컷어웨이 alt/캡션·찾아오는 길·메타/JSON-LD에서 모두 빼고, 시설 4카드를 `야외 아치형 돔 풀` / `히팅 수온 25℃` / `수중 조류발생기` / `소수 정원 전용`으로 정리.
- **이명욱 강사 카드 중복 제거**: 회사소개 대표 카드(`#director`)에 약력·연구·활동을 한 번만 남기고, 강사 소개에서는 이명욱 카드를 빼 JIHYO HYEON·김종윤 2장 2열 대칭으로 정리(`이명욱 대표 직강 · 지도진` 안내 + `대표 약력 보기` 앵커).
- **파트너 금액·손익 시뮬레이션 제거**: `120만 원`·`180만 원`·`연 30만 원`·`연 60만 원`·`100% 독립 귀속`·월 매출/순익 시뮬레이션을 모두 지우고, `창립 파트너 1기 (선착순 5명) — 상담 후 개별 안내` · `인증·운영 멤버십 (Basic / Pro) — 커리큘럼·웹앱 구성에 따라 맞춤 협의` · `수강료 운영 — 지점별 자율 운영 (세부 조건 협의)` 3항목 구조로 정리. 하단 카톡·전화 상담 버튼 유지.
- 폰트 서브셋 재생성(`chars-v6.txt`, 654자, 새 글자 `므·징·황·깁·뚤·롭·벤·살·암·옆·곡·뒷·루·쏟·앉·엄·엣·헤` 포함): `index.html` 등장 문자 대비 cmap 누락 0건. (2026-12-25 예약 카드 통합에서 `겨` 추가 → `chars-v7.txt`, 655자)

### AQUATIKA 예약 카드 1개로 통합 (2026-12-25)
- `#aquatika` 교육 프로그램 아래에 있던 별도 `aside.booking-card#aquatika-booking`(`수중운동 실시간 예약` 단독 카드, v5)을 **제거**하고, `예약 · 상담 신청` `.reserve-card`에 **`id="aquatika-booking"`**을 부여해 예약 카드를 1개로 통합했습니다. (CSS `.booking-card`·`.booking-k`·`.booking-sub`·`.booking-note`·`.booking-cta`, 반응형 규칙, reveal 선택자도 함께 정리)
- 통합 카드 구성: ① 작은 배지 1줄 `스포츠강좌이용권 · 장애인스포츠강좌이용권 회원 전용 (1:1 단독 / 1:3 소그룹)`(달력 아이콘) ② 제목 `회당 50분 · 평가–맞춤 설계–기록 기반 피드백으로 안전하게 진행합니다` ③ 버튼 3개 — `실시간 예약하기 →`(앰버 강조, https://myounguk.github.io/aqua/, `target="_blank" rel="noopener noreferrer"`, PC 좌측 열 전체 폭·태블릿/모바일 자동 폭) → `카톡 상담하기`(반투명 보조 버튼) → `전화 · 문자 상담 신청`(기존 `data-open-modal data-mode="aquatika"` 모달 유지) ④ 아래 안내 1줄 `사전 등록 바우처 회원은 실시간 예약에서 바로 신청, 처음 상담이 필요하시면 아래 항목을 눌러 편하게 남겨 주세요.` ⑤ 기존 `상담 시 알려 주시면 좋은 항목` 칩 선택기 19개 그대로 유지.
- 섹션 제목 부제를 `실시간 예약 · 상담 후 일정이 확정됩니다`로 바꾸고, 상단 서브 링크 `실시간 예약`(`#aquatika-booking`)이 통합 카드 상단으로 바로 이동합니다.
- 새 안내 문구에 들어간 `겨`가 서브셋에 없어 `fonts/PretendardVariable.woff2`를 `chars-v7.txt`(655자)로 재생성했습니다(`pyftsubset Pretendard.full.woff2 --text-file=chars-v7.txt --flavor=woff2 --layout-features='*'`, 133,268→133,340바이트).
- **`바드라가즈링` / `Bad Ragaz` 전체 제거**: 영상 aria-label·캡션·동적 수중운동 카드·3단계 아쿠아티카 카드(제목·불릿·각주)·파트너 본점 설명·FAQ에서 모두 빼고 `AQUATIKA 동적 수중운동 · 수중재활` · `부력·저항 기반 능동 수중운동·재활` · `수중 조류발생기 활용 유영·근력·밸런스 트레이닝` 표현으로 다듬음 (`바드라`·`Bad Ragaz` 0건).
- **`오키나와 다이빙` → `발리 다이빙`**: `인도네시아 발리 · 누사페니다 / 뚤람벤 등` 소개로 교체. `만타 10마리 떼` 과장 문구와 확정 날짜·가격 없이 기존 4항목(지역/기간/권장 레벨/포함) 구조 유지 (`오키나와`·`Okinawa` 0건).
- **투어 3카드 대표 사진(실제 사진)**: 사용자가 보낸 실사진으로 교체 — `tour-beomseom.jpg`(IMG_9623 범섬 협곡·빛줄기, 세로 원본을 16:9로 크롭해 빛줄기와 다이버가 함께 보이게) · `tour-wreck.jpg`(IMG_9624 선체 옆 다이버 2인) · `tour-bali.jpg`(IMG_7329 발리 풀장 단체 뒷모습, 얼굴 미노출) + 발리 카드 하단에 `tour-bali-map.jpg`(IMG_7293 뚤람벤 U.S.A.T. Liberty 수심도) 스트립. 전부 1200×675 JPEG로 경량화.

### 실제 시설 사진 교체 (2026-12-24)
- 사용자가 보낸 현재 돔형 풀 사진 3장(세로 원본을 가로 전체 × 16:9로 크롭, 1200×675 JPEG 최적화)으로 `A`·`B`·`C` 3장을 현재 실제 풀장 사진으로 통일.
  - A `real-dome-pool.jpg` ← `IMG_5217` (낮, 투명 아치 돔과 푸른 하늘·에메랄드 수조, y0=780 중앙-하단 균형 크롭) — “하늘이 열리는 아치형 돔 풀”
  - B `real-dome-gear.jpg` ← `IMG_6073` (원목 데크 입구·POOL RULES 안내판·수조·부력 도구, y0=820) — “데크 입구와 안전 안내”
  - C `real-dome-night.jpg` ← `IMG_7040` (조명 아래 맑고 푸른 수조와 반짝이는 아치 천장, y0=700) — “조명 아래 맑은 수조”
- `#map` 찾아오는 길 지점 카드 사진(`real-dome-pool.jpg`)도 새 사진으로 자동 교체. 예전 상담·대기 라운지 사진(`real-lounge.jpg`)은 파일만 보관(현재 페이지 미사용).
- 생성 스크립트: `work/sportslab-official-source/make_pool_photos.py` (원본 `attachments/2026-12-24/`는 사이트 폴더에 복사하지 않음).

### 큰 3개 브랜드 탭 전환 (2026-12-29)
- 상단 고정(sticky) 탭 바 `nav.brand-tabs#brandTabs` — 헤더 바로 아래(`top:var(--header-h)`, `margin-top:var(--header-h)`, `z-index:95`)에 `🤿 스쿠버홀릭`(기본) · `💧 AQUATIKA` · `🏛️ 연구소` 3개 큰 버튼(`min-height:50px`, 활성 탭은 네이비→틸 그라디언트 + 흰 글씨 고대비, 비활성은 흰 바탕). 열 비율 1.15 : 1.35 : 1(글자 길이에 맞춤), 글자 PC 17px · ≤640px `clamp(13px,4.1vw,16px)`, ≤360px 컨테이너 좌우 12px·간격 5px. 탭 바 높이 PC 68px(`--tabs-h:68px`) · 모바일 66px.
- 탭↔구역: `scuba` → `section#scubaholic` / `aqua` → `section#aquatika` + `section#partner` / `lab` → `section#top`(연구소 히어로) + `section#company` + `section#map`. 공통: 푸터. 2026-12-29 후속 개편으로 스포츠산업연구소 인트로 히어로(`section.hero#top`)를 공통 노출에서 `data-tabpanel="lab"`(연구소 탭) 최상단으로 옮겨, 세 탭 모두 탭 바 바로 아래에서 각자의 첫 장면(스쿠버홀릭 정어리 대표영상 / AQUATIKA 부력 바 대표영상 / 연구소 히어로)으로 시작한다. 비활성 구역은 DOM에서 지우지 않고 `hidden` 속성만 토글(`[data-tabpanel][hidden]{display:none!important}`) → 검색엔진은 모든 section을 HTML에서 그대로 읽음.
- URL 해시 `#scuba`(기본) · `#aqua` · `#lab`: 탭 클릭 시 `history.replaceState`로 주소만 갱신, `https://sports-lab.kr/#aqua`로 열면 AQUATIKA 탭이 바로 활성화된 채 해당 구역 상단으로 이동. `hashchange`(뒤로가기·주소 수정)도 반영.
- 기존 내부 앵커(상단 nav·모바일 메뉴·푸터·본문 링크) 클릭 시 목표가 속한 탭을 먼저 활성화하고 스크롤. `scroll-padding-top:calc(var(--header-h) + var(--tabs-h) + 14px)`으로 목표가 고정 바 바로 아래에 안착. 탭 클릭·키보드(← → / Home / End) 전환 시 활성 구역 상단으로 스크롤.
- 전환 애니메이션 `@keyframes tabIn`(opacity 0→1 · translateY 12px→0, 0.25s, `prefers-reduced-motion: reduce`에서 끔). 전환 직후 `.reveal` 투명 갇힘 방지 — `sls:tabchange` 이벤트로 화면에 들어온 `.reveal` 즉시 노출(더블 rAF + 140/430/860ms 재확인). 숨은 탭 영상은 자동재생하지 않고 `pause()`(탭을 열어 화면에 들어오면 기존 IntersectionObserver가 재생).
- 히어로 `padding-top`은 탭 바가 헤더 아래 자리를 차지해 34px(≤960px 22px)로 조정, sticky 카드(`.programs-photo`·`.branch-card`)의 top도 `--tabs-h`만큼 내림.

### 대표영상 · 해외 투어 숏폼 · 중복 영상 정리 (2026-12-29)
- **스쿠버홀릭 대표영상**: `attachments/2026-12-29/dp_color_video_1766802447-30ebaf48b45a4d9b9d1283901158e3be.mp4`(1280×720, 24fps, 13.62초, 5,224,817바이트, H.264 3.0Mbps + AAC 64kbps — 정어리 떼·하트 포즈·`SCUBA HOLIC` 워터마크) → `videos/scuba-sardine.mp4`(1280×720 H.264 High@3.1 `yuv420p`, 13.64초, **3,693,863바이트**, 2.17Mbps, 오디오 제거 `-an`(자동재생 무음), `-movflags +faststart`). 인코딩 `ffmpeg -an -c:v libx264 -preset slow -crf 27 -profile:v high -level 3.1 -pix_fmt yuv420p -movflags +faststart`(CRF 24=5.06MB · 26=4.13MB · 27=3.69MB 중 선택).
- **대표영상 포스터**: 영상 4.6초 구간(하트 포즈가 완성되는 순간)을 자동 회전 그대로 1280×720으로 추출 → `images/scuba-sardine-video-poster.jpg`(1280×720 JPEG 품질 82·progressive·optimize, **108,418바이트**).
- **대표영상 배치**: `index.html` `#scubaholic` 섹션의 상단 서브 링크 바로 아래, 기존 2열 영상 쇼케이스 **위**에 대표영상 `figure.video-showcase.scuba-hero-video` 추가. `max-width:1020px`(기존 2열 그리드와 같은 폭, 모바일 ≤640px margin-bottom 16px), `aspect-ratio 16/9`(PC 프레임 994×559 · 모바일 390 332×187), 태그 `SCUBAHOLIC · SARDINE`, 캡션 `정어리 떼 한가운데, 하트 포즈` / `은빛 정어리 떼가 물결처럼 펼쳐진 스쿠버홀릭 대표 수중 장면`, `autoplay muted loop playsinline preload="metadata" poster=... aria-label=...`, 토글 `#scubaSardineVideoToggle`, `setupShowcaseVideo('scubaSardineVideo','scubaSardineVideoToggle')` 연결. 기존 스쿠버홀릭 2영상은 그대로 유지.
- **해외 투어 세로 숏폼**: `attachments/2026-12-29/IMG_7343-6984513791d2458ead5a5d8b456b2ed5.mp4`(10.38초, 4,046,418바이트 — 원본은 1280×720 + 회전 메타데이터 `rotation=-90`, 실제 화면은 세로 9:16) → ffmpeg 자동 회전으로 **720×1280**으로 인코딩(`-metadata:s:v:0 rotate=0`, H.264 High@3.1 `yuv420p`, 30fps, 10.38초, **3,257,356바이트**, 2.51Mbps, `-an`, `-movflags +faststart`, CRF 28; CRF 26=4.26MB · 27=3.74MB · 28=3.26MB 중 선택) → `videos/tour-global-short.mp4`. 포스터는 2.0초 구간(풀장으로 뛰어드는 도미노 점프 순간) → `images/tour-global-short-poster.jpg`(720×1280, **137,437바이트**, 품질 82).
- **숏폼 배치**: `#scubaholic-tours` 국내·외 투어 카드 3장(`.tour-grid`) 바로 아래·안내문(`.voucher-note`) 위에 세로 숏폼 카드 `figure.video-showcase.tour-short` 배치. PC 최대 폭 340px(프레임 318×565, aspect 9/16, 카드 높이 679px), ≤640px 최대 폭 320px(프레임 298×530) 중앙 정렬, 태그 `GLOBAL TOUR · SHORT`, 캡션 `리조트 풀장, 도미노 점프` / `야자수와 빨간 파라솔 아래 풀장으로 이어지는 신나는 한 줄 점프`, `autoplay muted loop playsinline preload="metadata" poster=... aria-label=...`, 토글 `#tourShortVideoToggle`, `setupShowcaseVideo('tourShortVideo','tourShortVideoToggle')` 연결.
- **중복 영상 정리(추가 안 함)**: 2026-12-29 추가 승인으로 받은 AQUATIKA 영상 2개는 저장소의 기존 영상과 같은 장면이어서 새로 넣지 않고 기존 파일을 유지했다.
  - `attachments/2026-12-29/GX018053-…mp4`(8.97초, 3,367,564바이트) ↔ 기존 `videos/aquatika-motion.mp4`(9.01초, 216프레임, 2,656,505바이트): 같은 216프레임·같은 장면(PSNR 평균 42.8dB, t=0.5/2/4/6/8초 프레임 차이 4.9~7.1) → **기존 파일 유지**(더 가벼움).
  - `attachments/2026-12-29/2026-08-28-130327-…mp4`(13.93초, 5,262,939바이트) ↔ 기존 `videos/aquatika-current.mp4`(13.93초, 334프레임, 4,147,765바이트): 같은 334프레임·같은 장면(t=4초 프레임 평균 차이 3.0) → **기존 파일 유지**(더 가벼움). 기존 캡션 `AQUATIKA 동적 수중운동`(물속 1:1 부력봉 지도) / `수중 조류발생기 트레이닝`(돔형 풀·조류발생기·아쿠아누들 수업)도 그대로.
  - `범섬 작은동굴`(`GH010085-…mp4`)은 이번에도 넣지 않음.
- **폰트 서브셋**: 새 캡션의 `펼·쳐·뛰·빨·솔·숏` 6자가 서브셋에 없어 `chars-v9.txt`(662자)로 재생성(133,340→134,668바이트), `index.html` 표시 문자·alt·aria-label 기준 cmap 누락 0건.

### 해외 투어 숏폼 2열 정렬 · 수중 수어 숏폼 (2026-12-30)
- **수중 수어 세로 숏폼**: `attachments/2026-12-30/GX018418-178680dc1561400488972f7f82f52f98.mp4`(1280×720, 30fps, 17.40초, 522프레임, 6,474,049바이트, H.264 + AAC) → `crop=406:720:437:0`(x 437~843, 원본 중앙 기준)로 세로 9:16 크롭. 전 구간 1초·0.5초 간격 프레임으로 확인해 다이버의 마스크·양손·수어 동작이 모든 구간 크롭 안에 들어오고(오리발 끝만 2.5~3.0초·10.5초·14.2초 등 일부 프레임에서 가장자리에 닿음), 15%/40%/65%/88% 프레임 직접 검수 완료. `-an -c:v libx264 -preset slow -crf 26 -profile:v high -pix_fmt yuv420p -movflags +faststart -metadata:s:v:0 rotate=0` → `videos/scuba-sign-short.mp4`(406×720, H.264 High@3.0 `yuv420p`, 30fps, 17.40초, **1,136,832바이트**, 0.52Mbps; CRF 26=1.14MB · 27=0.98MB · 28=0.84MB 중 품질 우선 CRF 26 선택, 2.5MB 이하).
- **포스터**: 12.0초 구간(다이버가 양손을 양쪽으로 펼쳐 보이는 수어 동작이 가장 또렷한 순간) → `images/scuba-sign-short-poster.jpg`(406×720, JPEG 품질 90·progressive·optimize, **26,966바이트**).
- **2열 중앙 정렬**: 두 세로 숏폼 카드를 `div.tour-short-grid`(`display:flex; justify-content:center; align-items:stretch; gap:20px; margin:26px auto 0`)로 감싸 `figure.video-showcase.tour-short` 2개 배치. ≥768px 2열 중앙 대칭 — 카드 340×679.5(동일 폭·동일 높이), 프레임 318×565.3(`aspect-ratio:9/16`, `object-fit:cover`), gap 20, `centerOffset 0`. ≤767px는 1열 스택(`@media (max-width:767px)` column·가운데 정렬, 641~767px 카드 340px, ≤640px 기존 모바일 규칙대로 320px·프레임 298×529.8·radius 22/16px)이라 배지·재생 버튼이 겹치지 않음. 기존 1개일 때 양옆이 비던 문제 해소.
- **두 번째 카드**: 배지 `UNDERWATER SIGN · SHORT`(기존 `GLOBAL TOUR · SHORT`와 같은 영문 톤), 캡션 `수중 수어, 손으로 대화` / `마스크를 쓴 채 양손으로 주고받는 물속 수어 대화`, `video#scubaSignShortVideo`(width 406 height 720, `autoplay muted loop playsinline preload="metadata" poster="images/scuba-sign-short-poster.jpg"`), 일시정지 토글 `#scubaSignShortVideoToggle`(우하단 16/16px, ≤640px 10/10px), `setupShowcaseVideo('scubaSignShortVideo','scubaSignShortVideoToggle')` 연결. 기존 투어 숏폼 카드·탭 구조(`#scuba`·`#aqua`·`#lab`)·푸터·다른 섹션은 변경 없음.
- **폰트 서브셋**: 새 캡션의 `쓴` 1자가 서브셋에 없어 `chars-v10.txt`(663자)로 재생성(134,668→134,744바이트), `index.html` 표시 문자·alt·aria-label 기준 cmap 누락 0건(이모지 4자는 시스템 이모지 폰트 렌더).

### AQUATIKA 부력 바 대표영상 · 연구소 히어로 연구소 탭 이동 (2026-12-29)
- **AQUATIKA 대표영상**: `attachments/2026-12-29/GX018133-5205cb23042944aa935307d2a3d5049b.mp4`(1280×720, 24fps, 8.64초, 3,220,786바이트, H.264 High, 오디오 트랙 없음 — 맑은 파란 타일 풀 물속에서 부력 바 2개를 잡고 코어·균형 수중운동, 얼굴 미노출) → `videos/aquatika-hero-bar.mp4`(1280×720 H.264 High@3.1 `yuv420p`, 8.68초, **2,543,613바이트**, 2.35Mbps, `-an`, `-movflags +faststart`). 인코딩 `ffmpeg -an -c:v libx264 -preset slow -crf 26 -profile:v high -level 3.1 -pix_fmt yuv420p -movflags +faststart`(CRF 22=4.04MB · 24=3.21MB · 26=2.54MB · 28=2.01MB → 2.0~3.0MB 범위인 CRF 26 선택, 원본 대비 PSNR 42.7dB).
- **대표영상 포스터**: 영상 3.5초 구간(부력 바가 화면 위쪽을 가로지르며 두 다리를 뻗은 장면 — 0.5~7.0초 후보 중 선명도(라플라시안 분산) 최고) → `images/aquatika-hero-bar-poster.jpg`(1280×720 JPEG 품질 82·progressive·optimize, **95,670바이트**). 레포에 `assets/` 폴더가 없어 기존 포스터처럼 `images/`에 둠.
- **배치**: `#aquatika` 섹션의 **첫 블록**으로 `figure.video-showcase.aqua-hero-video` — 스쿠버홀릭 정어리 히어로와 같은 톤·비율(`max-width:1020px`, `aspect-ratio 16/9`, `.vs-frame`·`.vs-tag`·`.vs-caption` 공유), 태그 `AQUATIKA · BUOYANCY BAR`, 캡션 `부력 바를 잡고, 물속에서 균형과 코어를 다집니다` / `맑은 타일 풀 물속에서 부력 바 2개로 이어가는 AQUATIKA 수중운동 대표 장면`, `autoplay muted loop playsinline preload="metadata" poster=... aria-label=...`, 토글 `#aquatikaHeroVideoToggle`, `setupShowcaseVideo('aquatikaHeroVideo','aquatikaHeroVideoToggle')` 연결. 일시정지(`||`) 버튼은 좌측 하단(`.aqua-hero-video .vs-toggle{right:auto;left:16px;bottom:16px}`, ≤640px 10px). 기존 `aquatika-motion.mp4`·`aquatika-current.mp4` 쇼케이스 2개는 섹션 안 section-head·subnav 아래에 그대로 유지.
- **연구소 히어로를 연구소 탭으로**: `<section class="hero" id="top">` → `<section class="hero tab-panel" id="top" data-tabpanel="lab" hidden>`. 스포츠산업연구소 인트로 히어로(eyebrow·h1 `물속에서 찾는 새로운 삶의 가능성, 스포츠산업연구소`·hero-desc·카카오톡 상담하기/프로그램 둘러보기·배지 4개·돔 3D 도면)는 이제 `#lab` 탭 최상단(`#top` → `#company` → `#map` 순). `#scuba`·`#aqua` 탭에서는 노출되지 않음.
- **각 탭 첫 블록 정리**: `#scubaholic`은 정어리 대표영상 → section-head → subnav → 쇼케이스 2열, `#aquatika`는 부력 바 대표영상 → section-head → subnav → 쇼케이스 2열. 첫 영상 카드 여백 보정 `.container > .video-showcase:first-child{margin-top:-18px}`(≤640px -14px).
- **해시·앵커 보정**: `#top`은 이제 연구소 탭 히어로지만 헤더 로고(`a.brand href="#top"`, `맨 위로`)는 탭을 바꾸지 않고 현재 탭 그대로 페이지 맨 위로 스크롤하도록 클릭 처리(`preventDefault` → `replaceState('#top')` → `scrollTo(top:0)`), `syncFromHash()`도 `#top`을 탭 전환 없이 맨 위로만 처리(직접 로드 `https://sports-lab.kr/#top`은 기본 `scuba` 탭 + 맨 위).
- **폰트 서브셋**: 새 캡션 문구는 기존 서브셋 661자에 모두 있어 재생성 불필요(표시 문자·alt·aria-label 기준 누락 0건, 이모지 4자는 시스템 이모지 폰트 렌더).

### 모션 · 영상 (2026-12-24 추가, 외부 라이브러리 0건)
- **스크롤 등장(간이 AOS)**: 157개 요소에 `.reveal` — `IntersectionObserver`로 진입 시 `opacity 0→1`, `translateY(22px)→0`, 같은 줄 카드는 70ms 스태거(`--reveal-delay`). 이미 뷰포트 안 요소·IO 미지원·오류 시 즉시 표시, `prefers-reduced-motion: reduce`에서는 모션 자체를 켜지 않음(`html.motion` 미부여 → 콘텐츠 항상 보임).
- **호버 확대·들림**: 카드(브랜드 3종·시설 갤러리·신뢰 포인트·로드맵/프로그램·투어·수강료/파트너 유형·인증서 등) `translateY(-4px)` + 그림자, 사진 래퍼 `overflow:hidden` 안의 `<img>` `scale(1.04)`.
- **스크롤 진행 바**: 헤더 하단 3px, `#1d8a99`→`#42aab5`, `transform: scaleX()`.
- **PADI 통계 카운트업**: `6,600` · `128,000` · `3천만+` · `60년+` — 뷰포트 진입 시 1회만 카운트, 종료 시 원래 텍스트와 완전히 동일.
- **영상 8개**(`#aquatika` 대표영상 1 + `#aquatika` 쇼케이스 2 + `#scubaholic` 대표영상 1 + `#scubaholic` 쇼케이스 2 + `#scubaholic-tours` 해외 투어·수중 수어 세로 숏폼 2): `autoplay muted loop playsinline preload="metadata"` + 포스터, 뷰포트 밖에서는 자동 일시정지, 재생/일시정지 토글 버튼(대표영상 2개는 좌측 하단, 나머지 우하단), `prefers-reduced-motion: reduce`면 자동재생 없이 포스터 정지(수동 토글로 재생 가능).

### SEO / 검색엔진 소유 확인 (기존 닷홈 head 값 승계)
- `<link rel="canonical" href="https://sports-lab.kr">`, `og:url`, `og:image`(`https://sports-lab.kr/images/dome-exterior.jpg`)
- `<link rel="icon" type="image/png" sizes="64x64" href="images/favicon.png">`, `<link rel="apple-touch-icon" sizes="180x180" href="images/apple-touch-icon.png">`
- `google-site-verification`, `naver-site-verification`, `LocalBusiness` JSON-LD, `robots.txt`, `sitemap.xml`

## 동작
- 헤더 앵커 이동(고정 헤더 높이 보정), 스크롤 시 현재 섹션 하이라이트, 모바일 햄버거 드로어
- 문의 모달(모드 4종: `trial` · `aquatika` · `scuba` · `partner`), FAQ 아코디언 7문항, 접근성(스킵 링크·모달 포커스·ESC·`prefers-reduced-motion`)
- 외부 요청 0건(폰트·이미지·영상·CSS·JS 모두 로컬)

## 확인이 필요한 사항
- **파트너 멤버십 비용·수강료**는 금액을 표시하지 않고 상담 후 개별 안내로 정리했습니다. 실제 파트너 계약 전 최종 조건과 법률 검토가 필요합니다.
- 기존 사이트의 `로그인·회원가입`은 닷홈 회원 기능이라 정적 페이지에서는 제외했습니다. 예약·상담은 카카오톡·전화·문자·문구 복사로 받고, **AQUATIKA 수중운동 실시간 예약**만 외부 웹앱(https://myounguk.github.io/aqua/)으로 새 탭 연결합니다(사전 등록 회원 전용).
- `sports-lab.kr`은 GitHub Pages(저장소 `myounguk/sportslab-official` `main`)에 연결되어 HTTPS로 서비스 중입니다. `canonical`·`og:url`·`og:image`도 `https://sports-lab.kr` 기준입니다.
- `program-child.jpg`·`program-adult.jpg`는 600×400 원본이라 큰 화면 카드 폭에는 충분하지만, 더 선명한 원본이 있으면 교체를 권장합니다.

## 실사이트 검증 기록 (2026-12-24~25, GitHub Pages, Playwright Chromium)
- **2026-12-30 해외 투어 숏폼 2열 정렬 · 수중 수어 숏폼(커밋 `e51f71d`) 적용 후**: Pages `built`(2026-12-30T13:41:18Z, 2026-12-30 22:41 KST, `e51f71d`). `https://sports-lab.kr/` HTTP 200, 배포 `index.html` SHA-256 `5b679d780f54e15408a46df042da756656d6ad30a2a4f82dd8381c35b5e09b85`(254,392바이트) 로컬과 일치. `https://sports-lab.kr/#scuba` HTTP 200. `videos/scuba-sign-short.mp4` HTTP 206(`video/mp4`, `accept-ranges: bytes`, `content-range: bytes 0-1023/1136832`) · 전체 200 1,136,832바이트 SHA-256 `106946d9…c0ec` 일치. `images/scuba-sign-short-poster.jpg` HTTP 200(`image/jpeg`, 26,966바이트) SHA-256 일치. `fonts/PretendardVariable.woff2` HTTP 200(134,744바이트). **PC(1280×800·960·768)**: 두 숏폼 카드가 같은 행·같은 크기 340×679.5로 가운데 대칭(gap 20, `centerOffset 0`, 프레임 318×565.3, ratio 0.5625), 새 배지 `UNDERWATER SIGN · SHORT` 프레임 안(우측 여백 49.3px), 일시정지 버튼 우하단 16/16px, 캡션 넘침 0. **767px 이하**: 1열 스택(767~641 카드 340px, 390×844 320×636 · 360×740 320×636 · 320×700 280×564.9, 프레임 298×529.8/258×458.7), 배지 우측 여백 68.7px(390/360)·28.7px(320), 버튼 10/10px. 모든 뷰포트 가로 넘침 0(`scrollWidth == innerWidth`, 넘친 요소 0), 콘솔 오류 0 · 페이지 오류 0. 1280·768에서 숨은 탭 영상 `aquatika-current.mp4` `net::ERR_ABORTED` 1건(이전 기록과 같은 간헐 현상, 같은 영상 readyState 4 · 재생 정상). 영상: `tourShortVideo` 720×1280 · `scubaSignShortVideo` 406×720 모두 readyState 4 · 자동재생(currentTime 증가) · 토글 일시정지↔재생 정상(신규·기존 모두), 화면 밖 영상은 기존대로 IntersectionObserver가 일시정지. 폰트 서브셋 663자 누락 0건. 캡처: `downloads/sportslab-two-shorts-pc.png`(1280×703) · `downloads/sportslab-two-shorts-mobile.png`(780×2648, DPR 2) (검증 스크립트 `work/sportslab-sign-short/verify.py`, 리포트 `work/sportslab-sign-short/live/report.json`)
- **2026-12-29 AQUATIKA 부력 바 대표영상 · 연구소 히어로 연구소 탭 이동(커밋 `1c6d661`) 적용 후**: Pages `built`(2026-12-29T00:35:43Z, 2026-12-29 09:35 KST, `1c6d661f33541a1cd28424177a197c669c5a4ea4`). `https://sports-lab.kr/` HTTP 200, 배포 `index.html` SHA-256 `67c1b7c87fc9936b71f365ac6b0fa51faf285c2d2fabf4cb1ffe76a62116ead5`(252,513바이트) 로컬과 일치. `https://sports-lab.kr/#aqua` HTTP 200. `videos/aquatika-hero-bar.mp4` HTTP 206(`video/mp4`, `accept-ranges: bytes`, 2,543,613바이트) · `images/aquatika-hero-bar-poster.jpg` HTTP 206(`image/jpeg`, 95,670바이트). PC 1280×800 · 390×844 · 360×740 전부 가로 넘침 0(`scrollWidth == innerWidth`, 넘친 요소 0), 콘솔 오류 0·페이지 오류 0(360에서 숨은 탭 영상 `aquatika-current.mp4` `net::ERR_ABORTED` 1건 — 탭 전환 시 숨은 영상 일시정지의 기존 간헐 현상, 같은 영상 readyState 4). **기본 진입(`#scuba`)**: `#top` 연구소 히어로 `hidden`(display none), `#scubaholic` 첫 블록이 `figure.video-showcase.scuba-hero-video` → section-head → subnav → 쇼케이스 그리드. 정어리 프레임 390 332×187(top 201, 탭 바 134 아래 67) · 360 302×170(top 201) · PC 994×559(top 237, 탭 바 146 아래 91)로 첫 화면 안에 시작, `readyState 4`·1280×720·자동재생(currentTime 증가)·토글 일시정지↔재생, 버튼 좌측 10/하단 10(PC 16/16, 우측 여백 932). **AQUATIKA(`#aqua`)**: `#aquatika` 첫 블록이 `figure.video-showcase.aqua-hero-video`, 프레임·버튼 위치 동일(390 332×187 top 201 · PC 994×559 top 237, 버튼 좌측 10/16), `aquatikaHeroVideo` `readyState 4`·1280×720·자동재생(2.37~2.43초 진행)·토글 일시정지↔재생 정상, 캡션·태그 `AQUATIKA · BUOYANCY BAR` 표시. **연구소(`#lab`)**: `#top` 히어로가 첫 블록(h1 `물속에서 찾는 새로운 삶의 가능성, 스포츠산업연구소`) → `#company` → `#map` 순으로 표시되고 `#scuba`·`#aqua`·`#partner`는 비노출, `#map` 하단 도달 확인. **해시·앵커**: 스쿠버 탭에서 헤더 로고(`#top`) 클릭 → hash `#top` · scrollY 0 · `scuba` 유지 · 히어로 `hidden`. 직접 로드 `#aqua`→aqua 탭 · `#lab`→lab 탭 히어로 표시 · `#scuba`→scuba · `#top`→scuba 탭 맨 위 · `#company`→lab 탭 `#company` 안착(모바일 1091·PC 714). 로컬 동일 빌드 교차 탭 앵커: 스쿠버에서 스크롤 후 AQUATIKA 탭 클릭 → scrollY 0(아쿠아 상단 134 = 탭 바 하단), AQUATIKA에서 상단 내비 `연구소 소개` → lab 전환 · `#company` top 148, 연구소 히어로 `프로그램 둘러보기` → aqua 전환 · `#aquatika` 상단 134, AQUATIKA 서브링크 `예약·상담 신청` → `#aquatika-reserve` top 150, 모바일 푸터 `찾아오는 길` → lab 전환 · `#map` top 148. 폰트 서브셋 누락 0건(이모지 4자 제외). 캡처: `downloads/sportslab-scuba-start-mobile.png` · `downloads/sportslab-aqua-hero-mobile.png` · `downloads/sportslab-lab-start-mobile.png` · `downloads/sportslab-aqua-hero-pc.png` (+ `downloads/sportslab-scuba-start-pc.png` · `downloads/sportslab-lab-start-pc.png`) (검증 스크립트 `work/sportslab-aqua-hero/verify.py` · `extra.py`, 리포트 `work/sportslab-aqua-hero/live/report.json`)
- **2026-12-29 모바일 푸터 정리 · 찾아오는 길 연구소 탭 전용 · 정어리 영상 버튼 좌측 이동(커밋 `993736a`) 적용 후**: Pages `built`(2026-12-28T21:47:57Z, 2026-12-29 06:47 KST). `https://sports-lab.kr/` HTTP 200, 배포 `index.html` SHA-256 `7c9fe1a0…f549`(250,035바이트) 로컬과 일치. PC 1280×800 · 390×844 · 375×667 · 360×780 · 320×700(및 768/769/820/900 경계) 전부 가로 넘침 0(`scrollWidth == innerWidth`, 넘친 요소 0), 콘솔 오류 0 · 페이지 오류 0. **모바일 푸터(≤768px)**: `.footer-logos`·`.footer-top`(사이트맵 컬럼 3개·CONTACT·OPERATED BY) `display:none`, 새 `.footer-mobile` — 상호 2줄 `스포츠산업연구소` / `SPORTS LAB · SCUBAHOLIC JEJU`, 1줄 `제주 서귀포시 막숙포로 42-4 1층 · 대표 이명욱 (PADI #491930)`, 버튼 3개 `전화`(`tel:010-2103-0966`) · `카톡`(`https://pf.kakao.com/_PxlExan/chat`) · `찾아오는 길`(`#map`) 각 높이 46px, 그 아래 `footer-bottom`(© 2026 … · 수강료 안내) 표시. 푸터 높이 390 138px(버튼 98/98/139×46 한 줄) · 375 160 · 360 160 · 320 214(전화·카톡 1행, 찾아오는 길 2행 전체 폭), 버튼 전부 컨테이너 안. 769·820·900은 기존 사이트맵(3컬럼) 유지, `.footer-mobile` `display:none`. **PC 1280×800**: 푸터 로고 3종 + 사이트맵 4컬럼 그대로. **`#map`(찾아오는 길 & 문의)**: `<section class="section map-sec tab-panel" id="map" data-tabpanel="lab" hidden>`, `#tabLab` `aria-controls="company map"`. `#scuba`·`#aqua` 탭에서 `#map` `hidden`(비노출), `#lab` 탭에서 `#company`와 함께 노출. 모바일 푸터 `찾아오는 길` 클릭(aqua 탭) → `lab` 탭 전환 · hash `#map` · `#map` 상단이 탭 바 아래 14px(134→148) 안착. 모바일 메뉴 `찾아오는 길`(scuba 탭) → `lab` 전환 · 메뉴 닫힘 · 148 안착. PC 상단 내비 `찾아오는 길`·PC 푸터 `#map` 링크 → 160 안착(탭 바 146+14). `https://sports-lab.kr/#map` 직접 로드 → `lab` 탭 열림 · hash `#map` · 148(모바일)/160(PC) 안착. 탭 전환 `tabIn` 애니메이션(translateY 12px) 중 스크롤하면 12px 짧게 안착하던 것을 `scrollToEl()`이 `.tab-enter`면 280ms 뒤 스크롤하도록 보정. **정어리 대표영상 `#scubaSardineVideoToggle`**: `.scuba-hero-video .vs-toggle{right:auto;left:16px;bottom:16px}`(≤640px left/bottom 10px) — PC 프레임 994×559에서 버튼 46×46 좌측 16 · 하단 16(우측 여백 932), 우하단 `SCUBA HOLIC` 워터마크 가림 0. 다른 영상 토글 5개(수영장·바다·AQUATIKA 2·숏폼)는 우측 16px 유지. 일시정지↔재생 클릭 정상(`scuba-sardine.mp4` 1280×720 · readyState 4 · 재생 중). 기존 텍스트 노드 865개 제거·변경 0(추가 6개는 모바일 푸터 전용), 폰트 서브셋 누락 0(표시 문자 601자). 모바일 390에서 숨은 AQUATIKA 탭 영상 `aquatika-current.mp4` `net::ERR_ABORTED` 1건(탭 전환 시 숨은 영상 일시정지, 이전 기록과 같은 간헐 현상 · 다른 4개 뷰포트는 실패 요청 0). 캡처: `downloads/sportslab-footer-mobile-clean.png` · `downloads/sportslab-map-lab-mobile.png` · `downloads/sportslab-sardine-btn-left-pc.png` · `downloads/sportslab-footer-pc.png` (검증 스크립트 `work/sportslab-footer-clean/verify.py`, 리포트 `work/sportslab-footer-clean/live/report.json`)
- **2026-12-29 대표영상·해외 투어 숏폼(커밋 `d1e0af7`) + 브랜드 탭(커밋 `d53e545`) 적용 후**: Pages `built`(2026-12-28T21:17:55Z, 2026-12-29 06:18 KST). `https://sports-lab.kr/` HTTP 200, 배포 `index.html` SHA-256 `16201dc4…b922` 로컬과 일치. PC 1280×800 · 태블릿 820×1000 · 390×844 · 375×667 · 360×780 · 320×700 전부 가로 넘침 0(`scrollWidth == innerWidth`, 넘친 요소 0), 콘솔 오류 0·페이지 오류 0. **탭**: 기본 `스쿠버홀릭` 활성(#scubaholic 표시 · #company/#aquatika/#partner hidden) · 탭 바 sticky(PC top 78·높이 68 / 모바일 top 68·높이 66, `position:sticky`) · 버튼 높이 50px(≥48), PC 폭 364/427/317 · 390 114/133/99 · 320 94/110/82, 모든 라벨 버튼 안에 들어감(`scrollWidth == clientWidth`, labelIn true). `#tabAqua` 클릭 → `tabIn 0.25s` 애니메이션 · hash `#aqua` · #aquatika+#partner 표시 · 패널 상단이 탭 바 아래 2px에 안착 · 보이는 `.reveal` 59/59(투명 갇힘 0) · 이미지 17/17 · `aquatikaVideo`/`aquatikaCurrentVideo` readyState 4·1280×720·재생 확인. `#tabLab` → `#lab`, #company 표시, 패널 상단 +2px, `.reveal` 32/32. `#tabScuba` → `#scuba`, `.reveal` 46/46. 푸터 링크 `#aquatika-about` 클릭 시 AQUATIKA 탭 자동 활성화 후 요소 상단이 탭 바 아래 14px 안착, 상단 nav `연구소 소개` 클릭 시 연구소 탭 활성 후 `#company` 안착. `#aqua`·`#lab`·`#scuba`·`#aquatika-about` 직접 로드 시 해당 탭이 바로 열리고 해시 유지·구역 상단 안착(모바일 390). `prefers-reduced-motion: reduce`: `tabIn` 애니메이션 없음(`animationName: none`), `html.motion` 없음, 리빌 숨김 0. 키보드 →(ArrowRight)로 AQUATIKA 전환·포커스 이동. 숨은 탭 영상은 `paused:true`(자동재생 안 함), 공통 `#map`·푸터·히어로 어느 탭에서나 표시. 탭 바 스크롤 후 stuck 확인(PC 78/78, 모바일 68/68). PC `.drop-cursor`·`html.motion` 유지. **영상**: `videos/scuba-sardine.mp4` 3,693,863바이트 · `videos/tour-global-short.mp4` 3,257,356바이트 · `images/scuba-sardine-video-poster.jpg` 108,418바이트 · `images/tour-global-short-poster.jpg` 137,437바이트 — 전부 HTTP 206(`video/mp4`·`image/jpeg`), 실제 `<video>` readyState 4. 정어리 대표영상 1280×720·자동재생·재생 중(currentTime 증가)·토글 일시정지↔재생 · 16:9 프레임 PC 994×559 · 390 332×187 · 320 262×147. 해외 투어 숏폼 720×1280(세로)·aspect 9/16(0.563)·PC 카드 340×679 중앙(centerOffset 0) · 390 320×636 · 320 280×565 · 재생·토글 확인. 기존 `aquatika-motion.mp4`(2,656,505) · `aquatika-current.mp4`(4,147,765) · `scuba-pool.mp4` · `scuba-ocean.mp4` 모두 HTTP 206·readyState 4·1280×720 유지(중복 2건 미추가). 폰트 서브셋 662자(`chars-v9.txt`, 134,668바이트) 표시 문자·alt·aria-label cmap 누락 0건, `Pretendard Variable` loaded. 참고: 탭 전환·빠른 스크롤 중 숨은 탭 영상의 미디어 요청 1건이 `net::ERR_ABORTED`로 기록되는 경우가 있었으나(간헐적·재현 안 됨) 같은 영상 readyState 4·재생 정상. 캡처: `downloads/sportslab-sardine-pc.png` · `downloads/sportslab-sardine-mobile.png` · `downloads/sportslab-tour-vertical-pc.png` · `downloads/sportslab-tour-vertical-mobile.png` · `downloads/sportslab-tabs-pc.png` · `downloads/sportslab-tabs-scuba-mobile.png` · `downloads/sportslab-tabs-aqua-mobile.png` · `downloads/sportslab-tabs-lab-mobile.png` (검증 스크립트 `work/sportslab-tabs/verify.py` · `work/sportslab-sardine/verify.py`, 리포트 `work/sportslab-tabs-live/report.json` · `work/sportslab-sardine-live/report.json`)
- **AQUATIKA 예약 카드 1개로 통합 후(커밋 `f6d1eeb`, 2026-12-25)**: Pages `built`(2026-12-24T23:17:33Z, 2026-12-25 08:17 KST). `https://sports-lab.kr/` HTTP 200 — `index.html` SHA-256 `e4322192…d07d`(224,394바이트)·`fonts/PretendardVariable.woff2` SHA-256 `53f231fc…53d0`(133,340바이트) 로컬·배포본 일치, `https://myounguk.github.io/aqua/` HTTP 200. PC 1280×800 · 태블릿 820×1000 · iPhone 390×844 모두 가로 넘침 0(`scrollWidth == innerWidth`: 1280/820/390) · 콘솔 오류 0 · 페이지 오류 0 · 실패 요청 0 · 이미지 31/31 로딩 · `Pretendard Variable` loaded · 내부 앵커 깨짐 0. `#aquatika` 안 예약 카드 1개(`#aquatika-booking` = `div.reserve-card`, `aside.booking-card` 0 · `.booking-card` 0 · `.reserve-card` 1): PC 1124×491 · 태블릿 780×778 · 모바일 350×1226, 카드 내부 넘침 0. 배지 `스포츠강좌이용권 · 장애인스포츠강좌이용권 회원 전용 (1:1 단독 / 1:3 소그룹)`(13px / 모바일 12.5px) · 제목 `회당 50분 · 평가–맞춤 설계–기록 기반 피드백으로 안전하게 진행합니다`(PC 25px / 모바일 22px) · 버튼 순서 `실시간 예약하기 →`(`https://myounguk.github.io/aqua/`, `target=_blank` `rel=noopener noreferrer`, 앰버: PC 539×60 좌측 열 전체 폭 · 태블릿 201×60 · 모바일 310×54) → `카톡 상담하기`(`https://pf.kakao.com/_PxlExan/chat`: 193×60 / 193×60 / 310×54) → `전화 · 문자 상담 신청`(모달 열림 확인 `body.modal-open`, 241×60 / 241×60 / 310×54) · 안내 `사전 등록 바우처 회원은 실시간 예약에서 바로 신청, 처음 상담이 필요하시면 아래 항목을 눌러 편하게 남겨 주세요.` · 칩 19개 유지. 상단 서브 링크 8개 유지(`실시간 예약` → `#aquatika-booking` 클릭 시 카드 상단이 헤더 아래 96px/86px 안착, `예약·상담 신청` → `#aquatika-reserve`). 교육 프로그램 6카드 → `진행 방식` 간격 58px(모바일 44px)로 단독 카드 자리 제거 후 자연스럽게 이어짐. 로고 3종+PADI·PADI 60주년 5/5 로딩, 영상 4개 유지, 투어 실제 사진 4장 로딩, `약 25`·`안팎`·치수·`바드라`·`Bad Ragaz`·`오키나와`·`Okinawa`·`영진` 0건, `50분` 7건. 폰트 서브셋 655자(`chars-v7.txt`, `겨` 추가) cmap 누락 0건. 캡처: `downloads/sportslab-v6-merged-booking-pc.png` · `downloads/sportslab-v6-merged-booking-mobile.png` (검증 스크립트 `work/sportslab-v6/verify-v6-merged.py`, 리포트 `work/sportslab-v6/live-v6-report.json`)
- **AQUATIKA 수중운동 실시간 예약 카드 추가 후(커밋 `ed103b2`, 2026-12-25)**: Pages `built`(2026-12-24T21:40:38Z, 2026-12-25 06:40 KST). `https://sports-lab.kr/` HTTP 200 — `index.html` SHA-256 `441c415c…95f4`(225,415바이트) 로컬·배포본 일치, `https://myounguk.github.io/aqua/` HTTP 200(`스포츠바우처 수중운동 실시간 예약 시스템`). PC 1280×800 · 태블릿 820×1000 · iPhone 390×844 모두 가로 넘침 0(`scrollWidth == innerWidth`: 1280/820/390) · 콘솔 오류 0 · 페이지 오류 0 · 실패 요청 0 · 이미지 31/31 로딩 · `Pretendard Variable` loaded · 내부 앵커 깨짐 0. `#aquatika` 안 `#aquatika-booking`(`aside.booking-card`, 교육 프로그램 6카드 그리드 바로 아래 26px, 진행 방식 제목 위 58px): 제목 `수중운동 실시간 예약`(PC 29px / 모바일 24px) · 부제 `스포츠강좌이용권 · 장애인스포츠강좌이용권 회원 전용 (1:1 단독 / 1:3 소그룹)` · 안내 `사전 등록 회원 전용 · 처음 오신 분은 링크에서 회원 등록 후 바로 예약하실 수 있어요.` · 버튼 2개 `실시간 예약하기 →`(`https://myounguk.github.io/aqua/`, `target=_blank` `rel=noopener noreferrer`) + `카톡 상담하기`(`https://pf.kakao.com/_PxlExan/chat`). PC 카드 1124×210(버튼 세로 252×60 2개), 태블릿 780×282(버튼 가로 361×60 2개), 모바일 350×364(버튼 세로 314×54 2개), 카드 내부 넘침 0. 상단 서브 링크 8개(`실시간 예약` → `#aquatika-booking`, 클릭 시 카드 상단이 헤더 바로 아래 96px/86px에 안착). 로고 3종+PADI·PADI 60주년 5/5 로딩, 영상 4개 유지, 투어 실제 사진 4장(`tour-beomseom` · `tour-wreck` · `tour-bali` · `tour-bali-map`) 로딩, `약 25`·`안팎`·치수·`바드라`·`Bad Ragaz`·`오키나와`·`Okinawa`·`영진` 0건, `50분` 7건. 새 문구 추가 후에도 폰트 서브셋 654자(`chars-v6.txt`) cmap 누락 0건 — 재생성 불필요. 캡처: `downloads/sportslab-v5-aqua-booking-pc.png` · `downloads/sportslab-v5-aqua-booking-mobile.png` (검증 스크립트 `work/sportslab-official-source/verify-v5-booking.py`, 리포트 `work/sportslab-official-source/live-v5-report.json`)
- **문구·치수·중복·비용·투어 사진 반영 후(커밋 `b9f3074`, 2026-12-25)**: `https://sports-lab.kr/` HTTP 200 — `index.html` SHA-256 `8ed67347…f23a` 로컬·배포본 일치, GitHub Pages 반영(2026-12-25 06:10 KST). PC 1280×800 · 태블릿 820×1000 · iPhone 390×844 모두 가로 넘침 0 · 콘솔 오류 0 · 페이지 오류 0 · 실패 요청 0 · 이미지 31/31 로딩 · `Pretendard Variable` loaded · 폰트 서브셋 654자 cmap 누락 0건. `약 25`·`안팎`·치수·금액·`바드라`·`Bad Ragaz`·`오키나와`·`Okinawa`·`영진` 0건, `50분` 7건. 강사 카드 2장(PC 2열 553px 대칭 / 모바일 1열), 파트너 3항목·시뮬레이션 없음, 투어 3카드 PC 높이 647px·버튼 하단 정렬 일치, 발리 카드 수심도 스트립(320×75). 캡처: `downloads/sportslab-v4-{hero,facility,team,partner-cost,map,tours,steps}-{pc,mobile}.png` (검증 스크립트 `work/sportslab-official-source/verify-v4-fixes.py`, 리포트 `work/sportslab-official-source/live-v4-report.json`)
- **강사 소개 3인 · 이명욱 약력 · PADI 엠블럼/시각 요소 반영 후(커밋 `432cc20`)**: Pages `built`(2026-12-24T05:27:54Z). `https://sports-lab.kr/` HTTP 200 — PC 1280×800 · 태블릿 820×1000 · iPhone 390×844 모두 가로 넘침 0(`scrollWidth == innerWidth`: 1280/820/390) · 콘솔 오류 0 · 페이지 오류 0 · 실패 요청 0 · 이미지 27/27 로딩 · `Pretendard Variable` loaded · 폰트 서브셋 636자 cmap 누락 0건. 배포본 `index.html`·`fonts/PretendardVariable.woff2`·`images/logo-padi.png`·`images/logo-padi-60.png` SHA-256 로컬과 일치. 강사 카드 3장(PC 3열 363px / 태블릿 2열 + 김종윤 카드 전체 폭 780px / 모바일 1열 350px), 아바타 ML·JH·KJY. PADI 엠블럼 2종(512×555 · 512×503) 정상 로딩, 통계 카드 아이콘 4종·내부 넘침 0, 로드맵 화살표 `→`(PC 34×34, STEP 사이) / `↓`(≤1080px 세로). 캡처: `downloads/sportslab-official-team-desktop.png` · `downloads/sportslab-official-team-mobile.png` · `downloads/sportslab-official-padi-desktop.png` · `downloads/sportslab-official-padi-mobile.png` (검증 스크립트 `work/sportslab-official-source/verify-padi.py`)
- **현재 풀장 사진 교체 후(커밋 `4093bff`)**:  Pages `built`. PC 1280×800 · iPhone 390×844 — HTTP 200 · 이미지 25/25 로딩 · 가로 넘침 0 · 콘솔 오류 0 · 페이지 오류 0 · 실패 요청 0 · `Pretendard Variable` loaded. A/B/C 실사진 3장 모두 `1200×675` 로딩(`real-dome-pool.jpg` · `real-dome-gear.jpg` · `real-dome-night.jpg`), `#map` 지점 카드도 새 `real-dome-pool.jpg`로 교체 확인. 배포본 `index.html`·이미지 3장 SHA-256 로컬과 일치. 캡처: `downloads/sportslab-official-new-pool-desktop.png` · `downloads/sportslab-official-new-pool-mobile.png` (검증 스크립트 `work/sportslab-official-source/live-verify-pool.py`)
- URL: https://myounguk.github.io/sportslab-official/ · Pages `built`(커밋 `21f7741`) · HTTPS 강제
- **PC 1280×800 · iPhone 390×844(문서폭 390, DPR 3)**: HTTP 200 · 이미지 25/25 로딩 · `Pretendard Variable` loaded · 콘솔 오류 0 · 페이지 오류 0 · 실패 요청 0 · 가로 넘침 0(`scrollWidth == innerWidth`)
- **영상 4개**: `videos/aquatika-motion.mp4` · `aquatika-current.mp4` · `scuba-pool.mp4` · `scuba-ocean.mp4` 모두 HTTP 206(부분 요청 지원) · `<video>` `readyState 4` · `videoWidth 1280` · `videoHeight 720`
- 원본 파일 `index.html` 과 배포본 SHA-256 일치(`c1c5aa91…`)

## 검증 기록 (2026-12-24, Playwright Chromium, file:// 로드)
- **v3 (공식 로고 3종 · 모션 · 영상 4개 · 민간자격/SAMPLE 인증서 반영 후) — PC 1280×800 · 태블릿 820×1000 · iPhone 390×844**
  - 가로 넘침 0건(`scrollWidth == innerWidth`: 1280/1280, 820/820, 390/390; 넘친 요소 0), 콘솔 오류 0건, 페이지 오류 0건, 실패 요청 0건
  - 이미지 25/25 로딩(100%), `Pretendard Variable` `loaded`, 내부 앵커 끊김 0건, 외부 스크립트·이미지 0건
  - 스크롤 등장 156/156 `is-visible`·`reveal-done`, 모션 후에도 `opacity<1` 요소 0건
  - 영상 4개 모두 `readyState 4` · `videoWidth 1280` · `videoHeight 720` · muted · loop · playsinline · `preload="metadata"` (PC/태블릿/모바일)
  - 영상 쇼케이스 그리드: PC·태블릿 2열, 모바일 1열 / 토글 버튼 일시정지↔재생 정상
  - `prefers-reduced-motion: reduce`: `html.motion` 미부여, 숨겨진 `.reveal` 0건, 영상 4개 자동재생 정지(`autoplay` 제거·`paused`), 통계 원래 값 유지, 수동 토글 클릭 시 재생
  - `IntersectionObserver` 미지원 시뮬레이션: 모션 미적용·숨겨진 요소 0건·통계 최종값 유지
  - 카운트업: 진입 시 중간값 관찰(`2,268 → 5,368 → 6,581`) 후 최종 `6,600` · `128,000` · `3천만+` · `60년+` 원문과 일치
  - 호버: 히어로 이미지 `scale(1.04)`, 카드 `translateY(-4px)` + 그림자 / 스크롤 진행 바 `scaleX(0)` → 중간값 → `scaleX(1)`
  - 폰트 서브셋 재생성(625자, ASCII·공백 포함): `index.html` 등장 문자 대비 cmap 누락 **0건**
  - `index.html` 내 이전 수업시간 기준 문구·구 학교명 문자열 0건 / `50분` 7건 · `30~33℃` 1건(파트너 예시만) · 스쿠버홀릭 섹션 순서 유지
  - 개인정보 원문 문자열(`attachments`의 실제 인증서·영상과 관련된 이름·생년월일·발급번호·원본 파일명) `downloads/sportslab-official/` 전체 0건
  - 스크린샷: `downloads/sportslab-official-logos-header.png` (헤더+히어로+브랜드 3종), `downloads/sportslab-official-logos-footer.png` (푸터 3종), `downloads/sportslab-official-logos-mobile.png` (아이폰 상단), `downloads/sportslab-official-aquatika-video.png` (AQUATIKA 영상 2열), `downloads/sportslab-official-scuba-video.png` (스쿠버홀릭 영상 2열)
- **v2 (스쿠버홀릭 섹션 순서·PADI 교육·투어 개편 후)** — 위 항목 모두 통과(검증 보고서: `work/sportslab-official-source/final-verify-report.json`)
- **v1 (초기 제작)** — 위 항목 모두 통과
