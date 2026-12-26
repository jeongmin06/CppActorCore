# CppActorCore

C++20 Actor 메일박스와 Worker 스케줄러의 작은 독립 라이브러리다. 같은 Actor의 메시지는 FIFO로 하나씩 실행하고, 여러 Actor는 Worker에서 병렬 처리할 수 있다. 결과·예외·취소는 `std::future`로 호출자에게 전달한다.

이 저장소에는 게임 규칙, HTTP 서버, JSON 저장이 들어있지 않다. DefenseGame은 이 라이브러리의 소비자다.

## 학습 입구

[공개 학습 입구](index.html)는 24단원·240문항 비공개 HTML 학습 파일의 위치와 아이패드 다운로드 방법을 안내한다. 이론·문제·해설은 비공개 `DefenseGame-Docs`에만 있다.

## 빌드와 테스트

Apple Clang과 Xcode Command Line Tools만 설치된 macOS에서는 다음 명령으로 테스트할 수 있다.

```sh
mkdir -p /tmp/cpp-actor-core
clang++ -std=c++20 -Wall -Wextra -Wpedantic -pthread \
  -I include src/actor_runtime.cpp tests/actor_runtime_tests.cpp \
  -o /tmp/cpp-actor-core/actor_runtime_tests
/tmp/cpp-actor-core/actor_runtime_tests
```

CMake가 있으면 다음 명령을 사용할 수 있다.

```sh
cmake -S . -B /tmp/cpp-actor-core/build
cmake --build /tmp/cpp-actor-core/build
ctest --test-dir /tmp/cpp-actor-core/build --output-on-failure
```

다른 CMake 프로젝트에서는 `FetchContent`로 특정 커밋을 고정하고 `cpp_actor_core::cpp_actor_core` target에 링크할 수 있다.

## 수명과 취소

`ActorRuntime`이 Worker와 준비 큐를 소유한다. `create_actor()`가 메일박스를 만들고 `ask()`가 액션을 게시한다. 요청이 취소되면 future는 `ActorCancelled`로 완료될 수 있지만, 실행 중인 액션이 실제로 반환하기 전까지 같은 Actor의 다음 액션은 시작하지 않는다. 액션은 `CancellationToken::cancelled()`를 협력적으로 확인해야 한다.

긴 파일·네트워크 I/O를 Actor Worker에서 동기적으로 실행하지 않는다. 이 라이브러리는 현재 Actor 실행 기반이며 비동기 I/O 통합은 소비자 서버가 별도로 설계해야 한다.
