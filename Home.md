# Convention

> 기본 Convention은 MS 권고규칙을 따름.

### 1. 네임스페이스, 클래스, 프로퍼티, 함수에는 파스칼(Pascal)

```
Hanbros.SmartClient.Controls
Hanbros.Samsung.SmartClient.Web
 
public class MyClass() {}
```
 
### 2. 변수, 매계변수 등에는 카멜(camel)을 사용
 
```
public class MyClass(string myName) {}
```
 
### 3. 컨트롤에는 해당 컨트롤에 접두사를 붙이는 헝가리언 표기법을 사용
 
```
string _mtName;
protected System.Web.UI.WebControls txtMyName;
```
 
### 4. 네임스페이스는 회사명.솔루션명.제품명.타입을 사용
 
```
Microsoft.Office.Excel.Web
```
 
### 5. 줄인단어는 모두 대문자를 사용
 
```
public void GetMyID() {}
```
 
### 6. 가능 불가능은 Enable을 붙여서 사용
 
```
public bool EnableWrite()
{
}
``` 

### 7. 이다, 아니다는 Is를 붙여서 사용

``` 
public bool IsExist() {}
```
 
### 8. 값을 얻는 이름은 Get, 값을 쓰는 이름은 Set
 
```
public Dtatable GetMyBoards() {}
```
 
### 9. 중간 단어에 _사용은 자제한다.
 
```
public class My_Class() {} (X)
``` 

### 10. 인터페이스에는 I를 붙인다.
 
```
IRunable
```
 
### 11. 사용자 예외처리 클래스 경우 접미사에 Exception을 붙인다.
 
```
public class MyApplicationException () : ApplicationException {}
```
