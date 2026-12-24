# 테스트 찾기와 선택

## 명령어 목록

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

## 여러 저장소에서 실행하기

작업 공간에서는 상위 계획에 `member shell "../jsh"`처럼 등록합니다.
끝에 `optional`을 붙이면 해당 디렉터리가 없을 때 건너뜁니다. Jihoop 프로젝트
루트에서는 `.github/build.jbuild`를 읽습니다. `jbuild test jsh`로 저장소를,
`jbuild test jsh:terminal/editing`으로 한 항목을 선택하세요. `jbuild test :cross`는
모든 저장소의 `cross` 묶음을 실행합니다. `jbuild -C jsh test terminal/editing`도 가능합니다.
