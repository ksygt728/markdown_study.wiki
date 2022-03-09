
# 초기 세팅(VScode 기준)  
<details>
<summary>Extension Setting</summary>
<div markdown="1">       

### Extension Setting        
  - JAVA 설치
 
    ![JAVA](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6b02ffcd-ed95-4e48-86d6-556c07f2ee93/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T082950Z&X-Amz-Expires=86400&X-Amz-Signature=974b0e9b333e9f5dc200ae2b57fb7826d70fe5c4b9a188a4ac2c9295a23dcc0c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
        
  - Spring Boot 설치  
  
    ![Spring](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8d0098d6-a2d5-4de3-babf-cd9cc5e00670/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T090212Z&X-Amz-Expires=86400&X-Amz-Signature=7afdb0791e8ab195e323fb94df9bd3a0ee1c6434406842267594c7a1cc602be3&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
        
  - Lombok설치
        
    ![Lombok](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b02674a8-db67-4749-91d2-efe90f2a009b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T090304Z&X-Amz-Expires=86400&X-Amz-Signature=95368c7ca3cbba646d972735cdbd0ab7481ac1e8a515f1e7fe9b9595e0bf2a7b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
        
     JDK 는 11 쓰고 있습니다. (Spring boot를 업데이트 하니까 JDK1.8이 안먹힙니다)    
     환경설정에서 JDK 11 잡아주시면 될거 같아요!
     
</div>
</details>













<details>
<summary>서버 실행 방법</summary>
<div markdown="1">
   
### 서버 실행 방법
        
        
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a22f8fd0-e74b-4a00-b6d4-539fb148d678/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T092916Z&X-Amz-Expires=86400&X-Amz-Signature=9b56148e487470070f0a5f5358279987b2038d49ff8135e2dff3e5f462ae2080&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
Spring Boot extendsion pack을 받으시면 편집기 좌측 하단에 DashBoard가 생겨요!
        




![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/70607112-2138-4137-b379-de0ead5b1741/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T092941Z&X-Amz-Expires=86400&X-Amz-Signature=5499c7cbaef9850122bac1e03616ac3db28c51bb3adacb88ac52318d04dbc420&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)  
이거 누르시면 됩니다.  





![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/75a516bf-4498-4310-a9fd-092a4891c690/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T093002Z&X-Amz-Expires=86400&X-Amz-Signature=298e425a0bc454cdd0a8dae71686047c9e627af989e992a43fa9cae8e06f2c2a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
마지막에  “Started Application .... (JVM running)” 이 나오면 정상적으로 서버가 돌아가고 있는겁니다.  
(port 번호는 8119에요! [application.properties](http://application.properties) 파일에서 수정 가능한데 저희모두 안쓰는 포트번호를 맞추는게 좋을거 같아요) 


       
⚠️여기까지 서버 실행 과정에서 오류가 뜨면 저한테 말씀해주세요!
    
         
</div>
</details>
        

















    
# DB 설정

<details>
<summary>DB 설정</summary>
<div markdown="1">   
    
MySQL 쓰고 있어요! 
    
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/935428ac-6273-4cfa-86e1-632fef7535ac/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T090555Z&X-Amz-Expires=86400&X-Amz-Signature=90f303751a3d3a474327c64f91df18af00232199a81b8ed48b6e824468b7890b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    
원하시는 분들은 Workbench를 같이 다운받아서 사용해도 됩니다.
    
(console보다는 보기 편해요😀)
    
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/adadd4de-4599-4a4b-bf1e-00ec5d47f25d/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T092852Z&X-Amz-Expires=86400&X-Amz-Signature=49a2953f77463a2b2060ce48cec32efbf9f89df1f7531b0691fd5c3a2fdbf964&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    
Create Schema 클릭하셔서 만들어 주시면 됩니다.
    
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e9c748d2-37b7-433a-8917-399043445594/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T093526Z&X-Amz-Expires=86400&X-Amz-Signature=7d3cd9ef3ccc6f9635ced10a68fcea3b82dbd551206f25f3d4103a1e8ba23028&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)  
Workbench 를 사용안하시면 create database 이름; 이렇게 만드시면 됩니다!

⭐**이때 만드신 데이터베이스 파일명을 경로에 적게될거에요!**
    
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e3df8ed0-99f1-4384-bf51-4ac82f3d4d42/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T093541Z&X-Amz-Expires=86400&X-Amz-Signature=3bdcaf37a5649966eb4cda681dd1914654d623e64eda885389fa534b92d62132&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    
저희 프로젝트 경로에 application.properties파일이 있어요! 
    
**(app/src/main/resources/application.properties)**
    
> application.properties
> 
    
```java
#Server port
server.port = 8119
    
# View resolver setting (not use)
# spring.mvc.view.prefix=/WEB-INF/views/
# spring.mvc.view.suffix=.jsp
    
#JDBC 연동
**spring.datasource.url=jdbc:mysql://localhost:3306/vmsdb
spring.datasource.username=root
spring.datasource.password=1234**
//...생략...
```
    
- spring.datasource.url=jdbc:mysql://localhost:3306/(아까만든 DB이름!)
- spring.datasource.username=(mySQL 접속 본인 아이디)
- spring.datasource.password=(mySQL 접속 비밀번호)
    
이렇게 적으시면 됩니다! 
제 코드 예시로 보여드립니다!  
저는 DB이름을 vmsdb(visit management system db)로 만들었어요 ㅎㅎ
JPA를 사용하기 때문에 java code로 만든 Entity 클래스들을 자동으로 인식해서 테이블을 만들어요. (저희가 일일히 테이블생성을 하지 않아도 됩니다)
</div>
</details>












# Testcode 삽입
<details>
<summary>Testcode 삽입</summary>
<div markdown="1">   
### Testcode 삽입
    
    
1. 위에서 말씀드린대로 서버를 실행해주세요! [초기세팅 > 서버실행방법]
    
2. 브라우저에(크롬추천) [http://localhost:8119/insertAllData](http://localhost:8119/insertAllData) 라고 입력해주세요!
        
  (Postman 쓰신다면  GET 요청으로 똑같이 하시면 됩니다)
        
  ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f157b68f-0fff-4be7-a15d-2f55105380ee/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T093853Z&X-Amz-Expires=86400&X-Amz-Signature=df6e7f3030ff6de79dde8d016fd37a9b369bfde7b187aaa3d3a38da0672cc45b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)  
  success라는 응답을 받으면 DB에 test data가 잘 들어간겁니다!  
  ⚠️오류가 뜨거나 다른값이 return 되면 정상적인 데이터요청이 안된거라 저에게 꼭 말씀해주세요!
        
    
3. MySQL 에서 데이터가 잘 들어갔는지 확인해보세요!(Workbench에서도 해보셔도 됩니다)
        
  ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/da17d078-d069-4d93-8db3-68fcf0177b3f/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T093909Z&X-Amz-Expires=86400&X-Amz-Signature=c7bf8710292d40faaa0a7abd689d51346d113667983da62a40d9afd2ef175f32&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)     
  데이터를 프론트엔드까지 전달하는지 확인하기위한 목적으로 만들어서 대충 만들었습니다..ㅎㅎ 데이터가 많진 않아요!
        
  ⚠️ user테이블에 password 컬럼값들이 모두 인코딩 되어 들어가있습니다. 모든 서비스는 암호화작업을 거치지 않은 회원의 비밀번호를 저장하는 것은 불법이라 미리 적용해두었습니다
        
  현재 모든 아이디의 비밀번호는 <u>**123**</u> 입니다.
        
  ⚠️나중에 프론트엔드 로그인과 회원가입 폼이 구현되었을때 테스트용으로 회원가입을 했는데 비밀번호를 까먹어도 DB를 보고 찾을 수가 없어요!(디코딩이 안되는 암호화알고리즘입니다!) 아이디를 새로 만들던가 비밀번호 찾기폼을 만들어서 다시 설정해야하니까 기억하고 있어야 해요!
</div>
</details>













# api 요청
<details>
<summary>api요청</summary>
<div markdown="1">   
### api 요청
    
    
⚠️먼저 서버를 실행시켜 주세요!
    
- 현재 프로토타입으로 만들어 놓은 약속관련 기능은 4가지 입니다.
        
        
  - **[HOST] 요청된 약속관리 :  접견자에게 요청된 약속을 모두 가져옵니다.**
            
     🔗 요청 URL : [http://localhost:8119/getRequestedAppointment?ID=]()(아이디)
            
       e.g.            ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8f500bd0-a24c-4087-90dd-847e777bc26c/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T094315Z&X-Amz-Expires=86400&X-Amz-Signature=a194c1d5b351a0ced717113b7b12c99a49dcc58bf2affa890209254206411d78&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
            
  - **[HOST][GUEST] 내 약속 보기 : 접견자 or 방문자의 승인된 약속만 가져옵니다.**
            
    🔗 요청 URL : [http://localhost:8119/](http://localhost:8119/getRequestedAppointment?ID=q1q1)[http://localhost:8119/getMyAppointment?ID=q1q1&tempRole=](http://localhost:8119/getMyAppointment?ID=q1q1&tempRole=asd)USER
    e.g.         ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a7568c0c-4a83-4c72-bd90-846d944ab090/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T094348Z&X-Amz-Expires=86400&X-Amz-Signature=e8f59ab6fd1fbb2fc83d8cddfe929773120988885b9d89dae71730e7847df0b8&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)       
     (지금 security 건드리고 있어서 안될거에요....)

   - **[GUEST] 신청내역 확인하기 : 방문자의 약속결과를 가져옵니다 (승인,거절,대기)**
      🔗 요청 URL : [http://localhost:8119/getMyHistory?ID=](http://localhost:8119/getMyHistory?ID=q3q3)(아이디) ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/bfd2053c-38b8-48b5-b6bc-db69bd8ab8c4/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T094424Z&X-Amz-Expires=86400&X-Amz-Signature=b7fec545c73ccd8d1fa734c333210686cfeaf4be66c316a2963d51393ed79a2b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
            
   - **[GUEST] 도착 알림 보내기 : 방문자가 접견자에게 도착알림을 보냅니다.**
     🔗 요청 URL : [http://localhost:8119/getMyHistory?appointmentID=(아이디)](http://localhost:8119/sendArrived?appointmentID=1)            ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/1e250657-8559-4632-8f62-650ccdb5cacb/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T094403Z&X-Amz-Expires=86400&X-Amz-Signature=e1974890846d7c3f7b99c84e928f439cfef0de7ee09277dbb72e91d02de83685&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
도착알림보내기는 POST 방식이라 크롬으로 URL요청이 안됩니다. Postman을 사용하셔야 합니다.
        
    
    해당되는 URL로 요청을 보내시면  
    ```json
    {
        "results": [
            {
                "appointmentID": 14,
                "date": "2022-03-05 12:57:43",
                "visit_place": "삼성 생각안남",
                "visit_purpose": "생각안남2",
                "accompanyingPerson": 1,
                "isArrival": 0,
                "invite_link": "asfioafioqjw21ioioaafsopja",
                "remark": null,
                "guest": {
                    "name": "김승연",
                    "phoneNum": "01091360767",
                    "email_front": "ksygt728",
                    "email_back": "gmail.com",
                    "company": {
                        "companyID": 9,
                        "company_name": "삼성",
                        "department": "영업부"
                    },
                    "id": "ksygt728"
                },
                "host": {
                    "name": "김이름",
                    "phoneNum": "01091361232",
                    "email_front": "zzvs5200",
                    "email_back": "gmail.com",
                    "company": {
                        "companyID": 12,
                        "company_name": "삼성",
                        "department": "마케팅"
                    },
                    "id": "q1q1"
                },
                "appointmentPeriodOfUse_list": [],
                "appointmentRequestResult_list": []
            },
            {
                "appointmentID": 11,
                "date": "2022-03-05 12:57:43",
                "visit_place": "삼성 대기실 1",
                "visit_purpose": "거래",
                "accompanyingPerson": 1,
                "isArrival": 0,
                "invite_link": "asfioafioqjw21ioioaafsopja",
                "remark": null,
                "guest": {
                    "name": "김승연",
                    "phoneNum": "01091360767",
                    "email_front": "ksygt728",
                    "email_back": "gmail.com",
                    "company": {
                        "companyID": 9,
                        "company_name": "삼성",
                        "department": "영업부"
                    },
                    "id": "ksygt728"
                },
                "host": {
                    "name": "김이름",
                    "phoneNum": "01091361232",
                    "email_front": "zzvs5200",
                    "email_back": "gmail.com",
                    "company": {
                        "companyID": 12,
                        "company_name": "삼성",
                        "department": "마케팅"
                    },
                    "id": "q1q1"
                },
                "appointmentPeriodOfUse_list": [
                    {
                        "checkIn": "2022-03-05 12:57:43",
                        "checkOut": "2022-03-05 12:59:23",
                        "ap_periodID": 11
                    },
                    {
                        "checkIn": "2022-03-05 12:57:43",
                        "checkOut": "2022-03-05 12:59:23",
                        "ap_periodID": 12
                    },
                    {
                        "checkIn": "2022-03-05 12:57:43",
                        "checkOut": "2022-03-05 01:14:23",
                        "ap_periodID": 13
                    }
                ],
                "appointmentRequestResult_list": [
                    {
                        "isApproval": 0,
                        "approvalTime": "2022-03-05 12:57:43",
                        "rejectReason": null,
                        "ap_reqResultID": 9
                    }
                ]
            }
        ]
    }
    ```
    
    이런식으로 JSON 데이터가 응답됩니다.  웬만한 약속관련 요청은 이런 포맷으로 응답된다고 보시면 됩니다!    
이걸 프론트에서 필요하신거 이것저것 꺼내 쓰시면 될거같아요 ㅎㅎ
    
    간단하게 설명드리면 
    
    - results : 모든 약속데이터가 담기는 변수입니다. 각 약속을 기준으로 데이터가 들어갑니다.
    - 하나의 약속에는 **(1)약속에대한 정보, (2)방문자의 정보, (3)접견자의 정보, (4)약속에 대한 시간정보, (5)약속에 대한 요청 정보**가 들어갑니다.
    - **(2)방문자의 정보**는 다시 **(2-1)방문자의 정보, (2-2)방문자의 회사 정보가 들어갑니다.**
    - **(3)접견자의 정보**는 다시 **(3-1)접견자의 정보, (3-2)접견자의 회사 정보**가 들어갑니다.
    
    ```json
    {
        "results": [
            { //하나의 약속이 들어갑니다 
    			(1)약속에대한 정보
                "appointmentID": 14,
                "date": "2022-03-05 12:57:43",
                "visit_place": "삼성 생각안남",
                "visit_purpose": "생각안남2",
                "accompanyingPerson": 1,
                "isArrival": 0,
                "invite_link": "asfioafioqjw21ioioaafsopja",
                "remark": null,
    						 
                "guest": { (2) 방문자의 정보
    				(2-1) 방문자의 정보
                    "name": "김승연",
                    "phoneNum": "01091360767",
                    "email_front": "ksygt728",
                    "email_back": "gmail.com",
                    "company": { (2-2)방문자의 회사정보
                        "companyID": 9,
                        "company_name": "삼성",
                        "department": "영업부"
                    },
                    "id": "ksygt728"
                },
                "host": { (3) 접견자의 정보
    				(3-1) 접견자의 정보
                    "name": "김이름",
                    "phoneNum": "01091361232",
                    "email_front": "zzvs5200",
                    "email_back": "gmail.com",
                    "company": { (3-2) 접견자의 회사정보
                        "companyID": 12,
                        "company_name": "삼성",
                        "department": "마케팅"
                    },
                    "id": "q1q1"
                },
    				(4)약속에 대한 시간정보
                 "appointmentPeriodOfUse_list": [
                    {
                        "checkIn": "2022-03-05 12:57:43",
                        "checkOut": "2022-03-05 12:59:23",
                        "ap_periodID": 11
                    },
                    {
                        "checkIn": "2022-03-05 12:57:43",
                        "checkOut": "2022-03-05 12:59:23",
                        "ap_periodID": 12
                    },
                    {
                        "checkIn": "2022-03-05 12:57:43",
                        "checkOut": "2022-03-05 01:14:23",
                        "ap_periodID": 13
                    }
                ],
    			(5)약속에 대한 요청 정보
                "appointmentRequestResult_list": [
                    {
                        "isApproval": 0,
                        "approvalTime": "2022-03-05 12:57:43",
                        "rejectReason": null,
                        "ap_reqResultID": 9
                    }
                ]
            }
        ]
    }
    ```
    
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/5fc4f44a-2e21-4045-a931-99b62fbe4b4f/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T094437Z&X-Amz-Expires=86400&X-Amz-Signature=f53b83a640e9d0e7b5e3100ff437f1418df1009d92d85c2a7a02768fea04f1fa&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)     
트리로 표현하면 이런 형태입니다.
  
변수명은 SW설계서나  밑에 네페스DB.drawio를 참고해주세요!  
[네페스DB.drawio](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/31251cb7-9192-46d0-be73-c5ff8cd75209/네페스DB.drawio)
    
혹시 사용하시다가 헷갈리거나 이상한 부분이 있으시면 말씀해주세요!
</div>
</details>



















# 백엔드 프로젝트 구조
<details>
<summary>백엔드 프로젝트 구조</summary>
<div markdown="1">   
### 백엔드 프로젝트 구조
    
    
이건 참고하시라고 적었어요!
    
백엔드 프로젝트 구조는 Spring Boot 기반을 두고 있어요.
    
**주로 작업하는 공간**은 src/main/java/com/vms/app 에 **하위 폴더 10개**입니다.
    
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ace76532-da1b-4dfa-a1cb-8a88993f88f0/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T095521Z&X-Amz-Expires=86400&X-Amz-Signature=b1b2931b51878b320afcff83f8a6784ae6d9fed2b1120f148c952b38fe53c1a8&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    
- **auth** : Spring Security와 인증 관련된 java 클래스를 모아둔 패키지입니다.
 - **config** : @Configuration 이 붙은 파일들을 모아둔 패키지입니다. Ioc 컨테이너에 자주사용하는 객체들을 Bean으로 등록하고 DB, Security, Filter 설정을 해놓은 패키지입니다.
- **controller** : @Controller 가 붙은 클래스를 모아둔 패키지입니다. POST, GET 요청 등 받을 수 있는 컨트롤러를 모아둔 패키지입니다. Session 관련 처리와 요청을 받고 응답만 할뿐 비즈니스 로직을 처리하지 않습니다.
- **service** : @Service 가 붙은 클래스를 모아둔 패키지입니다. 비즈니스 로직을 처리하는 패키지입니다.  
  [XXX.java](http://XXX.java) 는 interface이고 [XXXImpl.java](http://XXXImpl.java) 는 interface를 구현하는 클래스들입니다. 추후 클래스의 변경, 비즈니스 로직의 버전관리의 이유로 의존성주입을 위해 만들었습니다.
        
 - **repository** : @Respository 가 붙은 데이터베이스 접근 파일들을 모아둔 패키지입니다. DAO같은거에요! JPA를 사용하기 때문에 Interface만 있을 뿐 구현체는 없습니다.
 - **filter** : 백엔드로 접근하기전에 선처리가 되어야 할 곳을 정의하는 filter를 모아둔 곳입니다. 아마 안쓸거 같아요
 - **interceptor** : filter와 비슷한 역할인데 마찬가지로 아마 안쓰일 듯 합니다
- **jwt** : jwt의 인증과 인가에 관여하는 filter클래스들입니다. 로그인을 요청할때는 JwtAuthenticationFilter.java 필터를 타고 권한이나 로그인이 필요한 페이지에 접근할때  [JwtAthorizationFilter.java](http://JwtAthorizationFilter.java) 필터를 타게됩니다.
 - **entity** : MVC패턴에서 model에 해당하는 부분입니다. ORM방식을 사용하기 떄문에 저희가 데이터베이스의 테이블을 직접 생성하지 않고 JPA의 하이버네이트가 entity클래스의 어노테이션을 보고 자동으로 테이블을 생성합니다.
 - **dto** : 데이터전송객체입니다. DB에서 entity타입으로 가져온 데이터를 dto타입으로 매핑해서 넘겨줍니다. entity는 DB관련설정과 관계매핑이 되어있어서 entity 타입으로 return 하는것은 많은 문제를 야기시킵니다. (Json 파싱 오류, 무한루프, @ToString etc)
        
    **entity**는 DB의 테이블 필드 타입을 정의하는 클래스, **dto는** 값을 전달하고 뿌리는 역할을 하는 클래스라고 생각하시면 됩니다.
        
 백엔드로 요청시,
        
    여러 Filter → SecurityFilterChain → Controller → Service → Respository → 쿼리실행 → 데이터를 가져와 retrun 이후 역순으로 Controller까지 올라가서 프론트에 응답합니다
        
Repository : 쿼리로 entity를 가져옴
Service : entity를 dto타입으로 매핑시켜 컨트롤러로 return 
Controller : dto데이터를 프론트엔드에 JSON으로 응답 
        
- resources랑 webapp은 정적파일이랑 프론트엔드 관련 파일을 놓는 곳인데 따로 사용하지는 않습니다.
- test폴더는 제가 Junit으로 테스트하는 폴더입니다
- tartget/generated-sources/java 는 동적쿼리를 사용하기 위해 QueryDsl을 사용하는 공간입니다.
    
⚠️ 안되시거나 문제가 있거나 궁금하신게 있다면 꼭 연락주세요! 제가 도움을 드리겠습니다😀
</div>
</details>


