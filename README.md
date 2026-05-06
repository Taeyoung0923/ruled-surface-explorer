# 선직면 탐구기 (Ruled Surface Explorer)

직선으로 곡면을 만들 수 있을까? — Phygital 수학 체험 시뮬레이터

## 개요

선직면(ruled surface)의 수학적 원리를 직관적으로 탐구할 수 있는 인터랙티브 3D 시뮬레이터입니다.
막대(직선)를 비틀면 원기둥, 쌍곡면, 원뿔 등 다양한 곡면이 만들어지는 과정을 직접 체험할 수 있습니다.

## 파일 구성

| 파일 | 설명 |
|------|------|
| `ruled-surface-43inch.html` | 43인치 전시 디스플레이 최적화 버전 (v0.3c-43) |
| `ruled-surface-explorer-v0_3c.html` | 표준 브라우저 버전 (v0.3c-p1) |
| `three.min.js` | Three.js r128 (오프라인 실행용) |

## 실행 방법

1. 파일을 모두 같은 폴더에 저장
2. HTML 파일을 Chrome 브라우저로 열기 (더블클릭 또는 드래그)
3. 인터넷 연결 시 CDN에서 Three.js를 불러오고, 오프라인 시 같은 폴더의 `three.min.js`를 사용

## 버전

### 43인치 전시 디스플레이 (ruled-surface-43inch.html)

수학체험센터 전시용 43인치 터치 디스플레이에 최적화된 버전입니다.

- **2컬럼 레이아웃**: 관람존(75%) + 터치존(25%)
- **전시/탐구 2-모드**: 전시 모드(자동 시연) ↔ 탐구 모드(인터랙티브)
- **60초 자동 복귀**: 무조작 시 전시 모드로 자동 전환
- **도슨트 즉시 리셋**: 타이틀 영역 3-tap으로 즉시 초기화

### 표준 브라우저 (ruled-surface-explorer-v0_3c.html)

PC/태블릿 브라우저에서 사용하는 범용 버전입니다.

- **TDS 4단계 구조**: 행동 → 타당화 → 공식화 → 제도화
- **도전 카드 시스템**: 4개 도전 + 예측-검증
- **갤러리**: 발견한 곡면 저장 + 은유 명명
- **수학자의 이름**: 잠금해제 → 표준형 방정식 + 3D 하이라이트

## 교육적 설계

- **놀이-우선(MR-064)**: 수학같지 않은 즐거운 놀이에서 출발하여 탐구로 진화
- **교수학적 변환(MR-065)**: 학습자 인지 경로에 맞춘 비계 설계
- **수학적 필요성(MR-076)**: 학생이 개념을 자기 문제 해결에 필요로 하는 상황 내장
- **Brousseau TDS × Feuerstein MLE**: 위임 → 밀리외 피드백 → 제도화

## 물리 엔진

ruled-surface-engine v1.2 (9함수, 인라인)

- `computeRodPoints` — 막대 좌표 생성
- `computeSurfaceVertices` — 회전 곡면 정점/법선
- `computeSectionRadius` — 수평 단면 반지름
- `computeProfileCurve` — y-ρ 프로필 곡선
- `computeStandardForm` — 일엽 쌍곡면 표준형 (a, c)
- `computeIndices` — 삼각형 인덱스 배열
- `classifySurface` — 곡면 분류 (7종)
- `computeWaistRadius` — 허리(최소 반지름) 계산
- `checkGoal` — 도전 카드 달성 판정

## 기술 스택

- **3D 렌더링**: Three.js r128
- **UI**: Vanilla JS + CSS (프레임워크 없음, 단일 HTML)
- **오프라인 동작**: CDN 실패 시 로컬 fallback

## 프로젝트

EduBridge — GNMC(경남수학문화관) Phygital 수학교육 플랫폼

## 라이선스

© 2026 EduBridge 프로젝트팀. All rights reserved.
