## Header
* '#'의 갯수에 따라 h1, h2, h3
* 현재 중간 목차는 '#'이 두 개인 h2
***
## 목차
* 순서가 있는 경우: 숫자 다음에 '.'을 찍으면 됨
1. 첫 번째
3. 두 번째: 번호를 3이라고 적어도 표시될 때는 2라고 나옴
3. 세 번째: 스페이스를 두 개 이상 놓고 번호를 적으면 화면에는 로마 숫자 소문자로 표시됨
* 순서가 없는 경우: Asterisk, 두칸 띄고 Asterisk, 네칸 띄고 Asterisk
  * 이렇게
    * 이렇게
***
## 인용
* '>', '>>', '>  *'
> 인용하면
>> 이렇게
>> * 인용 안에 목차를 넣을 수 있음
***
## 수평선
* 내용의 구분이 필요한 경우 사용: *** or --- or ___
* 문단을 구분할 경우 문단과 문단 사이에 한 줄을 비우면 됨
* 개행은 각 문장의 끝에 두 개의 스페이스를 넣고 엔터하면 됨
* 이렇게  
저렇게
***
## 강조, 링크
* '*'을 강조할 내용 앞뒤에 두면 기울여 쓰기: *기울여쓰기*
* '**'을 강조할 내용 앞뒤에 두면 굵게 쓰기: **굵게쓰기**
* [화면표시내용] (링크주소 "마우스오버시 표시내용")  
[MariaDB 설치](https://github.com/Heeyoung-Ahn/Excel-VBA-MariaDB/wiki/%EC%9C%88%EB%8F%84%EC%9A%B010%EC%97%90-MariaDB-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0 "Windows10에 MariaDB 설치하는 방법")
* <링크주소>  
<https://github.com/Heeyoung-Ahn/Excel-VBA-MariaDB/wiki/%EC%9C%88%EB%8F%84%EC%9A%B010%EC%97%90-MariaDB-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0>
***
## 코드
* 인라인 코드 블럭: 'back quote'로 감싸진 텍스트 `test`
* 코드 첫 줄과 마지막 줄에 'back quote' 3개 입력, 첫 줄의 back quote 옆에 코드 타입을 입력 할수 있음  
예) c, vba, sql
~~~vba
Sub test()
  Msgbox "Hello", vbinformation
End Sub
~~~
* 순서 없는 목차와 함께 사용하려면 아래처럼
  <pre>Sub test()
    Msgbox "Hello", vbinformation
  End Sub</pre>
* 코드를 숨겨뒀다가 자세히 보기 하면 나오게 `<details><summary>화면표시내용</summary>숨겨질내용</details>`
  <details><summary>자세히 보기</summary>
  <pre>Sub test()
    Msgbox "Hello", vbinformation
  End Sub</pre>
  </details>
***
## 이미지 삽입1
> 참조: <https://worthpreading.tistory.com/83>
* Issues 탭에서 New issue 만들고
* 페이지에 업로드할 사진을 drag & drop
* 링크가 생성되면 복사해서 원하는 페이지에 붙여넣기
* Issue는 저장하지 않고 닫으면 됨
***
## 이미지 삽입2
> 참조: <https://steemit.com/kr/@mishana/markdown>
* 윈도우 깃 폴더에 'image' 폴더 생성
* 깃에서 사용할 그림 파일 넣기
* commit to master
* 문법: `![Alt text](/path/to/img.jpg "Optional title")`  
![ADO Object Model](https://github.com/Heeyoung-Ahn/Excel_VBA-MariaDB/blob/master/image/ado_object_model.png)
* 이미지에 링크할 경우: `[![Alt text](/path/to/img.jpg)](링크주소)`
***
## 표작성
> 참조: <https://steemit.com/kr/@antares007/-201787t14245290z>
* 문단구분 후 작성: 위 문단 다음에 한줄 비우고 표 작성
* 헤더행(첫번째 행) 구분: 3개 이상의 `-`(hyphen/dash) 사용
* 컬럼 구분: `|` 사용 예) `|---|---|---|`
* 정렬 예) `|:--------|:--------:|--------:|`
* 표 작성 예

|Header1  |Header2   |Header3  |
|:--------|:--------:|--------:|
|row1     |data1     |data2    |
***
## 전체참조
* <https://github.com/fletcher/MultiMarkdown/blob/master/Documentation/MultiMarkdown%20User%27s%20Guide.md>
* <https://gist.github.com/ihoneymon/652be052a0727ad59601#this-is-a-h2>
* <https://blog.kalkin7.com/2014/02/05/wordpress-markdown-quick-reference-for-koreans/>
* <https://heropy.blog/2017/09/30/markdown/>  

