# claude-routines-warmup

> Claude의 5시간 사용 창을 원하는 시간에 리셋되도록 자동화하는 가장 쉬운 방법.  
> **CLI 설치 불필요 · 코딩 불필요 · 웹 브라우저만 있으면 됩니다.**

---

## 왜 이게 필요한가?

Claude는 **5시간 롤링 윈도우** 방식으로 사용량을 측정해요.  
첫 메시지를 보낸 순간부터 타이머가 시작되고, 5시간 후에 사용량이 리셋돼요.

예를 들어 아침 9시에 첫 메시지를 보내면 → 오후 2시에 리셋.  
오후 2시부터 오후 5시까지 근무시간 내에 세션을 2번밖에 못 쓰게 되는 거예요.

**해결책:** 근무 시작 전인 새벽에 미리 워밍업 메시지를 자동으로 보내서 타이머를 맞춰두는 것.

예) 새벽 5시에 자동 실행 → 오전 10시 리셋 → 오후 3시 리셋  
→ 9시~18시 근무시간 동안 **3세션** 사용 가능

---

## 준비물

- Claude **Pro, Max, Team, Enterprise** 플랜 (Free 플랜은 루틴 기능 없음)
- 웹 브라우저

---

## 설정 방법 (5분 소요)

### 1단계 — 루틴 페이지 열기

[claude.ai/code/routines](https://claude.ai/code/routines) 접속 후 **"New routine"** 클릭

![1단계](screenshots/screenshots1.png)

---

### 2단계 — 루틴 기본 정보 입력

- **이름(Name):** `세션 워밍업` (아무 이름이나 가능)
- **지침(Instructions):** `안녕`

> 지침 내용은 중요하지 않아요. 루틴이 실행되는 것 자체가 세션을 시작시키거든요.  
> 토큰을 최소한으로 소모하기 위해 짧게 입력하세요.

- **모델(Model):** `Claude Haiku` 선택 (가장 저렴하게 토큰 소모)

![2단계](screenshots/screenshots2.png)

---

### 3단계 — 저장소 선택 스킵

저장소(Repository) 선택 항목은 **선택 사항**이에요. 그냥 넘어가세요.

![3단계](screenshots/screenshots3.png)

---

### 4단계 — 트리거 설정 (핵심!)

**"Select a trigger"** 섹션에서 **Schedule** 선택

반복 주기와 시간을 UI에서 직접 선택할 수 있어요. 코드나 크론 표현식 없이 원하는 시간을 클릭으로 설정하면 돼요.

예) 반복: `매일` / 시간: `오전 5:00`

![4단계](screenshots/screenshots4.png)

---

### 5단계 — 저장

**"Create"** 버튼 클릭. 완료!

이제 매일 설정한 시간에 자동으로 루틴이 실행되고 5시간 타이머가 시작돼요.

![5단계](screenshots/screenshots5.png)

---

## 내 스케줄에 맞는 워밍업 시간 계산하기

**공식:** 워밍업 시간 = 근무 시작 시간 − (5시간 − 원하는 여유 시간)

| 워밍업 시간 | 1차 리셋 | 2차 리셋 | 적합한 스케줄 |
|---|---|---|---|
| 새벽 4시 | 오전 9시 | 오후 2시 | 9시 출근 |
| 새벽 5시 | 오전 10시 | 오후 3시 | 9시 출근 (여유 있게) |
| 새벽 6시 | 오전 11시 | 오후 4시 | 10시 출근 |

---

## 사용량 확인

[claude.ai/settings/usage](https://claude.ai/settings/usage) 에서 확인 가능한 항목:

- 5시간 세션 사용량
- 주간 사용량
- **루틴 일일 실행 횟수** (플랜에 따라 한도 있음)

> Pro 플랜 기준 루틴 일일 한도는 약 5회예요.  
> 워밍업 1회 실행 = 루틴 한도 1회 소모.  
> 하루 2번 워밍업이 필요하다면 한도 2회 사용.

---

## 주의사항

- 루틴 실행 = 사용량 **아주 조금** 소모 (Haiku 모델 + 한 단어 = 극소량)
- Claude Code, Claude.ai 채팅, Cowork은 **동일한 사용량 풀**을 공유해요
- 루틴은 **Research Preview** 상태라 기능이 변경될 수 있어요

---

## 관련 프로젝트 (CLI 방식)

CLI 환경에 익숙한 개발자라면 아래 프로젝트도 참고하세요:

- [tappress/claude-code-warmup](https://github.com/tappress/claude-code-warmup) — Vercel Cron 방식
- [vdsmon/claude-warmup](https://github.com/vdsmon/claude-warmup) — GitHub Actions 방식
- [nomadictuba2005/claude-session-keeper](https://github.com/nomadictuba2005/claude-session-keeper) — Node.js 방식

---

## 기여 / 이슈

스크린샷 업데이트, 번역 개선, 오류 제보 등 PR/Issue 환영해요!
