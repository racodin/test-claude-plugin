# shop-kit

쇼핑몰 팀 공용 스킬을 묶은 테스트용 Claude Code 플러그인입니다.

## 포함된 스킬

- `shop-kit:hello`: 현재 디렉터리에 `plugin-hello.js`를 만듭니다. 플러그인이 제대로 로드되는지 확인하는 용도입니다.
- `shop-kit:deploy-check`: 배포 전 점검 항목(git 상태, 테스트 스크립트, .gitignore)을 확인해 표로 보고합니다. 실제 배포는 하지 않습니다.

## 사용법

로컬 테스트: `claude --plugin-dir ./claude-plugins/plugins/shop-kit`

마켓플레이스로 설치: `/plugin marketplace add ./claude-plugins` 다음 `/plugin install shop-kit@team-tools`
