Exception Handling for REST with Spring 3.2

#### 일단은 RESTAPI에서 Exception은 대체 어떻게 해야하는 것인지 설명해주는 블로그 (완전 도움되었음.)
  [친절한 한글번역판](http://eurobeat.hosting.paran.com/wp/index.php/2014/03/exception-handling-for-rest-with-spring-3-2/)

  [친절한 영어원문](http://www.javacodegeeks.com/2013/02/exception-handling-for-rest-with-spring-3-2.html)

*핵심은 우리는 spring에서 최신으로 제공하는 @ControllerAdvice를 쓸것이다.

----
#### 원문 아저씨의 gitHub code를 예제로 아주 많이 참조하였다.
* 아저씨만의 Exception class이니 나는 내꺼 만들면 됨.
  - [아저씨의 Exception class]
(https://github.com/eugenp/tutorials/blob/master/spring-security-rest-full/src/main/java/org/baeldung/web/exception/MyResourceNotFoundException.java)
  - [아저씨가 Exception 사용한 곳.]
(https://github.com/eugenp/tutorials/blob/master/spring-security-rest-full/src/main/java/org/baeldung/web/controller/FooController.java)

  - [온갖 Exception들을 최종적으로 처리하는 Response Controller(핵심!!)]
(https://github.com/eugenp/tutorials/blob/master/spring-security-rest-full/src/main/java/org/baeldung/web/error/RestResponseEntityExceptionHandler.java)

------
#### IllegalArgumentExeption vs NullpointException 싸움은 진행중

http://stackoverflow.com/questions/3881/illegalargumentexception-or-nullpointerexception-for-a-null-parameter

http://stackoverflow.com/questions/15208544/when-should-an-illegalargumentexception-be-thrown
- 난 결국 illegalArgumentException을 내가 분류하고 싶은 에러의 종류별로 만들어서 해결했다.

#### spring DOCS - Exeption과 Http Error Code
* 공식문서의 위엄 
(http://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/mvc.html#mvc-ann-rest-spring-mvc-exceptions)

------
#### 그 외 다른 style의 spring REST 예외처리 example
* response를 원문아저씨보다 간단하게 처리하고 있다.
(http://www.jayway.com/2013/02/03/improve-your-spring-rest-api-part-iii/)

* errorMessage class도 따로 만들고 거대하지만 자세한 예제
(http://springinpractice.com/2013/10/09/generating-json-error-object-responses-with-spring-web-mvc)

* 404 json return stackoverflow answer
(http://stackoverflow.com/questions/22157687/spring-mvc-rest-handing-bad-url-404-by-returning-json)
