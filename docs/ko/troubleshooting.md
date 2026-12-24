# 문제 해결

## 새 테스트가 목록에 없을 때

`build.jbuild`에 `include "tests/topic.jtest"`로 그룹 파일을 등록하세요. 해당 프로젝트에서 `jbuild test --list`를 실행하고 그룹과 사례 ID를 정확히 복사하세요.

## 다른 컴파일러가 실행될 때

`JIHOOP`에 컴파일러의 절대 경로를 지정하세요. `jihoop.lock`의 패키지 리비전을 찾을 수 있도록 이웃한 Jihoop 저장소의 이력을 유지하세요.

[jbuild 빌드와 테스트 선택](start.md) · [참고 문서](https://github.com/jihoop-lang/jbuild/blob/main/README.ko.md)
