# jbuild 빌드와 테스트 선택

Git과 gzip, 셸 도구가 있는 x86-64 또는 AArch64 리눅스의 빈 디렉터리에서 시작하세요. 두 저장소는 같은 상위 디렉터리에 둡니다.

```sh
git clone https://github.com/jihoop-lang/jihoop.git
git clone https://github.com/jihoop-lang/jbuild.git
./jbuild/bootstrap
export PATH="$PWD/jbuild/out:$PWD/jihoop/out:$PATH"
jbuild --version
jbuild -C jbuild test --list
```

`jbuild -C jbuild test --show catalog/single`로 내용을 살펴보세요. Jihoop Script를 설치한 뒤 `jbuild -C jbuild test catalog/single`을 실행하면 선택한 사례 하나만 실행됩니다. `--groups`로 전체 그룹을 확인하세요.

[문제 해결](troubleshooting.md)
