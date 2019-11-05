## 권혁우
1. 어제 한 일
    - 디자인 드래프트 작성
2. 오늘 할 일
    - 디자인 드래프트 작업 마무리
3. 이슈

---

## 강관훈
- 어제 한 일 :
    - Dockerfile 로 컨테이너 만들어서 docker run container로 배포해봄.
    - 쿠버네티스 예제 돌리면서 이해해봄. (쿠버 공식문서 봐야함)
- 오늘 할 일 :
    - 쿠버 공식문서 볼 예정
    - CI CD 어디까지 목표로 할지 생각하기
- 이슈
    - 

    - TypeORM에서 Foreign key로 검색을 하고 싶은데 잘 안된다
        - 특정 사용자의 Todo만 추리고싶은데 그부분이 어려움

    CI CD 레퍼런스 : [https://thenewstack.io/understanding-the-difference-between-ci-and-cd/](https://thenewstack.io/understanding-the-difference-between-ci-and-cd/) 

    아주 좋은 글!

    - CI 란 : Integration을 Continuous 하게 하는 것
        - feature를 merge 할 때마다 통합된 완성본을 만들어 가는 과정
        - 그러한 "완성"을 확인하기 위해 빌드하여 테스트를 진행하는 과정을 포함한다.

    [](https://www.notion.so/d92efa46ef6f418b9b39a3fd08695658#ba89d6bda9564d26b872c0ab9a8e07c2)

    정리하면 feature는 mainline branch에 머지되고,  개발자들은 mainline에서 분기를 해서 개발을 하고, mainline이 테스트 통과해야 OK고, 테스트는 feature level이랑 mainline 레벨 동시에 되어야 한다는 것.

    그럼 여기서 mainline이 아닌 feature branch에 대한 테스트를 개발자가 각자 할 것인지 아니면 push 될 때 테스트가 진행되어야 하는지를 정해야 한다.

    - CD 란 : Deliver를 자주 하는 것 ! CI 처럼, 개별 feature를 Integrate 할 때마다, 혹은 그만큼 자주 Product를 deliver 하는 것을 의미한다. (선택할 수 있어야 한다)
        - 이땐 test 뿐만 아니라 빌드되어 개별 서버에 대한 배포가 자동적으로 이루어져야 한다.
        - CI가 CD보다 어렵다

        [](https://www.notion.so/d92efa46ef6f418b9b39a3fd08695658#b4e0e0b92c344885b76cce388737a5af)

        모든 빌드, 릴리즈, configuration, test 가 정확히 이루어지면서 빨라야함 ;;

        핵심은 이부분에 있다.

        - Trying to adopt Continuous Deployment without fully embracing Continuous Delivery first is a losing battle.
        - 모르면서 까불지 마라 다친다 라는 뜻.
    - 슬랙 봇에서 리뷰해야될 대상은 핵심 브랜치에 merge 하는 시점에서의 test coverage와 test result (master, develop, deploy)
    - CI & CD를 한다는건 곧 TDD가 따라 붙게 되는 것 같다.

---

## 김지혜
- 어제 한 일 : CI, CD에대해 고민했다.
- 오늘 할 일 : Next.js 학습
- 이슈 :

---
## 김동환

1. 어제 한 일 :  ffmpeg를 이용한 인코딩과 shaka packager 를 이용한 manifest 파일 생성
2. 오늘 할 일 :  MPEG-DASH Node.js 서버 구축
3. 이슈 :  환경설정 중 발생한 수많은 에러