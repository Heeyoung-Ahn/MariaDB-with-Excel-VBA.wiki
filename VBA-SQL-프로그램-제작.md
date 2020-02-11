### 데이터베이스 작업
* **테이블 설계**
* **이터베이스 만들기**
* **사용자 추가 및 권한 설정**
  * 비밀번호는 나중에 까먹지 않게 개발 노트에 따로 기록
  * 부여할 권한: execute, select, show view, delete, insert, update, lock tables
* **테이블 만들기**
  * 테이블 설계도 스케치
  * 테이블 설계도에 맞게 테이블 제작
  * 기본키 설정 및 Default값에 Auto_Increment 설정
* **뷰 만들기**
  * 역정규화 뷰 만들기 - VBA List 조회용
* **ERD 작성**: DBeaver 프로그램 활용
  * [DBeaver 프로그램 다운로드](https://dbeaver.io/download/)
  * [MariaDB Connector/J 다운로드](https://mariadb.com/kb/en/about-mariadb-connector-j/)
  * DBeaver 프로그램 설치
  * MariaDB connector 설정
***
### 추가기능 만들기
* **리본메뉴 편집 프로그램 설치**
  * [OfficeRibbonEditor442 다운로드](https://github.com/Heeyoung-Ahn/Excel_VBA/raw/master/files/OfficeRibbonEditor442.exe)
  * OfficeRibbonEditor442 설치
* **리본메뉴 UI 작성**
  * Office Ribbon Editor 열기
  * xlam(엑셀 추가기능 파일) drag & drop
  * CustonUI Parts 하위의 RibbonX14 더블클릭하여 열기
  * 편집
    * Notepad++에서 XML로 언어 설정하여 편집
    * imageMso는 MSO_image_Browser(2013).xlsm 파일에서 참조
      * [MSO_image_Browser(2013).xlsm 파일 다운로드](https://github.com/Heeyoung-Ahn/Excel_VBA/raw/master/files/MSO_Image_Browser(2013).xlsm)
* **추가 기능에 있는 시트 보는 방법**
  * VBA편집기에서 현재통합문서 IsAddin = False로 설정
  * 시트 편집 완료 후에는 다시 True로 변경
  * [추가기능관리 매뉴얼](https://github.com/Heeyoung-Ahn/Excel_VBA/wiki/%EC%B6%94%EA%B0%80%EA%B8%B0%EB%8A%A5-%EA%B4%80%EB%A6%AC-%EB%A7%A4%EB%89%B4%EC%96%BC)
***
### VBA Common Module coding
* **Project 수준의 변수 및 상수 설정**
  * Sample
~~~vba
Option Explicit

Public Const Banner As String = "교회회계 시범운영 프로그램"
Public Const ODBCDriver As String = "MariaDB ODBC 3.1 Driver"
Public Const programv As String = "v20200205"
Public conn As ADODB.Connection
Public rs As New ADODB.Recordset
Public connIP As String, connDB As String, connUN As String, connPW As String '//Task DB 연결 정보
Public user_id As Integer '사용자코드
Public user_gb As String '사용자구분(SA, AM, MG, WP)
Public user_nm As String '사용자이름
Public checkLogin As Integer '로그인 여부 0: 로그인 안함, 1 = 로그인
Public Const commonPW As String = "비밀번호" 'common DB 접속에 필요한 비밀번호
Public cuCode As Integer, pjCode As Integer 'Project에서 공통으로 사용할 변수 설정
~~~
* **DB 관련 코드**
  * Sample
~~~vba
'-----------------------
'  Common DB연결
'-----------------------
Sub connectCommonDB()
    connectDB "IP Address", "common", "common", commonPW
End Sub

'-------------------
'  Task DB연결
'-------------------
Sub connectTaskDB()
    connectDB connIP, connDB, connUN, connPW
End Sub

'-----------------------------------------------
'  DB연결 프로시저
'    - connectDB(서버 IP, 스키마, ID, PW)
'-----------------------------------------------
Sub connectDB(argIP As String, argDB As String, argID As String, argPW As String)
    Set conn = New ADODB.Connection
    conn.ConnectionString = "Driver={" & ODBCDriver & "};Server=" & argIP & ";Port=3306;Database=" & argDB & ";User=" & argID & ";Password=" & argPW & ";Option=2;"
    conn.Open
End Sub

'---------------------------------------------------------------------
'  레코드셋 설정 및 데이터 반환
'    - calDBtoRS(프로시저명, 테이블명, SQL문, 폼이름, 잡이름)
'    - 오류발생 시 에러 핸들링 및 로그 기록
'    - 오류발생 안하면 잡 수행 프로시저에서 로그 기록(필요 시)
'---------------------------------------------------------------------
Sub callDBtoRS(ProcedureNM As String, tableNM As String, SQLScript As String, Optional formNM As String = "NULL", Optional JobNM As String = "데이터 조회")
On Error GoTo ErrHandler

    Set rs = New ADODB.Recordset
    rs.CursorLocation = adUseClient
    rs.Open Source:=SQLScript, ActiveConnection:=conn, CursorType:=adOpenForwardOnly, LockType:=adLockReadOnly, Options:=adCmdText
    Exit Sub
    
ErrHandler:
    ErrHandle ProcedureNM, tableNM, SQLScript, formNM, JobNM
    writeLog ProcedureNM, tableNM, SQLScript, 1, formNM, JobNM '//오류코드 1
End Sub

'-------------------------------------------------------------------------------------
'  SQL문을 실행하고 실행결과 영향을 받은 레코드 수를 반환
'    - executeSQL(프로시져명, 테이블명, SQL문, 폼이름(옵션), 잡이름(옵션))
'    - SQL문 실행 결과 성공 여부를 알기 위해 영향 받은 레코드 수 검토
'    - 오류발생 시 에러 핸들링 및 로그 기록
'-------------------------------------------------------------------------------------
Public Function executeSQL(ProcedureNM As String, tableNM As String, SQLScript As String, Optional formNM As String = "NULL", Optional JobNM As String = "기타") As Long
On Error GoTo ErrHandler

    Dim affectedCount As Long
    
    conn.Execute CommandText:=SQLScript, recordsaffected:=affectedCount
    executeSQL = affectedCount
    Exit Function
    
ErrHandler:
    ErrHandle ProcedureNM, tableNM, SQLScript, formNM, JobNM
    writeLog ProcedureNM, tableNM, SQLScript, 1, formNM, JobNM '//오류코드 1
End Function

'--------------------------
'  DB 및 RS 연결 해제
'--------------------------
Sub disconnectRS()
    On Error Resume Next
        rs.Close
        Set rs = Nothing
    On Error GoTo 0
End Sub
Sub disconnectDB()
    On Error Resume Next
        conn.Close
        Set conn = Nothing
    On Error GoTo 0
End Sub
Sub disconnectALL()
    On Error Resume Next
        rs.Close
        Set rs = Nothing
        conn.Close
        Set conn = Nothing
    On Error GoTo 0
End Sub

'------------------------------------------------
'  SQL 패턴매칭 검색어 처리('%검색어%')
'------------------------------------------------
Public Function PText(argString As Variant) As String
    If argString = "" Or Len(argString) = 0 Then
        PText = "'%%'"
    Else
        PText = "'%" & Trim(Replace(Replace(argString, "%", "\%"), "'", "''")) & "%'"
    End If
End Function

'------------------------------------------------
'  SQL 스칼라매칭 검색어 처리('검색어')
'------------------------------------------------
Public Function SText(argString As Variant) As String
    If argString = "" Or Len(argString) = 0 Then
        SText = "''"
    Else
        SText = "'" & Trim(Replace(Replace(argString, "%", "\%"), "'", "''")) & "'"
    End If
End Function