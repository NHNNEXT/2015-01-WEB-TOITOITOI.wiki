# Tools
* [Github Desktop](https://desktop.github.com)
* [SourceTree](https://www.sourcetreeapp.com) 강추 *2

# basic learning materials
* 정호영 교수님이 [자료들을 정리](https://github.com/honux77/practice/wiki/learngit) 해주셨네요!
* http://learnbranch.urigit.com/ : 직접 명령을 쳐 보며 배울 수 있고, interactive하게 브랜치를 시각화해서 보여줘요!
* https://www.atlassian.com/git/tutorials/ : 항목별로 명령어가 나누어져 있어요! (Setting up a repository - init, clone / Saving changes - add, commit / Inspecting a repository - status, log / Undoing Changes - checkout, reset / Rewriting history - rebase)
* https://git-scm.com/book/en/v2/Getting-Started-Git-Basics : 공식 사이트 위엄ㅋㅋ. 하지만 다른 자료들에 비해 설명이 더 재밌지는 않아요.
* http://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide : 'for beginners'! 깃 설치부터 GUI까지 깃 작업흐름에 대해 하나하나 관련된 문서가 다 구비 돼 있어요

# concepts
* 처음 사용시에는 `add`-`commit`-`push`만 기억하세요! 일단 익숙해집시다
* 현재 상태가 궁금해지기 시작했다면, `git log`, `git status`를 공부하세요
* `git diff`를 써 보세요! 변경사항을 추려서 보여줘요.
* ---- 여기까지 하면, 깃은 로그를 남기는 용으로, 깃헙은 코드를 공유하는 클라우드용으로 썼을 거에요 ----
* 하지만 깃은 버전관리툴!
  * 브랜치를 공부해보세요.
  * `git checkout`을 공부하세요. 특정 시점(commit, branch)으로 돌아갑니다.
  * diff도 커밋별, 브랜치별로 비교할 수도 있어요.
* 이제부턴 구체적으로 궁금한 상황들이 생길거예요. 검색을 생활화합시다.
  * 구글에서 `git + 구체적인 상황을 영어로` 검색하면 잘 나와요. (ex - git discard last commit)
  * 보통 커밋에 관련된 상황은 push한 경우와 아닌 경우로 나뉘어요. 검색할 때 상황에 맞춰 after push 등을 붙여주세요. (ex - change commit message after push)
* track, ignore
  * 깃은 관리(track)하는 파일에 대해서만 변경사항을 지켜봐요.
  * 아예 새로운 파일(untracked file)을 만들었다면
    * 앞으로 관리할 파일이라면 git add 를 통해 관리할 파일 목록에 추가해 주고,
    * 계속 존재할 파일이지만 깃에서 관리하지는 않을 거라면(ex - 이클립스의 .project 파일, 자바 빌드 결과물인 .class 등) .gitignore 파일에 파일명을 등록해주세요
    * 사용중인 언어에 따른 .gitignore 가이드 파일이 [여기](https://github.com/github/gitignore) 있습니다.
    * 임시로 존재하는 파일이라면 add하지 말고 그냥 무시하면 돼요!
    * [여기](https://www.gitignore.io/) 검색창에 현재 프로젝트에서 쓰고있는 기술을 쓰면 gitignore파일이 만들어 집니다.
* local, remote
    * local은 내 컴퓨터에서 깃을 관리하는것
    * remote는 다른 컴퓨터에서 깃을 관리하는것!
    * remote 등록     
`git remote add pb`(remote이름) `https://github.com/dragonist/2015-02-HTML5`(remote 실제 주소)
    * remote 에 push 하기     
`git push pb`(remote이름) `master`(브렌치 이름)
    * 보통 `git remote add orgin https://github.com/dragonist/2015-02-HTML5` (이렇게 중심으로 둘 remote 이름은 orgin으로 하는 경향이 있음! 하지만 remote 이름은 아무거나 다 괜찮아요!)
* HEAD
* 로컬 저장소 자유자재로 가지고 놀기
  * stash
    * git pull을 하려는데 conflict가 난다! 하면 git stash로 내 작업물을 잠깐 저장해둔 다음, pull을 받은 다음 stash했던 작업물을 다시 적용합니다. 그 동안 내가 작업한게 매우매우 많다면 비추. 내 작업량이 적고 pull받아야 할 게 많을 때, 이 명령어를 사용하면 좋습니다. [참고](https://git-scm.com/book/ko/v1/Git-도구-Stashing)
  * reset
    * `git reset --option toSomeCommit` 형식으로 사용합니다. 지금 작업중인 브랜치(혹은 커밋 묶음)을 toSomeCommit에서 다시 시작하고 싶을 때 사용하면 됩니다. 리셋에는 다섯가지 옵션이나 있지만, 제가 주로 쓰는건 `--mixed`와 `--hard`입니다. mixed는 아직 푸시하지 않은 커밋을 다시 정리해서 커밋하고 싶을 때, hard는 내 작업물을 싹 날리고 다시 시작하고 싶을 때 사용합니다. 물론, 이미 push한 커밋에 대해서는 적용하기 어렵습니다.
* 트리(브랜치)와 히스토리(커밋 로그) 예쁘게 단장하기
  * 주의! 이미 푸쉬한 커밋과 트리를 변경하는 것은 다른 팀원들에게 혼란을 줄 수 있어요! [참고](https://git-scm.com/book/ko/v1/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-Rebase%ED%95%98%EA%B8%B0#Rebase의-위험성)
  * rebase
    * rebase는 오픈소스 프로젝트 관리에 주로 씁니다. 트리의 모양을 이쁘게 관리하기 위해서죠. 프로젝트 진행중에 사용할 일은 많지 않습니다. 하지만 배워두면 좋아요. [참고](https://dogfeet.github.io/articles/2012/git-merge-rebase.html)
  * git merge
  * git cherry-pick

# specific scenario
우리가 궁금해서 찾아 본 상황들
* 이미 add해 버린 파일을 ignore(+untrack)하게 하자 : [`git rm --cached`](http://stackoverflow.com/questions/1274057/making-git-forget-about-a-file-that-was-tracked-but-is-now-in-gitignore)
* 리모트 브랜치 상황을 알아보자 : [`git ls-remote`](http://gitready.com/intermediate/2009/02/13/list-remote-branches.html)
  * 그리고 로컬 브랜치에서 트래킹하기 : [`git checkout --track -b`](http://stackoverflow.com/questions/9537392/git-fetch-remote-branch)