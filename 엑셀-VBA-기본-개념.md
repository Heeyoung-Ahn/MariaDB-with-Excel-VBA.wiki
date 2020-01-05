## 엑셀 매크로, VBA
* 엑셀 매크로: 반복되는 엑셀 작업을 기록해서 필요할 때마다 단축키 등을 통해서 해당 작업을 실행할 수 있게 도와주는 엑셀 기능
* VBA(Visual Basic for Application): 매크로의 기능을 개발할 때 사용되는 프로그래밍 언어 중 하나
* **VBA는 매크로를 만들기 위한 언어이고, 매크로는 VBA로 만들어진 엑셀 기능**
* VBA 구조: Code > Procedure > Module > Project
***
## Object(개체)
* Application, Workbook, Worksheet, Range, Cell, Chart, PivotTable
* 개체를 선택할 때는 `컬렉션("개체이름")`형식으로 표현
* 개체와 개체를 구분할 때는 '.'으로 구분
* 코드 샘플  
  `Application.Workbooks("파일이름").Worksheets("시트이름").Range("영역범위")`
## Property(속성)
* OO(개체)의 값을 XX로 하라에서 XX가 속성
* 개체의 속성값 설정: **`[개체].[속성] = [속성값]`**
* 개체의 속성값을 반환: **`[개체].[속성]`**
* 코드 샘플  
  `Worksheets("Sheet1").Range("A1").Value = "Welcome!"`  
  `Range("A1").Font.Color = Vbblue`  
  `Msgbox Worksheets.Count`
## Method(메서드)
* OO(개체)가 XX한다에서 XX가 메서드
* **`[개체].[메서드], [개체].[메서드(인수1, 인수2, ...)]`**
* 코드 샘플  
  `Cells(1,1).CurrentRegion.ClearContents`  
  `Worksheets("Sheet1").Columns(1).Find(What:="Find Text", LookAt:= xlWhole)`  
  `Application.Union(Columns(1), Columns(3)).Select`
***
## 참조
* <https://docs.microsoft.com/en-us/office/vba/api/overview/excel>
* <https://wikidocs.net/book/295>
* <http://www.excelgaard.dk/Lib/>
