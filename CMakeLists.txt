cmake_minimum_required(VERSION 3.20)
project(vortex_injector CXX)
set(CMAKE_CXX_STANDARD 20)

add_subdirectory(vendor/minhook)
add_subdirectory(injector)
add_subdirectory(payload)
