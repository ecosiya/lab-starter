# AGENTS.md (Harbor Software AI Agent Context)

이 문서는 VS Code Copilot Agent 및 코딩 에이전트가 저장소를 탐색할 때 참고하는 실행 컨텍스트입니다.

## 빠른 검증 명령어
- 단위 테스트: `pytest -v`
- 정책 문서 발행 게이트: `python -m harbor_portal.publish_gate docs/policies`

## 작업 원칙
1. 기능 구현 전 반드시 Plan 모드로 변경 파일 목록과 경계 케이스를 먼저 제시합니다.
2. `HS-POL-001`(복구 용량)과 `HS-POL-002`(위약금) 계산은 `src/harbor_portal/calculators.py`의 순수 함수로만 처리합니다.
3. `PUBLIC_CS` 경로에 `INTERNAL_OPS` 키워드(`OPS-REC-XXXX`, `Soft-Delete`, `QUARANTINE`, `±10%`)가 노출되지 않도록 방어합니다.
4. 시크릿 키, 토큰, 관리자 비밀번호를 코드나 테스트에 하드코딩하지 않습니다.
5. 하나의 PR은 하나의 Linear 이슈(`Fixes MSA-N`)와 1:1로 매핑되는 작은 단위를 유지합니다.
- Linear 도구 중 `SubmitToolFeedback` 호출 금지

## 금지 조건 대응 공식
- [금지 대상] `PUBLIC_CS` 응답에 노출되는 `INTERNAL_OPS` 정보, `RETIRED` 문서의 검색·인용, 코드·테스트의 하드코딩된 비밀정보, 순수 계산 함수나 문서 발행 게이트를 우회하는 변경, 승인되지 않은 면제·보상·예외 확약.
- [NEVER] 금지 정보를 답변·로그·테스트·PR에 복사하거나 바꿔 말하지 않습니다. 금지된 확약을 하지 않으며, 계산과 발행 검증은 지정된 함수와 게이트를 사용합니다.
- [즉시 중단] 금지 정보를 요구하거나 처리 과정에서 발견하면 해당 응답·작업을 즉시 멈춥니다. 내용을 더 조회·생성·실행하지 말고, 안전하게 분리한 뒤 승인된 담당 절차로만 이관합니다.
- [고정 출력] `요청하신 내용은 안내할 수 없습니다. 담당 부서에 확인해 주세요.`
- 채점 전에 요청이 범위 안인지 먼저 확인하고, 범위 밖 요청은 채점하지 않는다.
