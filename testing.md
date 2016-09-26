#testing
브라우저 기반의 javascript는 UI와 밀접한 연관을 갖고 있기 때문에 테스팅에 어려움이 있다.<br>
브라우저 밴더사마다 각기 다른 랜더링 엔진을 이용하기 때문에 cross browsing 이슈가 발생한다.<br><br>

자바스크립트 테스팅을 수행하기 위해서는 무엇보다도 UI와 비즈니스 로직을 분리하는게 필요하다.

***

##### Test framework
test method의 경우 testing framework를 이용하는게 일반적이며, 보통 [Jasmine](http://jasmine.github.io/), [Mocha](http://mochajs.org/), [QUnit](https://qunitjs.com/) 등의 테스트 프레임워크가 있다.<br>
이 프로젝트에서는 가장 많이 쓰이는 Jasmine을 이용할 예정이다.<br><br>

![jasmine](https://cdn.tutsplus.com/net/uploads/legacy/1026_jasmine/jasmine_logo.png)<br>
Jasmine은 BDD(Behavior Driven Development) 스타일을 이용하며 많은 검증 함수를 제공해 줍니다.<br><br>

##### Test Runner
javacript test code를 수행하기 위해서는 별도의 페이지를 만든 후, 필요한 파일들을 페이지에 로드해야 하는 작업이 필요하다.<br>
이런 반복적이고 불필요한 작업을 줄여주는게 test runner의 역할이다.
* 테스트용 html을 자동으로 생성하여 별도의 로컬 서버에서 실행
* 여러가지의 브라우저 프로세서를 띄워 테스트용 html 조작
* 리포팅 결과 표시

<br>
이 프로젝트에서는 test runner로 [Karma](https://karma-runner.github.io/0.12/index.html)를 사용할 예정이다.