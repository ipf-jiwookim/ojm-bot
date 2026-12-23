# ojm-bot

마곡 인근 식당 3곳의 점심 메뉴를 슬랙에 자동 전송하는 단일 파일 파이썬 봇.
**무엇을 어떻게 판별하는지는 [README.md](README.md)에 있다. 여기엔 작업하다 걸리는 것만 적는다.**

## 슬랙 전송

운영 채널(`오늘-점심-모묵지`)로 바로 나간다. **사용자가 명시적으로 요청하기 전에는 보내지 않는다.**
로컬 실행은 반드시 `DRY_RUN=1` — 전송도 안 하고 전송 마커도 안 건드린다.

```bash
DRY_RUN=1 python3 lunch_bot.py   # ./dryrun/{babplus,sarang,babjit}.png 크롭만 생성, 전송 없음
python3 test_lunch_bot.py        # 격자 검출·요일 열 선택 자체 점검 (네트워크 불필요)
```

## 같은 날 재전송하려면 캐시 마커를 지워야 한다

두 번째 실행은 GitHub Actions 캐시 마커(`lunch-sent-YYYY-MM-DD`, 밥짓는부엌은
`lunch-sent-babjit-YYYY-MM-DD`)에 걸려 조용히 스킵된다. 메뉴를 하나도 못 보낸 실행은 마커를 안 남긴다.
"코드를 고쳤는데 실행해도 아무 일이 없다"면 대개 이것이다.

```bash
gh cache list --limit 3
gh cache delete <id>
```

## 스케줄은 이 레포에 없다

GitHub cron은 누락이 잦아 제거했다. 외부 스케줄러(**cron-job.org**)가 평일 두 번(Asia/Seoul)
`workflow_dispatch` API(`POST .../actions/workflows/302546537/dispatches`)를 호출한다.

- 9:30 밥플러스 + 사랑해밥상: 본문 `{"ref":"main"}`
- 10:30 밥짓는부엌: 본문 `{"ref":"main","inputs":{"only":"밥짓는부엌"}}`

워크플로 파일을 고쳐도 실행 시각은 안 바뀐다. 시각을 바꾸려면 cron-job.org 콘솔에서 고친다.
공휴일과 주말 차단은 모두 봇에만 있다(cron-job.org는 평일만 트리거하고 공휴일은 모른다).

호출에 쓰는 토큰은 이 레포 하나에 Actions 쓰기 권한만 준 전용 토큰이다. 만료되면 크론이 401로 실패한다.
val.town은 2027-01-10 서비스 종료 예정이라 2026-12-18에 cron-job.org로 옮겼다. val.town 트리거도 아직 남아 있는 것으로 보인다(2026-12-21부터 9:30에 두 번씩 실행됨). 전송 마커 덕에 중복 발송은 없다.

## 사랑해밥상 요일 판별을 뒤집지 말 것

어느 요일 칸인지는 **이미지를 읽지 않고** `published_at`(그 주 월요일) + `date.today().weekday()`로
정한다. OCR은 거부권만 갖는다 — 유효한 날짜인데 7일 이상 어긋날 때만 크롭을 포기한다.

과거 25주 실측: 게시 시각 기준 **25/25**, 날짜 OCR 기준 **21/25**. OCR을 판별에 쓰면 퇴보다.

격자 검출이나 크롭을 건드렸으면 과거 게시물 전체로 회귀 검증한다. 카카오 posts API의
페이지네이션 파라미터는 `since=<직전 페이지 마지막 item의 sort 값>`이다
(SPA 번들에서 확인. `limit`/`page`/`offset`/`cursor`는 전부 무시된다):

```bash
curl -s -H 'User-Agent: Mozilla/5.0' -H 'Referer: https://pf.kakao.com/' \
  'https://pf.kakao.com/rocket-web/web/profiles/_xerxkxen/posts?since=<sort>'
```

## 외부 요청 헤더

- **카카오**: `User-Agent` + `Referer: https://pf.kakao.com/`
- **네이버**: 위 둘만으로는 **429**가 온다. `Accept-Language: ko-KR,ko;q=0.9`까지 있어야 200.
  검색·반경 API는 캡차(`ncaptcha`)로 막혀 있다. 쓸 수 있는 건 플레이스 상세/소식 SSR뿐.

## 한글 폰트가 없으면 조용히 폴백한다

카드의 식당명 띠에 한글을 그린다. 러너에 `fonts-nanum`이 필요하고
(`.github/workflows/lunch.yml`의 apt 설치 줄), 못 찾으면 **카드를 건너뛰고 원본을 보낸다**.
띠가 사라졌으면 폰트를 먼저 의심할 것.

## 코드 관례

- 단일 파일(`lunch_bot.py`) 유지. 식당 추가는 `fetch_*` 함수 하나 + `SOURCES` 항목 하나.
- 수집 함수는 예외를 던지지 말고 `(None, "안내문")`을 돌려준다. 한 곳이 죽어도 나머지는 보낸다.
- 주석·로그·커밋 메시지는 한국어. 주석은 "왜 이렇게 했는지"를 적는다(실측치가 있으면 숫자로).
