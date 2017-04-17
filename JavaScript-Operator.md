연산자(Operators)는 하나 혹은 그 이상의 값을 하나의 값으로 만들 때 사용한다.

== 1. 산술 연산자(Arithmetic Operators) 

 + , - ,* , / , % , ++ , --

== 2. 대입 연산자(Assignment Operators)
 = , += , -= , *= , /= , %=

== 3. 비교 연산자(Comparison Operators)

 == , === , != , !== , > , < , >= , <= , ?

== 4. 논리 연산자(Logical Operators)
 
 && , || , !

== 5. 타입 연산자(Type Operators)

   typeof : 변수의 자료형을 문자열로 반환한다. null과 배열의 경우 object, 함수의 경우 function를 반환하는 것에 유의하여야 한다.
   instanceof : 객체가 동일 객체형의 인스턴스이면 true를 반환한다.

== 6. !!
!!의 역할은 피연산자를 불린값으로 변환하는 것이다.

console.log(!!1);  //true
console.log(!!0);  //false
console.log(!!'string'); //true
console.log(!!'')  //false
console.log(!!null) //false
console.log(!!undefined)  //false
console.log(!!{})  //true
console.log(!![])  //true

객체(배열포함)의 경우 빈 갹체라도 존재하기만하면 true로 변환된다.
객체의 존재 확인 후 그 결과를 반환해야 하는 경우, !!를 사용하면 간제로 피연산자를 boolean으로 형 변환 할 수 있다.

== 7.단축 평가(Short-Circuit Evaluation)
논리 연산자가 왼쪽에서 오른쪽으로 평가될때, 논리연산자는 다음의 규칙을 따라서 "단축 평가"로 검사된다.

true || anything    true
false||anything     anything
true&&anything      anything
false&&anything     false

Boolean값으로 평가하기 위해 참조하여야 할 곳까지 진행하여 평가가 중지하게된 계기가 된 값을 리턴한다.

var foo = "Cat" && "Dog" // t && t returns "Dog"

이 경우, "Cat"은 true로 평가되므로 "Dog"까지 평가해 보아야 한다. 평가가 중지하게된 계기가 된 값("Dog")을 리턴한다.

var foo = false && "Cat"  // f && t returns false

이경우,false가 처음 등장했으므로 평가는 중지되고 false가 리턴된다

var foo = "Cat" || "Dog"  //t || t returns "Cat"

이 경우, "Cat"은 true로 평가 되므로 평가는 중지되고 Cat이 리턴된다.