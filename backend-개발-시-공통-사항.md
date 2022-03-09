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
        
        
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/935428ac-6273-4cfa-86e1-632fef7535ac/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T090555Z&X-Amz-Expires=86400&X-Amz-Signature=90f303751a3d3a474327c64f91df18af00232199a81b8ed48b6e824468b7890b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
        
Spring Boot extendsion pack을 받으시면 편집기 좌측 하단에 DashBoard가 생겨요!
        


        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/70607112-2138-4137-b379-de0ead5b1741/Untitled.png)
        
        이거 누르시면 됩니다
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/75a516bf-4498-4310-a9fd-092a4891c690/Untitled.png)
        
        마지막에  “Started Application .... (JVM running)” 이 나오면 정상적으로 서버가 돌아가고 있는겁니다. (port 번호는 8119에요! [application.properties](http://application.properties) 파일에서 수정 가능한데 저희모두 안쓰는 포트번호를 맞추는게 좋을거 같아요)
        
        ⚠️여기까지 서버 실행 과정에서 오류가 뜨면 저한테 말씀해주세요!
        
         
</div>
</details>
        

















    
# DB 설정

<details>
<summary>DB 설정</summary>
<div markdown="1">   
    
MySQL 쓰고 있어요! 
    
![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/935428ac-6273-4cfa-86e1-632fef7535ac/Untitled.png)
    
원하시는 분들은 Workbench를 같이 다운받아서 사용해도 됩니다.
    
(console보다는 보기 편해요😀)
    
![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/adadd4de-4599-4a4b-bf1e-00ec5d47f25d/Untitled.png)
    
Create Schema 클릭하셔서 만들어 주시면 됩니다.
    
![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e9c748d2-37b7-433a-8917-399043445594/Untitled.png)
    
Workbench 를 사용안하시면 create database 이름; 이렇게 만드시면 됩니다!
    
⭐**이때 만드신 데이터베이스 파일명을 경로에 적게될거에요!**
    
![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e3df8ed0-99f1-4384-bf51-4ac82f3d4d42/Untitled.png)
    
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













