# local repository
- 로컬 저장소
- .git 폴더를 가지고 있는 디렉토리

# remote repository
- 원격 저장소
- local repository를 업로드 하는 곳

# Working Directory
- 작업중인 폴더

# Staging Area
- Working Directory에서 작업한 변경 내용을 기록하는 곳
- git 저장소에 commit하기 전에 올려두는 곳

# status
- 파일의 상태

### tracked
-- stage에 올라가 있거나 commit된 파일

### untracked
-- tracked 상태가 아닌 파일

# add
- 변경 사항을 stage에 올리는 것

# commit
- stage에 올라가 있는 파일을 git 저장소에 저장하는 것

# push
- commit한 파일을 remote repository에 올리는 것

# Pull Request
- 사용자가 원격 저장소에 push해 새로운 사항이 적용됐을 경우 다른 사용자에게 push된 상황을 알리는 것

# fetch
- 원격 저장소에서 local git으로 최신 meta data정보를 확인하는 것
- 원격 저장소에서의 변경사항에 대한 확인만 하고, 변경된 데이터를 local git에 실제로 가져오지는 않음

# pull
- 원격 저장소에서 변경된 meta data 정보를 확인할 뿐 아니라 최신 데이터를 복사해 로컬 git으로 가져오는 것

# merge
- brunch를 병합하는 것

# checkout
- brunch를 바꾸는 것