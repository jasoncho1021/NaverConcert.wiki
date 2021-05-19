## 객체리터럴
```javascript
var healthObj = {
  name : "달리기",
  lastTime : "PM10:12",
  showHealth : function() {
    console.log(this.name + "님, 오늘은 " + this.lastTime + "에 운동을 하셨네요");
  }
}
healthObj.showHealth();
```
그런데 healthObj의 형태를 가진 여러개의 객체가 필요하다면 어떻게 할까?  
healthObj2, healthObj3...  
그렇게 구현해도 되지만, 비슷한 객체를 계속 중복 생성하게 된다.  
더군다나 각 객체마다 showHealth라는 메서드는 중복으로 들어가 있을 것이다.  

## 동적으로 객체생성
```javascript
function Health(name, lastTime) {
  this.name = name;
  this.lastTime = lastTime;
    this.showHealth = function(){...}
}
const h = new Health("달리기", "10:12");
```
Health함수는 new키워드로 불리면서, 객체를 생성하는 함수 역할을 한다.  
그래서 Health를 생성자(constructor)라고 한다.  
하지만 아직 문제가 하나 존재한다.  
아직 h와 h2를 열어보면 showHealth메서드가 여전히 중복해서 존재한다.  
이처럼 동일한 메서드가 여기저기 메모리 공간을 차지하는 것은 분명 자원 낭비다.  


## static 변수 같은 prototype
자바스크립트는 prototype이라는 공간을 통해서 객체간의 재사용 되는 것을 바라보게 할 수 있다.  
![image](https://user-images.githubusercontent.com/12610035/63410582-9b9fed80-c42e-11e9-975a-40d9faaa3992.png)

함수를 정의하면 함수만 생성되는 것이 아니라 Prototype Object도 같이 생성된다.  
그리고 생성된 함수는 prototype이라는 속성을 통해 Prototype Object에 접근할 수 있다.  
Prototype Object는 일반적인 객체와 같으며 기본적인 속성으로 constructor와 __proto__를 가지고 있다.  
constructor는 Prototype Object와 같이 생성되었던 함수를 가리키고 있다.  
__proto__는 Prototype Link로써 부모 Prototype Object를 순회하여 사용하고자 하는 변수와 함수를 찾을 수 있다.    
![image](https://user-images.githubusercontent.com/12610035/63420139-0d813280-c441-11e9-80f0-577a91e882ee.png)

## javascript prototype, 생성자 패턴
```javascript
function Health(name, lastTime) {
  this.name = name;
  this.lastTime = lastTime;

}

Health.prototype.showHealth = function() {
    console.log(this.name + "," + this.lastTime);
}

const h = new Health("달리기", "10:12");
const h2 = new Health("걷기", "14:20");
console.log(h);                                
console.log(h.showHealth === h2.showHealth); //true
h.showHealth();
h2.showHealth();

Health.prototype.showHealth = function() {
    console.log("updated prototype:"+ this.name + "," + this.lastTime);
}

h.showHealth();
h2.showHealth();
```
### prototype 조작 및 결과 확인
```javascript
function Person(){}

var joon = new Person();  
var jisoo = new Person();

Person.prototype.getType = function (){  
    return "인간"; 
};

console.log(joon.getType());   // 인간
console.log(jisoo.getType());  // 인간

joon.getType = function (){  
    return "사람"; 
};

console.log(joon.getType());   // 사람
console.log(jisoo.getType());  // 인간

jisoo.age = 25;

console.log(joon.age);   // undefined
console.log(jisoo.age);  // 25
```
```javascript
var Parent = function() {
    this.f = function() {
        console.log("HI");
    }
}
Parent.f = function() {
	console.log("HELLO");
}
var A = new Parent();
A.f();                    // HI
```
### prototypal한 방식의 재사용  
Object.create()를 사용하여 객체를 생성과 동시에 프로토타입객체를 지정
```javascript
var person = {  
    type : "인간",
    getType : function(){
        return this.type;
    },
    getName : function(){
        return this.name;
    }
};

var joon = Object.create(person);  
joon.name = "혁준";

console.log(joon.getType());  // 인간  
console.log(joon.getName());  // 혁준 
```  
Reference  
http://www.nextree.co.kr/p7323/  
https://medium.com/@bluesh55/javascript-prototype-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-f8e67c286b67