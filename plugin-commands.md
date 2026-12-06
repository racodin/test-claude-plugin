# Claude Code 플러그인 명령어 정리

`claude plugin ...` 명령 위주로 정리했습니다.
예제 이름은 다음과 같습니다.

- 마켓플레이스: `team-tools` (GitHub 저장소 `racodin/test-claude-plugin`)
- 플러그인: `shop-kit`
- 플러그인 ID: `플러그인이름@마켓플레이스이름` 형식이므로 `shop-kit@team-tools`

---

## 1. 플러그인 만들기 (배포자)

### 1-1. 최소 폴더 구조

```
test-claude-plugin/                       ← GitHub 저장소 루트
├── .claude-plugin/marketplace.json       ← 마켓플레이스 정보
└── plugins/shop-kit/
    ├── .claude-plugin/plugin.json        ← 플러그인 정보 (이름, 버전)
    └── skills/hello/SKILL.md             ← 스킬
```

`marketplace.json`의 플러그인 항목과 `plugin.json`에 같은 `"version"`을 적어 둡니다.

### 1-2. 검증

```bash
claude plugin validate .                    # 마켓플레이스 검증 (저장소 루트에서)
claude plugin validate ./plugins/shop-kit   # 플러그인 검증
```

### 1-3. 설치 없이 바로 테스트

```bash
claude --plugin-dir ./plugins/shop-kit
```

실행 후 Claude Code 안에서 `/shop-kit:hello`를 입력합니다.
플러그인 스킬은 항상 `플러그인이름:스킬이름` 형태로 부릅니다.

### 1-4. GitHub에 올리기

```bash
git add -A
git commit -m "shop-kit 추가"
git push
```

### 참고: 개인용 플러그인 뼈대 만들기

```bash
claude plugin init my-plugin
```

`~/.claude/skills/my-plugin/`에 뼈대를 만들고, 다음 세션부터 `my-plugin@skills-dir`로 자동 로드됩니다.
나만 쓰는 플러그인을 빠르게 시작할 때 사용합니다.

---

## 2. 마켓플레이스 관리 (사용자)

```bash
claude plugin marketplace add racodin/test-claude-plugin   # 추가 (GitHub 저장소)
claude plugin marketplace add ./test-claude-plugin         # 추가 (로컬 폴더)
claude plugin marketplace list                             # 등록된 목록 보기
claude plugin marketplace update team-tools                # 최신 정보 받기 (이름 생략 시 전체)
claude plugin marketplace remove team-tools                # 제거
```

`add`에 `--scope project`를 붙이면 프로젝트 설정에 등록합니다. 기본값은 `user`입니다.

---

## 3. 플러그인 설치 (사용자)

```bash
claude plugin install shop-kit@team-tools
```

설치 범위:

| 범위 | 의미 |
|---|---|
| `user` | 내 모든 프로젝트에서 사용 (기본값) |
| `project` | 이 프로젝트에서 사용, 팀원과 공유 (`.claude/settings.json`) |
| `local` | 이 프로젝트에서 나만 사용 |

---

## 4. 상태 확인

```bash
claude plugin list                               # 설치된 플러그인, 버전, 범위, 켜짐 여부
claude plugin list --json --available            # 마켓플레이스의 최신 버전까지 함께 보기
claude plugin details shop-kit@team-tools        # 플러그인에 든 스킬 등 구성 보기
```

**새 버전이 있는지 확인하기**

```bash
claude plugin marketplace update team-tools
claude plugin list --json --available
```

`available`의 `version`이 `installed`의 `version`보다 높으면 새 버전이 있는 것입니다.

---

## 5. 업데이트

### 5-1. 배포자: 새 버전 올리기

```bash
# ① 스킬 수정
# ② 버전 올리기: plugin.json과 marketplace.json의 "version"을 같은 값으로 (예: 1.0.1)

claude plugin validate .                         # ③ 검증
claude plugin tag plugins/shop-kit --dry-run     # ④ 두 파일의 버전이 맞는지 미리 확인

git add -A
git commit -m "shop-kit 1.0.1"
git push                                         # ⑤ 배포

claude plugin tag plugins/shop-kit --push        # ⑥ (선택) shop-kit--v1.0.1 태그 생성 및 push
```

### 5-2. 사용자: 새 버전 받기

```bash
claude plugin marketplace update team-tools      # ① 최신 정보 받기
claude plugin update shop-kit@team-tools         # ② 업데이트 (설치 범위는 자동으로 찾음)
# ③ Claude Code를 다시 시작해야 적용됨
claude plugin list                               # ④ 버전 확인
```

---

## 6. 끄기와 삭제

```bash
claude plugin disable shop-kit@team-tools                 # 끄기 (설치는 유지)
claude plugin enable  shop-kit@team-tools                 # 다시 켜기

claude plugin uninstall shop-kit@team-tools               # 삭제 (user 범위)
claude plugin uninstall shop-kit@team-tools -s project    # 삭제 (project 범위)
claude plugin uninstall shop-kit@team-tools -s local      # 삭제 (local 범위)

claude plugin marketplace remove team-tools               # 마켓플레이스까지 제거
```

- `project`나 `local` 범위는 **설치했던 프로젝트 폴더에서** 실행해야 합니다.
- 플러그인이 남긴 데이터를 보존하려면 `uninstall`에 `--keep-data`를 붙입니다.

---

## 7. Claude Code 안에서 쓰는 명령

터미널 대신 Claude Code 대화창에서도 할 수 있습니다.

```
/plugin                                          # 플러그인 관리 화면 (설치, 삭제, 업데이트)
/plugin marketplace add racodin/test-claude-plugin
/plugin install shop-kit@team-tools
/shop-kit:hello                                  # 플러그인 스킬 실행
```

---

## 8. 명령어 한눈에 보기

| 하고 싶은 일 | 명령 |
|---|---|
| 검증 | `claude plugin validate <경로>` |
| 설치 없이 테스트 | `claude --plugin-dir <플러그인 경로>` |
| 마켓플레이스 추가 | `claude plugin marketplace add <저장소>` |
| 마켓플레이스 목록 | `claude plugin marketplace list` |
| 마켓플레이스 새로고침 | `claude plugin marketplace update [이름]` |
| 마켓플레이스 제거 | `claude plugin marketplace remove <이름>` |
| 설치 | `claude plugin install <플러그인@마켓>` |
| 설치 목록 | `claude plugin list` |
| 최신 버전 비교 | `claude plugin list --json --available` |
| 구성 보기 | `claude plugin details <플러그인@마켓>` |
| 업데이트 | `claude plugin update <플러그인@마켓>` 후 재시작 |
| 끄기 / 켜기 | `claude plugin disable` / `enable <플러그인@마켓>` |
| 삭제 | `claude plugin uninstall <플러그인@마켓> [-s 범위]` |
| 릴리스 태그 | `claude plugin tag <플러그인 경로> [--dry-run \| --push]` |
| 전체 도움말 | `claude plugin --help`, `claude plugin <명령> --help` |
