# CICD

## 참조

- [CI/CD란 무엇일까요?]( https://www.redhat.com/ko/topics/devops/what-is-ci-cd )
- [What are the differences between GitHub Actions and other CI tools like Jenkins?](https://stackoverflow.com/questions/52953357/what-are-the-differences-between-github-actions-and-other-ci-tools-like-jenkins)
- [AWS에서 CI/CD 환경 구축 #3 - 코드 빌드, CodeBuild](https://yunsangjun.github.io/blog/cloud/2019/06/21/aws-cicd03.html )
- [github workflow Usage limits]( https://help.github.com/en/actions/automating-your-workflow-with-github-actions/about-github-actions#usage-limits)
- [What is Jenkis - GangBoard]( https://www.gangboard.com/blog/what-is-jenkins/ )
- [Jenkins vs Github Actions]( https://knapsackpro.com/ci_comparisons/jenkins/vs/github-actions )
- [Compute Engine에서 분산형 빌드에 Jenkins 사용 - Google Cloud]( https://cloud.google.com/solutions/using-jenkins-for-distributed-builds-on-compute-engine?hl=ko )
- [AWS CodeStar vs Jenkins]( https://stackshare.io/stackups/aws-codestar-vs-jenkins )

## CI/CD

> 애플리케이션 개발 단계를 자동화하여 애플리케이션을 ㅂ다 짧은 주기로 고객에게 제공하는 방법

- CI - 지속적인 통합(Continous Integration)
  - 개발자를 위한 자동화 프로세스
  - build & test 자동화 -> 공유 저장소에 병합(merge)
- CD - 지속적인 서비스 제공(Continuous Delivery) 또는 지속적인 배포(Continuous Deployment)
  - 파이프라인의 추가 단계에 대한 자동화
  - 지속적인 제공
    - 개발자들이 애플리케이션에 적용한 변경 사항이 버그 테스트를 거쳐 리포지토리에 자동으로 업로드 되는 것
  - 지속적인 배포
    - 개발자의 변견 사항을 리포지토리에서 고객이 사용가능한 프로덕션 환경까지 자동으로 릴리스 하는 것

## 비교

| 도구                       | 장점                                                         | 단점                                                         |
| -------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| GitHub actions<br />(SaaS, Self-hosted가능) | - 디버깅 하기 쉽다.<br />- 어렵지만 컨테니어기반 travis 환경으로 재사용 가능<br />- workflow에서 actions이 독립적이기 때문에 각기 다른 환경에서 사용(컴파일, 테스트)할 수 있다.<br />- 오픈소스(main.workflow)<br />- 인증을 통해 github API 활용 가능<br />- workflow의 방향성 있는 비순환 그래프는 CI/CD와 workflow를 모델링하는 좋은 방법 | - No native caching(기능을 사용할 수 있지만 복잡함)<br />- no support for pull requests from forks.<br />- 자료부족<br />- unit-test 작업에 적절하지 않음<br />- 최대 20 workflows까지 가능(저장소 당)*<br />- 최대 1000API 호출(시간당, 저장소당)* |
| Jenkins<br />(Self-hosted) | - 오픈소스, 무료<br />- 설치, 설정하기 쉬움<br />- 많은 plugin system이 있기 때문에 서로 다른 플랫폼에 대해서 building, deploying, automating이 가능하다.<br />- 분산형 빌드에 (부분적으로) 사용가능(jenkins master - jenkins agent 개념) | -  필요한 플러그인에 대한 학습<br />- github에 비해 부분적으로 병행실행가능(현 요구사항에는 크게 문제되지 않는듯) |
| nCloud SourceDeploy        | - 국내 서비스, 한글 서비스 지원                              | - 자료없음                                                   |
| AWS CodeStar               | - 빠르게 시작할 수 있음<br />- CI/CD 통합                    |                                                              |

- *출처 확인필요(github workflow)
- CICD에서의 캐시
  - 빌드할 때마다 의존성 라이브러리를 다운로드하기 때문에 많은 시간이 소요됨
  - 캐시 옵션을 활용하여 파일을 한번만 받고 이후 받은 파일을 활용하여 빌드 시간을 단축시킬 수 있다.