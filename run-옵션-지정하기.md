local-properties.xml 이 resouces package에 있는 상태라면, 
WebserverLauncher를 실행하기 전에 옵션을 지정해 줍시다. 

1. 이클립스 메뉴 Run > Run Configurations 
2. 왼쪽 메뉴바에서 Java Application 중에서 WebServerLauncher를 선택합니다. 
WebServerLauncher가 여러개인 경우 프로젝트가 '2015-01-WEB-TOITOITOI'인 것을 선택해야합니다.

3. Arguments (두번째 탭)을 누르고, VM Arguments에 아래 내용을 넣어줍니다.
````
-Dspring.profiles.active=local 
````

4. Apply , Run 버튼을 누릅니다. 

=========
이렇게 하면,  spring이 local-poperties를 참조해 서버가 문제없이 실행됩니다.(되기를 바랍니다.)