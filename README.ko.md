# jbuild

> **보관된 저장소입니다.** [Jihoop의 main 브랜치](https://github.com/jihoop-lang/jihoop)를
> 빌드하고 `jihoop build`, `jihoop test`, `jihoop ci`를 사용하세요.
> [빌드와 CI](https://github.com/jihoop-lang/jihoop/blob/main/docs/ko/tasks.md),
> [테스트 작성법](https://github.com/jihoop-lang/jihoop/blob/main/docs/ko/testing.md)을 참고해 프로젝트를 옮길 수 있습니다.
> 아래 내용은 마지막 독립 버전을 설명합니다.

[사용 설명서](https://jihoop-lang.github.io/jbuild/ko/) · [English](README.md) · [Jihoop 프로젝트](https://jihoop-lang.github.io/ko/)

[Jihoop](https://github.com/jihoop-lang/jihoop)과
[Jihoop Script](https://github.com/jihoop-lang/jihoop-script) 프로젝트를 빌드하고
실행합니다. 테스트 목록과 실제 내용을 읽은 뒤 한 항목, 묶음 또는 전체를 검사할 수 있습니다.

```sh
jbuild test --groups
jbuild test --list
jbuild test --show catalog/single
jbuild test catalog/single
jbuild test catalog
jbuild test
jbuild test --all
```

위 명령은 [jbuild 자체 테스트 계획](build.jbuild)에서 실행할 수 있습니다.
목록과 정의를 볼 때는 선언만 읽습니다. 빌드 전에도 사용할 수 있으며
스크립트 실행, 의존성 다운로드, 출력 디렉터리 생성은 일어나지 않습니다.

## 처음 설치하기

Apple Silicon macOS와 Windows x64에서는 [릴리스](https://github.com/jihoop-lang/jbuild/releases)의 호스트용 압축 파일을 풀고 `bin`을 `PATH`에 추가하세요. 네이티브 빌드에는 Jihoop도 필요합니다.

Linux x86-64 또는 AArch64에서 Git, gzip과 기본 셸 도구를 준비하세요.
잠금 파일에 기록된 버전을 가져올 수 있게 두 저장소의 전체 이력을 받습니다.

```sh
git clone https://github.com/jihoop-lang/jihoop.git
git clone https://github.com/jihoop-lang/jbuild.git
./jbuild/bootstrap
export PATH="$PWD/jbuild/out:$PWD/jihoop/out:$PATH"
jbuild --version
jbuild -C jbuild test --list
```

[bootstrap](bootstrap)은 이웃한 Jihoop 저장소의 네이티브 시드를 사용합니다.
[GitHub 액션](action.yml)은 모듈 시그니처와 네이티브 프로세스, 스레드, 터미널
공통 API를 지원하는 Jihoop 0.19.0을 사용합니다.
액션에는 Jihoop Script 0.5.0도 포함됩니다. `@std/testing.jhps`의
`check_image`로 Linux, macOS, Windows, WASI 실행 파일을 검사할 수 있습니다.
패키지 API의 커밋은 `jihoop.lock`에 따로 고정합니다.
설치한 컴파일러를 선택하려면 `JIHOOP`에 절대 경로를 지정하세요.
첫 빌드는 가능한 경우 [jihoop.lock](jihoop.lock)의 커밋을 로컬 이력에서 가져옵니다.
jbuild와 Jihoop 컴파일러는 Script 설치 없이 빌드할 수 있습니다.

Script 프로젝트와 jbuild 통합 검사에는 현재 버전의 Jihoop Script를 사용하세요.
두 저장소의 상위 디렉터리에서 다음 명령으로 준비할 수 있습니다.

```sh
git clone https://github.com/jihoop-lang/jihoop-script.git
jbuild -C jihoop-script build
export PATH="$PWD/jihoop-script/out:$PATH"
jbuild -C jbuild test
```

jpm과 Jihoop을 설치했다면 `jpm install ./jbuild`로 로컬 소스를 설치할 수 있습니다.
여러 저장소를 함께 빌드하는 방법과 선택 검사에 필요한 도구는
[작업 공간 안내서](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.ko.md)를 참고하세요.

## 첫 테스트 작성하기

패키지 이름, 진입점과 의존성은 `jihoop.jihoop`에 그대로 둡니다.
일반적인 패키지는 별도 빌드 설정 없이 바로 실행할 수 있습니다.

```sh
jihoop init hello
cd hello
jbuild check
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

테스트가 늘어나면 [tests/tables.jtest](tests/tables.jtest)처럼 관련 묶음을 주제별로
모으고 다음과 같이 등록하세요.

```text
include "tests/tables.jtest"
```

가져오는 파일에는 `group`을 작성합니다. `tests/`에 파일을 추가하기만 해서는
실행되지 않습니다. 이름은 영문자나 밑줄로 시작하고 영문자, 숫자, 밑줄과
붙임표를 쓸 수 있습니다. 이름을 일정하게 유지하고 설명에는 확인할 동작을
사람이 읽기 쉽게 적으세요. 설명은 한국어로 써도 됩니다.

## Script 예제를 표로 작성하기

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

## 검사 찾고 선택하기

| 명령 | 범위 |
| --- | --- |
| `jbuild test --groups` | 묶음별 설명, 개수, 반복 조건과 선택 여부 |
| `jbuild test --list [묶음]` | 선택 검사를 포함한 이름, 설명, 소스 위치 |
| `jbuild test --show 묶음/항목` | 준비할 빌드, 공통 명령과 해당 항목의 실제 내용 |
| `jbuild test --list --filter byte` | 이름이나 설명에서 문자열 검색. 영문 대소문자는 구분하지 않음 |
| `jbuild test --json` | 표의 입력과 기대 결과까지 포함한 JSON 목록 |
| `jbuild test 묶음 묶음/항목` | 지정한 항목을 중복 없이 선언 순서대로 실행 |
| `jbuild test` | 모든 기본 묶음 |
| `jbuild test --all` | `optional`로 표시한 묶음까지 전부 실행 |

`--filter 문자열`로 목록과 실행 범위를 좁히고 `-v`로 통과한 명령의 출력도 볼 수 있습니다.
잘못된 이름이 하나라도 있으면 시작 전에 알려 줍니다. 실행 중 실패하면 명령, 기대값과
실제 결과, 소스 위치를 표시하고 다음 항목으로 넘어갑니다. 마지막에 실패한 이름을
다시 모아 보여 주고 하나라도 실패하면 0이 아닌 종료 코드를 돌려줍니다.

작업 공간에서는 상위 계획에 `member shell "../jsh"`처럼 등록합니다.
끝에 `optional`을 붙이면 해당 디렉터리가 없을 때 건너뜁니다. Jihoop 프로젝트
루트에서는 `.github/build.jbuild`를 읽습니다. `jbuild test jsh`로 저장소를,
`jbuild test jsh:terminal/editing`으로 한 항목을 선택하세요. `jbuild test :cross`는
모든 저장소의 `cross` 묶음을 실행합니다. `jbuild -C jsh test terminal/editing`도 가능합니다.

## 검사 작성하기

```text
fixture clean {
    cwd "${tmp}"
    clearenv
    env "PATH" "/usr/bin:/bin"
}

group streams "입출력" {
    before { use clean }
    test echo "중간에 0이 있어도 끝까지 출력한다" {
        exec "cat" stdin "a\0b" stdout "a\0b" stderr "" timeout 5
    }
    test missing "없는 파일의 이름을 오류에 표시한다" {
        exec "cat" "missing" status 1 diagnostic "missing"
    }
}
```

- `run`은 프로젝트를 빌드해 실행합니다. `exec`에는 실행 파일과 인자를 각각 적습니다.
  두 명령 모두 셸 해석 없이 인자를 전달합니다. 기본 작업 위치는 프로젝트 루트입니다.
  `env`, `unset`, `clearenv`와 `cwd`는 같은 항목의 이후 단계에 적용합니다.
  `write`는 새 파일을 만듭니다.
- 일반 명령은 기본 종료 코드가 0이고 지정한 출력만 비교합니다.
  `stdout`과 `stderr`는 바이트 단위로 비교합니다. `contains`는 표준 출력에서,
  `diagnostic`은 표준 오류에서 일부 문자열을 찾습니다. `timeout`은 초 단위입니다.
  기본 표준 입력은 비어 있습니다. 수집하는 출력은 스트림마다 16 MiB까지 지원합니다.
- `before`는 **항목마다** 실행합니다. `fixture`와 `use`로 공통 준비 과정을 공유합니다.
  묶음 첫 줄에 `matrix "-O0" "-O3"`를 쓰면 각 조건마다 새 `${tmp}`와 `${variant}`로
  반복합니다. 모든 조건이 통과해야 해당 항목이 통과합니다.
- `native "tests/unit.jhp" "unicode" "-O3"`는 `pub fn unicode() -> i64`를
  가져와 호출합니다. 마지막 인자의 기본값은 `-O0`입니다.
  `script "assert(2 + 2 == 4)"`는 Jihoop Script 코드를 실행합니다.
  `prelude`로 공통 가져오기와 함수 정의를 공유할 수 있습니다. 재사용하는 도우미는
  `testing/`에 두고 무엇을 확인하는지는 항목 이름 가까이에 적으세요.
- 큰따옴표 안에서는 이스케이프를 쓸 수 있고 백틱 안에서는 원문을 유지합니다.
  백틱이 들어 있는 코드는 큰따옴표 세 개로 감싸세요. 구분 기호를 별도 줄에 놓으면
  닫는 쪽 들여쓰기만큼 공통 여백을 잘라냅니다. 주석은 `//`로 시작합니다.

## 빌드와 추가 작업

`jbuild check`는 빌드 작업이나 프로그램을 실행하지 않고 매니페스트에
지정한 진입점을 검사합니다. 매니페스트가 없어도 `jbuild check --offline demo.jhp`나
`jbuild check words.jhps`로 한 파일을 검사할 수 있습니다. 브라우저용 코드를
검사하려면 `--target wasm32`를 붙이세요. Jihoop 파일은 `--lib`로 라이브러리를
검사하거나 `--goals`로 각 증명 단계의 목표를 볼 수 있습니다. 흔한 오류에
한국어 도움말을 보려면 `--ko`를 붙이세요.

`jbuild build`는 개발용으로 매니페스트의 진입점을 `-O0`로 빌드합니다.
`jbuild run -- 인자 ...`는 호출한 디렉터리에서 결과를 실행합니다.
확장자에 따라 컴파일러를 선택합니다. `jbuild build file.jhp -o out/demo`,
`jbuild run file.jhps -- 인자`, `jbuild build --target wasm32` 또는
`jbuild build --offline -O0`처럼 파일이나 옵션을 지정하면 바로 컴파일러에
전달합니다. 단일 파일의 기본 결과는 `out/이름` 또는 `out/이름.wasm`입니다.

특별한 빌드 절차는 `build`로 정의합니다. `jbuild build --list`로 등록된 작업을 보고
`program "out/이름"`으로 실행 파일을 지정할 수 있습니다. 아래 작업은
`jbuild run report -- "two words"`로 실행합니다.

```text
target report "로컬 보고서를 생성한다" {
    needs build
    exec "${script}" "report.jhps" "${bin}" args
}
```

`needs 이름`으로 지정한 작업은 프로젝트 실행 중 한 번만 수행합니다.
`args`에 `--` 뒤의 인자가 들어갑니다. 컴파일러는 `JIHOOP`과 `JIHOOP_SCRIPT`,
이웃 저장소의 빌드 결과, `PATH` 순으로 찾습니다. 하위 매니페스트에서 고정한
Jihoop이 필요하면 `toolchain "compiler"`처럼 선언합니다. 잠금 파일에서 `${core}`를
찾습니다. `JIHOOP`을 따로 지정하지 않으면 Linux에서는 시드로, macOS와
Windows에서는 설치된 컴파일러로 `${jihoop}`을 빌드합니다. 컴파일러를
지정해도 직접 실행하는 네이티브 `check`, `build`, `run`은 `${core}/lib`를
사용합니다. `JIHOOP_LIB`로 바꿀 수 있습니다. `--offline`은 도구 모음의
의존성을 찾을 때도 적용됩니다.

경로, 인자와 환경 변수 값에 `${root}`, `${bin}`, `${tmp}`(개별 검사),
`${work}`(프로젝트 실행), `${variant}`, `${source}`, `${jihoop}`,
`${script}`, `${self}`, `${arch}`와 `${path}`를 쓸 수 있습니다.
`${target}`은 호스트의 전체 대상 이름(`aarch64-macos` 등),
`${arch}`는 소스 파일 접미사(`x86_64`, `aarch64`, `macos`, `windows`)입니다.
`${exe}`와 `${pathsep}`는 Windows에서 각각 `.exe`와 `;`, 다른 호스트에서는
빈 문자열과 `:`입니다. `${bin}`은 이미 실행 파일 확장자를 포함합니다.

`$$`는 달러 기호 하나입니다. 파일 내용, 표준 입력, 기대 결과와 Script 본문은
원문 그대로 사용합니다. 도우미는 `JBUILD`, `JBUILD_ROOT`, `JBUILD_TMP`를
읽을 수 있습니다. 실행을 마치면 임시 파일을 정리합니다. 계획에 로컬 명령을
쓸 수 있으므로 처음 보는 계획은 먼저 `--show`로 확인하세요.

## 프로그램 설치와 릴리스

`jpm install 이름 --source`는 jbuild에 현재 컴퓨터용 프로그램 하나를
빌드하도록 요청합니다. 설치할 파일을 직접 살펴보려면 프로젝트 루트에서
`jbuild stage --dest files`로 새 디렉터리를 만드세요. 두 경우 모두 `-O3`로
빌드하고 `out/`은 그대로 둡니다. `build.jbuild`, 테스트 계획과 테스트용
매니페스트를 읽지 않습니다. 개발에만 필요한 의존성은 `testing/jihoop.jihoop`
같은 별도 매니페스트에 둡니다. 컴파일러는 프로그램의 잠금 파일에 따라
의존성을 가져옵니다. 캐시만 쓰려면 `--offline`을 붙이세요.

기본 설치 파일은 `bin/이름`(Windows에서는 `bin/이름.exe`)과 `package.jbuild`입니다. 실행할 때 필요한 파일은
`release.jbuild`에 데이터로 선언합니다. 예를 들어 jterm은 컴파일에 쓴 gui와
같은 커밋의 글꼴을 포함합니다.

```text
tree "@gui/assets" "assets"
```

- `copy "registry.jpm" "bin/registry.jpm"`은 일반 파일 하나를, `tree`는
  디렉터리를 복사합니다. 원본 경로는 프로젝트 루트 또는 `@별칭/`으로 지정한
  의존성을 기준으로 하며 대상 경로는 설치 디렉터리를 기준으로 합니다.
  디렉터리는 합칠 수 있습니다. 링크와 파일 이름 충돌은 허용하지 않습니다.
- `manifest "compiler"`는 하위 매니페스트를 선택합니다.
  `version_file "bootstrap/VERSION"`은 한 줄짜리 버전 파일을 읽습니다.
  `stdlib "@jihoop/lib"`는 컴파일러에 맞는 표준 라이브러리를 고정합니다.
  `library "libmath"`는 jpm이 관리하는 라이브러리를 연결할 `lib/libmath` 자리를 남깁니다.
- `--name 이름`으로 명령 이름을 바꿉니다. `--entry 파일`로 기본 진입점과 다른
  프로그램을 선택하면 기본 프로그램의 리소스를 제외합니다. 컴파일러는
  `JIHOOP`, `JIHOOP_SCRIPT` 또는 `PATH`에서 찾습니다.

`jbuild release`와 `jbuild build --release`는 GitHub Actions의 버전 태그에서만
실행됩니다. 태그는 패키지 버전 앞에 `v`를 붙인 이름이어야 하며 체크아웃한
커밋이 이벤트의 커밋과 같아야 합니다. [릴리스 워크플로](.github/workflows/release.yml)는
[액션](action.yml)에 `release: 'true'`를 지정합니다. 테스트용 Script 런타임을
생략하고 같은 진입점을 Linux x86-64와 AArch64용으로 빌드합니다.
jbuild 0.2.0부터 지원하는 대상만 골라 `release.jbuild`에 추가할 수 있습니다.

```text
target "aarch64-macos"
target "x86_64-windows"
```

액션은 `out/release/이름-커밋-대상.tar.gz`마다 설치 정보, 실행 파일 형식과
`.sha256`을 확인한 뒤 GitHub Releases에 게시합니다. Linux의 대상 이름은
`x86_64-linux`와 `aarch64-linux`입니다. `jbuild test stage/checksum`은
작은 파일로 체크섬을 검증합니다. `stage --target`은 GitHub Actions에서
설치기를 만들 때만 쓸 수 있습니다.

[Apache-2.0](LICENSE)
