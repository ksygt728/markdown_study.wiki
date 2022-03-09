# 줄바꿈  
1. 줄바꿈을 하고 싶다면 문장 뒤에 <u>**스페이스바를 두번 + Enter**</u> 해준다.  
```
안녕하세요.  
반갑습니다.
``` 
안녕하세요.  
반갑습니다.



2. \<br> 로도 바꿀 수 있다.  
```
안녕하세요<br>반갑습니다.
```
안녕하세요<br>반갑습니다.


# 문단 나누기  
한줄의 공백을 두어 작성하면 된다. (총 두 줄 띄우는 셈)  
```
안녕하세요.

반갑습니다.
```
안녕하세요.

반갑습니다.


# 중첩된 구조  
아래와 같이 ```중첩된 구조```를 만드려면 두번째 줄을 <b><u>스페이스바 2번</b></u> 눌러 띄우준 후 작성한다. 세번 중첩된 줄을 만드려면 스페이스바 4번.  
```
- hi
  - hello
    - 안녕 
```
- hi
  - hello
    - 안녕



# 마크다운 문법을 그대로 보여주고 싶을 때  
마크다운 문법 앞에 ```\```를 붙여준다.  
```
\<u>안녕\</u>
```
\<u>안녕\</u>  



# Header  
글의 제목이 된다. 각 제목마다 permalink가 있는것이 특징. #~######로 제목 크기에 따라 h1 ~ h6을 나타낸다.  
```
# h1
## h2
### h3
#### h4
##### h5
###### h6
```
header는 직접 사용하면 link가 걸려서 생략  


# 텍스트  
### 강조
```
**강조된 텍스트 입니다**
```
**강조된 텍스트 입니다**

### 기울임
```
*기울여진 텍스트입니다.*
*** 3개를 쓰면 굵고 기울여진 텍스트 입니다 ***
```
*기울여진 텍스트입니다.*  
*** 굵고 기울여진 텍스트 입니다. *** <- 왜 안되지...  


# 취소선
```
~~최소된 텍스트입니다.~~~
```
~~최소된 텍스트입니다.~~~

# 밑줄
```
<u>밑줄 있는 텍스트입니다</u>
```
<u>밑줄 있는 텍스트입니다</u>  


# 글씨 색
```
<span style="color:yellow">노란 글씨입니다. </span>  
```
<span style="color:yellow">노란 글씨입니다.</span>  
이거 지금 막힌듯 ... ㅠㅠ  


# 코드 블록
이런게 `인라인 코드` 입니다.  

**코드블록**  
\``` 3개 연속으로 쓰기  
```
#include <iostream>
using namespace std;

int main()
{
  cout << "Hello World !" << endl; // 안녕! 
}
```

# 링크
###### 링크만 있는 inline 링크  
<링크 주소>  
```
<http://www.google.com>
```
<http://www.google.com>


#### 설명이 있는 링크 
```
[구글 홈페이지](http://www.google.com)  
```
[구글 홈페이지](http://www.google.com)  

#### <동일 파일 내에서의 문단(헤더) 이동 링크>
[설명어](문단의 주소)

1. 헤더 <u>제목 문자열</u>을 복사하고 `(문단의 주소)`에 복사한다.
2.  특수문자를 제거한다.
3. 공백을 `-`로 변경한다.
4. 대문자는 소문자로 변경한다.
    ex) "#Markdown! 장점" > "markdown-장점"
    ```[마크다운 문법을 그대로 보여주고 싶을때](#마크다운-문법을-그대로-보여주고-싶을-때)```
    [마크다운 문법을 그대로 보여주고 싶을때](#마크다운-문법을-그대로-보여주고-싶을-때)
  
  ~~이건 공부좀 더 해봐야 할듯~~


# 그림링크 삽입
![image](이미지 주소)  
로컬 파일 경로도 가능하다.  
  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6b02ffcd-ed95-4e48-86d6-556c07f2ee93/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220309%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220309T082950Z&X-Amz-Expires=86400&X-Amz-Signature=974b0e9b333e9f5dc200ae2b57fb7826d70fe5c4b9a188a4ac2c9295a23dcc0c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

~~원본에서 링크를 복사해야하는듯~~


# 인용문
`>`로 표현할 수 있다. `>>`두개 쓰면 중첩된 인용문. 중첩시킬땐 앞에 스페이스바 2번!
```
> 이건 인용문 이에요.
  >>이건 인용문 속 인용문이에요
```
> 이건 인용문 이에요.
  >>이건 인용문 속 인용문이에요


# 리스트

**unordered list**  
```
-순서가  
  * 없는  
    + 목록
  * 순서가
- 없어용
```
- 순서가
  * 없는  
    + 목록
  * 순서가
- 없어용

**ordered list**  
```
1. 순서가  
2. 있는
  1. 목록
    - 하나
    - 둘
  2. 목록
    - 하나
    - 둘
 3. 목록 
 ```

 
1. 순서가
2. 있는  
   1. 목록
      - 하나
      - 둘
   2. 목록
      - 하나
      - 둘
3. 목록   

~~이것도 조금 헷갈린다 ㅠㅠ~~  
  
**check list**  
```
[] 체크 안됨  
[x] 체크 됨
```
- [ ] 체크 안됨
- [X] 체크 됨



# 구분선
`***`와`---`로 나타낼 수 있다.  
```
***
---
```
***
---


# 테이블
`|`와 `-`(3개 이상)의 조합으로 테이블을 만들 수 있다.  
~~이건 사용하게 되면 찾아보기~~


# 토글 리스트 (접기/펼치기)
```
<details>
<summary>여기를 눌러주세요</summary>
<div markdown="1">
숨겨진 내용
<div>
</details>
```


<details>
<summary>여기를 눌러주세요</summary>
<div markdown="1">       

숨겨진 내용

</div>
</details>

# 버튼
링크 부분을 그냥 `#`으로 두면 페이지 맨위로 이동  
```
<a href="#" class="btn--success">Success Button</a>
```
<a href="#" class="btn--success">Success Button</a>
```
[Default Button](#){: .btn .btn--primary }
```
[Default Button](#){: .btn .btn--primary }
