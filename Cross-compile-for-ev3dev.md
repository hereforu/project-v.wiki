1. [brickstrap으로 해보기](https://github.com/hereforu/project-v/wiki/Cross-compile-for-ev3dev#brickstrap)
1. [docker로 해보기](https://github.com/hereforu/project-v/wiki/Cross-compile-for-ev3dev#docker)

## <a name="brickstrap"></a>brickstrap으로 해보기 
일주일전만해도 docker image가 올라오지 않아서 선택의 여지가 없었다. 물론 다른 방법이 없는 것은 아니다.
* Windows에서 [MentorGraphics toolchain](https://www.mentor.com/embedded-software/sourcery-tools/sourcery-codebench/editions/lite-edition/)깔아 build하는 것은 linux에서 활용 가능한 library들을 활용하지 못한다는 단점이 있고, 
* machine에서 바로 build하는 것은 인간적으로 너무 느려서 고려 대상이 되기 어렵다.  

Tutorial [Using Brickstrap to Cross-Compile](http://www.ev3dev.org/docs/tutorials/using-brickstrap-to-cross-compile/)에서 시키는대로 따라가보자.
ubuntu 최신 버전을 설치하면 `sudo update-guestfs-appliance` 에서 실패하고,
ubuntu 14.04를 설치해서 진행하면 `sudo update-guestfs-appliance`은 성공하나 `brickstrap -p ev3dev-jessie -c ev3 create-rootfs`이거 한 10분 설치하다가 막판에 fail 몇 개가 나오고 `brickstrap -p ev3dev-jessie -c ev3 shell` mount에 실패하게 된다.

## <a name="docker"></a>docker로 해보기 
    