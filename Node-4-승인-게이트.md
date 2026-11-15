# Node 4 승인 게이트

bypass/yolo 모드처럼 도구의 승인 프롬프트가 꺼져 있어도 `git push`·`merge`·`rebase`·파일 삭제 같은 명령이 사람 승인 없이 실행되지 않게 막습니다.

## 도구별 장치

| 도구 | 장치 | bypass 모드 동작 |
|---|---|---|
| Claude | [`hooks/claude/node4-approval-gate.py`](https://github.com/astromelon/ai-global-pipeline/blob/main/hooks/claude/node4-approval-gate.py) (PreToolUse `ask`) + `permissions.ask` ([스니펫](https://github.com/astromelon/ai-global-pipeline/blob/main/config/claude/settings.gate-snippet.json)) | 확인창이 뜸 |
| Gemini | [`config/gemini/ai-global-pipeline.toml`](https://github.com/astromelon/ai-global-pipeline/blob/main/config/gemini/ai-global-pipeline.toml) (`ask_user`, priority 900) | "denied by policy" |
| Codex | [`config/codex/default.rules`](https://github.com/astromelon/ai-global-pipeline/blob/main/config/codex/default.rules) (`prompt`) + 기록 전용 훅 [`node4-approval-gate-codex.py`](https://github.com/astromelon/ai-global-pipeline/blob/main/hooks/codex/node4-approval-gate-codex.py) | 거부(옵션이 앞에 붙은 변형은 비켜 감) |
| agy | [`hooks/agy/node4-approval-gate-agy.py`](https://github.com/astromelon/ai-global-pipeline/blob/main/hooks/agy/node4-approval-gate-agy.py) (PreToolUse `deny`) + [deny 정규식 28개](https://github.com/astromelon/ai-global-pipeline/blob/main/config/agy/settings.deny-snippet.json) | 거부(settings의 `ask`는 무시되지만 `deny`는 지켜짐) |

## 게이트 대상 (요약)

정확한 목록은 세 훅의 `GATED`와 `gate_hits`가 기준입니다.

- **원격·이력 변경:** `git push`·`merge`·`rebase`·`clean`, `git reset --hard`, `git pull`(`--ff-only`가 없거나 `--rebase`·`-r`이 있으면), `git update-ref -d`, `git branch -D`, `git worktree remove --force`
- **GitLab/GitHub:** `glab mr *`, `glab api` 쓰기 요청(`-X PUT/POST/PATCH/DELETE`), `gh pr merge`
- **파일 삭제:** `rm`, `git rm`(`--cached`만이면 제외), `Remove-Item`/`ri`, `del`/`erase`, `rmdir`/`rd`, `unlink`, `find … -delete`, `[IO.File]`/`[IO.Directory]::Delete`, `.Delete()`, 인터프리터 스크립트 속 삭제 API(`shutil.rmtree`·`fs.rmSync` 등)
- **커밋 안 된 작업 폐기:** `git checkout -- <파일>`/`.`/`-f`, `git checkout <ref> <파일>`, `git checkout-index -f`, `git switch --discard-changes`/`-f`, `git restore`(`--staged`만이면 제외), `git stash drop`/`clear`

## 판정 방식

- 세 Python 훅은 판정 로직을 `# ==== 판정 공통 블록 시작`~`끝` 사이에 **글자 그대로 같게** 복사해 둡니다(동기화 테스트가 확인).
- 따옴표 처리는 셸별 토크나이저입니다. bash(`\` 이스케이프, heredoc)와 PowerShell(백틱, here-string) 규칙을 나눠 판정합니다. Claude 훅은 도구 이름(Bash/PowerShell)에 맞는 규칙만, agy·Codex 훅은 두 규칙의 합집합을 씁니다.
- `bash -lc`, `git "push"`, `rm.exe`, `| bash`, git 옵션 약어(`--har`) 같은 변형도 잡습니다.
- 100,000자를 넘는 명령은 판정 없이 "명령 길이 초과"로 겁니다.
- 훅 자체가 오류를 내면 입력에 게이트 관련 단어가 있을 때만 막습니다. agy 훅은 모든 호출에 걸리므로 무조건 막으면 agy 전체가 멈추기 때문입니다.
- Claude·agy 훅 stdout은 ASCII JSON입니다(cp949 한글로 agy가 `invalid UTF-8`로 멈춘 장애 재발 방지).

## 로그

각 훅 옆 `*.log`(JSONL, 1MB 회전, 자격증명 가림)에 남습니다. 합쳐 보기:

```powershell
python $HOME/.ai-gate/gate_report.py                  # 최근 20건
python $HOME/.ai-gate/gate_report.py --since 24h --tool agy
```

## 게이트 대상을 바꿀 때

함께 고칠 곳: 세 훅의 `GATED`, Claude `permissions.ask`, Gemini TOML, Codex `default.rules`, agy deny 정규식. 그리고 `test_gate_hooks_in_sync.py`의 `SAMPLE_COMMANDS`에 표본을 추가합니다.

제약: Gemini 정규식에 중첩 반복자 금지, 한 규칙에 `commandPrefix`와 `commandRegex` 동시 사용 금지, agy 정규식(RE2)에 전후방 탐색 금지.
