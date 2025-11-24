cmake_minimum_required(VERSION 3.22)

set(THIS_PROJECT_NAME "handcrafted_threads")

project(${THIS_PROJECT_NAME} LANGUAGES C)

file(GLOB_RECURSE SRC CONFIGURE_DEPENDS app-native/*.c)

include_directories("../../../include")

add_library(${THIS_PROJECT_NAME} SHARED ${SRC})

set_target_properties(${THIS_PROJECT_NAME} PROPERTIES PREFIX "" OUTPUT_NAME "threads")

if (WIN32)

elseif (APPLE)
    target_compile_options(${THIS_PROJECT_NAME} PUBLIC -fPIC -fno-rtti -fno-exceptions)
elseif (UNIX)
    target_compile_options(${THIS_PROJECT_NAME} PUBLIC -fPIC -fno-rtti -fno-exceptions)
endif ()

if(MSVC)
    set(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} /Od")
    set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} /O2 /MT")
else()
    set(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} -O0")
    set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} -O3")
endif()

set(CMAKE_SKIP_RPATH ON)

if (WIN32)
    set_target_properties(${THIS_PROJECT_NAME} PROPERTIES LIBRARY_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/native/windows-amd64")
elseif (APPLE)
    set_target_properties(${THIS_PROJECT_NAME} PROPERTIES LIBRARY_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/native/macos")
elseif (UNIX)
    set_target_properties(${THIS_PROJECT_NAME} PROPERTIES LIBRARY_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/native/linux-amd64")
endif ()