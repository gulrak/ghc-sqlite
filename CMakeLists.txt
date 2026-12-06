cmake_minimum_required(VERSION 3.21)
if(POLICY CMP0077)
    cmake_policy(SET CMP0077 NEW)
endif()
project(ghc-sqlite VERSION 1.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED YES)

include(FetchContent)

option(GHC_SQLITE_BUILD_TESTS "Build the tests (needs Catch2, fetched if necessary)" ${PROJECT_IS_TOP_LEVEL})

# The SQLite amalgamation as its own target, so users of ghc::sqlite can also use the C API (<sqlite3.h>).
find_package(Threads REQUIRED)
add_library(ghc-sqlite3 STATIC src/sqlite3/sqlite3.c src/sqlite3/sqlite3.h src/sqlite3/sqlite3ext.h)
target_include_directories(ghc-sqlite3 PUBLIC src/sqlite3)
target_link_libraries(ghc-sqlite3 PUBLIC Threads::Threads ${CMAKE_DL_LIBS})
add_library(ghc::sqlite3 ALIAS ghc-sqlite3)

add_library(ghc-sqlite-static STATIC src/sqlite.cpp include/ghc/sqlite.hpp)
target_compile_features(ghc-sqlite-static PUBLIC cxx_std_20)
target_include_directories(ghc-sqlite-static PUBLIC include)
target_link_libraries(ghc-sqlite-static PUBLIC ghc::sqlite3)
add_library(ghc::sqlite ALIAS ghc-sqlite-static)

if(GHC_SQLITE_BUILD_TESTS)
    include(CTest)
    enable_testing()
    add_subdirectory(test)
endif()
