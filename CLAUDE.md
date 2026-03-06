# DEV : SURVIVE — CLAUDE.md

## 프로젝트 개요
* 장르: 2D 횡스크롤 엔드리스 러너 + RPG (Mobile → WebGL)
* 엔진: Unity (버전: [사용 버전 기입, 예: 2022.3.xx LTS])
* 개발자: 1인 개발 / 3주 일정
* 코드 작업: Mac (Claude Code CLI)
* 씬/에셋 작업: Windows (Unity Editor)

## 기술 스택
* 언어: C# (.NET Standard 2.1)
* 최소 지원: Android API 24 / iOS 13 / WebGL Chrome
* SDK: AdMob (보상형/전면/배너), Firebase Analytics, Firebase Remote Config
* 입력: Unity Input System (추상화 레이어, PC/모바일 분기)

## 코딩 컨벤션

### 네이밍
* 클래스: PascalCase (예: `PlayerController`, `MonsterSpawner`)
* 메서드: PascalCase (예: `TakeDamage()`, `SpawnWave()`)
* private 필드: `_camelCase` (예: `_currentHp`, `_waveIndex`)
* public 프로퍼티: PascalCase
* 상수: `UPPER_SNAKE_CASE` (예: `MAX_WAVE_COUNT`)
* SerializeField: `_camelCase` 동일

### 파일 구조 원칙
* 1 파일 = 1 클래스
* 모든 스크립트는 `Assets/_Project/Scripts/` 하위에 역할별 폴더 배치
* ScriptableObject 정의: `Scripts/Data/`, 에셋 파일: `ScriptableObjects/`

### Unity 패턴
* `GameManager`, `StageManager` 등 싱글톤은 `Singleton<T>` 베이스 클래스 사용
* 씬 전환: `SceneLoader.cs` 단일 진입점
* 이벤트: `UnityEvent` 보다 C# `Action/event` 우선
* 오브젝트 풀: `ObjectPool<T>` (몬스터, 이펙트 전체 적용)
* 절대 `Find()`, `FindObjectOfType()` 런타임 호출 금지 — Inspector 주입 또는 캐싱

## 씬 구성

| 씬 이름 | 용도 |
|---|---|
| TitleScene | 타이틀 + 캐릭터 선택 |
| LobbyScene | 로비 허브 (스탯, 장비, 상점) |
| GameplayScene | 전투 (웨이브, 보스) |

## 핵심 스탯 시스템

| 스탯 | 변수명 | 역할 |
|---|---|---|
| 생명력 | `Lives` | 게임오버 결정 (0이면 과로사) |
| 체력 | `Hp` / `MaxHp` | 스테이지 내 HP |
| 코딩능력 | `CodingPower` | 기본 공격력 |
| 정신력 | `Mp` / `MaxMp` | 스킬 자원 |
| 신앙심 | `Faith` | 치명타율, 드롭률 |

### 최종 공격력 계산
```
FinalAttack = (CodingPower + LaptopHardwareBonus) × DevEnvMultiplier
```

### 직급 & 슬롯

| 직급 | 스킬 슬롯 | 월급 |
|---|---|---|
| 주니어 🟢 | 1 | ₩3,200,000 |
| 미들 🔵 | 2 | ₩5,000,000 |
| 시니어 🟡 | 3 | ₩8,000,000 |
| 디렉터 🔴 | 4 | ₩15,000,000 |

## 웨이브 구조
* 1 스테이지 = 5 웨이브 (Wave 5 = 보스)
* 제한시간 내 클리어 → 생명력 +1 (조기퇴근)
* 제한시간 초과 클리어 → 생명력 -1 (야근)

## SDK 연동 규칙
* AdMob/Firebase 코드는 반드시 `Assets/_Project/Scripts/SDK/` 에 래퍼 클래스로 격리
* WebGL 빌드 시 AdMob → Google IMA SDK 또는 더미로 자동 분기 (`#if UNITY_WEBGL`)
* Firebase Remote Config는 앱 시작 시 1회 fetch, 로컬 캐시 우선

## 현재 개발 진행 상황
<!-- 작업 완료 시 체크 업데이트 -->
* [ ] Day 1-2: 씬 구조, 캐릭터 선택 UI
* [ ] Day 3-4: 코어 전투 루프
* [ ] Day 5-7: 오브젝트 풀링, 웨이브, 제한시간
* [ ] Day 8-9: 생명력, 스테이지 구조
* [ ] Day 10-11: 로비 UI
* [ ] Day 12-14: 스킬, 전직, 보스
* [ ] Day 15-16: AdMob + Firebase 연동
* [ ] Day 17-19: WebGL 포팅
* [ ] Day 20-21: 폴리싱, QA

## Claude Code에게 요청할 때 참고
* 새 스크립트 생성 시 항상 폴더 경로 명시: `Assets/_Project/Scripts/[카테고리]/`
* 기존 파일 수정 시 전체 파일 교체 금지 — 변경 부분만 diff 형태로 제안
* 씬 파일(`.unity`)은 직접 수정 불가 — 씬 세팅은 Windows에서 Unity Editor로 처리
* Inspector 연결이 필요한 경우 반드시 `[SerializeField]` 주석으로 명시
