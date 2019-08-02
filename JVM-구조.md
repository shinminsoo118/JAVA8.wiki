<h2> JVM 구조</h2>

- JVM의 구성을 살펴보면 크게 4가지(Class Loader, Execution Engine, Garbage Collector, Runtime Data Area)로 나뉜다. <br />
![](https://t1.daumcdn.net/cfile/tistory/9973563D5ACE031521)


1. Class Loader

자바에서 소스를 작성하면 Person.java처럼 .java파일이 생성된다.<br />
.java 소스를 자바컴파일러가 컴파일하면 Person.class파일이 생성된다.<br />

이렇게 생성된 클래스파일들을 엮어서 JVM이 운영체제로부터 할당받은 메모리영역인 Runtime Data Area로 적재하는 역할을 Class Loader가 한다.(자바 애플리케이션이 실행중일때 이런 작업이 수행된다.)

2. Execution Engine

Class Loader에 의해 메모리에 적재된 클래스(바이트 코드)들을 기계어로 변경해 명령어 단위로 실행하는 역할을 한다.
명령어를 하나하나 실행하는 인터프리터방식이 있고 JIT컴파일러를 이용하는 방식이 있다.

3. Garbage Collector

Garbage Collector는 Heap 메모리 영역에 생성된 객체들 중에 참조되지 않는 객체들을 탐색 후 제거하는 역할을 한다.<br />
GC가 역할은 하는 시간은 정확히 언제인지를 알 수 없다. (참조가 없어지자마자 해제되는 것을 보장하지 않음)<br />
또 다른 특징은 GC가 수행되는 동안 GC를 수행하는 쓰레드가 아닌 다른 모든 쓰레드가 일시정지된다.<br />

4. Runtime Data Area

JVM의 메모리 영역에는 자바 애플리케이션을 실행할 때 사용되는 데이터들을 적재하는 영역이다.<br />
이 영역은 크게 Method Area, Heap Area, Stack Area, PC Register, Native Method Stack로 나눌 수 있다.<br />

![](https://t1.daumcdn.net/cfile/tistory/99AED1445ACE0E4B04)

1. Method area

클래스 멤버 변수의 이름, 데이터타입, 접근제어자 정보같은 필드 정보와 메소드의 이름, 리턴 타입, 파라미터, 접근제어자 정보같은 메소드 정보, Type정보(interface인지 class인지), Constant Pool, static 변수, final class 변소등이 생성되는 영역이다.

2. Heap area

new 키워드로 생성된 객체와 배열이 생성되는 영역이다.<br />
메소드 영역에 로드된 클래스만 생성이 가능하고 Garbage Collector가 참조되지 않는 메모리를 확인하고 제거하는 영역이다.<br />

3. Stack area

지역변수, 파라미터, 리턴값, 연산에 사용되는 임시 값등이 생성되는 영역이다.<br />
int a = 10; 이라는 소스를 작성했다면 정수값이 할당될 수 있는 메모리공간을 a라고 잡아두고 그 메모리 영역에 값이 10이 들어간다. 즉, 스택에 메모리에 이름이 a라고 붙여줒고 값이 10인 메모리 공간을 만든다.

클래스 Person p = new Person();이라는 소스를 작성했다면 Person p는 스택 영역에 생성되고 new 로 생성된 Person 클래스의 인스턴스는 힙 영역에 생성된다.<br />

그리고 스택영역에 생성된 p의 값으로 힙 영역의 주소값을 가지고 있다. 즉, 스택 영역에 생성된 p가 힙 영역에 생성된 객체를 가리키고 있는 것이다.<br />
메소드를 호출할때마다 개별적으로 스택이 생성된다.<br />

4. PC Register

Thread가 생성될 때마다 생성되는 영역으로 Program Counter즉, 현재 쓰레드가 실행되는 부분의 주소와 명령을 저장하고 있는 영역이다. 이것을 이용해서 쓰레드를 돌아가면서 수행할 수 있게 한다.

5. Native method stack

자바 외 언어로 작성된 네이티브 코드를 위한 메모리 영역이다.





