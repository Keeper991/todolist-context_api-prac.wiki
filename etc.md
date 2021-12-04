## 이전 commit에서 폴더명만 바꾸기
`TodoContext.js`가 처음으로 commit되었을 때, `src/Shared` 라는 directory안에 있었다.  
다른 폴더들은 전부 소문자로 시작하는 반면에, `Shared` 혼자 대문자로 시작하는 게 눈엣가시였다.

`checkout`으로 이전 커밋으로 돌아가 폴더명만 살짝 바꿔줬는데, 변경사항을 인지하지 못했다.  
`rebase`로 돌아가서 해당 시점부터 최근까지 모든 commit에서 폴더명을 바꿔봤는데도 실패했다.  
찾아보니 `git mv`으로 바꿔줘야 git이 알아먹는다는 것을 발견했다.  
꽤나 단순한 방법인데, 생각보다 애를 많이 먹었다.

## 개미 잡자고 총을 쓸 필욘 없다
정렬기능을 구현하면서, 글자 하나 바꾸자고 했던 행동때문에 repo에 찝찝한 이력만 남았다.  
정렬기준 중에서 item 내용에 따라 정렬하는 기준을 "이름 순"이라 작성하고 commit-pr-merge했다.  
헌데 다시 생각해보니, "이름 순" 보다는 "내용 순"이 더 적합한 것 같아 commit 내역이 남지 않게 수정하고 다시 push하려고 했다.  
merge된 develop을 pull하고 reset으로 merge commit을 날린 뒤, 강제 push했다.  
그리고 작업했던 feature branch에서 rebase로 수정을 마친 후 다시 PR을 날렸는데, 곰곰히 생각해보니  
PR이력은 삭제되지 않는다는 걸 잊고 있었다. 그래서 이전 PR을 revert하고 feature branch를 다시 push했는데,  
또 생각해보니 이미 develop은 앞서 강제 push를 통해 merge되기 전의 상태였다. revert한 게 무색해졌다.  
결국 뭔가 찝찝하고 허전한 구석이 있는 상태로 "이름 순"에서 "내용 순"으로 수정했다..  
다음엔 그냥 hotfix branch를 파서 하던가 해야겠다.