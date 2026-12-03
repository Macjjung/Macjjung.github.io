# Product Management Portfolio

Product Management 포트폴리오의 범용 버전과 회사 지원용 버전을 관리합니다. HTML/CSS/JavaScript만 사용하며 외부 빌드·글꼴 의존성은 없습니다.

## 현재 구성과 디자인
표지·About Me·Contents + 세 프로젝트 각각 표지·문제/판단·실행·결과 + TRIA 2장 + 경력·강점 요약·감사 인사, 총 19장입니다.
최세화 포트폴리오를 참고해 문제→판단→실행 관계도, 보상 전후 흐름, 배정 판단의 합류 도식, 결과 비교를 구성했습니다. 기본 버전의 표지·경력 요약·감사 인사는 중립색을 사용하고, 프로젝트 표지·그래프·도식은 기존 블루 계열을 유지합니다. 실제 자료가 없는 곳은 확인된 내용을 설명하는 도식을 사용하며 구매 이벤트 용어는 ‘이벤트’로 통일합니다.

## 로컬 보기
### 회사별 주소
- 기본 `/`: 범용 포트폴리오. 한국어는 `/?lang=ko`, 영어는 `/?lang=en`입니다.
- `/coupangz6/`: 기존 쿠팡 Shopping Lead PM 지원본. 한국어는 `/coupangz6/?lang=ko`, 영어는 `/coupangz6/?lang=en`입니다.
- `/wantedk4/`: Wanted용 독립 작업본. 한국어는 `/wantedk4/?lang=ko`, 영어는 `/wantedk4/?lang=en`입니다.
- Wanted 편집은 `wantedk4/` 안의 HTML·CSS·JavaScript·이미지에서만 진행합니다. Wanted는 구매 이벤트를 제외하고 TRIA를 포함한 15장이며, 쿠팡은 기존 17장을 유지합니다.
- 회사별 고정 경로는 `scripts/company_routes.json`에서 관리합니다. 패키징은 기본 범용 버전과 등록된 회사 경로를 함께 포함하고, 경로 목록 파일 자체는 포함하지 않습니다.
- 새 회사 주소는 회사명 영문 슬러그 뒤에 랜덤 소문자 1개·숫자 1개를 붙여 한 번 생성한 뒤 유지합니다. 기본 페이지에는 다른 회사 링크를 표시하지 않습니다.

### 실행
프로젝트에서 `python3 -m http.server 8000 --bind 127.0.0.1` 실행 후 `http://127.0.0.1:8000/index.html#cover`를 엽니다. 서버 없이 index.html을 브라우저로 열어도 정적 슬라이드를 볼 수 있습니다.
방향키·Home/End·버튼·목차·스와이프·이어 읽기를 지원합니다. 1920×1080 캔버스를 비례 축소하며 인쇄 시 전체 19장을 출력하도록 전환합니다. 작은 모바일 화면에서도 16:9를 유지하므로 긴 본문은 확대나 가로 화면으로 읽는 것이 적합합니다.

## 파일 역할
- `docs/CONTENT.md`: 원본 사실과 수치. 사용자 피드백과 2026-11-11 제공 영문 이력서의 기간·역할·결제·커머스 경험을 반영했습니다.
- `docs/DESIGN_SYSTEM.md`: 현재 시각적 방향·서체·색·패턴·검수 기준.
- `docs/STRUCTURE-PROPOSAL.md`: 장별 구성. `docs/REFERENCES.md`: 참고작 적용 방식.
- `docs/CONTENT-REVIEW.md`: 미확인 자료. `docs/SLIDE-REVIEW.md`: 최신 검수 결과.
- `js/locales/ko.js`: 한국어 19장 본문·고정 문구·탐색 문구.
- `js/locales/en.js`: 독립된 영어 19장. 비즈니스 문맥에 맞게 번역하고 화면 배치를 검수한 버전.
- `js/portfolio-data.js`: `?lang=ko` / `?lang=en`에 따라 사용할 콘텐츠를 선택.
- `docs/LANGUAGES.md`: 언어별 편집·검수·출력 관리 방법.
- `js/main.js`: 각 variant의 화면 생성과 탐색. `css/style.css`: 한 벌의 현재 스타일.
- `docs/archive/`: 과거 지침·슬라이드 원문·상세 기록. 현재 지침이나 배포 자료가 아닙니다.

실제 화면을 추가할 때는 `assets/images/`에 확인된 파일을 두고 `panels[n].image`에 `verified`, `src`, `alt`, `caption`을 지정합니다. 상세 형식은 DESIGN_SYSTEM.md에 있습니다. 실제 이미지가 연결되면 해당 도식 영역을 교체합니다. 06장은 상단 설명을 유지하며 좌측 하단에 무료재화 핵심 성과, 우측 하단에 사용자 제공 더 블랙 서비스 흐름 이미지를 배치합니다.

## 언어별 보기
상단 언어 선택 메뉴로 전환하면 현재 페이지와 보기 모드를 유지합니다. 일반·Wanted 버전은 한국어, 쿠팡 지원본은 영어가 기본입니다.
- 한국어: `index.html?lang=ko#cover`
- 영어: `index.html?lang=en#cover`

영어 본문·차트·레이블·탐색 문구를 번역했습니다. 원본 제품 이미지 안의 한국어는 유지하고 영어 캡션으로 설명합니다. 영어에만 글자 크기·간격을 조정했으며 한국어 콘텐츠는 유지했습니다. 관리 방법은 `docs/LANGUAGES.md`를 따릅니다.

## 검수와 패키징
`python3 scripts/check_locales.py`로 언어 간 슬라이드 구조·차트 원수치·번역 상태를 검사합니다. 패키징도 이 검사를 먼저 수행합니다.
기존 15장의 실제 캡처와 겹침·넘침 결과는 `artifacts/slide-review/`에 있습니다. 재검사는 별도 임시 프로필의 Chrome을 디버깅 포트 9333으로 실행한 뒤 `python3 scripts/verify_slides.py --url http://127.0.0.1:8000 --debug-port 9333`을 사용합니다. 검사 도구는 자신의 새 탭만 생성합니다.

`python3 scripts/package_site.py --output /tmp/portfolio-package`로 새 폴더에 패키징합니다. 기존 출력 폴더는 덮어쓰지 않습니다. 활성 소스·favicon·현재 데이터에 명시된 검증 이미지 외에는 포함하지 않습니다. 참고 PDF·archive·비공개 자료·사용하지 않는 원본 이미지는 제외됩니다.

온라인 게시와 로컬 수정은 별개입니다. 이번 변경은 커밋·push·온라인 게시를 수행하지 않았습니다.

## 기본본 TRIA 추가 · 2026-12-04
기본본은 기존 구매 이벤트를 포함한 세 프로젝트를 유지하고 16~17장에 TRIA를 추가했다. 18~19장은 경력 요약·감사 인사다. TRIA 실제 화면 두 장을 전환·확대할 수 있다. 기본본의 중립색 표지 및 회사별 독립 구성은 유지했다.
