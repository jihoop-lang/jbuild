# 빌드, 실행과 추가 작업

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

## 작업 이름 지정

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

## 변수와 경로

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
