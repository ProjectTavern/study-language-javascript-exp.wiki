[Idiomatic.js](https://github.com/rwaldron/idiomatic.js/) : 일관되고 자연스러운 코드를 작성하는 원칙

[구글 자바스크립트 스타일 가이드](https://google.github.io/styleguide/jsguide.html)

[jQuery 자바스크립트 스타일 가이드](http://contribute.jquery.org/style-guide/js/)

[Airbnb 자바스크립트 스타일 가이드](https://github.com/airbnb/javascript)

[GitHub의 인기 표기법](http://sideeffect.kr/popularconvention/)

[자바스크립트, 이기는 스타일](http://seravo.fi/2013/javascript-the-winning-style)

[자바스크립트의 작동원리](https://joshua1988.github.io/web-development/translation/javascript/how-js-works-inside-engine/)

* 엄격한 모드를 쓰십시오. 엄격한 모드는 자바스크립트를 더욱 명확하게 해줍니다.
* 항상 세미콜론을 써서 자동 세미콜론 삽입의 함정을 피해야합니다.
* 항상 일치(===) 불일치(!==) 연산자를 쓰십시오. 이 규칙을 정확히 지키기를 권합니다.
* 다음 두 조건은 동등하지만 전자를 권합니다.
~~~javascript
if(x !== undefined && x !== null)
if(x !=null)
~~~
* 들여쓰기는 공백이나 탭 중 하나만 쓰십시오.
* 자바스크립트에서는 문자열 리터럴에 작은 따옴표나 큰 따옴표를 모두 쓸 수 있지만, 작은 따옴표가 더 많이 쓰입니다.
* 전역 변수를 피해야 합니다.

<h1>Allman Style</h1>

~~~javascript
function foo(a, b)
{
    if (a)
    {
        somefunc();
    }
    else
    {
        nofunc();
    }
}
~~~
<h1>One True Brace Style : 1TBS</h1>

~~~javascript
function foo(a, b, c) {
    if (a) {
        somefunc();
    } else {
        nofunc();
    }
}
~~~

{} == Object.prototype
<br>
[] == Array.prototype

ECMAScript5: 마지막 쉼표
ECMAScript5: 예약어