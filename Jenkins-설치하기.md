#### Jenkins 
젠킨스 아저씨는 대체 누구인가? 
[Jenkins 역할 알아보기](http://www.moreagile.net/2013/01/jenkins-cicontinuous-integration-1.html)

#### Jenkins를 위해 (서비스를 담당하는 tomcat이 아니고,) 새로운 tomcat이 필요해요!
* Jenkins는 빌드 후에, 서버를 끄고 성공한 버전으로 배포하고 다시 서버를 켜는 작업을 합니다.(빌드 및 배포작업)
* 서비스를 담당하는 tomcat에 의존해 있으면 서버를 끌때 Jenkins도 같이 종료되니까 
젠킨스도 죽고,서비스도 함께 죽게 됩니다.

그래서 일단은 tomcat을 하나 더 설치해 줄게요. 
 
[tomcat 8 설치 참조 링크](http://jangae72.tistory.com/32#recentTrackback)   
1. http://tomcat.apache.org/ 에 방문하고 다운받을 버전을 선택합니다.  
2. zip, tar.gz 링크에서 우클릭 > '링크 주소 복사'  
3. 다운 받을 서버의 터미널에서   
````
wget 복사한 링크 주소
````
* wget ? 파일을 다운로드할 때 사용되는 커맨드라인 프로그램이다. 웹이나 Ftp사이트를 통해 컨텐츠를 다운로드할 때 유용하다.     
단일의 파일, 다중의 파일, 혹은 사이트 전체도 다운로드 할 수있다. 사용법은 : wget 다운로드 링크주소 [ref. 리눅스 커맨드라인 완벽입문서]

이 후의 작업은 모두 참조 링크를 따라가면 된다.
* 단,  catalina_home을 지정하는 부분은 내가 설치한 tomcat의 위치로 수정해야한다. 블로거의 것을 그대로 따라하면 낭패!
CATALINA_HOME=/usr/local/[apache-tomcat-8.0.0-RC5] [이 부분을 customize해줘야 합니다.]