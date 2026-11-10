# RUNBOOK — Quetzalcoatl 운영

> 상태: 활성 · 날짜: 2026-10-27 · 소유자: Orchestrator · 승인: CHENGHAO QUAN

## 현재: v3.4.0

2026-11-10 사용자가 이 대화에서 v3.4.0 push·태그·배포를 명시적으로 승인했다. 작업 소스는 `D:\AI\Codex\work\quetzalcoatl-memory-principles-20261110` (`docs/memory-provenance-resume`, 원칙 변경 `6620f4a`, 기반 `fe3c4b1`)다. 기존 개인 설치 백업과 해시는 Git 제외 폴더 `local-evidence/`에 보존한다. 실제 게시·설치·검증 상태는 [배포 실행 기록](../04-quality/verify-runs/2026-11-10-v3.4.0-release.md)을 따른다. 강제 푸시·히스토리 재작성은 이 승인에 포함하지 않는다.

## 공개 배포 절차

소스 진실 원천은 작업 중인 이 repo다. 과거 환경의 경로는 `/home/chquan/Quetzalcoatl`이었다. 배포 경로 2가지.

```mermaid
flowchart TD
  S[소스 repo 편집·커밋·태그·푸시] --> A{설치 방식}
  A -- 플러그인 --> P[플러그인 캐시는 버전별 사본<br/>재설치해야 최신 반영]
  A -- 개인 스킬 심볼릭 --> L[~/.claude/skills 심볼릭이면 즉시 반영]
```

1. **커밋·태그·푸시·GitHub Release 게시**: 공개 배포가 승인된 사이클에서 수행(아래 과거 사전승인 기록의 적용 범위를 확인). Release는 `gh release create vX.Y.Z --latest --notes-file <CHANGELOG 발췌>` — 태그 푸시만으로는 Release 페이지가 생기지 않는다.
2. **플러그인 사용자**: 캐시 `…/quetzalcoatl/<버전>/`은 버전별 **사본**이다(심볼릭 아님). 최신(현재 3.4.0)을 받으려면 재설치/업데이트:
   ```text
   /plugin marketplace update quetzalcoatl   # 또는 marketplace add 재실행
   /plugin install quetzalcoatl@quetzalcoatl
   ```
   새 세션에서 `/quetzalcoatl:Quetzalcoatl` 호출 시 최신(현재 3.4.0) 적용. 플러그인을 사용하지 않고 개인 스킬 사본을 쓰는 호스트에서는 3·4단계를 따른다.
   ⚠️ **마켓플레이스 클론이 stale이면 재설치가 구버전을 다시 깐다**(2026-07-03 실제 재발 — v3.0.0 재설치 시도가 2.0.1을 재설치). 증상: 캐시에 새 버전 디렉터리가 안 생김. 조치: `git -C ~/.claude/plugins/marketplaces/quetzalcoatl merge --ff-only origin/main`으로 클론을 먼저 최신화한 뒤 `claude plugin update quetzalcoatl@quetzalcoatl`(또는 in-app `/plugin`) 재실행.
3. **개인 스킬(심볼릭) 사용자**: `~/.claude/skills/Quetzalcoatl`가 이 repo로 심볼릭이면 즉시 반영. 사본이면 복사 갱신.
4. **Codex 개인 스킬 사용자**: `~/.codex/skills/Quetzalcoatl`도 repo `skills/Quetzalcoatl/`를 복사 갱신(`cp`)한다 — Claude 플러그인과 **별개 설치 경로**라 둘 다 동기해야 한다(예: 2026-06-29 1.4.2→1.6.0 동기). v3.0.0부터 `SKILL.md`+`TEMPLATES.md` **두 파일**이 한 세트다(폴더째 복사).
5. **챗 환경(ChatGPT 등) 사용자**: 페이스트 번들 `dist/Quetzalcoatl-FULL.md`를 붙여넣는다. 번들은 `scripts/build-paste-bundle.sh`로 생성하며 CI가 신선도를 검사한다.

## 사전승인 목록 (§18.2 — 이 repo의 자율 사이클에서 확인 없이 실행)

| 행동                                                  | 근거                                                                                                          |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 커밋 · 주석 태그 `vX.Y.Z` · `origin main` push        | 배포 1단계(사용자 승인 문서)                                                                                  |
| **GitHub Release 게시**(`gh release create --latest`) | **사용자 사전승인 2026-10-06**("앞으로는 사전 승인으로 둬") — 그전(v3.1.0·v3.2.0)에는 §1.6 게이트로 매번 확인 |
| 플러그인 재설치(로컬 캐시) · Codex 사본 동기          | 배포 2·4단계, 가역                                                                                            |
| 대시보드 미러 같은 URL redeploy                       | §7.2 규율                                                                                                     |

여전히 게이트(§1.6): `git push --force`·히스토리 재작성 · 새 공개 저장소 · 유료 외부 API 호출(더빙 등, §6.5) · 삭제 · 공식 채널 게시.

## 검증

- `grep '^version:' skills/Quetzalcoatl/SKILL.md` → `3.4.0`.
- `bash scripts/validate-local.sh` → `ALL OK`(CI `validate.yml`과 동등한 구조 검사 10항목 + living-doc 드리프트 가드; 릴리스 커밋 전에는 `--no-living`). 번들 신선도(`scripts/build-paste-bundle.sh` 재빌드 diff 0)도 여기 포함.
- 검증표: [VERIFY.md](../04-quality/VERIFY.md)(이 저장소 자신의 C-29 — 표면·구동 수단·기능 지도·실행 기록 `verify-runs/`). 릴리스 뒤 V-3(플러그인 로드)·V-5(미러)·V-6(원격 CI) 실행 기록을 추가한다.
- 재설치 후 플러그인 캐시(또는 개인 스킬 폴더)에 `SKILL.md`와 **`TEMPLATES.md`가 함께** 있는지 확인 — 한 세트(v3.0.0 분리 구조).
- 새 세션에서 `/Quetzalcoatl` → §18~§22 동작 + 템플릿 필요 모드에서 `TEMPLATES.md` 로드 확인.

## 롤백

| 상황              | 방법                                                        |
| ----------------- | ----------------------------------------------------------- |
| 푸시 전           | `git reset --hard <이전커밋>` (로컬만)                      |
| 푸시 후, 되돌리기 | `git revert <범위>` 후 push (히스토리 보존, 안전)           |
| 특정 버전 재설치  | `git checkout v1.1.0 -- skills/` 또는 플러그인 1.1.0 재설치 |

> `git push --force`/히스토리 재작성은 §1.6 게이트 — 사람 승인 필요.

## 모니터링 지표

- 사용자 보고: 자율 실행이 게이트에서 멈추는가(R1).
- 핸드오프 시 충돌 빈도(R2).
- ChatGPT 경로에서 기능 강등이 동작하는가(R3).
