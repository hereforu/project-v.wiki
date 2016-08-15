1. [brickstrap으로 해보기](https://github.com/hereforu/project-v/wiki/Cross-compile-for-ev3dev-%5BLego-Mindstorm-EV3-사용-시%5D#brickstrap)
1. [docker로 해보기](https://github.com/hereforu/project-v/wiki/Cross-compile-for-ev3dev-%5BLego-Mindstorm-EV3-사용-시%5D#docker)
1. [machine에서 실행시키기](https://github.com/hereforu/project-v/wiki/Cross-compile-for-ev3dev-%5BLego-Mindstorm-EV3-사용-시%5D#execution)

## <a name="brickstrap"></a>brickstrap으로 해보기 
일주일전만해도 docker image가 올라오지 않아서 선택의 여지가 없었다. 물론 다른 방법이 없는 것은 아니다.
* Windows에서 [MentorGraphics toolchain](https://www.mentor.com/embedded-software/sourcery-tools/sourcery-codebench/editions/lite-edition/)깔아 build하는 것은 linux에서 활용 가능한 library들을 활용하지 못한다는 단점이 있고, 
* machine에서 바로 build하는 것은 인간적으로 너무 느려서 고려 대상이 되기 어렵다.  

Tutorial [Using Brickstrap to Cross-Compile](http://www.ev3dev.org/docs/tutorials/using-brickstrap-to-cross-compile/)에서 시키는대로 따라가보자.
ubuntu 최신 버전을 설치하면 `sudo update-guestfs-appliance` 에서 실패하고,
ubuntu 14.04를 설치해서 진행하면 `sudo update-guestfs-appliance`은 성공하나 `brickstrap -p ev3dev-jessie -c ev3 create-rootfs`이거 한 10분 설치하다가 막판에 fail 몇 개가 나오고 `brickstrap -p ev3dev-jessie -c ev3 shell` mount에 실패하게 된다.
> 잘 안되니...아예 시작하질 말자!

## <a name="docker"></a>docker로 해보기 
개발 환경을 배포하는데 docker 만한 놈이 없을텐데, 왜 docker image를 만들어 배포하지 않을까? 라는 생각을 하고 있었는데...드디어 배포가 되었다. 
Windows home edition에 docker toolbox를 설치해도 어짜피 virtual box에서 돌아가니,
virtual box에 linux를 깔던 linux mahcine을 하나 만들든 linux 환경에서 시작해보자.

***

* Oracle virtual box를 설치하고 
*  ubuntu를 설치한다. (UI는 필요 없으니 [ubuntu server](http://www.ubuntu.com/download/server)를 설치하자)
*  ubuntu 설치가 완료되면 [docker 설치 가이드](https://docs.docker.com/engine/installation/linux/ubuntulinux/)를 참고하여 docker를 설치한다. Create a Docker group까지 완료하여 sudo 붙이지 않고도 docker를 run 시킬 수 있도록 하자
*  이제 ev3dev image를 땡겨 오자

> `docker pull ev3dev-docker-docker.bintray.io/debian-jessie-armel-cross`

> ###### _The armel architecture supports the ARMv4 instruction set, The armhf architecture supports ARMv7 platform, and more, it adds direct hardware floating-point support_

> HW에 맞는 image를 땡겨 온다. 현재 올라가 있는 이미지는 아래와 같다
> ```
docker pull ev3dev-docker-docker.bintray.io/debian-jessie-armel-cross
docker pull ev3dev-docker-docker.bintray.io/debian-jessie-armhf-cross
docker pull ev3dev-docker-docker.bintray.io/raspbian-jessie-armhf-cross
```

*  `docker images`를 통해 image가 제대로 설치되어 있는지 확인한다

> ```
REPOSITORY                                                  TAG                 IMAGE ID            CREATED             SIZE
ev3dev-docker-docker.bintray.io/debian-jessie-armel-cross   latest              23df0b5e9723        6 days ago          1.51
```
 나오면 성공!

* 편의를 위해 `docker tag ev3dev-docker-docker.bintray.io/debian-jessie-armel-cross ev3cc`로 image에 짧은 이름을 준다
* 환경은 준비되었으니 이제 build를 해보자.

***

고맙게도 C++ build를 위한 makefile은 이미 준비되어 있다. 여기서부터 시작해보자.
* `mkdir cpp_template` 으로 project를 위한 폴더를 생성하고 `cd cpp_template`로 해당 폴더로 이동 (폴더 이름은 맘대로)
* 이제 고마우신 분이 올린 C++ binding code를 받는다. 

>`git clone https://github.com/ddemidov/ev3dev-lang-cpp` 

* `mkdir cpp_build`로 build 결과가 저장될 폴더를 만든다. `ls -al`로 아래와 같은 상황인지 확인하자.

>```
drwxrwxr-x 4 jason jason 4096 Aug 12 09:33 .
drwxr-xr-x 9 jason jason 4096 Aug 12 09:29 ..
drwxrwxr-x 2 jason jason 4096 Aug 12 09:33 build
drwxrwxr-x 7 jason jason 4096 Aug 12 09:31 ev3dev-lang-cpp
```

* guide 문서에 있는대로 설치한 docker image를 run 시키자

>```
 docker run --rm -it -v /home/jason/cpp_template/ev3dev-lang-cpp/:/src -v /home/jason/cpp_template//build/:/build ev3cc
```
> ###### run: _means we are running a new container_
> ###### --rm: _indicates that we want to throw away the container when we are done. If you don’t do this, docker saves a new container from each run command, which takes up space on your hard drive_
> ###### -it: _is two options, it means “interactive” and “tty”. This will let us use the command prompt inside of the container_
> ###### -v: _<host-path>:<container-path> lets us use a directory from our host computer inside of the container_
> ###### ev3cc: _is the name of the docker image we are using_
> 혹시 `exec format error`가 발생하면 `-entrypoint="/bin/bash` option을 준다

* 성공적으로 수행되면 요런 prompt가 생긴다. `compiler@9bc46ec67662:~$`
* `compiler@9bc46ec67662:~$ cd /build` build 폴더로 이동한다
* tutorial에 따르면 build 속도를 위해 `/opt/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabi/bin/arm-linux-gnueabi-gcc`를 사용하는 것이 좋다!라고 되어있다. 하지만 이걸 사용하면 run-time시에 glibcxx version 문제로 실행이 안된다. ev3 machine의 '/usr/lib/arm-linux-gnueabi/libstdc++.so.6'를 보면 `GLIBCXX_3.4.20`가 최고인데 `/opt/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabi/bin/arm-linux-gnueabi-gcc`로 빌드하면 `GLIBCXX_3.4.21`을 요청하기 때문이다. update하고 link 걸어 줌 될 것 같은데...일단 요거 안써도 돌아가므로 다음 기회에 하도록 하자.
* `cmake /src -DEV3DEV_PLATFORM=EV3` (Raspberry-pi 일경우는 `EV3` 대신 `RPI`를 사용하자)
* `make`하면 실행할 수 있는 파일들이 생성된다!

>```
compiler@4b3f89a6a09b:/build/demos$ ls -al
total 8521
drwxrwxrwx 1 root root    4096 Aug 15  2016 .
drwxrwxrwx 1 root root    4096 Aug 14 13:47 ..
drwxrwxrwx 1 root root    4096 Aug 14 13:47 CMakeFiles
-rwxrwxrwx 1 root root     235 Aug 14 13:47 CTestTestfile.cmake
-rwxrwxrwx 1 root root   15727 Aug 14 13:47 Makefile
-rwxrwxrwx 1 root root 1053672 Aug 14 13:47 button-test
-rwxrwxrwx 1 root root     979 Aug 14 13:47 cmake_install.cmake
-rwxrwxrwx 1 root root 1265044 Aug 14 13:47 drive-test
-rwxrwxrwx 1 root root 1556972 Aug 14 13:47 ev3dev-lang-demo
-rwxrwxrwx 1 root root 1484500 Aug 14 13:47 ev3dev-lang-test
-rwxrwxrwx 1 root root 1151852 Aug 14 13:47 remote-control
-rwxrwxrwx 1 root root 1100668 Aug 14 13:47 remote_control-test
-rwxrwxrwx 1 root root 1082068 Aug 14 13:47 sound-test
```

## <a name="execution"></a>machine에서 실행시키기 
* 일단 machine을 network에 연결시켜야 한다. Raspberry-pi는 이미 연결되어 있을 것 같고...lego mindstorm이라면 [Connecting to the Internet via USB](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-usb/)를 참고하여 연결한다.
* ssh에서 제공되는 scp를 사용하여 실행 가능한 파일들을 `/home/robot/` folder로 copy한다.

> ###### virtual box를 사용한다면 실행 파일이 만들어지는 build 폴더를 virtual box와 windows간 공유폴더에 만들고 [winscp](https://winscp.net/eng/download.php)를 사용하면 편한 작업이 가능하다.

* `chmod`를 통해 실행 권한을 주고 파일을 실행 하자!


