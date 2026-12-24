cmake_minimum_required(VERSION 4.0)

project("Red Eclipse" LANGUAGES CXX)

set(CMAKE_CXX_FLAGS "-fomit-frame-pointer -ffast-math -fno-finite-math-only -Wall -fsigned-char -fno-exceptions -fno-rtti -Wno-invalid-offsetof -std=c++17")

find_package(PkgConfig REQUIRED)
pkg_check_modules(DEPS REQUIRED IMPORTED_TARGET zlib sdl2 SDL2_image openal sndfile gl libenet mbedtls mbedx509 mbedcrypto md4c entity)

file(GLOB CLIENT_SOURCES engine/*.cpp master/*.cpp game/*.cpp shared/*.cpp)
file(GLOB EXCLUDED_SOURCES shared/genkey.cpp shared/pch.cpp shared/tessfont.cpp)
list(REMOVE_ITEM CLIENT_SOURCES ${EXCLUDED_SOURCES})
add_executable(client ${CLIENT_SOURCES})

target_include_directories(client PRIVATE engine master game shared)

target_link_libraries(client PRIVATE PkgConfig::DEPS)
