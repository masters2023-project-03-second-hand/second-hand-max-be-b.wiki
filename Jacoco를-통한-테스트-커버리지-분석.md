## 개요
마스터클래스를 들으며 종종 등장하는 말이 있습니다.
> "코드 커버리지는 어느정도 되세요?"

이 질문이 들어올 때마다 저는 "아직 측정해보지 않았습니다."라는 답변을 할 수 밖에 없었는데요, 이번 글에서는 왜 코드 커버리지 측정이 필요하고 어떻게 측정을 수행했는지 작성해보려 합니다.

## 코드 커버리지?
코드 커버리지는 테스트코드가 실제 코드를 얼마나 실행했는지를 백분율로 나타내는 지표입니다.
코드 커버리지를 통해 작성된 테스트코드의 수가 충분한지 확인할 수 있습니다.

### 왜 필요한가?
프로젝트를 진행하며 테스트 커버리지를 측정하고 싶은 순간들이 있었습니다.
- 어떤 것들이 테스트가 안된거지?
  - 어떤 기능을 구현할 때 바로 테스트코드까지 작성하면 좋겠지만, 마감기한이 얼마 남지 않았을 때는 기능만 빠르게 구현해보고 PR을 날리는 경우가 있었습니다.
    이후 다시 기능 개발을 시작하기 전 어떤 테스트를 작성하지 않았는지 기억이 나지 않았습니다.
- 현재 작성된 테스트코드가 프로덕션 코드의 어느정도를 커버하고 있지?
  - 테스트코드를 작성했음에도 실제 프로덕션 코드의 어느 부분까지 테스트하는지에 대한 확신은 없었습니다.

## Jacoco를 통한 코드 커버리지 측정
이를 해결하기 위해 정적 분석 도구인 jacoco를 사용해보려고 합니다.

### Jacoco?
Jacoco는 자바진영에서 테스트코드 커버리지를 분석해주는 무료 라이브러리입니다. 
이번에 우리 팀은 Jacoco를 도입해 코드 커버리지를 분석해보려합니다.

### Jacoco 적용하기
우선 Jacoco를 적용하기 위해서는 `build.gradle`에 다음과 같은 작업이 필요합니다.
[gradle 문서](https://docs.gradle.org/current/userguide/jacoco_plugin.html)에도 친절하게 어떻게 설정하는지에 대해 나와있습니다.

먼저 완성된 gradle 파일을 보여드리고 나머지에 대해 설명하겠습니다.

```gradle

plugins {
    // ...
    id 'jacoco'
}

jacoco {
    toolVersion = "0.8.9"
}

/** Jacoco start **/
test {
    finalizedBy jacocoTestReport
}

jacocoTestReport {
    dependsOn test

    reports {
        xml.required.set(true)
        html.required.set(true)

        // QueryDSL Q클래스 제외
        def Qdomains = []
        for (qPattern in "**/QA".."**/QZ") {
            Qdomains.add(qPattern + "*")
        }

        afterEvaluate {
            classDirectories.setFrom(files(classDirectories.files.collect {
                fileTree(dir: it,
                        exclude: [] + Qdomains)
            }))
        }

        xml.destination file("${buildDir}/jacoco/index.xml")
        html.destination file("${buildDir}/jacoco/index.html")
    }
}
/** Jacoco end **/
```

먼저 plugin에 jacoco를 추가해주고 버전을 명시해줍니다.
```gradle
plugins {
    // ...
    id 'jacoco'
}

jacoco {
    toolVersion = "0.8.9"
}
```

여기까지 수행했다면 아래와 같이 `test.exec` 파일이 생성된 것을 확인할 수 있습니다. 이 파일은 jacoco가 테스트코드를 실행하고 코드 커버리지를 분석해 만들어준 보고서 파일입니다.

![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/5d2181fa-9e63-44c5-91f7-7f50b4b548c8)

하지만 이 파일은 바이너리 파일이기 때문에 우리가 읽을 수 없습니다.

### XML, HTML 파일로 커버리지 보고서 생성
```gradle
test {
    finalizedBy jacocoTestReport
}
```
jacoco report가 항상 테스트 수행이후에 만들어지도록 설정합니다.

```gradle
jacocoTestReport {
    dependsOn test // 테스트 이후에 수행하도록

    reports {
        xml.required.set(true)  // github actions 에서 사용하기 위해 리포트를 xml 파일 생성
        html.required.set(true) // 우리가 읽을 수 있는 html 파일 리포트 생성

        // QueryDSL Q클래스 제외 (커버리지를 측정할 필요가 없는 클래스 제외)
        def Qdomains = []
        for (qPattern in "**/QA".."**/QZ") {
            Qdomains.add(qPattern + "*")
        }

        afterEvaluate {
            classDirectories.setFrom(files(classDirectories.files.collect {
                fileTree(dir: it,
                        exclude: [] + Qdomains)
            }))
        }

        xml.destination file("${buildDir}/jacoco/index.xml")   // `build` 디렉토리에 리포트 파일 생성
        html.destination file("${buildDir}/jacoco/index.html")
    }
}
/** Jacoco end **/
```

Jacoco를 통해 우리가 읽을 수 있는 XML, CSV, HTML 파일로 리포트를 작성할 수 있습니다.
Jacoco Gradle 플러그인은 `jacocoTestReport`라는 태스크가 존재합니다. 이 태스크는 리포트를 읽을 수 있는 형태로 출력해주는 역할을 합니다.

이제 테스트가 실행되고 나면 아래와 같이 .html, .xml 파일을 얻을 수 있습니다.

![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/529ace70-6bb7-4d3f-98cb-57e709cfebee)

> .csv 파일도 얻을 수 있습니다.

이제 직접 .html 파일을 열어 확인해보면 아래와 같이 커버리지가 측정된 모습을 확인할 수 있습니다.

![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/d473bc2f-cc6f-4551-8ebd-94d56acbc8a9)

## Github actions를 통한 커비리지 리포트 생성
이제 jacoco를 통한 코드 커버리지를 알 수 있습니다. 그런데 PR마다 커버리지가 어느정도 되는지 알고 싶어 아래와 같이 github actions를 통해 커버리지 측정 결과를 PR에 코멘트 형식으로 달도록 설정했습니다.
```yaml
      # 테스트 커버리지를 PR에 코멘트로 등록합니다
      - name: Comment test coverage on PR
        id: jacoco
        uses: madrapps/jacoco-report@v1.2
        with:
          title: 📝 테스트 커버리지 리포트
          paths: ${{ github.workspace }}/build/jacoco/index.xml
          token: ${{ secrets.PRIVATE_REPO_ACCESS_TOKEN }}
          min-coverage-overall: 50
          min-coverage-changed-files: 50
```
- min-coverage-overall
  - 프로젝트 전체 테스트커버리지에 대한 기준입니다.
- min-coverage-chaged-files
  - 변경이 일어난 파일의 테스트 커버리지에 대한 기준입니다.

## 결론
이번에 코드 커버리지를 측정하는 작업을 수행했습니다.
제가 생각하는 장점은 다음과 같습니다.
- 배포시 현재 우리의 테스트코드가 프로덕션 코드의 몇 퍼센트를 커버하고 있는지 알 수 있어 자신감(?)이 생기는 것 같습니다.
- 리팩토링할 때 테스트코드가 이 로직은 커버를 하고 있으니까 일단 해보자라는 마인드가 생겼습니다. 로직은 테스트코드가 검증하니까!