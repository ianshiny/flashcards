<div align="center">

# 🗂️ 플래시카드 암기장

### 뒤집고, 떠올리고, 걸러내고. 외울 것만 남기는 3D 플래시카드

<br>

<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3_3D-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
<img src="https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
<br>
<img src="https://img.shields.io/badge/dependencies-0-4f46e5?style=flat-square" alt="의존성 0">
<img src="https://img.shields.io/badge/single_file-index.html-7c3aed?style=flat-square" alt="단일 파일">
<img src="https://img.shields.io/badge/offline-ready-15803d?style=flat-square" alt="오프라인">
<img src="https://img.shields.io/badge/mobile-responsive-0ea5e9?style=flat-square" alt="반응형">
<img src="https://img.shields.io/badge/a11y-keyboard_friendly-f59e0b?style=flat-square" alt="키보드 접근성">

<br><br>

<a href="https://flashcards-alpha-lemon.vercel.app"><img src="https://img.shields.io/badge/▶_바로_써보기-flashcards--alpha--lemon.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel에서 바로 써보기"></a>

<br><br>

**설치도, 서버도, 인터넷도 필요 없어요.**<br>
`index.html` 하나를 더블클릭하면 바로 시작합니다.

<br>

[✨ 기능](#-주요-기능) · [🚀 시작하기](#-시작하기) · [⌨️ 단축키](#️-키보드-단축키) · [🧠 학습 흐름](#-학습-흐름) · [🛠️ 기술](#️-기술-하이라이트) · [🗺️ 로드맵](#️-로드맵)

<br>

<img src="docs/grid.png" alt="플래시카드 암기장 메인 화면" width="900">

</div>

<br>

## 📸 미리보기

<table>
  <tr>
    <td align="center" width="68%">
      <img src="docs/study.png" alt="학습 모드"><br>
      <sub><b>🎯 학습 모드</b>: 한 장씩 집중해서, 키보드만으로</sub>
    </td>
    <td align="center" width="32%">
      <img src="docs/mobile.png" alt="모바일 화면"><br>
      <sub><b>📱 모바일</b>: 360px까지 깨지지 않는 반응형</sub>
    </td>
  </tr>
</table>

<br>

## ✨ 주요 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔄 3D 카드 뒤집기</h3>
      클릭 한 번이면 카드가 Y축으로 180° 회전합니다.<br>
      앞면은 <b>질문</b>, 뒷면은 <b>정답</b>. 진짜 카드처럼 넘겨보세요.
    </td>
    <td width="50%" valign="top">
      <h3>✅ 암기 완료 필터</h3>
      외운 카드는 <code>외웠어요</code> 한 번으로 표시하고,<br>
      <b>전체 · 미암기 · 암기 완료</b> 탭으로 남은 카드만 골라 봅니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 과목별 관리</h3>
      영어 단어, 한국사, 자격증…<br>
      과목(덱)을 나눠 만들고, 과목마다 진행률을 따로 확인합니다.
    </td>
    <td width="50%" valign="top">
      <h3>🎯 학습 모드</h3>
      한 장씩 크게 보며 <kbd>O</kbd> / <kbd>X</kbd>로 채점하고,<br>
      끝나면 <b>틀린 카드만 한 번 더</b> 돌릴 수 있습니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>💾 자동 저장</h3>
      모든 변경은 브라우저 <code>localStorage</code>에 즉시 저장됩니다.<br>
      새로고침해도, 내일 다시 열어도 그대로예요.
    </td>
    <td width="50%" valign="top">
      <h3>📦 가져오기 / 내보내기</h3>
      전체 데이터를 JSON 파일 하나로 백업하고,<br>
      다른 기기에서 <b>합치기</b> 또는 <b>덮어쓰기</b>로 복원합니다.
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 세부 기능 전체 보기</b></summary>
<br>

| 영역 | 기능 |
|---|---|
| **과목** | 추가 · 선택 · 이름 변경 · 삭제(카드 수 확인) · 과목별 진행률 · 빈 이름/중복 이름 방지 |
| **카드** | 추가 · 수정 · 삭제 · 다른 과목으로 이동 · 섞기 · 긴 텍스트 카드 안 스크롤 |
| **암기** | 앞면/뒷면 어디서든 `외웠어요` · 필터 3종 + 개수 · 진행 막대 · 🎉 전부 외우면 축하 배너 · 암기 상태 초기화 |
| **학습 모드** | 현재 과목 + 현재 필터 기준 · 섞어서 학습 옵션 · 진행 표시 `3 / 12` · 결과(외움/다시/건너뜀) · 틀린 카드 재학습 |
| **데이터** | `localStorage` 자동 저장 · JSON 내보내기/가져오기 · 잘못된 파일 거부 · 깨진 저장 데이터 자동 복구 |
| **접근성** | 키보드만으로 전체 조작 · `aria-pressed`로 뒤집힘 상태 전달 · `prefers-reduced-motion` 대응 |

</details>

<br>

## 🚀 시작하기

**🌐 웹에서 바로:** https://flashcards-alpha-lemon.vercel.app

**💻 내 컴퓨터에서:**

```bash
# 1. 저장소 받기
git clone https://github.com/ianshiny/flashcards.git

# 2. 열기. 끝!
start flashcards/index.html      # Windows
open  flashcards/index.html      # macOS
```

> [!TIP]
> 처음 열면 **웹 기초**, **영어 단어** 샘플 과목이 들어 있어요. 마음껏 뒤집어보고 지운 뒤 나만의 카드를 만드세요.

> [!IMPORTANT]
> 데이터는 **지금 쓰는 브라우저 안에만** 저장됩니다. 브라우저 데이터를 지우면 함께 사라지니, 가끔 사이드바의 **내보내기**로 백업해 두세요.

<br>

## ⌨️ 키보드 단축키

<table>
  <tr>
    <th>상황</th><th>키</th><th>동작</th>
  </tr>
  <tr>
    <td rowspan="2"><b>카드 목록</b></td>
    <td><kbd>Tab</kbd></td><td>카드 · 버튼 사이 이동</td>
  </tr>
  <tr>
    <td><kbd>Space</kbd> / <kbd>Enter</kbd></td><td>카드 뒤집기</td>
  </tr>
  <tr>
    <td><b>카드 추가</b></td>
    <td><kbd>Ctrl</kbd> + <kbd>Enter</kbd></td><td>바로 추가</td>
  </tr>
  <tr>
    <td rowspan="5"><b>🎯 학습 모드</b></td>
    <td><kbd>Space</kbd></td><td>뒤집기</td>
  </tr>
  <tr>
    <td><kbd>O</kbd></td><td>✅ 외웠어요 → 다음 카드</td>
  </tr>
  <tr>
    <td><kbd>X</kbd></td><td>🔁 다시 볼 카드 → 다음 카드</td>
  </tr>
  <tr>
    <td><kbd>←</kbd> <kbd>→</kbd></td><td>이전 / 다음 (표시 없이 이동)</td>
  </tr>
  <tr>
    <td><kbd>Esc</kbd></td><td>학습 종료</td>
  </tr>
</table>

> [!NOTE]
> 한글 입력 상태(<kbd>ㅐ</kbd> <kbd>ㅌ</kbd>)에서도 <kbd>O</kbd> <kbd>X</kbd> 단축키가 그대로 동작합니다.

<br>

## 🧠 학습 흐름

```mermaid
flowchart LR
    A([📖 질문 보기]) --> B{💭 정답이<br/>떠오르나?}
    B -- 클릭 / Space --> C[🔄 뒤집어서 확인]
    C --> D{맞혔나?}
    D -- O --> E[✅ 암기 완료]
    D -- X --> F[🔁 다시 볼 카드]
    B -- 이미 앎 --> E
    F --> G([🎯 틀린 카드만<br/>한 번 더])
    G --> A
    E --> H([🙈 미암기 필터에서<br/>자동으로 숨김])

    style A fill:#eef0ff,stroke:#4f46e5,color:#1f2333
    style C fill:#4f46e5,stroke:#4f46e5,color:#fff
    style E fill:#e6f6ec,stroke:#15803d,color:#15803d
    style F fill:#fdecec,stroke:#dc2626,color:#dc2626
    style G fill:#f3e8ff,stroke:#7c3aed,color:#1f2333
    style H fill:#e6f6ec,stroke:#15803d,color:#1f2333
```

<br>

## 🛠️ 기술 하이라이트

<details>
<summary><b>🎴 3D 뒤집기는 이렇게 만들었어요</b></summary>
<br>

```css
.scene { perspective: 1000px; }                 /* 원근감 */

.card {
  transform-style: preserve-3d;                 /* 자식 면을 3D 공간에 배치 */
  transition: transform .6s cubic-bezier(.4, .2, .2, 1);
}
.card.is-flipped { transform: rotateY(180deg); }

.face { backface-visibility: hidden; }          /* 등 돌린 면은 숨김 */
.back { transform: rotateY(180deg); }           /* 뒷면은 미리 돌려둠 → 글자가 거울처럼 안 보임 */
```

**한 겹 더 챙긴 부분:** 일부 브라우저에서 스크롤 영역이 있는 면은 `backface-visibility`가 무시돼 반대쪽 글자가 비칠 때가 있어요. 그래서 회전이 **정확히 절반(0.3초) 지난 시점**에 `visibility`를 바꾸도록 지연 전환을 함께 걸었습니다.

```css
.face { transition: visibility 0s linear .3s; }
```

</details>

<details>
<summary><b>🗄️ 데이터 구조</b></summary>
<br>

```jsonc
// localStorage key: "flashcards.v1"
{
  "version": 1,
  "decks": [
    {
      "id": "d_…",
      "name": "웹 기초",
      "cards": [
        {
          "id": "c_…",
          "question": "HTTP 상태 코드 404의 의미는?",
          "answer": "Not Found",
          "memorized": false,
          "createdAt": 1733650000000
        }
      ]
    }
  ],
  "ui": { "currentDeckId": "d_…", "filter": "all" }
}
```

내보내기 파일도 같은 구조를 씁니다(`ui` 제외). 그래서 백업 파일을 그대로 다시 가져올 수 있어요.

</details>

<details>
<summary><b>🛡️ 안전 장치</b></summary>
<br>

- **HTML 삽입 방지:** 모든 사용자 입력은 `textContent`로만 화면에 넣습니다. `<script>`를 입력해도 글자로 보여요.
- **가져오기 검증:** 구조가 하나라도 어긋난 파일은 통째로 거부하고, 기존 데이터는 건드리지 않습니다.
- **덮어쓰기 이중 확인:** 되돌릴 수 없는 작업은 한 번 더 묻습니다.
- **저장 데이터 복구:** 저장된 데이터가 깨져 있으면 샘플로 시작하고 콘솔에 경고를 남깁니다.

</details>

<br>

<div align="center">

| 📄 파일 | 🧩 라이브러리 | 🌐 서버 | ⚡ 빌드 |
|:---:|:---:|:---:|:---:|
| **1개** | **0개** | **필요 없음** | **필요 없음** |

</div>

<br>

## 📁 프로젝트 구조

```
flashcards/
├── 📄 index.html                    # 앱 전체 (HTML + CSS + JS)
├── 📋 26_플래시카드_암기장_PRD.md    # 기획 문서 (요구사항 · 화면 · 검수 기준)
├── 📖 README.md
└── 🖼️ docs/                         # README 스크린샷
    ├── grid.png
    ├── study.png
    └── mobile.png
```

<br>

## 🗺️ 로드맵

- [x] 3D 카드 뒤집기
- [x] 암기 완료 표시 & 필터
- [x] 과목(덱)별 관리
- [x] 학습 모드 + 틀린 카드 재학습
- [x] JSON 가져오기 / 내보내기
- [x] 모바일 반응형 & 키보드 접근성
- [ ] 🌙 다크 모드
- [ ] 📊 간격 반복(SRS): 잊어버릴 때쯤 다시 보여주기
- [ ] 📑 CSV 가져오기 (엑셀에서 카드 한 번에 만들기)
- [ ] 🖼️ 이미지 카드

<br>

<div align="center">

---

<sub>Made with ☕ and 🧠 · 한 장씩 뒤집다 보면 어느새 다 외워져 있을 거예요.</sub>

</div>
