### 문제 1. 다음 코드의 실행 결과로 알맞은 것은?<br>
-> 단, split 함수는 () 안 인자값을 바탕으로 문자열을 나누는 역할을 수행함

<pre>var ch = "자바스크립트 다 까먹었다 망했네...";
var arr = ch.split(" "); 

for(let i = 0; i < arr.length; i+=2)
{
    console.log(i + " : " + arr[i]);
}</pre>
<br><br><br>
### 문제 2. 다음 코드의 실행 결과로 알맞은 것은?<br>
<pre>var say = 'Hello';

function print() 
{
  console.log(say);

  var say = ' World';
  console.log(say);

  function inner_print() 
  {
    console.log(say);
    var say = 'Good';

    console.log(say);
    say = ' Bye';

    console.log(say);
  }

  inner_print();
}

print();</pre>
