# AI Global Pipeline 위키

Claude Code · Gemini CLI · Antigravity(agy) · Codex 4개 AI 코딩 CLI가 **같은 유지보수 절차**를 따르게 하는 규칙·훅·검사 도구 모음입니다.

> 이 위키는 개요와 길잡이입니다. 명령·숫자·세부 규칙의 기준은 항상 `main` 브랜치의 파일입니다.
> 위키와 저장소가 다르면 저장소가 맞습니다.

## 페이지

| 페이지 | 내용 |
|---|---|
| [[파이프라인 개요]] | Node 1~5와 [Handoff] 흐름 |
| [[Node 4 승인 게이트]] | 도구별 차단 장치와 게이트 대상 명령 |
| [[설치 가이드]] | 파일 배치, 자리표시자, Orca 없이 쓰기 |
| [[동기화 테스트와 훅]] | 사본이 어긋나지 않게 하는 테스트와 사후 훅 |
| [[프롬프트 스킬]] | `/vc-*` 스킬 5개 |
| [[알려진 한계]] | 게이트가 막지 못하는 경우 |

## 저장소 구조

| 경로 | 내용 |
|---|---|
| [`pipeline/`](https://github.com/astromelon/ai-global-pipeline/blob/main/pipeline/ai-global-pipeline.md) | 파이프라인 규칙 마스터 |
| [`hooks/`](https://github.com/astromelon/ai-global-pipeline/tree/main/hooks) | Claude·agy·Codex 게이트 훅 |
| [`config/`](https://github.com/astromelon/ai-global-pipeline/tree/main/config) | 각 도구 설정 스니펫·정책·규칙 |
| [`ai-gate/`](https://github.com/astromelon/ai-global-pipeline/blob/main/ai-gate/README.md) | 동기화 테스트·사후 훅·동기화/내보내기 스크립트, 프롬프트 스킬 |

이 저장소는 사용자 홈에 설치된 원본을 `ai-gate/export_public_repo.py`로 내보낸 **공개용 사본**입니다.
`pipeline/`·`hooks/`·`config/`·`ai-gate/`는 다음 내보내기 때 덮어써지므로, 고칠 때는 원본을 고친 뒤 내보냅니다.

라이선스: [MIT](https://github.com/astromelon/ai-global-pipeline/blob/main/LICENSE)
