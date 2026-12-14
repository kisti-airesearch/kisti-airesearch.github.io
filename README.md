# Large-scale AI Research Center @ KISTI

Website of the **Large-scale AI Research Center**, Division of AI and Data,
Korea Institute of Science and Technology Information (KISTI).

Live: https://kisti-airesearch.github.io

> 아래 운영 가이드는 사이트를 이어받아 관리할 분을 위해 한국어로 작성했습니다.

---

## 1. 한눈에 보기

- 순수 HTML/CSS 정적 사이트입니다. 빌드 과정이 없습니다.
- `main` 브랜치에 push하면 GitHub Pages가 자동으로 배포합니다. 반영까지 보통 1~2분 걸립니다.
- **저장소가 공개(public)입니다.** 커밋된 파일은 누구나 볼 수 있고, Pages가
  `https://kisti-airesearch.github.io/<경로>`로 그대로 서비스합니다. HTML 주석도
  "페이지 소스 보기"로 보입니다. → [7장](#7-공개-저장소-주의사항)

## 2. 파일 구조

| 경로 | 내용 |
| --- | --- |
| `index.html` | 메인 — 소개, 최신 뉴스 헤드라인, 연구 분야, KONI 모델, 연락처 |
| `research.html` | 연구 분야·KONI 제품 상세, 데모 영상 링크 |
| `people.html` | 구성원 (센터 / AI Model Research Team / Autonomous Intelligence System Research Team) |
| `publications.html` | 논문 목록 |
| `news.html` | 센터가 직접 내는 소식 (행사, MOU, 수상 등) — 전문과 사진 |
| `media.html` | 외부 언론 보도, YouTube 영상 |
| `AI_Co-Scientist_promo_v6.html` | AI Co-Scientist 홍보 페이지. research.html의 AI Co-Scientist 제목에서 링크됩니다. 이미지가 내장된 단독 파일입니다 |
| `assets/css/style.css` | 전체 스타일 |
| `assets/js/main.js` | 모바일 메뉴 토글 |
| `images/` | 사이트에서 쓰는 웹용 이미지 (로고, 마스코트, 뉴스 사진, 파비콘) |
| `source/image/` | 원본 이미지 (뉴스 사진 원본, KONI 로고 원본). 웹용 이미지를 다시 만들 때 씁니다 |
| `.nojekyll` | GitHub Pages의 Jekyll 처리를 끄는 빈 파일입니다. 지우지 마세요 |

## 3. 작업 순서

여러 사람이 같은 저장소를 고칩니다. 작업 전에 항상 최신본부터 받으세요.

```bash
git pull                     # 1. 최신본 받기 (안 하면 push가 거부됩니다)
# 2. 파일 수정
# 3. 수정한 html 파일을 브라우저로 직접 열어 확인
git add -A
git commit -m "무엇을 바꿨는지"
git push                     # 4. 1~2분 뒤 사이트에 반영
```

push가 `rejected (fetch first)` 또는 `(non-fast-forward)`로 거부되면 다른 사람이 먼저
올린 커밋이 있다는 뜻입니다. `git pull --rebase`로 받은 뒤 다시 push하세요.
**`git push --force`는 쓰지 마세요.** 다른 사람의 작업이 지워집니다.

## 4. 페이지별 업데이트 방법

각 HTML 파일 안에도 `HOW TO ADD ...` 주석으로 작성법이 적혀 있습니다.

### 4.1 뉴스 (news.html + index.html)

1. **news.html**에 전체 내용을 씁니다. 해당 연도 목록 맨 위(최신순)에 기존 `<li>` 블록을 복사해 추가합니다.
   - `id`: 짧은 영문 슬러그 (예: `kdd-2026`). `news.html#kdd-2026`처럼 항목 하나만 공유할 때 씁니다
   - `<time>`: `YYYY.MM.DD`
   - `<h3>`: 제목. 메인에 한 줄로 들어갈 길이로 씁니다
   - `<p>`: 본문 (영문)
   - 사진: `<div class="news-figures">` 안에 `<img>`를 넣습니다. 세로로 긴 사진 한 장이면 `class="news-figures portrait"`로 폭을 줄입니다
2. **index.html**의 News 섹션에 **제목만** 복사합니다. 메인은 **최신 3건만** 유지하고,
   가장 오래된 항목은 메인에서만 지웁니다 (news.html에는 그대로 둡니다).

구분: 우리가 내는 소식은 **news.html**, 외부 언론이 우리를 다룬 기사는 **media.html**에 넣습니다.

### 4.2 언론 보도 (media.html)

`News` 섹션의 해당 연도 목록 맨 위에 추가합니다. 형식은 `날짜 | 기사 제목(링크) — 매체명`입니다.
기사 주소 끝의 추적용 파라미터(`?utm_...` 등)는 지우고 넣으세요.

### 4.3 논문 (publications.html)

**머리표 규칙**

| 머리표 | 대상 |
| --- | --- |
| `[J#]` | 저널 |
| `[C#]` | 학술대회 (ACL Findings 포함) |
| `[W#]` | 워크숍 |

- 번호는 종류별로 따로 매기고, **오래된 논문이 1번**입니다. 연도가 바뀌어도 번호는 이어집니다.
  새 논문은 그 종류의 다음 번호를 받고, 기존 번호는 바뀌지 않습니다.
- 목록은 **최신순**으로 놓습니다. 같은 학회 논문끼리는 제목 알파벳순입니다.
- 연도 섹션은 게재(학회 개최) 연도 기준입니다. 예: 2027년 2월 AAAI 발표 논문은 `2027` 섹션.

**표기**

- 수락됐지만 아직 게재 전이면 학회·저널명 뒤에 `(accepted)`를 붙입니다. 게재되면 지우고 권호·논문 번호를 적습니다.
- 링크는 가능하면 `https://doi.org/...` 형식을 씁니다 (출판사 사이트 구조가 바뀌어도 깨지지 않습니다). DOI가 없으면 ACL Anthology, OpenReview, arXiv 순으로 씁니다.
- 저자명은 **논문에 실린 표기 그대로** 씁니다 (People 페이지 표기와 다를 수 있습니다).
- 학회명 구분자는 `ICML 2026&nbsp;— The Forty-Third ...`처럼 `&nbsp;—`를 씁니다. 줄이 넘어갈 때 `—`만 다음 줄로 떨어지지 않게 하기 위해서입니다.
- **수정 중(revision)이거나 심사 중인 논문은 올리지 마세요.** 주석으로 감춰도 공개됩니다 ([7장](#7-공개-저장소-주의사항)).

### 4.4 구성원 (people.html)

`<div class="person">` 블록을 복사합니다. 팀 안에서는 팀장(`lead-card`)이 맨 앞이고, 나머지는
**이름(given name) 알파벳순**입니다. 직책이 여러 개면 ` / `로 구분합니다
(예: `Principal Researcher / UST Professor`). 연구분야는 첫 글자만 대문자로 씁니다.

### 4.5 연구 (research.html)

`<div class="research-block">` 하나가 항목 하나입니다. 데모 영상은 본문 끝에 이렇게 넣습니다.

```html
<p class="video-link">
  <a href="https://youtu.be/영상ID" target="_blank" rel="noopener">▶ Watch demo on YouTube</a>
</p>
```

KONI 제품을 새로 추가하면 index.html의 `KONI Group` 카드에도 링크를 넣으세요.

### 4.6 메뉴·푸터를 바꿀 때

상단 메뉴와 푸터(주소, 연락처, 사이트 링크)는 **6개 페이지에 똑같이 복사되어 있습니다.**
하나를 바꾸면 6개 모두 바꿔야 합니다. 새 페이지를 만들 때도 기존 페이지를 복사해서 시작하세요.
메뉴·푸터·파비콘·스타일시트 링크가 함께 따라옵니다.

## 5. 이미지 다루기

1. 원본을 `source/image/news/` 또는 `source/image/research/`에 넣습니다.
2. 웹용으로 줄여서 `images/`에 넣습니다. 기준은 **가로 1600px, 파일당 수백 KB 이하**입니다.
   휴대폰 원본은 3~4MB라 그대로 쓰면 페이지가 매우 느려집니다. ffmpeg 예시:
   ```bash
   ffmpeg -i source/image/news/EVENT2027_img01.jpeg -vf scale=1600:-2 -q:v 4 images/EVENT2027_img01.jpg
   ```
3. 파일 이름은 `행사명연도_imgNN.jpg` 형식입니다 (예: `KDD2026_img01.jpg`). GitHub Pages는 대소문자를 구분합니다.
4. `<img>`에는 `alt`(설명), `width`/`height`(실제 픽셀 크기), `loading="lazy"`를 넣습니다.

**외부 이미지 주소를 직접 걸지 마세요.** LinkedIn 등에서 복사한 이미지 주소는 대개 서명된 임시 링크
(`?e=...&t=...`)라 몇 주 뒤 만료됩니다. 파일을 받아서 위 절차대로 넣으세요.

## 6. 꼭 지킬 규칙

### CSS를 바꾸면 `?v=` 값을 올리세요

모든 페이지가 스타일시트를 `assets/css/style.css?v=2026-12-14`처럼 버전을 붙여 불러옵니다.
**style.css를 수정하면 6개 페이지의 `?v=` 값을 모두 새 값(보통 날짜)으로 바꾸세요.**
안 바꾸면 방문자 브라우저가 캐시에 남은 예전 CSS를 새 HTML과 함께 써서 레이아웃이 깨집니다.
2026년 10월에 연구 페이지가 실제로 이렇게 깨졌습니다.

### 특수문자는 HTML 엔티티로 쓰세요

`&` → `&amp;`, `×` → `&times;`, 줄바꿈되지 않는 공백 → `&nbsp;`.
파일은 UTF-8입니다. 에디터에서 인코딩을 바꾸지 마세요.

## 7. 공개 저장소 주의사항

이 저장소와 사이트는 **전부 공개**입니다.

- **HTML 주석(`<!-- -->`)도 공개입니다.** 화면에만 안 보일 뿐, 페이지 소스와 GitHub에서 누구나 읽을 수 있습니다. 비공개 정보를 주석으로 숨기지 마세요.
- 한 번 커밋한 내용은 나중에 지워도 **git 기록에 남습니다.**
- 올리지 말 것: 협약서·공문 원본(PDF 등), 서명자 개인정보, 심사 중인 논문 제목, 내부 사업명.
- MOU 뉴스는 **협약 사실, 상대 기관, 날짜, KISTI의 역할, 기간** 정도만 요약해서 씁니다.
- `.gitignore`에 올리면 안 되는 파일 목록과 그 이유가 적혀 있습니다.

## 8. 문제 해결

**사이트에서 사진이 깨져 보이는데 저장소 파일은 정상일 때**

GitHub Pages가 배포 중에 파일을 빈 상태(0바이트)로 올리는 경우가 있습니다
(2026년 12월에 실제로 발생). 다시 배포하면 고쳐집니다. 아무 수정이나 커밋해서 push하세요.
아래 두 주소를 열어 보면 어느 쪽 문제인지 알 수 있습니다.

- 사이트: `https://kisti-airesearch.github.io/images/파일명`
- 원본: `https://raw.githubusercontent.com/kisti-airesearch/kisti-airesearch.github.io/main/images/파일명`

**수정했는데 사이트에 안 보일 때**

1~2분 기다린 뒤 `Ctrl+Shift+R`(강력 새로고침)을 누르세요. 배포 진행 상황은 GitHub 저장소의
**Actions** 탭에서 볼 수 있습니다.

## 9. 남은 할 일 (2026년 12월 기준)

| 언제 | 할 일 |
| --- | --- |
| 2027년 2월 AAAI 발표 후 | `[C7]` Union-SD의 `(accepted)`를 지우고 논문 링크 추가 |
| Re-Anchor 게재 시 | `[J6]`의 `(accepted)`를 지우고 권호·DOI 추가. 2027년에 게재되면 2027 섹션으로 이동 |
| KEIR LNCS 후속 출판물 발간 시 | `[W1]`의 `Workshop` 링크를 논문 DOI(`Paper`)로 교체 |
