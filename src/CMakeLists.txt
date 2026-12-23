cmake_minimum_required(VERSION 4.0)

project("Red Eclipse" LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_C_FLAGS "-fomit-frame-pointer")
set(CMAKE_CXX_FLAGS "-fomit-frame-pointer -ffast-math -fno-finite-math-only -Wall -fsigned-char -fno-exceptions -fno-rtti -Wno-invalid-offsetof")

find_package(PkgConfig REQUIRED)
pkg_check_modules(DEPS REQUIRED IMPORTED_TARGET zlib sdl2 SDL2_image openal sndfile gl libenet mbedtls)

file(GLOB CLIENT_SOURCES engine/*.cpp master/*.cpp game/*.cpp shared/*.cpp)
list(REMOVE_ITEM CLIENT_SOURCES shared/genkey.cpp shared/pch.cpp shared/tessfont.cpp)
add_executable(client ${CLIENT_SOURCES})

target_include_directories(client PRIVATE engine master game shared)

target_link_libraries(client PRIVATE PkgConfig::DEPS)
