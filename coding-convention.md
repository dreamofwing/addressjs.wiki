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


<br><br>
## 선언과 할당
### 변수
변수의 선언은 호이스팅 비용과 가독성을 고려하여 분산시키지 않고, 함수 스코프의 시작 지점에서 var를 한 번만 사용하여 선언한다.<br>
변수는 var 선언과 동시에 할당(초기화)하는 것을 원칙으로 하지만, 아래와 같은 예외 상황을 허용한다.<br>
* 선언과 할당을 동시에 함으로 인해 가독성이 크게 떨어지는 경우, 선언과 할당을 나눠서 할 수 있다.<br>
이런 경우라도 선언은 반드시 스코프의 시작 지점에서 수행되어야 하며, 할당은 최대 두 번까지 사용하는 시점에 나눠 처리할 수 있다.<br>
* 할당 없이 선언만 하는 변수가 많을 경우, 한 줄로 연결해서 선언할 수 있다.<br>
* 선언만 하는 변수와 선언과 동시해 할당을 하는 변수가 섞여 있을 경우, 가독성을 생각하여 이 둘을 적절히 구분하여 선언한다.<br>
* 함수를 바로 빠져나가는 예외처리 조건문이 있을 경우, 변수의 할당은 반드시 예외처리 조건문 이후에 처리한다.
* CommonJS 방식의 모듈 선언으로 인해 외부와 내부에서 사용하는 변수를 구분해야 할 경우, var를 두 번에 나눠 사용할 수 있다.
* 콜백 등을 처리하기 위해 익명 함수를 사용할 경우, 해당 익명 함수의 스코프 안에서 변수를 선언하되 위의 룰을 그대로 적용한다.<br>
이 경우 필요에 따라서는 변수를 외부에 선언하여 클로저를 사용하는 것을 허용한다.


[변수의 선언 및 할당]
```javascript
// Good
var foo = '',
    bar = '',
    quux;
 
// Bad
var foo = '';
var bar = '';
var qux;
```
```javascript
// Good(1)
var foo, bar, quux;

// Good(2)
var foo, 
    bar, 
    quux;
 
// Bad
var foo;
var bar;
var qux;
```
```javascript
// Good
var foo, bar, quux, item,
    i = 0,
    j = 0,
    len = this._array.length,
    len2 = this._array2.length;
 
// Bad
var foo;
var bar;
var qux;
var i = 0;
var j = 0;
var len = this._array.length;
var len2 = this._array2.length;
var item;
```
[스코프내 변수 선언]
```javascript
// Good
function foo() {
    var bar = '',
        qux;
    ...
}
 
// Bad
function foo() {
    ... 
    var bar = '',
        qux;
}
```
[변수가 많아져 가독성이 떨어질 경우]
```javascript
// Good
function foo() {
    var i,
        j,
        len,
        len2,
        item;

    i = 0;
    len = this._array.length;
    for (; i < len; i++) {
        item = this._array[i];
        ...
    }
 
    // 선언은 집입부에서 하고, 할당은 사용 시점에 수행
    j = 0;
    len2 = this._array2.length;
    for (; j < len2; j++) {
        item = this._array2[j];
        ...
    }
 }
 
// Bad
function foo() {
    var i = 0;
        len = this._array.length;

    for (; i < len; i++) {
        ...
    }

    // statement 내에서의 var 사용 제한
    for (var j = 0, len2 = this._array2.length; j < len2; j++) {
        // statement 내에서의 var 사용 제한
        var item = this._array2[j];
        ...
    }
}
```
[선언 시점에 값이 할당되지 않는 변수들]
```javascript
// bad
var i = 0, length = ary.length, j, k;

// good
var i = 0,
    length = ary.length,
    j,
    k;

// good
var i = 0,
    length = ary.length,
    j, k;
```
[예외처리로 바로 빠져나가는 경우]
```javascript
// Good
function foo(isValid) {
    var i,
        len;

    // 예외처리로 바로 빠져나감
    if (!isValid) {
        return false;
    }

    // 선언은 집입부에서 하고, 할당은 사용 시점에 수행
    i = 0;
    len = this._array.length;
    for (; i < len; i++) {
    ...
}
 
// Bad
function foo() {
    // 진입부에서 변수 선언과 할당 동시 수행 제한
    var i = 0;
        len = this._array.length;

    // 예외처리로 바로 빠져나감
    if (!isValid) {
        return false;
    }

    for (; i < len; i++) {
    ...
}
```
[콜백 등 익명 함수를 사용하는 경우]
```javascript
// Good
function foo() {
    ...

    // 익명 함수의 스코프 안에서 변수 선언
    forEach(ary, function(data1, data2) {
        var resultData1 = calcData(data1),
            resultData2 = calcData(data2);
    ...
    });
}

// Allow
function foo() {
    var length = ary.length,
        i = 0,
        ...

    forEach(ary, function(data1, data2) {
        var resultData1 = calcData(data1),
            resultData2 = calcData(data2);
        ...
    
        // 필요에 따라 외부에 변수 선언 가능 (클로저 사용 허용)
        i += (length + 2);
        ...
    });
}

// Not Good
function foo() {
    var resultData1, resultData2,
    ...

    forEach(ary, function(data1, data2) {
        resultData1 = calcData(data1);
        resultData2 = calcData(data2);
        ...
    });
}
```

<br><br>
### 배열과 객체
배열과 객체는 반드시 리터럴로 선언한다.<br>
* 생성자 방식을 사용하는 것보다 가독성이 좋고 속도도 빠르다.
* 직관적이다.
* 자바스트립트 엔진이 리터럴 표기법에 더 최적화 되어있다.

[배열]
```javascript
// Good
var emptyArr = [];
var arr = [1, 2, 3, 4, 5];

// Bad
var emptyArr = new Array();
var arr = new Array(1, 2, 3, 4, 5);
```
[객체]
```javascript
// Good
var emptyObj = {};
var obj = {
    pro1: 'val1',
    pro2: 'val2'
};

// Bad
var emptyObj = new Object();
var obj = new Object();

// 추가: 객체의 프로퍼티가 1개인 경우에만 한줄 정의를 허용한다.
// Good
var obj = {foo: 'a'};

// Good
var obj = {
    foo: 'a'
}

// Bad
var obj = {foo: 'a', bar: 'b'}
```


***