### MariaDb Backup: mysqldump
1. Command Prompt
2. cd C:\Program Files\MariaDB 10.4\bin\
3. mysqldump --routines -u계정명 -p비밀번호 --all-databases > D:\20200115.sql  
**`백업형식 : myslqdump -u계정명 -p비밀번호 백업대상데이터베이스명 > 저장할파일명`**  
**# Stored Procedure 포함: --routines**
4. Restore: mysql -u계정명 -p비밀번호 < D:\20200115.sql  
**`복구형식 : mysql -u계정명 -p비밀번호 복구할테이터베이스명 < 저장한파일명`**
***
### 백업 자동화
1. bat파일 작성
~~~
@echo off

set HOUR=%time:~0,2%
set MINUTE=%time:~3,2%
set SECOND=%time:~6,2%

echo Running dump...
"C:\Program Files\MariaDB 10.4\bin\"mysqldump --routines -u계정명 -p비밀번호 --all-databases --result-file="D:\%DATE% %HOUR%시 %MINUTE%분 %SECOND%초.sql"
echo Done!
~~~
2. bat파일을 특정 디렉토리에 저장
3. 작업 스케줄러에 작업 등록
   1. 기본 작업 만들기
   2. 이름 및 설명 작성
   3. 작업 주기: 매일
   4. 시작 시간
   5. 프로그램 시작: bat파일 선택
***
### 참조
* <https://writingdeveloper.tistory.com/287>