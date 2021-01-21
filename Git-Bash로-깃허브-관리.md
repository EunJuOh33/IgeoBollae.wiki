## Git Bash로 깃허브 관리하기   

### 들어가기 전..   
- 나는 이클립스를 사용중이기 때문에 
- 먼저 이클립스의 프로젝트와 깃허브를 연동해 준 후 아래의 방법을 통해 Git Bash를 사용했다.
- 이클립스에서 commit 과 push 를 굉장히 쉽게 할 수 있도록 되어있어서 굳이 이 방법을 쓰지 않아도 된다.
- 이클립스와 깃허브를 연동하는 방법은 예전에 ['여기'](https://special-o.tistory.com/5) 정리해두었다ㅎㅎ

### 프로젝트 디렉토리로 이동  
- `cd [경로명]` : 이동 명령어  
- `cd ..` : 상위 파일로 이동
- ![처음 경로](https://user-images.githubusercontent.com/62224851/105315587-e1a04880-5c02-11eb-8fbb-8b87c02a0744.png)
- ![마스터까지](https://user-images.githubusercontent.com/62224851/105315625-f4b31880-5c02-11eb-81a6-51f4a05cb2f9.png)

### 브랜치 생성하기
1. 브랜치 생성  
`git branch [브랜치명]`

2. 생성한 브랜치로 이동  
`git checkout [브랜치명]`

3. 작업 시작!

### 작업(커밋) 단위 쪼개기
1. 일부 작업이 완료되면(ex. 가게 정보 post API 설계) add  
`git add .`

2. 커밋하기  
`git commit -m '[커밋 메세지]'`

3. 리모트(깃허브) 브랜치로 push 하기  
  3-1. push할 리모트 브랜치 정의   
  `git push --set-upstream origin [브랜치명(로컬 브랜치와 같은 이름으로)]`  
  3-2. push  
  `git push`

### Pull Request
1. push하면 리모트(깃허브) 저장소에 new pull request 알림이 뜸 -> 클릭

2. 작업 내용 작성

### Pull
1. 로컬에서 dev 브랜치로 이동 (없으면 생성(`git branch dev`) 후 이동)  
`git checkout dev`

2. merge된 리모트 dev 브랜치에서 코드 내려받기  
`git pull`


## 참고
[붕.호.타 위키](https://github.com/BoongHota/BoongHota/wiki/Git-&-Github)