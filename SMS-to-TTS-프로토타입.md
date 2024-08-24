## 활용요소
- IFTTT
- Dropbox
- [Google TTS API](http://jmnote.com/wiki/%EA%B5%AC%EA%B8%80_TTS_API)
- mplayer (Linux mp3 player)
- Python watchdog 라이브러리

## 사용방법
1. IFTTT가입
2. 레서피 복사하여 활성화
	- <https://ifttt.com/recipes/196275-recieved-sms-to-dropbox>
    	- 조건을 걸 전화번호 입력
    - 유사하게 문자메시지를 보낼때, 혹은 특정 문자열을 포함할 때등 다양한 조건 가능
3. IFTTT 앱을 휴대폰에 설치
	- <https://play.google.com/store/apps/details?id=com.ifttt.ifttt>
4. 스피커 장비에 Dropbox 설치
	- <http://www.dropboxwiki.com/tips-and-tricks/install-dropbox-in-an-entirely-text-based-linux-environment>
5. mplayer 설치
		sudo apt-get install mplayer
6. Listener daemon 설치
	- 첨부파일 다운로드 : [tts_listener.py](/files/0a70564d-5c5e-1538-815c-5e3d30ac1d21)
	- watchdog 설치
    		sudo pip install watchdog
7. Listener 실행
	- Dropbox로 동기화되는 폴더를 파라미터로 지정
    		python tts_listener.py ~/Dropbox/IFTTT/SMS