## TDD란

Test-Driven 개발 방식으로 코드를 작성하기 전 테스트 설계부터 진행하는 개발 방식입니다. 테스트 작성이라 함은 선 코드 작성 후 테스트 작성 순서를 떠올리기 쉽지만 TDD는 정확히 그 반대의 순서로 진행됩니다. TDD 방법론을 주장한 켄트백은 TDD가 결정과 피드백 사이의 갭을 줄여준다고 말합니다. 여기서 결정이란 개발자가 어떠한 기능을 이런 이런 방식으로 작성해야지 결정하는 것을 의미하고 피드백은 그 코드를 작성했을 때 프로그램이 제대로 작동하는지(success) 아니면 에러를 뱉어내는지를 의미합니다.`일단 떠오르는 대로 작성하고 에러는 나중에 처리하자!` 보다 시작부터 발생할 수 있는 에러와 예외, 코드 간의 유기적 관계들을 미리 고려하면서 에러 발생율이 낮은 코드를 작성하고 디버깅 시간을 줄여 결과적으로 애자일한 개발을 가능하게 하는 것이 TDD의 목적인 것 같습니다.

## Unit test와 Integration test

테스트의 종류도 그 목적에 따라 다양합니다. 이 프로젝트에서는 Unit Test, Integration Test를 진행하였습니다.

Unit test는 각 함수들이 독립적으로 제기능을 수행하는지 확인합니다. 외부 다른 함수들과 상호작용하지 않는 상태로 테스트를 진행합니다. 따라서 들어가는 파라미터나 리턴값을 직접 지정해주어야합니다. 

## TDD 실습 - signup API 구현

### 설치 및 세팅

### Unit test 설계

### Integration test 설계

 참고 자료
 - [TypeScript Express에서 세팅하는 JEST](https://velog.io/@cloudjun/Node-TypeScript-Express%EC%97%90%EC%84%9C-%EC%84%B8%ED%8C%85%ED%95%98%EB%8A%94-JEST)
 - [Node.js - Jest 를 이용한 테스팅 (Testing using Jest)](https://lgphone.tistory.com/100)
 - [Supertest 사용법 (2) - 사용 예제](https://velog.io/@modolee/supertest-user-guide-02)