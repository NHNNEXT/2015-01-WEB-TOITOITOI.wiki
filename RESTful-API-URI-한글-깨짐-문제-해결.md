#### URI path에 한글변수가 있는 경우 한글깨짐 문제

* 문제 발생
만들려는 controller의 URI는 아래 모습이었다. 
````
/api/place/{placeId}/dear/{dear}/post?page={page}
````
````
@PathVariable("dearName")String dear
````

Springd의 @PathVariable어노테이션을 사용하고 있었는데 {dear}의 값이 한글로 controller에 넘어오지 못하고 URI요청에서 디코딩 되어 이상한 값으로 서버에 넘어왔다. 그래서 서버는 이상한 uri로 들어온 요청이라서 mapping되는 컨트롤러가 없다는 에러를 알려주었다.

URI에 있는 값도 utf8로 인코딩해서 받으려면 아래와 같이 하면된다. 
  - tomcat이 설치된 directory를 찾음.(finder사용하면 편리) 
  - tomcat/conf/server.xml 열고 URIEndocing="UTF-8"추가하기.
  - [URIEncoding="UTF-8"추가 자세히 보기](http://egloos.zum.com/springmvc/v/513986)

p.s: 처음에는 내 웹서버 프로젝트 아래에있는 server.xml을 다 고쳤으나 소용이 없었다.(삽질)