# 설치 파일 구성하기

`jpm install 이름 --source`는 jbuild에 현재 컴퓨터용 프로그램 하나를
빌드하도록 요청합니다. 설치할 파일을 직접 살펴보려면 프로젝트 루트에서
`jbuild stage --dest files`로 새 디렉터리를 만드세요. 두 경우 모두 `-O3`로
빌드하고 `out/`은 그대로 둡니다. `build.jbuild`, 테스트 계획과 테스트용
매니페스트를 읽지 않습니다. 개발에만 필요한 의존성은 `testing/jihoop.jihoop`
같은 별도 매니페스트에 둡니다. 컴파일러는 프로그램의 잠금 파일에 따라
의존성을 가져옵니다. 캐시만 쓰려면 `--offline`을 붙이세요.

## 실행에 필요한 파일 포함하기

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

## 릴리스 태그

`jbuild release`와 `jbuild build --release`는 GitHub Actions의 버전 태그에서만
실행됩니다. 태그는 패키지 버전 앞에 `v`를 붙인 이름이어야 하며 체크아웃한
커밋이 이벤트의 커밋과 같아야 합니다. [릴리스 워크플로](../../.github/workflows/release.yml)는
[액션](../../action.yml)에 `release: 'true'`를 지정합니다. 테스트용 Script 런타임을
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

[Apache-2.0](../../LICENSE)
