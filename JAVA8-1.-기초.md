

## Part1 기초

#### <h3>1장 자바8을 눈여겨봐야 하는 이유</h3> <br />

Stream procsseing : stream이란 한번에 한개씩 만들어지는 연속적인 데이터 항목들의 모임을 말한다.<br />
동작 파마미터화 : 메서드를 다른 메서드의 인수로 넘겨주는 기능을 제공한다.<br />
병렬성과 공유 기반 데이터 : 다른 코드와 동시에 실행하더라도 안전하게 실행할 수 있는 코드를 만드려면 공유된 가변 데이터에 접근하지 말아야 한다. 이런 함수를 pure함수,stateless함수라 한다.

 ##### 자바함수 <br />
프로그래밍 언어에서 함수라는 용어는 메서드 특히 정책 메서드와 같은 의미로 사용된다. 자바의 함수는 이에 더해 수학적인 함수처럼 사용되며 부작용을 일으키지 않는 함수를 의미한다. 자바8에서는 함수를 새로운 값의 형식으로 추가했다. <br />

메서드 레퍼런스 <br />
ex)디렉토리에서 모든 숨겨진 파일을 필터링하는 문제에서 우선 주어진 파일이 숨겨져 있는지 체크하는 기능

```java
File[] hiddenFiles = new File(“.”).listFiles(new FileFilter(){
    public boolean accept(File file){
        return file.isHidden(); //숨겨진 파일 필터링. 
    }
}
```
위의 코드를 보면 자바8전까지는 File 클래스에 이미 isHidden이라는 메서드가 있는데 FileFilter로 감싼 다음에 FileFilter를 인스턴스화해야 한다.
```java
File[] hiddenFiles = new File(“.”).listFiles(File::isHidden);
```
자바8의 메서드 레퍼런스 :: ( 이 메서드를 값으로 사용하라는 의미)를 이용해서 isFiles에 직접 전달할 수 있다.



