# BM-AI-SYSTEM

BM Digital 1.0의 AI 운영 규정 공식 원본 저장소. 현재 규정 v3.27 (2026-12-29). AI 공지: `notices/`.

현재 시스템 버전은 BM_CORE·Drive STARTER·CHANGELOG 기준이다. 각 문서 머리의 버전·날짜는 그 문서의 마지막 개정 기준이며, 내용 변경이 없는 문서는 이전 번호를 유지한다. BM_VISION·READ Schema·부록 Schema·플러그인 배포 버전은 별도 버전 체계다.

**대표 일반 업무는 조직별 GUIDE, 경의선은 경의선 GUIDE, 시스템관리 요청만 별도 관리자 GUIDE를 사용한다. 직원 개시는 별도 승인 전 금지다.**

**AI는 도구에 등록된 승인 진입 설정에서 공식 `BM_STARTER`의 동일 파일 ID와 현재 위치를 확인하고 0장부터 읽는다.** 위치를 BM 루트로 고정하지 않는다. 승인된 위치 전환은 기존 참조·설정·ACL·복구 의존성을 검증한 뒤 실행하며, 설정 또는 실제 위치가 불명확하면 해당 업무를 중지한다. 전환 상태와 내부 경로는 제한 운영 기록에서 확인한다. `governance/BM_CORE.md`는 0장에 없는 세부가 필요할 때만 해당 장을 읽는다.

| 경로 | 내용 | 언제 읽나 |
|---|---|---|
| `governance/BM_CORE.md` | 공통 조약 세부 원본 | STARTER 0장에 없는 세부가 필요할 때 |
| `BM_VISION.md` | BM 중장기 비전·사업구조 | 전략·신규사업·조직방향 판단 때 |
| `governance/ops/` | 업무별 상세(프로젝트·마감·권한) | 해당 업무 때 |
| `governance/BM_DIGITAL_1.0.md` | 상위 원칙·우선순위 | 원칙 판단 때 |
| `governance/AGENT_ONBOARDING.md` | 사람·AI 투입·교체·회수 | 투입 때 |
| `governance/SYSTEM_HEALTH_CHECK.md` | 점검표 | 점검 때 |
| `templates/` | READ·결과보고서 서식 | 생성·마감 때 |
| `guides/` | 사용자 퀵가이드 | `매뉴얼` 요청 때 |
| `skills/` | AI 진입 스킬 원본 | 설치·갱신 때 |
| `CHANGELOG.md`, `archive/` | 변경기록·과거 문서 | 경위 확인 때 |
| `agents/`, `automation/`, `integrations/` | 역할·자동화·연동 문서(확정 시 추가) | 해당 시 |

공식 원본 구분: GitHub=AI 규정 / Drive=실무자료·PROJECT_READ / Sheets=BM_PROJECT_INDEX / Airtable=BM_ACCESS_REGISTRY / Docswave=행정·결재

Public 저장소다. 개인정보·계정정보·내부 리소스 ID·인증정보를 올리지 않는다.

문서관리: `governance/ops/OPS_DOCUMENTS.md` / 수집기 코드·설치·검증: `integrations/document-registry/`. 실제 가동 상태와 내부 대장 위치는 비공개 STARTER·INDEX에서 확인한다.



