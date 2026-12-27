# 임한솔 · 장현정 모바일 청첩장

2027년 3월 6일 토요일 오후 2시 20분 · 어반폴 트레마리스

주소: 대구광역시 북구 워터폴리스로 5길 3 (검단동 1922)

게시 주소: https://ihs61855.github.io/wedding-invitation/

HTML/CSS/JavaScript로 만든 GitHub Pages용 청첩장입니다. 빌드나 Node 패키지 설치가 필요하지 않습니다.

실제 정보와 사진 준비는 [청첩장 준비 체크리스트](./TODO.md)에서 관리합니다.

## 구성

- 폴더에 있던 두 장의 사진을 사용한 세로형 커버와 꽃잎 효과
- 첫 접속 시 BGM 자동 재생 시도와 메인 사진 위 소리 켜기·끄기 버튼
- 초대글, 신랑·신부 이름, 한국 시간 기준 달력과 실시간 카운트다운
- ICS 일정 저장, 사진 확대·키보드 이동·좌우 스와이프
- 예식장 지도, 네이버 지도·카카오맵 연결, 주소 복사
- 지도는 어반폴 공식 홈페이지에서 연결한 단일 장소를 중심으로 표시하며, 지도 앱 버튼도 검색 결과 대신 어반폴 상세 장소로 연결
- 포항·경부·중앙/중부내륙고속도로지선 경로와 버스 정류장·300/320번 노선을 개별 접이식 안내로 제공
- 대절버스 탑승 위치: 삼성전자 정문 주차장, 루체스타비즈 앞
- 신랑 측·신부 측 접이식 계좌 안내와 계좌번호 복사 (현재 양가 각 3개의 예시 데이터)
- 휴대폰 기본 공유와 링크 복사, 카카오톡 미리보기용 Open Graph 메타데이터
- 신랑 측·신부 측 선택, 이름 20자·댓글 200자, 최신순 10개씩 페이지 이동
- 서버에서 공통 삭제 비밀번호를 검사하는 삭제 모달

## 미리보기와 게시

`index.html`을 브라우저로 열어 기본 화면을 볼 수 있습니다.
HTTP 미리보기는 이 폴더에서 `python -m http.server 4173 --bind 127.0.0.1` 실행 후
http://127.0.0.1:4173/ 에 접속합니다.

GitHub Desktop에서 변경 사항을 Commit 한 다음 Push origin을 누르세요.
GitHub 저장소 Settings → Pages는 `Deploy from a branch`, `main`, `/(root)`로 설정합니다.
커밋만 하고 Push하지 않으면 공개 사이트에는 반영되지 않습니다.

## 공유 방명록 최초 연결

GitHub Pages는 댓글을 저장할 서버를 제공하지 않으므로 Supabase를 연결합니다.
연결 전에는 작성 폼을 비활성화하고 ‘방명록을 준비하고 있어요’를 표시합니다.
브라우저에만 저장하는 댓글을 공유 댓글처럼 표시하지 않습니다.

1. https://supabase.com/ 에 가입하고 대시보드에서 New project를 만듭니다.
   프로젝트 이름과 데이터베이스 비밀번호를 정하고, 가까운 리전을 선택합니다.
   데이터베이스 비밀번호는 방명록 삭제 비밀번호와 별개입니다.
2. 프로젝트의 SQL Editor → New query를 엽니다.
3. 이 저장소 바깥, 상위 ‘모바일청첩장’ 폴더에 준비된 `supabase-setup.sql`의 전체 내용을 붙여 넣고 Run을 누릅니다.
   해당 복사본에는 요청하신 삭제 비밀번호가 설정되어 있으므로 저장소에 옮기지 않습니다.
   복사본이 없다면 `supabase/schema.sql`의 `CHANGE_ME_DELETE_PASSWORD`를 바꾼 복사본을 실행합니다.
4. 프로젝트의 Connect 화면에서 Project URL과 Publishable key를 복사합니다.
   키는 Settings → API Keys에서도 확인할 수 있습니다.
5. `config.js`의 `supabaseUrl`과 `supabasePublishableKey`에 각각 붙여 넣고 저장합니다.
   브라우저에 공개 가능한 publishable key(또는 기존 anon key)만 넣습니다.
   secret key, service_role 키, DB 비밀번호, 삭제 비밀번호는 넣지 않습니다.
6. 페이지를 새로고침하면 폼이 활성화됩니다. 댓글을 작성하고 다른 휴대폰에서도 확인하세요.
7. 댓글을 11개 이상 준비해 1페이지 10개와 다음 페이지를 확인합니다.
   잘못된 삭제 비밀번호가 거절되고, 지정 비밀번호로 삭제되는지 확인하세요.
8. `config.js` 변경도 Commit → Push origin으로 게시합니다.

SQL은 테이블 직접 읽기·쓰기·삭제를 익명 사용자에게 허용하지 않고,
한 번에 10개만 반환하는 목록 RPC, 글쓰기 RPC, 비밀번호 확인 삭제 RPC만 공개합니다.
댓글·비밀번호 설정·요청 횟수 기록 테이블 모두 RLS를 활성화합니다.
SQL Editor가 삭제 관련 경고를 표시할 수 있지만, 초기 설정은 댓글 삭제 함수를 정의할 뿐 기존 댓글을 삭제하지 않습니다.
공통 비밀번호는 비공개 스키마에 bcrypt 해시로 보관합니다.
글쓰기는 연결 IP 기준 분당 5회, 삭제 시도는 5분당 5회로 제한합니다.
클라이언트 IP 헤더를 받을 수 없는 환경에서는 공유 제한이 적용될 수 있습니다.
비밀번호를 아는 사람은 다른 사람의 댓글도 삭제할 수 있는 공통 관리자 비밀번호 방식입니다.

## Supabase 정기 조회

`.github/workflows/keep-supabase-alive.yml`은 GitHub 서버에서 한국 시간 매일
01:17, 09:17, 17:17에 기존 `list_guestbook` RPC로 방명록을 조회합니다.
컴퓨터를 꺼도 실행되며, 댓글을 추가·수정·삭제하지 않습니다.
사이트의 `config.js`에 있는 공개 publishable key를 사용하므로 별도의 Secrets나 SQL 설정은 필요 없습니다.
댓글 내용과 키는 실행 로그에 출력하지 않습니다.

실행 방법:

1. 워크플로우와 스크립트를 커밋하고 기본 브랜치 `main`에 Push합니다.
2. GitHub 저장소 → Actions에서 필요하면 워크플로우 사용을 활성화합니다.
3. `Keep Supabase Alive` → `Run workflow`로 한 번 실행합니다.
4. `Read guestbook from Supabase`에 `Supabase 방명록 조회 성공`과 초록색 체크가 표시되는지 확인합니다.
5. 이후 예약 실행 내역도 확인합니다. 네트워크 오류는 최대 3번 재시도하며, 계속 실패하면 실행이 실패로 표시됩니다.

로컬에서도 Node.js 24에서 `node scripts/check-guestbook.cjs`로 같은 조회를 확인할 수 있습니다.

이 설정은 [정기 조회 방식의 Keep-Alive 가이드](https://velog.io/@sc7258/Supabase-Free-%ED%94%8C%EB%9E%9C-%EC%9E%90%EB%8F%99-%EC%9D%BC%EC%8B%9C%EC%A0%95%EC%A7%80-%EB%B0%A9%EC%A7%80)를
현재 방명록에 맞게 간소화한 것입니다. 무료 프로젝트의 자동 일시정지 방지를 보장하지는 않습니다.
[Supabase 공식 기준](https://supabase.com/docs/guides/platform/free-project-pausing)은 최근 일주일간 활동량을 평가하며,
하루 몇 번의 DB 요청이면 보통 충분하다고 안내하지만 정확한 최소 횟수는 명시하지 않습니다.
이미 일시정지된 프로젝트를 자동 복구하는 기능도 아니므로, 그 경우에는 대시보드에서 재개해야 합니다.

[GitHub의 예약 실행 제한](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)도 적용됩니다.
공개 저장소에서 60일간 저장소 활동이 없으면 예약 워크플로우가 자동 비활성화될 수 있습니다.
예약 실행 자체만으로 이 조건이 해제된다고 가정하지 말고, 장기간 운영 시 한 달에 한 번 Actions 상태를 확인하세요.
비활성화돼 있으면 `Enable workflow`로 다시 활성화합니다.
GitHub 사정으로 예약 실행이 지연되거나 누락될 수도 있습니다.

## 수정할 파일

BGM 파일은 `audio/bgm.mp3`이며, 제공받은 YouTube 영상(https://www.youtube.com/watch?v=T_D_pp283nw)의 음원을 사용합니다.
음원 파일 자체에 0.5배 음량을 적용했습니다. 플레이어 기본 볼륨은 35%를 유지하므로 기존보다 절반 수준으로 재생됩니다.
반복 재생하며, 화면에 처음 진입하면 자동 재생을 시도하고,
브라우저의 소리 자동 재생 제한으로 차단되면 화면 첫 터치나 소리 버튼으로 시작합니다.
사용자가 소리를 끈 뒤에는 다른 곳을 눌러도 자동으로 다시 켜지지 않습니다.
버튼은 실제 오디오 재생 상태를 표시하며, 끈 뒤 다시 켜면 이어서 재생합니다.

계좌는 `config.js`의 `accounts.groom`, `accounts.bride`에 있습니다.
`relation`은 관계, `holder`는 예금주, `bank`는 은행, `number`는 계좌번호입니다.
현재는 예시은행과 000으로 시작하는 가짜 계좌입니다. 실제 자료로 교체하려면 해당 값을 직접 수정합니다.
화면에는 별도의 예시 안내 문구를 표시하지 않으며, 양가 계좌는 기존 접이식 구성을 유지합니다.

네이버 QR 주소는 `config.js`의 `qrUrl`에 보관했습니다.
네이버 QR 코드가 활성화되어 원본 GitHub Pages 청첩장으로 연결되는 것을 확인했습니다.
현재 `useQrUrlForSharing`은 `true`이며 공유·링크 복사에는 QR 주소를 사용합니다.
원본 주소를 공유하려면 이 값을 `false`로 바꿉니다.

공유 썸네일은 `images/share-thumbnail.jpg`(1200×630)입니다. `share-preview.html`은 해당 이미지를 만든 원본 화면입니다.
Open Graph와 Twitter Card 메타데이터에 절대 주소로 연결했으며, 실제 미리보기는 Push 이후 해당 파일이 공개된 상태에서 확인합니다.
네이버 QR 페이지 자체의 대표 이미지는 네이버 QR 편집 화면에서도 설정해야 할 수 있습니다.

- `index.html`: 초대 문구, 표시되는 날짜·장소, 공유 미리보기 정보
- `style.css`: 글꼴, 색상, 여백, 모바일 화면
- `config.js`: 예식 시간, 지도·공유 주소, Supabase 공개 연결 정보
- `script.js`: 달력, 갤러리, 복사·공유·방명록 화면
- `guestbook.js`: Supabase RPC 통신
- `supabase/schema.sql`: 비밀번호가 없는 서버 설정 템플릿

화면의 날짜는 `index.html`에도 있으므로 예식 정보를 변경할 때 설정 파일과 함께 수정하세요.
사진과 공유 썸네일은 `images` 폴더에서 관리합니다.

| 파일 | 용도 |
|---|---|
| `images/main.jpg` | 첫 화면 대표 사진, 공유 썸네일의 원본 |
| `images/gallery-01.jpg` ~ `images/gallery-19.jpg` | `new` 폴더의 사진만 원래 파일명 역순으로 배치한 갤러리 19장 |
| `images/thumbs/gallery-01.jpg` ~ `gallery-19.jpg` | 갤러리 선택 버튼에 사용하는 작은 사진 |
| `images/closing.jpg` | 하단 마무리 사진 |
| `images/share-thumbnail.jpg` | 링크 공유 미리보기 썸네일 (1200×630) |
| `images/map.png` | 교통 안내의 셔틀버스 탑승 위치 약도 (클릭하면 크게 보기) |

사진을 교체할 때는 위 파일명을 유지하고 `index.html`의 해당 이미지 주소에 붙은 `v` 값을 갱신합니다.
갤러리는 HTML의 `data-photo-src`에 있는 사진 주소를 선택 화면과 확대 화면에서 함께 사용합니다.
사진을 추가하려면 `.gallery-thumbs`에 버튼을 추가하고 `data-select-photo`를 0부터 순서대로 지정합니다.
갤러리 사진 목록과 전체 수는 이 버튼들에서 자동으로 읽습니다. 초기 HTML의 전체 수와 확대 화면의 초기 숫자도 함께 맞춥니다.
대표 사진을 교체하면 `share-preview.html`의 사진 주소도 갱신한 뒤 공유 썸네일을 다시 생성하고 공유 이미지 주소의 `v` 값을 갱신합니다.

대표 사진은 앞서 업로드한 `newImage/main.jpg`를 사용하며, 그 원본은 저장소 상위의 `photo-originals-20261121-c431a8c4` 폴더에 보관합니다.
현재 갤러리는 저장소 상위 `new` 폴더의 사진 19장만 사용합니다.
원래 파일명을 역순으로 정렬해 `_18`, `_17`, …, `_01`, 번호 없는 파일 순서로 연결했습니다.
원본 19장은 저장소 상위의 `photo-originals-gallery` 폴더로 옮겨 보관하고, `images`에는 비율을 유지하며 크기와 용량을 줄인 웹용 파일을 배치했습니다.
하단 마무리 사진은 `closing.jpg`로 분리해 갤러리와 독립적으로 관리합니다.
글꼴은 Google Fonts에서 불러오며 연결되지 않으면 시스템 바탕체를 사용합니다.

## 검증

`node --test tests/guestbook.test.cjs`로 RPC 경로·입력·키 사용·오류 처리를 확인합니다.
브라우저에서는 모바일 가로 넘침, 달력 날짜, 사진 확대·전환, 지도 링크를 확인합니다.
실제 Supabase 댓글 저장·삭제는 최초 연결 후 위 절차로 확인해야 합니다.
