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




