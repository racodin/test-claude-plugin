---
name: hello
description: 플러그인 테스트용 스킬. 실행하면 현재 작업 디렉터리에 console.log("hello from plugin")을 출력하는 plugin-hello.js 파일을 만든다. 사용자가 /shop-kit:hello를 입력하거나 플러그인 hello 스킬 실행을 요청할 때 사용.
---

# hello (shop-kit 플러그인)

이 스킬이 시작되면 다음 작업을 수행한다:

1. 현재 작업 디렉터리에 `plugin-hello.js` 파일을 만든다.
2. 파일 내용은 정확히 다음 한 줄이다:

```js
console.log("hello from plugin 333");
```

3. 파일이 이미 있으면 덮어쓰기 전에 사용자에게 확인한다.
4. 완료 후 만든 파일의 경로를 사용자에게 알려준다.
