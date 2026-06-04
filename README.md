# HPAI_digital_twin_project_hyewon
echo "# HPAI_digital_twin_project_hyewon" >> README.md 하면 내 VS_CODE_PYTHON 폴더에 README.md 파일이 생김
# 문제 의식: 왜 우리에게 Git과 Github가 필요한가?
AI에게 개발 지시할 때, 
건드려서는 안되는 부분을 건드렸을 경우
복구 시 기존 기능을 완벽히 유지하는 복구가 어려움.
(맥락을 다 기억하고 있지 않거나 hallucination 등으로 인해)
>>그러므로 버전 관리가 필요

# 배경지식
0. 버전 관리란? 
파일의 변화 과정을 기록하는 것!
특정 시점에 버전을 저장해두면, 
필요할 때 다시 저장된 버전을 복구할 수 있다는 것이 중요

1. Git이란?
개발하면서 생기는 파일의 버전을 기록해주는 시스템
코드 변경 이력을 내 컴퓨터에서 '로컬'로 관리

2. Branch란? 
독립된 작업공간. 
Branch를 만들면, 원본 코드에 영향을 주지 않으면서
코드를 변경/ 새 코드를 짤 수 있음
"Git branch를 딴다 == 새 작업공간을 만든다"
"branch checkout한다 == 그 작업공간으로 이동한다"
"branch checkout을 통해 branch 간 이동할 수 있음"

3. Github이란?
Git으로 관리하는 프로젝트를 클라우드에 저장하고
협업할 수 있게 해주는 서비스 플랫폼
Gitlab, Bitbucket 등도 있으나 Github가 가장 유명함

4. Github를 통해서 협업하기
Github를 이용해서 서로 코드 공유, 코드 리뷰 진행
프로젝트를 GitHub Repository(=내폴더)에 저장,
올린 코드를 서로 확인한 후 서비스로 배포(deploy)한다.

5. 배포란?
배포란 개발한 서비스(서버)를 해당 버전으로 사람들에게
공개하는 것

6. 서버: 운영 서버, 개발 서버
운영 서버: 유저들이 사용하는 서버
개발 서버: 개발자들이 코드를 확인하는 서버

7. Git Branch 전략(개념만 이해)이란? 
이름을 지정하고 branch를 만들어서 작업하는 전략으로 개발자들이 사용함
예시: main branch, develop branch, feature branch, hotfix branch
