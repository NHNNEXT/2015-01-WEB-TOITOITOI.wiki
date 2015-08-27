###Jank 문제란?
 우리가 보는 모니터는 보통 1초에 60번 화면을 그려냅니다. 덕분에 정지된 화면이 아닌, 자연스럽게 움직이는 화면을 볼 수 있는거죠.<br> 이렇게 깜빡이는 정도를 <b>'주사율'</b>이라고 하며, <b>Hz(헤르츠)</b>단위를 씁니다. 60Hz라고 하면 1초에 60번 화면이 새로고침 되는거죠.<br>
60Hz 기준으로, 부드러운 애니메이션 효과를 보려면 <b>0.016초(16ms)</b>에 한번씩 화면을 만들어야 합니다. 그런데 문제는 모바일에서는 프레임 하나를 생성하는데 시간이 오래걸리다는 겁니다. 즉, <b>애니메이션이 버벅거리는 현상</b>이 나타나는 것입니다.<br>이렇게 버벅거리는 현상을 <b>'Jank(지그재그로 걷다)'</b>라고 하며, 많은 엔지니어들이 문제의 주범으로 자바스크립트의 <b>'DOM'</b>을 꼽습니다. <b>DOM의 느린 속도</b> 때문에 모바일에서 한 화면을 만드는데 많은 시간이 걸리는 것이죠. <br>그래서 Flipboard 같은 서비스는 DOM을 사용하지 않고 HTML의 <canvas> 엘리먼트로 애니메이션을 그리기도 합니다. <br><br>좋은 UX를 가진 모바일 웹을 만들려면 마주칠 수 밖에 없는 문제이기 때문에, 이 참에 우리도 연구해봤으면 좋겠습니다.<br>아래는 엔지니어들이 <b>나름의 해결책들을 제시한 링크들</b>입니다.<br><i>(ps. 생각보다 국내에서는 위 문제를 다루는 글들이 별로 없더군요. 열심히 공부해서 가치있는 웹개발자가 됩시다.)</i>  (멋지다!)
<br>
***
<br>
[Jank Free](http://jankfree.org/) **<b>Jank Free에 대한 모든 것</b><br>
[60fps On The Web](http://engineering.flipboard.com/2015/02/mobile-web/#DrawingModes) Flipp Board의 나름의 해결책<br>
[모바일 웹 앱 성능 최적화 방법들](http://readme.skplanet.com/?p=4437) 국내 자료<br>
[렌더링 성능 향상](http://wikibook.co.kr/article/web-sites-optimization-3/)<br>
[렌더링 최적화 방법](http://mobicon.tistory.com/120) 렌더링 과정에 대한 용어 정리<br>
[Why Mobile Web is Slow?](http://www.codenameone.com/blog/why-mobile-web-is-slow.html) 자바스크립트가 느린 이유<br>
[Native Web vs Mobile Web](http://readwrite.com/2015/02/27/native-vs-web-apps-ceasefire) 네이티브 웹 vs 모바일 웹<br>
<br>
