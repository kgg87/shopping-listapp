# 쇼핑 리스트 앱

아이템 추가, 체크, 삭제를 지원하는 간단한 웹 앱.

## 구조
- `index.html` 하나에 HTML, CSS, JavaScript가 모두 들어 있다.
- 외부 라이브러리와 빌드 과정이 없다. 파일을 브라우저에서 바로 열어 실행한다.
- 데이터는 Supabase의 `shopping_items` 테이블에 저장하고, `fetch`로 REST API를 직접 호출한다.

## 규칙
- 단일 파일 구조를 유지하고, 외부 의존성은 먼저 물어본 뒤 추가한다.
- 화면 문구와 커밋 메시지는 한국어로 쓴다.
- 사용자 입력은 `innerHTML`이 아니라 `textContent`로 표시한다(XSS 방지).
- 브라우저마다 만든 비밀 목록 ID를 localStorage의 `shopping-list-id` 키에 두고 `x-list-id` 헤더로 보낸다.
  RLS 정책이 이 ID와 같은 `list_id`의 행만 허용하므로, RLS를 끄거나 느슨하게 바꾸지 않는다.
- 코드에는 공개용(publishable) 키만 넣는다. secret/service_role 키는 넣지 않는다.
- 예전 localStorage `shopping-list` 데이터(`[{ name, checked }]`)를 옮기는 코드를 유지한다.

## 확인 방법
수정 후 추가, 체크, 삭제, 새로고침 후 목록 유지를 브라우저에서 확인한다.

## Git
- `git add .` 대신 올릴 파일을 지정한다. PPT와 `.claude` 등은 올리지 않는다.
