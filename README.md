# 파이브앤하프 마스터 (안드로이드 앱)

3쿠션 파이브앤하프 시스템을 소개 → 개념 → 따라하기 → 연습 순서로 익히는 앱입니다.
화면은 `app/src/main/assets/index.html` 하나이고, 앱은 이 화면을 가로 전체 화면 웹뷰로 띄웁니다.
인터넷 권한이 없으며 오프라인으로 동작합니다(글꼴은 휴대폰 기본 한글 글꼴).

## APK 만들기 1: GitHub 자동 빌드 (PC 설치 불필요)

1. GitHub에서 새 저장소를 만들고 이 폴더의 파일을 모두 올립니다(`.github` 폴더 포함).
2. 저장소의 **Actions** 탭에서 "Build APK"가 끝날 때까지 5~10분 기다립니다(초록 체크).
3. 휴대폰 브라우저로 저장소의 **Releases → 파이브앤하프 마스터 (최신 빌드)** 를 열고 `FiveHalfMaster.apk`를 눌러 내려받습니다.
4. 내려받은 파일을 눌러 설치합니다("출처를 알 수 없는 앱 설치"를 한 번 허용).

화면(`app/src/main/assets/index.html`)을 고쳐 다시 올리면 APK가 자동으로 새로 만들어집니다.
저장소를 비공개로 만들면 Releases 다운로드에 GitHub 로그인이 필요합니다.

## APK 만들기 2: PC의 Android Studio

1. Android Studio를 설치합니다(최신 버전 권장).
2. Android Studio에서 **Open** → 압축을 푼 `FiveHalfMaster` 폴더를 엽니다.
   처음 열 때 Gradle과 라이브러리를 자동으로 내려받습니다(몇 분 걸림).
   Gradle wrapper가 없다는 안내가 나오면 **OK/Use Gradle wrapper**를 눌러 진행합니다.
3. 메뉴 **Build → Build App Bundle(s) / APK(s) → Build APK(s)** 를 누릅니다.
4. 완료 알림의 **locate**를 누르면 `app/build/outputs/apk/debug/app-debug.apk` 가 열립니다.
5. 이 파일을 휴대폰으로 옮겨 실행해 설치합니다.
   ("출처를 알 수 없는 앱 설치"를 한 번 허용해야 합니다.)

휴대폰을 USB로 연결하고 개발자 모드·USB 디버깅을 켠 경우, 초록색 ▶ **Run** 버튼으로 바로 설치·실행할 수도 있습니다.

## 화면을 고치려면

`app/src/main/assets/index.html` 만 수정한 뒤 다시 빌드하면 됩니다.

## 구성

| 파일 | 내용 |
| --- | --- |
| `app/src/main/assets/index.html` | 학습 화면 전체(소개·개념·따라하기·연습) |
| `app/src/main/java/kr/fivehalf/master/MainActivity.kt` | 웹뷰를 가로 전체 화면으로 띄움 |
| `app/src/main/AndroidManifest.xml` | 가로 화면 고정(`sensorLandscape`) |
| `app/src/main/res/` | 앱 이름, 아이콘, 테마 |

- 패키지 이름: `kr.fivehalf.master` (Play 스토어에 올릴 때 바꾸려면 `app/build.gradle.kts`의 `applicationId`)
- 최소 지원: Android 8.0 (API 26)
