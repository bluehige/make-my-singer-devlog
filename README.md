# 🎤 오늘부터 프로듀서 (*MAKE MY SINGER!*) — 개발기 아카이브

> 이 저장소에는 **공개 가능한 개발기·설계 의사결정·AI 보컬 연구 기록·UI 진화 스크린샷**만 있습니다.
> 게임 소스코드, 보컬 생성·복원 엔진 구현, 원본 기획서, 음성 파일, 서버 운영 정보는 비공개 저장소(`bluehige/make-my-singer`)에 별도 보관합니다.

> **게임 제목**: 오늘부터 프로듀서 — *MAKE MY SINGER!*
> **장르**: 보컬 프로듀싱 · 육성 비주얼노블 시뮬레이션 + 로컬 오픈소스 AI 노래 제작
> **엔진**: Godot 4.6.3-stable (`gl_compatibility`, Desktop & WebAssembly 단일 스레드)
> **보컬 연구·제작 환경**: 단일 로컬 GPU(RTX 5080 16GB VRAM) · 오프라인 오픈소스 중심 파이프라인
> **개발 기간**: `2026-10` ~ `2026-12-24` (진행 중)
> **개발 방식**: 1인 개발자 + AI 멀티에이전트 협업 (`GamePlanner` 작업 계약서 + 검증 게이트 + LLM Wiki)

---

## 1. 공개 / 비공개 분리 원칙

| 구분 | 보관 위치 | 포함 범위 |
|---|---|---|
| **공개 아카이브 (현재 저장소)** | `bluehige/make-my-singer-devlog` (Public) | 개발 연대기, UI/UX 진화 비교, 26차+ 로컬 AI 가창 실험 교훈, 10대 금지 규칙(P1~P10), WebAssembly 최적화·버그 해결 기록, 선별 스크린샷 |
| **비공개 핵심 저장소** | `bluehige/make-my-singer` (Private) | Godot 게임 전체 소스(`game/`), 3단 보컬 엔진·릴레이(`tools/`), 원본 통합 기획서·결정대장, 보이스 매니페스트, 내부 작업 지시서·실험 스크립트 |
| **로컬 전용 (Git 미포함)** | 개발 PC / 서버 전용 | 무손실/압축 음성 파일(`.wav`/`.opus`), 모델 가중치, 웹 배포 번들·서버 운영 설정·라이브 테스트 주소 |

---

## 2. 한눈에 보는 개발 타임라인

```mermaid
flowchart LR
    P1["2026-10 ~ 11\n보컬 PoC · 규칙 설계\n2~4분 완곡 기준 확정"] --> P2["2026-12-01 ~ 02\nGodot 4.6.3 전환\n4영역 VN · V2+ · V3 UI"]
    P2 --> P3["2026-12-14 ~ 19\n1~26차 보컬 엔진 사투\n25차 5단 CPU 복원 완성"]
    P3 --> P4["2026-12-21\n10대 금지 규칙(P1~P10)\n실측 감사·오디션 풀믹스"]
    P4 --> P5["2026-12-22 ~ 23\n5인 Voice Lock · 405클립\n3단 보컬 전 20챕터 전환"]
    P5 --> P6["2026-12-24\n웹 304 캐시 · 실측 자막 싱크\n자동 선별 · 제작실 핍진성"]
```

---

## 3. 화면으로 보는 UI 진화

| 초기 Godot V2+ 프로토타입 (`2026-12-02`) | Studio Editorial V3 주간 편성 (`2026-12-24`) |
|---|---|
| [![초기 Godot V2+ 프로토타입](screenshots/01_early_godot_poc.jpg)](01_CONCEPT_AND_UI_EVOLUTION.md) | [![Studio Editorial V3 주간 편성](screenshots/03_chapter1_weekly_hub.jpg)](01_CONCEPT_AND_UI_EVOLUTION.md) |
| 젤리 베벨 버튼·단순 카드 구성의 초기 시안 | 4영역 비주얼노블 구도 · Pretendard 타이포 · 실시간 피로/목 예측 |

| 5인 보컬 제작실 — 핍진성 개편 후 | 5번째 캐릭터 '오나래' 제작안 최종 검토 |
|---|---|
| [![보컬 제작실](screenshots/05_vocal_studio_editor.jpg)](03_FIVE_CAST_VOICE_LOCK_AND_3STAGE_STUDIO.md) | [![오나래 제작안 검토](screenshots/06_vocal_studio_review_narae.jpg)](03_FIVE_CAST_VOICE_LOCK_AND_3STAGE_STUDIO.md) |
| 엔진·모델·수동 후보수 UI를 걷어내고 실제 녹음실 어휘로 통일 | 캐릭터별 맞춤 키·음역 예산 및 가사 시트 검토 화면 |

---

## 4. 목차 (주제별 개발기)

| 장 | 문서 | 핵심 내용 |
|---|---|---|
| **01장** | [01_CONCEPT_AND_UI_EVOLUTION.md](01_CONCEPT_AND_UI_EVOLUTION.md) | 웹 스프레드시트 시제품의 실패 교훈에서 Godot 4.6.3 4영역 VN · Studio Editorial V3까지 |
| **02장** | [02_VOCAL_AI_26_ROUNDS_AND_10_RULES.md](02_VOCAL_AI_26_ROUNDS_AND_10_RULES.md) | 단일 16GB GPU 로컬 AI 가창 26차 실험기, "째짐"의 진짜 원인 규명, 10대 절대 금지 규칙(P1~P10) |
| **03장** | [03_FIVE_CAST_VOICE_LOCK_AND_3STAGE_STUDIO.md](03_FIVE_CAST_VOICE_LOCK_AND_3STAGE_STUDIO.md) | 5인 캐릭터 보이스 락(405클립 + 무손실 44.1 kHz 앵커), 자유 작곡 3단 파이프라인, 실측 가사 싱크 & 차순위 자동 재시도 |
| **04장** | [04_WEB_OPTIMIZATION_AND_LIVE_FIXES.md](04_WEB_OPTIMIZATION_AND_LIVE_FIXES.md) | 웹 55 MB 재다운로드 해소(`ETag`/`304`), WASM 툴팁 16진수 코드 박스 버그, 제작실 핍진성(Diegetic UI) 전면 개편 |
| **부록** | [CHANGELOG_TIMELINE.md](CHANGELOG_TIMELINE.md) | `2026-10` ~ `2026-12-24` 정제 마일스톤 및 주요 커밋 연대기 |

---

## 5. 핵심 개발 원칙 (요약)

1. **수치는 거르는 도구일 뿐, 청취 합격이 아니다 (`P10` · E4 게이트)**: 피치 오차(`±50¢`), 화자 유사도, LUFS, ASR 가사 일치율이 모두 통과해도 사람이 블라인드로 직접 듣고 *"다시 듣고 싶은가"*를 통과하기 전에는 절대 PASS를 선언하지 않습니다.
2. **규칙과 UI의 완전 분리**: 1~2장 스탯·피로·목 상태·긴장·평가 계산은 정수 결정론 규칙 엔진(`PM=1000`, 시드 분리)에 단일 원천으로 두고 UI에서 수치를 하드코딩하지 않습니다.
3. **16GB GPU 공존 설계**: 게임 클라이언트는 `gl_compatibility` 저메모리 모드를 유지해, 로컬 AI 노래 생성 워커와 같은 PC에서도 안정적으로 공존합니다.
