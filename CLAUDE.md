# 또병이 앱 (ttobyoung)

기병·와이프가 함께 쓰는 PWA. 빌드 없는 정적 사이트(Vercel 자동 배포) + Firebase Firestore(프로젝트 `ttobyoung`).

## 구조
- `index.html` `styles.css` `app.js`(화면) `db.js`(Firestore 연결) `sw.js` `manifest.webmanifest`
- 데이터는 저장소가 아니라 Firestore `families/{가족코드}/` 아래에 있음
  - `meta/settings` (`createdAt`, `lastBackupAt`), `meta/finance`
  - `events/{id}`, `todos/{id}`, `gear/{id}`
- `firestore.rules`: 가족 코드(4자 이상)를 아는 기기만 읽기·쓰기. 바꾸면 Firebase 콘솔 → Firestore → 규칙에 붙여넣고 게시해야 반영됨
- **가족 코드는 저장소·커밋·이 파일에 절대 쓰지 않음** (코드가 유일한 잠금장치)

## 앱에서 직접 하는 것
일정·할 일 추가/수정/삭제, 할 일 체크, 준비물 상태·매장가·매장 메모, 설정에서 백업 받기·파일 불러오기

## Claude가 데이터를 바꾸는 방법
이 환경에서는 Firestore에 직접 접속할 수 없음. 대신 **업데이트 파일**을 만든다.

**기본: 자동 업데이트** — `updates/{id}.json`에 업데이트 파일을 추가하고 `updates/index.json`의 `updates` 배열 끝에 id를 넣어 커밋·푸시. Vercel 배포 후 앱을 열면(또는 다시 앱으로 돌아오면, 1분 간격) 아직 적용 안 한 id를 순서대로 적용하고 `meta/updates.applied[id]`에 기록 → 두 폰 중 한 번만 적용. id 예: `2026-11-27-carrier`. 이미 올린 파일은 고치지 말고 새 id로 추가.
- `updates/`는 앱 주소로 공개되므로 **경제(finance)는 절대 여기 넣지 않음** (앱도 자동 업데이트의 finance는 무시). 경제는 파일로 보내 설정 → 파일 불러오기.

**수동** — 파일을 사용자에게 보내고 앱 설정 → 파일 불러오기로 적용 (경제, 또는 사용자가 원할 때).

```json
{
  "type": "ttobyoung-update",
  "note": "젖병 조사 결과",
  "gear":   [ { "id": "bottle", "status": "조사 완료", "pick": "...", "onlinePrice": 30000, "note": "...",
               "detail": { "summary": "...", "options": [ { "name": "...", "price": "...", "pros": "...", "cons": "..." } ],
                           "checks": ["..."], "doc": "https://..." } } ],
  "events": [ { "id": "...", "title": "...", "type": "hospital", "start": "2026-11-20", "end": null, "place": "...", "note": "..." } ],
  "todos":  [ { "id": "...", "title": "...", "due": "2026-11-20", "done": false } ],
  "remove": [ { "col": "todos", "id": "t4" } ],
  "finance": { "active": true, "sections": [ ... ] }
}
```
- 같은 id는 **필드 단위로 병합**(merge), 새 id는 추가. 보낸 필드만 바뀌고 앱에서 입력한 `storePrice`·`storeNote` 등은 유지됨
- 준비물 id 목록은 2026-11-03 출산 준비 리스트 반영 업데이트 파일 기준 (베이비하우스 체크리스트에서 X 품목은 제외, 이름 적힌 품목은 `선물`)
- 새 준비물은 `category`(이동/수면/의류/수유/위생/건강/생활), `name`, `when`(출산 전/후), `order`(정렬, 기존 0~20) 포함
- `status`: 조사 전 → 조사 중 → 조사 완료 → 매장 확인 → 구매 완료, 또는 `선물`(누가 사주기로 함, `note` 맨 앞에 이름. 체크리스트의 X+이름 품목도 선물)
- 일정 `type`: birth hospital anniv trip shopping etc. `start`가 `YYYY-MM`이면 월만 표시
- 사용자가 앱에서 이미 고쳤을 수 있으니, 바꿀 필요 없는 필드는 보내지 않기
- 파일명 예: `ttobyoung-update-2026-11-01-bottle.json`

**백업 파일**(`"type": "ttobyoung-backup"`)은 불러오면 전체를 교체하므로, Claude는 업데이트 파일만 만든다.

## 경제 탭
`meta/finance` = `{ active, intro, sections: [{ id, title, items: [{ name, value }] }] }`.
**계좌번호·카드번호·주민번호 등 식별번호는 절대 넣지 않음.** 은행명·용도·금액 정도만.
