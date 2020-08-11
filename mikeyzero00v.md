### 문제 1) 다음 실행 결과로 알맞은 것은?<br>
![](https://imgur.com/a/b5CwiDj#aSwc0DC)

### 문제 2) 다음 코드의 출력 결과로 알맞은 것은?<br>
var say = 'Hello';<br>
<br>
function print() {<br>
  console.log(say);<br>
  var say = ' World';<br>
  console.log(say);<br>
<br>
  function inner_print() {<br>
    console.log(say);<br>
    var say = 'Good';<br>
    console.log(say);<br>
    say = ' Bye';<br>
    console.log(say);<br>
  }<br>
<br>
  inner_print();<br>
}<br>

print();<br>
