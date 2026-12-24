# 공통 준비 작업, 명령과 기대 결과

## 성공과 실패 비교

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

## 인자와 결과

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
