# Github 첫 사용법

https://docs.google.com/document/d/1QI-A2Wiw_D87h7_hXvcWQnw4B8zligocwMXfl_PP9ek/edit?tab=t.0 
> 위 링크에 안내된 과정을 따라 
1) Git설치 및 환경 설정,
2) Github에 처음 코드 업로드하기(이 부분은 본인의 github 페이지에 나오는 명령어 참조),
3) Github에 수정한 코드 업데이트하기를 해보세요!

> 단 "2) Github에 처음 코드 업로드하기"를 진행할 때,
> github에 나온 아래 메세지를 git init부터 git push까지
> 그대로 보고 따라하면 됩니다


echo "# HPAI_digital_twin_project_hyewon" >> README.md
git init
git add . 
> 이때 '.'은 모든 파일이라는 뜻
> 특정 파일만 올리고 싶은 경우 'add ' 뒤에 파일이름을 붙여주면 됨
ex) git add Github_tutorial.md

git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/hey-hyewon/HPAI_digital_twin_project_hyewon.git
git remote -v
> remote -v는 내가 연결한 주소값이 잘 뜨는지 확인하는 명령어
git push -u origin main

![alt text](image.png) # push 결과

# Github로 팀프로젝트하는 법

'1. 깃허브에서 소스 코드 다운로드'

git clone 주소 폴더 이름

'2. Github에서 내 branch 만들기'

git checkout -b branch 이름

'3. 내 브랜치에 소스 코드 업데이트하기'

git add.
git commit -m "커밋 메시지"
git push origin branch 이름

'4. Master(main) branch에 소스 가져오기(pull)'

git pull origin master

#pull하기 전에 기존에 소스코드들을 먼저 commit해야 합니다

'5. Branch끼리 이동하기'
git checkout branch 이름

#작업 중인 branch에서 main branch혹은 다른 branch로 이동