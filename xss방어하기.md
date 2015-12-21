### xss 방어하기

* xss에 대한 설명과 xss방어 library

http://www.slideshare.net/HyeongKyuLee/spring-camp2015-xss

Pom.xml 에 추가
```
<dependency>
    <groupId>com.navercorp.lucy</groupId>
    <artifactId>lucy-xss-servlet</artifactId>
    <version>2.0.0</version>
</dependency>
```

Web.xml 설정 (characterEncodingFilter뒤에 두어야 함.)
```
<filter>
    <filter-name>xssEscapeServletFilter</filter-name>
    <filter-class>com.navercorp.lucy.security.xss.servletfilter.XssEscapeServletFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>xssEscapeServletFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```


[lucy-xss-servlet-fileter Manual](https://github.com/naver/lucy-xss-servlet-filter/blob/master/doc/manual.md)

Q: Filtering 시점은 언제인가요 ?
-A: URL 호출 시점이 아닌 서버코드에서 parameter 값을 획득하는 ServletRequest의 getParameter(), getParameterValues(), getParameterMap() 호출 시 필터링을 진행합니다.

Q:우리프로젝트에서 
requestParam :  dear (String), content(String) - post method / nPage (Integer) - GET method 
이 중 막을 필요가 없는 것도 있을까?

A: Get method여도 검색어를 입력하고 검색결과에 input값을 보여주는 경우.

----
Lucy-XSS Filter, Lucy-XSS Preventer 선택 기준
* XSS Filter는 보안에 중점을 두면서도, HTML 태그 또한 정상 동작하도록 하는 White List 방식의 XSS 공격 방어 라이브러리이다.
XSS Preventer는 파라미터로 받은 문자열을 Escape(<→< >→> "→" '→') 하는 XSS공격 방어 라이브러리이다. 즉 HTML이 아닌 단순 텍스트 파라미터에 대해서는 XSS Preventer를 사용해 전체를 Escaping 하는 것이 올바른 대응 방법이고
게시판, 메일, 방명록 등 HTML 태그 기능이 필요한 서비스는 XSS Filter를 사용해 필터링 하는 것이 효과적인 방법이므로 개발자는 두 가지 상황을 고려해 방어 라이브러리를 사용해야 한다.
마지막으로 사용자 입력데이터가 뷰에 다시 노출시킬 목적이 아닌 Business Logic에만 쓰이는 데이터일 경우에는 둘 다 사용하지 말아야 한다. 불필요한 eacape/unescape이 발생해 원본데이터가 훼손될 수 있다.

현재 우리서비스에서는 HTML 태그기능을 지원하지 않으니까  XSS Filter는 사용을 안해도 되는걸까? ㅇㅇ