# 채널의 코드 구하기

필요한 정보는 [링크](https://github.com/GHGHGHKO/slack-auto-reply#%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-github-secrets-%EB%AA%A9%EB%A1%9D)와 같습니다.

### channel
채널 명의 코드입니다. (여기는-테스트-채널입니다. 의 코드 ex,  C34UF656MPX)  
코드는 slack -> 채널명 우클릭 -> 채널 세부정보 보기 -> 맨 아래로 스크롤 -> 채널 ID입니다.  (사진 추가 예정)
![image](https://user-images.githubusercontent.com/26823834/226891328-61d9bde5-d7ac-4fae-a93e-e1b095ce4cf0.png)
![image](https://user-images.githubusercontent.com/26823834/226891450-34371145-39e8-4ae3-ac95-9eae8cd8c8d4.png)


### botCode
해당 코드가 reply를 단 경우 thread를 달지 않기 위해 사용합니다.  
botCode는 slack -> 앱 -> 봇 이름 우클릭 -> 앱 세부정보 보기 -> 멤버 ID입니다. (사진 추가 예정)
![image](https://user-images.githubusercontent.com/26823834/226892088-e6beb387-da8c-4a6d-a646-e42eec901eb0.png)  
![image](https://user-images.githubusercontent.com/26823834/226892204-b229c2f4-e747-4810-b399-689e608cb28a.png)


### keys
slack의 api를 사용하기 위한 key 입니다. (xoxb로 시작합니다.)  (사진 추가 예정)  
[slack](https://api.slack.com/) 접속 -> Your Apps -> 원하는 App Name 선택 -> OAuth & Permissions -> OAuth Tokens for Your Workspace -> Bot User OAuth Token 복사  
![image](https://user-images.githubusercontent.com/26823834/226892927-56963921-ba86-452f-9811-c4930b6e0aa4.png)


### channelName
chat.postMessage slack API를 사용 할 때 채널 명을 입력해야 합니다. (ex, 새로운-봇-테스트)  
![image](https://user-images.githubusercontent.com/26823834/226893008-5982b36b-85e2-4a0f-bd20-3bd537167647.png)


### text
thread에 달고 싶은 내용을 입력하면 됩니다.