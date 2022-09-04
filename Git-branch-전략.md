1. 브랜치명 : 각자 담당한 페이지 이름으로 브랜치 생성 후 작업

2. 브랜치 설명
main 브랜치 : 절대 개인적인 push나 PR 금지, PR Approve 3개 이상일 때 merge 가능
dev 브랜치 : 1차 기능 완성한 것들을 모을 브랜치, PR Approve 2개 이상일 때 merge 가능

3. 깃 작업 방식
- fork받아서 각자 레포에서 작업 후 원본 레포로 합치기로 
(이유 : 이게 실무에선 정석이라고 하고, 브랜치가 많아지면 이 방식이 더 깔끔해서 )
- git remote repository에 브랜치를 만들고 > 본인 repository에 브랜치 받아서 사용하기
- 기능 완성 후 PR 여부 카톡에 공지해주기
- 무조건 organization repository를 fork한 후 > 각자 해당하는 브랜치에서 작업하고 > PR 남겨서 원본 repository에 합친 후에 > 기능이 완성되면 dev로 PR 남겨서 > merge하는 방식으로 진행