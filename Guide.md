## Clone
*  "https://github.com/opensource-community-Team-6/computer-science-curriculum.git" 를 로컬 저장소에 클론 받습니다. 

   `git clone https://github.com/opensource-community-Team-6/computer-science-curriculum.git`

## Dev Enviroment
* node.js install

  node.js가 설치되어 있지 않으면 다음 [링크](https://nodejs.org/ko/)를 클릭해서 설치해주세요.

*  프로젝트 폴더로 이동

   `cd computer-science-curriculum`


*  node_modules 설치

   `npm i` or `npm install`

*  node_modules 설치

   `npm i` or `npm install`

*  서버 시작

   `npm run s`

   http://localhost:1614 에 접속

## Add Issue
   * [이슈](https://github.com/opensource-community-Team-6/computer-science-curriculum) 페이지로 이동합니다.
   * New issue 버튼을 클릭합니다.
   * 작성 예시)

   ![image](https://user-images.githubusercontent.com/49256790/91652069-ab84ef80-eace-11ea-84e4-4918ea5b5dec.png)

   * Assignees 등록
     본인 아이디를 선택합니다.

   ![image](https://user-images.githubusercontent.com/49256790/91652093-d8390700-eace-11ea-8f18-3c5a21d637cd.png)

   * Label 등록
     이슈 상황에 맞는 라벨을 등록합니다.

   ![image](https://user-images.githubusercontent.com/49256790/91652132-04548800-eacf-11ea-86c7-d5e386a0a515.png)


## Branch
   
   * 브랜치 만들기

       - 브랜치 규칙 : {본인이름or닉네임}/{feature/fix/refactor}#{이슈번호}
       ```
          예시:) 기능추가 이슈 : jojeongje/feature#1
                 버그수정 이슈 : jojeongje/fix#2
                 리팩토링 이슈 : jojoengje/refactor#3 
       ```
       - `git branch jojeongje/feature#1`

   * 브랜치 이동

      `git checkout jojeongje/feature#1`

   * 브랜치에 해당하는 작업을 진행

## Commit
   * 모든 변경사항 스테이징
   
     `git add .`
   *  commit
       - 커밋 규칙 : [#{이슈번호}] {feat/fix/refactor/chore} - {내용}
       ```
          예시:) [#1] feat - 타이틀 수정
       ```
       - `git commit -m "[#1] feat: 타이틀 수정"`

## Push
   - `git push origin jojeongje/feature#1`
      <-- 커밋한 브랜치명