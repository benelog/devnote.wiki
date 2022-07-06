## curl

## terminator

sudo apt install terminator


## GIT 사용환경 ( zshell + scm_breeze )

### git, gitk

    sudo apt-get install git gitk

### zshell


    sudo apt install zsh
    curl -L http://install.ohmyz.sh | sh

( <https://github.com/robbyrussell/oh-my-zsh> 참고 )

### scm breeze

    git clone git://github.com/ndbroadbent/scm_breeze.git ~/.scm_breeze
    ~/.scm_breeze/install.sh
    source ~/.bashrc   # or source ~/.zshrc

( <https://github.com/ndbroadbent/scm_breeze> 참고 )


## sudo apt install direnv


## Java

## JDK
https://blog.benelog.net/installing-jdk.html


### sdkman

https://sdkman.io/install

sdk install java

 java 17.0.3-tem



### direnv


---------

## Scure Boot
https://wiki.ubuntu.com/UEFI/SecureBoot


-----------


## Java 개발환경

### Java8, 9

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
    java -version

- http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html
- https://medium.com/@shaaslam/how-to-install-oracle-java-9-in-ubuntu-16-04-671e598f0116

#### 수동설치
    sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.8.0_31/bin/java 1000
    sudo update-alternatives --config java
    sudo update-alternatives --display java



### nvm
https://trustyoo86.github.io/nodejs/2019/02/18/ubuntu-nvm.html

### Springsource Tool Suite
<http://spring.io/tools/sts/all>에서 다운로드 하여 설치

### IntelliJ Community Edition
<http://www.jetbrains.com/idea/download/> 에서 다운로드 하여 설치

### Android Studio
ubuntu-developer-tools-center를 이용하여 설치. Ubuntu 14.10부터는 'add-apt-repository'로 저장소 추가를 하지 않아도 됨.

    sudo add-apt-repository ppa:didrocks/ubuntu-developer-tools-center
    sudo apt-get update
    sudo apt-get install ubuntu-developer-tools-center
    udtc android

( <http://www.webupd8.org/2014/09/canonical-releases-ubuntu-developer.html> 참조 )

## 기타
sudo update-rc.d -f nginx disable

https://webpack.github.io/docs/troubleshooting.html#not-enough-watchers

rfkill list all

http://askubuntu.com/questions/380586/wireless-is-disabled-by-hardware-switch-wifi-doesnt-work-hard-blocked-yes

http://askubuntu.com/questions/847250/new-ubuntu-16-04-with-no-wifi/847282

## VPN
* https://cis.technion.ac.il/en/central-services/communication/off-campus-connection/ssl-vpn/install-pulse-client-linux/
* https://gist.github.com/eugenetriguba/beb90e0bca7e5299436693d9b74a9853


```
docker run -it \
	--name test-gui \
	--env="DISPLAY" \
	--volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
	ubuntu:20.04 bash
	

docker build -t vpn-gw:0.3 .

docker run -it \
	--env="DISPLAY" \
	--volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
	vpn-gw:0.3 bash
```

