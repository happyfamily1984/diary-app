# 📔 diary-app

텔레그램 일기장의 **달력형 모바일 웹 앱**입니다. 휴대폰에서 열고 *홈 화면에 추가*하면 앱처럼 쓸 수 있어요.

- 이 저장소에는 화면 코드만 있고 일기 데이터는 없습니다.
- 일기와 월간 AI 분석은 접속 시 입력한 GitHub 토큰으로 private 일기 저장소에서 직접 읽어 오며,
  토큰은 그 기기 브라우저에만 저장됩니다.
- 원본 코드는 일기 저장소의 `web/` 폴더이고, 이 저장소는 GitHub Pages 배포용 사본입니다.

## 📱 안드로이드 앱 (APK)

`android/` 는 이 웹 앱을 전체 화면으로 여는 간단한 안드로이드 앱입니다.
`android/` 가 바뀌면 GitHub Actions 가 빌드해서 [Releases](../../releases/tag/apk) 에 올립니다.

폰에서 받기: https://github.com/happyfamily1984/diary-app/releases/download/apk/diary.apk

## ⚡ 일기장 서버 (Cloudflare Worker)

`cloudflare/worker.js` 가 앱의 서버입니다 — GitHub Actions·Cron·텔레그램을 쓰지 않습니다.

- 🎤 **말로 기록하기**: 앱이 녹음(16kHz WAV)을 보내면 Worker 의 저장 공간(Durable Object)에 잠시 보관했다가
  Gemini 로 받아써서 일기 저장소에 글로 남기고, 녹음은 지웁니다. 실패하면 녹음을 남겨 두고 앱에서 "다시 시도"할 수 있습니다.
- 📖 **일기** / 💡 **아이디어**: 기록마다 종류(`kind`)가 있고, 달력에 색으로 구별됩니다. 새 기록은 아이디어가 기본입니다.
- 🧠 **이 달의 분석**: 일기와 아이디어를 함께 분석합니다.

설정 후 Worker 주소를 브라우저로 한 번 열면 앱이 서버 주소를 알게 되고(예전 텔레그램 연결은 끊김), 설정을 점검합니다.
토큰들은 코드가 아니라 Worker 의 Secrets 에 넣습니다 (`GEMINI_API_KEY`, `GITHUB_TOKEN`, `GITHUB_REPO`).

## 📱 APK 서명 (덮어쓰기 업데이트)

이 저장소 Settings → Secrets and variables → Actions 에 `APK_SIGNING_PASSPHRASE`(직접 정한 긴 비밀번호) 를 넣으면,
첫 빌드가 서명 키를 만들어 그 비밀번호로 암호화해 `android/signing/keystore.p12.enc` 에 올리고 이후 빌드는 모두 그 키로 서명합니다.
같은 키라서 앱을 지우지 않고 덮어쓰기로 업데이트할 수 있습니다. 비밀번호를 바꾸거나 잃어버리면 키를 다시 만들어야 합니다.

## 배민리프레시 연결 (안드로이드 앱 2.4~)

배민리프레시 앱(`com.baeminrefresh.app`, 저장소 `happyfamily1984/baeminrefresh`)의 실험실 "일기장 쓰기"를 켜면,
📖 일기 · 💡 아이디어 버튼을 배민리프레시가 대신 보여 주고 **녹음·전송은 이 앱이** 합니다.

- 통로: `android/.../LinkProvider.java` — `content://io.github.happyfamily1984.diary.link` 에 `call(method, arg)`.
  호출한 앱이 `com.baeminrefresh.app` 일 때만 받습니다.
  - `attach` / `detach`: 배민리프레시가 버튼을 보여 주는 동안(`hosted`) 이 앱의 자기 플로팅 버튼을 숨김 / 다시 보임
  - `toggle` + `diary`|`idea`: 녹음 시작·끝. 녹음 서비스가 꺼져 있으면 `result=need_open` → 배민리프레시가 이 앱을
    `record` extra로 잠깐 열어 녹음을 시작하고 뒤로 물러남(마이크 포그라운드 서비스는 앱이 보일 때만 시작 가능)
  - 답: `result`, `state`(idle/recording/sending), `kind`
- 상태 변화는 `io.github.happyfamily1984.diary.STATE` 방송(배민리프레시에게만)으로 알림.
- 길게 누르기: 배민리프레시가 이 앱을 `open` extra(`diary`/`idea`)로 열어 최근 일기/아이디어 페이지를 보여 줌.
- 이 통로(메서드 이름·extra·방송 이름)를 바꾸면 배민리프레시 `DiaryLink.kt`도 같이 바꿔야 합니다.
