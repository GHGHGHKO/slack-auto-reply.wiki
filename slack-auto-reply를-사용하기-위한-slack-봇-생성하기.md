# slack 봇 만들기

https://api.slack.com/ 사이트에 접속하여  
Create an app을 클릭합니다.
![image](https://user-images.githubusercontent.com/26823834/226893574-9978c5d3-ab87-44ef-a662-54cf4981f12a.png)  

Create an app 화면이 나오면  
From scratch를 클릭합니다.  
![image](https://user-images.githubusercontent.com/26823834/226893756-350ce451-9611-4f2e-b64a-ed2f54eb18c2.png)  

원하는 App Name과 slack workspace를 선택합니다.  
![image](https://user-images.githubusercontent.com/26823834/226893915-4a5e72b0-d87d-496f-b3e4-e4340de50a11.png)  

좌측 Features -> OAuth & Permissions 에 접속합니다.  
![image](https://user-images.githubusercontent.com/26823834/226894141-355f10cd-259d-4fcd-ba0e-771180949d23.png)  

Scopes로 이동합니다.  
![image](https://user-images.githubusercontent.com/26823834/226894270-bef05268-b8a2-4184-8079-6b1d13c9de1a.png)  

Add an OAuth Scope를 클릭하여  
사진처럼 추가합니다.  
![image](https://user-images.githubusercontent.com/26823834/226894518-e5254232-89e7-4a0d-8139-71ccc64c05d3.png)  
channels:history - slack 채널의 글 정보를 불러오기 위해 사용합니다.  
channels:read - 채널의 기본 정보를 불러오기 위해 사용합니다.  
chat:write - 채널에 thread를 달기 위해 사용합니다.  

OAuth Tokens for Your Workspace로 이동합니다.  
Install to Workspace를 클릭합니다.  
![image](https://user-images.githubusercontent.com/26823834/226894797-dd0e0461-9938-45e6-a7df-e7f0c5d8df2f.png)  

만약 xxx 앱에 설치할 봇 사용자가 없습니다.  
라는 경고가 나오면

