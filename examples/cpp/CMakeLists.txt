cmake_minimum_required(VERSION 4.2)
project(bisection VERSION 0.1.0)

include(CTest)
enable_testing()

add_executable(bisection main.cpp)

set(CPACK_PROJECT_NAME ${PROJECT_NAME})
set(CPACK_PROJECT_VERSION ${PROJECT_VERSION})
include(CPack)
