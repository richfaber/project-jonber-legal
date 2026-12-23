# project-jonber-legal

존버빌(JonberVille)의 이용약관·개인정보처리방침. GitHub Pages 로 낸다 — https://richfaber.github.io/project-jonber-legal/

**왜 따로 있나.** 스토어는 앱을 안 깐 사람도 열 수 있는 주소를 요구한다. 앱 서버(집)에 두면 서버가 내려갈 때
문서도 내려가 심사 중 반려된다. 본 저장소(project-jonber)는 비공개라 Pages 를 못 쓴다. 그래서 문서만 공개로 뗐다.

**고칠 때 같이 볼 것** — 방침에 적은 숫자는 코드가 지키는 값이다. 한쪽만 고치면 거짓말이 된다.

| 방침의 말 | 코드 (project-jonber) |
|---|---|
| 광장 채팅 30줄 · 60분 | `server/src/config.ts` 의 `chat.keep` · `chat.ttlMs` |
| 신고 1년 · 1,000건, 직전 30분 · 20줄 | `server/src/admin/reports.ts` 의 `KEEP_MS` · `KEEP`, `PlazaRoom` 의 `remember` |
| 금칙어 10분 · 하루 | `server/src/admin/sanctions.ts` |
| 운영 기록은 용량만큼 | `deploy/docker-compose.yml` 의 `logging` |
| 운영 기록의 앱 성능 기록(광장을 옮길 때 프레임 시간) | `app/src/net/perf.ts` · 서버 `PlazaRoom` 의 `perf` 처리 — 보내는 값을 늘리면 여기도 |
| 날씨 지역 — IP 로 22개 도시 중 하나 짐작, 저장 안 함, 날씨 업체에 이용자 정보 안 감 | `server/src/weather/geoip.ts` · `places.ts` · `kma.ts`(기상청) · `met.ts`(대신), 클라 `app/src/net/weather.ts`(고른 지역은 기기에 `jonber.place`) |
| 오락실 전적 — 마지막 판 뒤 90일, 기기 표식의 해시에 묶음, 다른 이용자에게 공개 | `server/src/arcade/records.ts` 의 `KEEP_DAYS`, `PlazaRoom` 의 `device`(=`blockKey`) |
| 명예의 전당 — 게임마다 위 10, 이름 8글자, 기기 표식의 해시와 묶어 이름표에 👑·🏆(2026-11-05~, 해시는 밖에 안 나감) | `server/src/arcade/ranks.ts` 의 `TOP`·`badgeOf` |
| 미술관 그림 좋아요·싫어요·댓글 — 이름 없이 공개, 댓글 80글자, 지울 때까지, 기기 표식 해시 + 제재 열쇠 | `server/src/museum/notes.ts` 의 `MAX_LEN` · `HIDE_AT`, `PlazaRoom` 의 `onArt*` |
| 급등락 알림 — 켤 때만, 토큰·코인·기준·마지막 확인 때, 끌 때·구글이 없다고 할 때·60일 안 열면 지움, 구글 FCM 위탁·국외 이전, 늦은 알림 10분~3시간에 버림 | `server/src/push/alerts.ts` 의 `RULES`(`ttlSec`)·`STALE_DAYS`·`setSub`, `push/fcm.ts`, 앱 `app/src/net/push.ts` |
| 이용 통계 — 세는 기능 이름, 앱·웹 구분, 날짜별 합계만(기능·앱웹은 기기와 안 묶음), 기간 없이 보관 | `server/src/admin/uses.ts` 의 `USES`(**이름을 더하면 방침이 먼저**) · `stats.ts`, 검사 `server/scripts/stats.test.ts` |
| 웹 방문 통계 — 연 페이지·들어온 경로·운영체제·브라우저·화면 크기·언어·국가(미·러·중은 지역), 물음표 뒤 값은 안 보냄 | `app/index.html` 의 통계 줄, `app/scripts/stats.mjs`(검사), 통계 서버 설정의 `collect`·`collect_regions` |
| 만 19세 이상 · 규칙 동의 | `app/src/ui/Rules.tsx` (규칙 문구를 고치면 `RULES_VERSION` 을 올린다) |

약관·방침을 크게 바꾸면 `Rules.tsx` 의 `RULES_VERSION` 을 올려 다시 동의받는다(약관 제10조).
