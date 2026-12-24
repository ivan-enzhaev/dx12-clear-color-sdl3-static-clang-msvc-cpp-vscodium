cmake_minimum_required(VERSION 3.29)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

project(dx12-clear-color-sdl3-static-clang-msvc-cpp-vscodium LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded")

set(SDL3_PATH "C:/libs/sdl3-3.4.22-clang-msvc" CACHE PATH "Path to static SDL3 installation")
list(APPEND CMAKE_PREFIX_PATH "${SDL3_PATH}")

find_package(SDL3 REQUIRED CONFIG)

set(APP_TARGET app)

set(PROJECT_SOURCES
    src/main.cpp
)

add_executable(${APP_TARGET} ${PROJECT_SOURCES})

set_target_properties(${APP_TARGET} PROPERTIES
    LINKER_TYPE LLD
)

if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
    set_target_properties(${APP_TARGET} PROPERTIES
        WIN32_EXECUTABLE TRUE
    )
endif()

target_link_libraries(${APP_TARGET} PRIVATE
    SDL3::SDL3-static
    d3d12
    dxgi
    dxguid
)
