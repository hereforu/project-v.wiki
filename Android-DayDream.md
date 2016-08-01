1. android용 테스트앱 설치 및 테스트
   
  - 설치시 필요한 도구
    => 안드로이드 스튜디오(예전에 이클립스를 많이 썻으나 현재는 구글에서 IntelliJ 기반 안드로이드 스튜디오를 개발하여 지원하는 상황)
       JDK 1.7 이상(대부분 1.7이상을 사용)
       안드로이용 모바일 폰(vm을 사용하여도 되나 예전에 비해 개선되었다고는 하나 아직까지 많은 버그가 존재하므로 안드로이드용 모바일 추천)
       (사용가능 안드로이드 버젼 -> 안드로이드 sdk23이상만 지원, 킷켓 이전 버젼은 지원하지 않음) 

  - 안드로이드 스튜디오 설치(https://developer.android.com/studio/index.html)
    => 다운로드 후 설치
  - https://github.com/googlevr/gvr-android-sdk 로 들어가서 샘플 앱 및 코어 api를 다운로드 받음
  - 안드로이드 스튜디오를 켜고 Open an existing Android Studio project를 클릭 후 위 git 사이트에서 받은 폴더를 찾아서 클릭!
  - 자동으로 import 되다가 빌드시에 필요한 부분이 있으면 아래에 경고창과 함께 link 표시가 뜨고 클릭을 하면 안드로이드 스튜디오에서
    알아서 설치를 해줌
  - 모든 빌드 필요 요소 설치 후(안드로이드는 안드로이드 스튜디오를 사용하면서 부터 grandle이라는 빌드 시스템을 사용합니다. make와 같은 역할)
    소스를 볼 수 있고 데모 파일 실행을 위해서는 안드로이드 폰 혹은 VM을 올려서 실행시키면 됨
  - 테스트에서 실제 기기에 연결(테스트 시에 모바일 폰 환경설정 👍 설정 -> 개발자 옵션 -> 디버깅 허용 에 체크가 되어야지만 PC와 연결)

  - 테스트 앱은 문제없이 돌아가며 아래와 같은 모습으로 나옴

![](https://github.com/hereforu/project-v/blob/master/test1.png | height = 100px | width = 100px)

  (reference page : https://developers.google.com/vr/android/get-started)