<h2> JVM 구조</h2>

- JVM의 구성을 살펴보면 크게 4가지(Class Loader, Execution Engine, Garbage Collector, Runtime Data Area)로 나뉜다. <br />
![](https://t1.daumcdn.net/cfile/tistory/9973563D5ACE031521)


1. Class Loader

자바에서 소스를 작성하면 Person.java처럼 .java파일이 생성된다.<br />
.java 소스를 자바컴파일러가 컴파일하면 Person.class파일이 생성된다.<br />

이렇게 생성된 클래스파일들을 엮어서 JVM이 운영체제로부터 할당받은 메모리영역인 Runtime Data Area로 적재하는 역할을 Class Loader가 한다.(자바 애플리케이션이 실행중일때 이런 작업이 수행된다.)

2.


