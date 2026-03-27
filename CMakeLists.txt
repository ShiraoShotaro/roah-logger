cmake_minimum_required(VERSION 3.30)

project(roah-logger
    VERSION
        1.0.0
    DESCRIPTION
        "Roah Logger Utility (spdlog wrapper)"
    LANGUAGES
        CXX
)

add_compile_options(
    "$<$<CXX_COMPILER_ID:MSVC>:/utf-8>"
    "$<$<CXX_COMPILER_ID:MSVC>:/EHsc>"
    "$<$<CXX_COMPILER_ID:MSVC>:/MP>"
    "$<$<CXX_COMPILER_ID:MSVC>:/W4>"
    "$<$<CXX_COMPILER_ID:MSVC>:/WX>"

    "$<$<CXX_COMPILER_ID:GNU>:-Wall>"
    "$<$<CXX_COMPILER_ID:GNU>:-Wextra>"
    "$<$<CXX_COMPILER_ID:GNU>:-Werror>"
)
add_compile_definitions(
    "$<$<CXX_COMPILER_ID:MSVC>:NOMINMAX>"
    "$<$<CXX_COMPILER_ID:MSVC>:WIN32_LEAN_AND_MEAN>"
)

find_package(spdlog REQUIRED)

# --- LIBRARY ---
add_library(roah-logger)
set_target_properties(roah-logger
    PROPERTIES
        CXX_STANDARD 20
        CXX_STANDARD_REQUIRED ON
        CXX_EXTENSIONS OFF
)
target_sources(roah-logger
    PRIVATE
        src/logger.cpp

    PUBLIC
        FILE_SET
            HEADERS
        TYPE
            HEADERS
        BASE_DIRS
            include
        FILES
            include/roah/logger.hpp
)
target_link_libraries(roah-logger
    PRIVATE
        spdlog::spdlog
)
target_compile_definitions(roah-logger
    PUBLIC
        "$<$<CONFIG:Debug>:ROAH_DEBUG>"
)
install(
    TARGETS roah-logger
    EXPORT ${CMAKE_PROJECT_NAME}-export
    FILE_SET HEADERS
)

# --- INSTALL ---
install (
    EXPORT
        ${CMAKE_PROJECT_NAME}-export
    FILE
        ${CMAKE_PROJECT_NAME}Targets.cmake
    DESTINATION
        lib/cmake/${CMAKE_PROJECT_NAME}
    NAMESPACE
        ${CMAKE_PROJECT_NAME}::
    EXPORT_LINK_INTERFACE_LIBRARIES
)

include(CMakePackageConfigHelpers)
configure_package_config_file(
    "cmake/Config.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/${CMAKE_PROJECT_NAME}Config.cmake"
    INSTALL_DESTINATION
        "lib/cmake/${CMAKE_PROJECT_NAME}"
    NO_SET_AND_CHECK_MACRO
)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/${CMAKE_PROJECT_NAME}ConfigVersion.cmake"
    VERSION
        "${CMAKE_PROJECT_VERSION_MAJOR}.${CMAKE_PROJECT_VERSION_MINOR}.${CMAKE_PROJECT_VERSION_PATCH}"
    COMPATIBILITY
        AnyNewerVersion
)

install(
    FILES
        "${CMAKE_CURRENT_BINARY_DIR}/${CMAKE_PROJECT_NAME}Config.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/${CMAKE_PROJECT_NAME}ConfigVersion.cmake"
    DESTINATION
        "lib/cmake/${CMAKE_PROJECT_NAME}"
)
