cmake_minimum_required(VERSION 3.20)
project(CppActorCore LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(cpp_actor_core src/actor_runtime.cpp)
add_library(cpp_actor_core::cpp_actor_core ALIAS cpp_actor_core)
target_include_directories(cpp_actor_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_compile_options(cpp_actor_core PRIVATE -Wall -Wextra -Wpedantic)

if(CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
  enable_testing()
  add_executable(actor_runtime_tests tests/actor_runtime_tests.cpp)
  target_link_libraries(actor_runtime_tests PRIVATE cpp_actor_core::cpp_actor_core)
  target_compile_options(actor_runtime_tests PRIVATE -Wall -Wextra -Wpedantic)
  add_test(NAME actor_runtime_tests COMMAND actor_runtime_tests)
endif()
