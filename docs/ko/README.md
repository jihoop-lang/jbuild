# jbuild

Jihoop 프로젝트를 빌드하고 테스트 계획에서 필요한 사례만 골라 실행하세요.

- [jbuild 설치](start.md)
- [예제 보기](#예제)

## 가이드

- [빌드와 실행](targets.md) ![](@/jihoop/computer.svg) 매니페스트로 시작해 인자를 받는 빌드 작업을 추가합니다.
- [테스트 작성](tests.md) ![](@/jihoop/typewriter.svg) 눈으로 확인할 결과를 적고 표의 각 행에 고유한 ID를 붙입니다.
- [테스트 선택](catalog.md) ![](@/jihoop/review.svg) 그룹 목록을 보고 실행할 내용을 확인한 뒤 조건에 맞는 사례만 실행합니다.

## 예제

목록 조회는 jbuild 저장소에서 실행하세요. 인사말 테스트는 새 hello 프로젝트에 작성합니다.

### 목록 조회

```sh
jbuild test --groups
jbuild test --list catalog
jbuild test --show catalog/single
```

위 명령은 선언만 읽습니다. [테스트 선택 →](catalog.md)

### 테스트 작성

```text
group greeting "Greetings" {
    test hello "Print one line" {
        run stdout "Hello, jihoop!\n" stderr ""
    }
}
```

매니페스트 옆의 `build.jbuild`에 저장하세요. [테스트 작성 →](tests.md)

### 한 사례 실행

```sh
jbuild test --show greeting/hello
jbuild test greeting/hello
```

실행할 명령과 기대하는 출력을 먼저 확인하세요. [테스트 작성 →](tests.md)

## 참고 자료

- [검사 문법](checks.md) 공통 준비 작업, 시간 제한, 빌드 옵션별 반복과 출력 검사를 설정합니다.
- [패키지 구성](install.md) 프로그램과 실행에 필요한 파일을 함께 준비합니다.
- [문제 해결](troubleshooting.md) 누락된 테스트와 컴파일러 경로를 확인합니다.
- [Folio](https://jihoop-lang.github.io/folio/ko/) 프로젝트의 한영 문서를 배포합니다.
- [GitHub ↗](https://github.com/jihoop-lang/jbuild) jbuild 소스 코드와 예제, 테스트 계획을 살펴보세요.
