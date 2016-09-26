### 목적

읽기 쉽고 관리하기 쉬운 코드를 목표로 한다.

유연함이 장점인 자바스크립트이기 때문에 오히려 명확하고 엄격한 규칙이 요구가 됩니다.<br>
프로그램의 성능이 떨어지지 않으면서 가독성이 좋은 코드 작성을 목표로 합니다.

***
<br>
### 명명규칙
* 상수는 대문자와 '_'를 사용한다.
* 함수, 변수는 소문자 카멜표기법을 사용한다.
    * 배열은 복수형 이름을 사용
    * 정규표현식은 'r'로 시작
    * 이벤트 핸들러는 'on'으로 시작
    * 반환 값이 불린인 함수는 'is'로 시작 
    * private은 '_'로 시작
    * 커스텀 객체의 프로퍼티 이름에도 동일
* jquery 객체인 변수는 $로 시작한다.

[상수]
```javascript
ADDRESS_NUMBER;
```
[변수]
```javascript
// 숫자, 문자, 불린
number;
variableName;

// 배열
numbers;

// 정규표현식
rExpr;
```
[함수]
```javascript
// 함수
functionName; 

// 이벤트 핸들러
onClickEventHandler;

// 불린 반환 함수
isChekcable;
```
[private]
```javascript
_privateVariableName;
_privateFunctionName;
```
[커스텀 객체와 프로퍼티]
```javascript
customObjectName;
customObjectName.propertyName;
customObjectName._privatePropertyName;
_privateCustomObjectName;
_privateCustomObjectName._privatePropertyName;
```
[jquery 변수]
````javascript
$selectedcheckBox;
```

***