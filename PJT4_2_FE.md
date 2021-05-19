## Event Delegation
![image](https://user-images.githubusercontent.com/12610035/62543389-d5062400-b898-11e9-9b34-cda0f18cb066.png)

### Event Bubbling
클릭한 지점이 하위엘리먼트라고 하여도, 그것을 감싸고 있는 상위 엘리먼트까지 올라가면서 이벤트리스너가 있는지 찾는 과정으로써  
이벤트 처리 대상이 동적으로 추가되어도 상위 요소에서 이벤트를 받아 일괄적으로 처리할 수 있다.  

### Event Bubbling 값 확인 예제
![image](https://user-images.githubusercontent.com/12610035/62545311-72168c00-b89c-11e9-8698-8482c19a2a6d.png)

```html
<!-- 파란영역 클릭시
최하위 blue부터 차례로 최상위 엘리먼트까지 올라오며 이벤트 리스너를 실행시킨다.

"target blue"
"blue"
"target blue"
"yellow"
"target blue"
"red"

-->

<div class='red'>
  <div class='yellow'>
    <div class='blue'>
    </div>
  </div>
</div>

<script>
  const divs = document.querySelectorAll('div');  
  function logClassName(event) {
    console.log("target "+ event.target.classList.value);
    console.log(this.classList.value);
    // this(=event.currentTarget)             
  }
  divs.forEach(div => div.addEventListener('click', logClassName));
</script>

```
## var, let, const
변수 선언 방법과 적용 범위  
var는 function-scoped  
let, const는 block-scoped

```javascript
a = 19;
var a;

let b;
b = 11;          // 선언 이후에만 할당할 수 있음

scopeTester();
function scopeTester() {
  a = 20;
let c = 2;
  if(a>1){
    let c = 19;
    console.log(c);	
  }
var a;
console.log(c);		// { } 밖 let c = 2 출력
}
```
```javascript
a = 19;
var a;

scopeTester();
function scopeTester() {
  a = 20;
let c = 2;
  if(a>1){
    let c = 19;
    console.log(c);
	
  }
  a;		           // var 선언 안 하면 function넘어 전역변수화
  console.log(c);
}
console.log(a);            // 19
```