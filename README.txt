AIC Payment Request - Android APK 자동 빌드 프로젝트
=====================================================

이 프로젝트를 GitHub에 올리면, GitHub가 알아서 APK 설치 파일을 만들어 줍니다.
컴퓨터에 Android Studio를 설치할 필요가 없습니다. 빌드에는 보통 5~10분이 걸립니다.
안드로이드 10 이상 휴대폰에서 쓸 수 있습니다.


1단계. GitHub에 프로젝트 올리기

  1) github.com에 로그인하고, 오른쪽 위 + 버튼 > New repository 를 누릅니다.
     이름은 aic-payment-request 처럼 아무거나 괜찮습니다. Public을 권장합니다. (Private도 되지만, 나중에 APK를 받으려면 휴대폰에서도 같은 GitHub 계정으로 로그인해야 합니다.)
  2) 이 zip의 압축을 풉니다.
  3) 저장소 화면에서 "uploading an existing file" 링크를 눌러, 압축을 푼 폴더 "안에 있는" 파일과 폴더를 전부 끌어다 놓습니다.
     (app 폴더, build.gradle, settings.gradle, gradle.properties 등)
     Commit changes 버튼을 누릅니다.

  주의: .github 폴더는 숨김 폴더라서 끌어다 놓을 때 빠지는 경우가 많습니다. 아래 방법으로 직접 만들어 주세요.
  4) 저장소 화면에서 Add file > Create new file 을 누릅니다.
  5) 파일 이름 칸에 .github/workflows/build-apk.yml 을 입력합니다. (슬래시 / 를 입력하면 폴더가 만들어집니다.)
  6) 이 폴더의 WORKFLOW_build-apk.yml 파일을 메모장으로 열어 내용을 전부 복사해서 붙여넣습니다.
  7) Commit changes 를 누릅니다. 이 순간부터 자동 빌드가 시작됩니다.


2단계. APK 받기

  1) 저장소 위쪽 Actions 탭을 엽니다. "Build APK"가 돌고 있고, 초록색 체크가 뜨면 끝난 것입니다.
  2) 저장소 첫 화면 오른쪽의 Releases 에서 "Latest APK"를 누르면 AIC_Payment_Request.apk 파일이 있습니다.
  3) 휴대폰 브라우저에서 이 Releases 주소를 열어 APK를 바로 내려받으면 됩니다.
     주소를 카카오톡이나 메일로 휴대폰에 보내 두면 편합니다.


3단계. 휴대폰에 설치하기

  1) 내려받은 AIC_Payment_Request.apk 를 누릅니다.
  2) "출처를 알 수 없는 앱 설치" 허용 화면이 나오면, 지금 쓰는 브라우저(또는 파일 앱)에 대해서만 허용합니다.
  3) Google Play 프로텍트 경고가 뜨면 "세부정보 > 무시하고 설치"를 누릅니다. 스토어에 올린 앱이 아니라서 나오는 정상적인 경고입니다.
  4) 홈 화면에 AIC 아이콘이 생깁니다.


사용 방법
  - 항목을 입력하고 Save PDF 를 누르면 PDF가 휴대폰의 Downloads 폴더에 저장되고, 이어서 보내기 창이 열립니다.
    카카오톡, 메일 등으로 바로 보내거나 창을 닫으면 됩니다.
  - 입력한 내용은 휴대폰 안에만 저장됩니다. 이 앱에는 인터넷 권한이 없어서 어디로도 전송하지 않습니다.
  - 인터넷 권한이 없어서 글꼴은 휴대폰 기본 글꼴로 표시됩니다. 기능은 같습니다.


앱을 고치고 싶을 때
  - 화면은 app/src/main/assets/index.html 한 파일입니다. GitHub에서 이 파일을 새 버전으로 바꿔 올리면 APK가 자동으로 다시 만들어집니다.
  - 서명 키(app/aic-debug.keystore)를 프로젝트에 고정해 두었기 때문에, 새 APK는 기존 앱 위에 그대로 설치됩니다. 지우고 다시 설치할 필요가 없습니다.
  - 앱 이름은 app/src/main/res/values/strings.xml, 버전 번호는 app/build.gradle 에서 바꿉니다.


알아 둘 점
  - 이 APK는 회사 내부 배포용입니다. Google Play 스토어에 올리려면 별도의 서명 키와 설정이 필요합니다.
  - 서명 키 파일이 프로젝트에 같이 들어 있으므로, 저장소를 Public으로 두면 누구나 같은 키로 앱을 만들 수 있습니다. 내부용 도구라서 큰 문제는 아니지만, 마음에 걸리면 Private으로 쓰세요.
  - 이 프로젝트를 만든 환경에서는 안드로이드 빌드 도구를 받을 수 없어서 APK를 실제로 빌드해 보지는 못했습니다. Java 코드는 안드로이드 API 기준으로 컴파일 검사를 마쳤습니다. 혹시 Actions에서 빨간 X가 뜨면, 실패한 단계를 눌러 나오는 마지막 오류 화면을 캡처해서 보내 주세요.
