cmake_minimum_required(VERSION 3.15...3.31)

project(
  ${SKBUILD_PROJECT_NAME}
  VERSION ${SKBUILD_PROJECT_VERSION}
  LANGUAGES CXX)

set(PYBIND11_FINDPYTHON ON)
find_package(pybind11 CONFIG REQUIRED)

pybind11_add_module(
  _core
  MODULE
  src/main.cpp
  src/sources/YGValue.cpp
  src/sources/YGStyle.cpp
  src/sources/YGNodePrint.cpp
  src/sources/YGNode.cpp
  src/sources/YGLayout.cpp
  src/sources/YGEnums.cpp
  src/sources/YGConfig.cpp
  src/sources/Utils.cpp
  src/sources/Yoga.cpp
  src/sources/log.cpp
  src/sources/event/event.cpp
  src/sources/internal/experiments.cpp)

target_compile_features(_core PRIVATE cxx_std_17)

target_compile_definitions(_core PRIVATE VERSION_INFO=${PROJECT_VERSION})

install(TARGETS _core DESTINATION ${SKBUILD_PROJECT_NAME})
