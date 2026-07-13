cmake_minimum_required(VERSION 3.21)
if(POLICY CMP0077)
    cmake_policy(SET CMP0077 NEW)
endif()
project(ghc-sqlite VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED YES)

include(CheckIncludeFileCXX)
include(FetchContent)
include(CTest)
enable_testing()

option(USE_FMTLIB_POLYFILL "Use fmt instead of std::format" OFF)

set(_ghc_sqlite_use_fmtlib OFF)
if(NOT GHC_CUSTOM_LOGGER_PROVIDED)
    if(USE_FMTLIB_POLYFILL OR TARGET fmt::fmt)
        set(_ghc_sqlite_use_fmtlib ON)
    else()
        include(CheckCXXSourceCompiles)
        set(_fmt_test_source "
        #include <format>
        int main() {
          auto s = std::format(\"{} {}\", 1, 2);
          (void)s;
          return 0;
        }")
        check_cxx_source_compiles("${_fmt_test_source}" HAVE_WORKING_STD_FORMAT)

        if(NOT HAVE_WORKING_STD_FORMAT)
            message(STATUS "std::format not usable; enabling fmt polyfill")
            set(_ghc_sqlite_use_fmtlib ON)
        endif()
    endif()

    if(_ghc_sqlite_use_fmtlib AND NOT TARGET fmt::fmt)
        message(STATUS "Using fmt as the std::format polyfill")
        set(FMT_TEST OFF CACHE BOOL "Disable fmt tests" FORCE)
        FetchContent_Declare(
            fmt
            GIT_REPOSITORY  https://github.com/fmtlib/fmt.git
            GIT_TAG         11.2.0
            GIT_SHALLOW     TRUE
        )
        FetchContent_MakeAvailable(fmt)
    endif()
endif()

add_subdirectory(test)

add_library(ghc-sqlite-static STATIC src/sqlite.cpp include/ghc/sqlite.hpp src/sqlite3/sqlite3.c src/sqlite3/sqlite3.h src/sqlite3/sqlite3ext.h include/ghc/logger.hpp)
target_compile_features(ghc-sqlite-static PUBLIC cxx_std_20)
target_include_directories(ghc-sqlite-static PUBLIC include)
if(_ghc_sqlite_use_fmtlib)
    target_link_libraries(ghc-sqlite-static PUBLIC fmt::fmt)
    target_compile_definitions(ghc-sqlite-static PUBLIC USE_FMTLIB_POLYFILL)
endif()
if(GHC_CUSTOM_LOGGER_PROVIDED)
    target_compile_definitions(ghc-sqlite-static PUBLIC GHC_CUSTOM_LOGGER_PROVIDED=\"${GHC_CUSTOM_LOGGER_PROVIDED}\")
endif()
add_library(ghc::sqlite ALIAS ghc-sqlite-static)
