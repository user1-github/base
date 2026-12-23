cmake_minimum_required(VERSION 4.0)

project("Red Eclipse" LANGUAGES C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_C_FLAGS "-fomit-frame-pointer")
set(CMAKE_CXX_FLAGS "-fomit-frame-pointer -ffast-math -fno-finite-math-only -Wall -fsigned-char -fno-exceptions -fno-rtti -Wno-invalid-offsetof")

find_package(ZLIB REQUIRED)
find_package(SDL2 REQUIRED)
find_package(SDL2_image REQUIRED)
find_package(OpenAL REQUIRED)
find_package(SndFile REQUIRED)
find_package(OpenGL REQUIRED)
find_package(MbedTLS REQUIRED)

add_subdirectory(enet EXCLUDE_FROM_ALL)

file(GLOB CLIENT_SOURCES engine/*.cpp master/*.cpp game/*.cpp shared/*.cpp)
file(GLOB EXCLUDED_SOURCES shared/genkey.cpp shared/pch.cpp shared/tessfont.cpp)
list(REMOVE_ITEM CLIENT_SOURCES ${EXCLUDED_SOURCES})
add_executable(client ${CLIENT_SOURCES})

target_include_directories(client PRIVATE enet/include engine master game shared)

target_link_libraries(client PRIVATE ZLIB::ZLIB SDL2::SDL2 SDL2_image::SDL2_image OpenAL::OpenAL SndFile::sndfile OpenGL::OpenGL MbedTLS::mbedtls MbedTLS::mbedx509 MbedTLS::mbedcrypto enet rt)
