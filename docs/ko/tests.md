# 고유한 ID로 테스트 작성하기

## 네이티브 프로젝트 검사

패키지 이름, 진입점과 의존성은 `jihoop.jihoop`에 그대로 둡니다.
일반적인 패키지는 별도 빌드 설정 없이 바로 실행할 수 있습니다.

```sh
jihoop init hello
cd hello
jbuild build
jbuild run
```

매니페스트 옆에 `build.jbuild`를 만들고 아래 내용을 저장하세요.

```text
group greeting "명령줄 인사" {
    test hello "기본 인사를 한 줄로 출력한다" {
        run stdout "Hello, jihoop!\n" stderr ""
    }
}
```

`jbuild test --list`는 `greeting/hello`라는 이름과 설명, 파일 위치를 보여줍니다.
`jbuild test --show greeting/hello`로 실제 확인 내용을 볼 수 있습니다.
`jbuild test greeting/hello`는 프로그램을 한 번 빌드하고 실행해 결과를 비교합니다.

테스트가 늘어나면 [tests/tables.jtest](../../tests/tables.jtest)처럼 관련 묶음을 주제별로
모으고 다음과 같이 등록하세요.

```text
include "tests/tables.jtest"
```

가져오는 파일에는 `group`을 작성합니다. `tests/`에 파일을 추가하기만 해서는
실행되지 않습니다. 이름은 영문자나 밑줄로 시작하고 영문자, 숫자, 밑줄과
붙임표를 쓸 수 있습니다. 이름을 일정하게 유지하고 설명에는 확인할 동작을
사람이 읽기 쉽게 적으세요. 설명은 한국어로 써도 됩니다.

## Script에서 표 사용하기

새 디렉터리의 `jihoop.jihoop`에 Script 진입점을 지정하세요.

```text
package "words" {
    entry "words.jhps"
}
```

`words.jhps`에 `println(join(args, "|"))`를 저장합니다.
다음 `build.jbuild`는 같은 명령을 서로 다른 입력으로 검사합니다. 각 행을 따로 실행할 수 있습니다.

```text
group arguments "단어 경계 유지" {
    each { run "${source}" args expect }
    case spaces "한 단어 안의 공백을 보존한다" "한 글" "two" stdout "한 글|two\n"
    case empty  "가운데 빈 인자를 보존한다" "a" "" "b" stdout "a||b\n"
}
```

```sh
jbuild run -- "한 글" two
jbuild test --show arguments/empty
jbuild test arguments/empty
jbuild test arguments
```

설명 다음의 첫 문자열이 `${source}`입니다. 경로, 값 또는 코드가 될 수 있습니다.
`args`는 나머지 인자를 원래대로 붙입니다. `write "${tmp}/input" source`는 첫
문자열을 그대로 파일에 씁니다. `expect`가 붙은 명령에 행의 입력과 기대 결과를
적용합니다. 표에서는 기본값이 **종료 코드 0, 빈 표준 출력과 빈 표준 오류**입니다.
