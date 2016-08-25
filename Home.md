
# My Short Summary
1. 클래스에서 `public` -> `private` 순으로 정의한다.
1. 하나의 인자를 가지는 생성자의 경우: 
 * `explicit`사용 권장
 * 다만 이경우 default ctor도 같이 정의해줘야하나?
1. ctor 난 assignment operator의 경우는 다른 객체로부터 자기자신을 생성하는 것이므로 반드시 `return *this;` 부분이 들어가는 것이며, 리턴값은 `vector& operator=(...)` 또는 `const vector& operator=(...)` 가 된다. 
1. 이에 반해 `vector operator+(const vector& that) const {...}`에서 알수 있듯이, (본인 객체 + 다른 객체)의 경우 이미 본인 객체가 생성된 상태이므로, `return *this;` 와 같은 코드가 나올일이 없으며..실제로는 결과 값을 담을 새로운 객체를 하나 생성해서 해당 값을 리턴한다 (copy 발생).

1. c4996 에러를 제거하기 위해서는 `-D_SLC_SECURE_NO_WARNINGS` 가 필요하다. 