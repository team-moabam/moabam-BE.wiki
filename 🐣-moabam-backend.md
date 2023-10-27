# 프로젝트 초기 세팅방법

## checkstyle

1. Settings -> Editor -> Code Style -> 점 3개 -> import style -> import scheme -> IntelliJ code style XML -> 여기에서 프로젝트 경로 /config/naver-intellij-formatter-custom.xml 선택

2. Settings -> Tools -> Actions on Save -> Reformat code 체크
   - 이슈 : 저장해도 리포맷 안되는 경우 있음. 그럴때는 빈줄에 엔터 한번 치고 저장하고 지우고 다시 저장하면 먹힘

3. Settings -> Plugins -> Marketplace에서 CheckStyle-Idea 설치 
    - Settings -> Tools -> Checkstyle에서 Configuration File에 파란색 플러스 모양 클릭
    - 이름 : naver-custom-checkstyle 입력하고 Use a Local File에서 프로젝트 경로/config/checkstyle/checkstyle.xml 클릭
    - Next 누르고 suppression value 밑에 빈칸 더블클릭하고 config/checkstyle/suppressions.xml 입력 이후 finsh
    - 생성된거 체크 눌러서 활성화시키고 Apply
    - 좌측 중하단 쯤에 연필모양 생김 그거 클릭하면 우리가 설정한 chechkstyle에서 위배되는거 확인 가능해짐
    - 혹은 노란색 밑줄 그어지는거에 마우스 올려보면 어떤 부분에서 경고 뜨는지 확인 가능

이렇게하면 저장했을때 웬만한건 컨벤션에 맞게 수정되는데 .. enum 밑에 공백은 안되는거같음 그건 노란줄 띄워주면 일일이 수정 부탁 ^0^
앞으로 커밋 푸쉬 전 무조~건 gradle에서 clean 하고 build 해보셈
실패한다고 놀라지 마셈 컨벤션 틀린거는 뜸 ㅋㅋ

<br>

## config 파일 관리

만약, 업데이트 할 일이 있으면, 팀원들에게 공유 후 업데이트 완료되었다고 알리자.

- `git submodule add https://github.com/team-moabam/config.git src/main/resources/config`
- `git submodule update --remote`