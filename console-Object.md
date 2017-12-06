참고: [데드파이어: 자바스크립트 console 객체](http://www.deadfire.net/jscript/projscript003.html)

<hr>

* console 객체는 현재 ECMAScript 표준에 속한 부분은 아니지만, 사실상 표준으로서 모든 브라우저들이 이를 구현하고 있음

1. console.log()
    - 일반적인 객체의 toString()을 호출하여 문자열 합치기로 표현
    - format 문자열로 표현

2. console.info()

3. console.warn()

4. console.error()

5. console.dir()
    - 객체 정보를 트리형태로 출력

6. console.assert()
    - 인자값이 false인 경우에만 출력
    - exception을 발생시킴
    - true인 경우에는 아무것도 발생시키지 않음
    - 로그 발생시 두번째 인자 이상 제공되는 값을 추가로 출력: 문자열인 경우 해당 문자열을 출력, 객체의 경우 객체 정보가 출력

7. console.group() / console.groupEnd()
    - 로그 간의 그룹을 묶을 수 있는 기능

8. console.time() / console.timeEnd()
    - time('id')로 시작되며 timeEnd('id')로 끝난 시간의 기록을 측정하여 로그로 출력
    - 페이지 당 1만개까지 키 값을 부여할 수 있음

9. console.trace()
    - 스택의 함수 호출정보를 출력해주는 기능