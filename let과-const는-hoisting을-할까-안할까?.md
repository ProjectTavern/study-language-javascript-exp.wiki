[MEDIUM](https://medium.com/korbit-engineering/let%EA%B3%BC-const%EB%8A%94-%ED%98%B8%EC%9D%B4%EC%8A%A4%ED%8C%85-%EB%90%A0%EA%B9%8C-72fcf2fac365)<br>
[Temporal Dead Zone](http://jsrocks.org/2015/01/temporal-dead-zone-tdz-demystified)

이해에 필요한 용어: var, let, const, hoisting, TDZ

이 글을 보기 전에 우선하여 var, let, const에 대한 개념적인 이해와 차이점을 알 필요가 있다.

우선 이해를 하고 있다는 전제하에 이야기를 시작해본다.

let과 const는 레퍼런스 오류를 발생시키므로 얼핏보기에는 호이스팅을 하지 않는다는 착각을 불러일으킬 수 있다.

실제로는 let과 const는 var와 마찬가지로 호이스팅을 한다. 

호이스팅이 진행되는 과정은 var와 동일하다.

하지만 작성자가 let과 const로 선언한 구절까지 도달하기 전에는 var와 다르게 구분되어져 있으며, 그 구절까지 도달하기 전에 할당이 존재하게 되면 레퍼런스 오류를 일으킨다.

이렇게 최초 호이스팅이 되었지만 실제 작성된 선언문까지 도달하기까지의 구간에서는 Temporal Dead Zone(TDZ)이 관리를 하게 된다.

그리고 실제로 선언이 일어나고, const의 경우에는 할당까지 동시에 일어나게 되면 TDZ를 떠나게 되면서 정상적으로 동작한다.