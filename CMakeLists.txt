cmake_minimum_required(VERSION 3.28)
project(ds-myprice-intelligence LANGUAGES CXX)
set(CMAKE_CXX_LANGUAGES 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)
add_subdirectory(apps)
add_subdirectory(packages)

set(DUCKDB_ROOT "$ENV{HOME}/.local/opt/duckdb/current" CACHE PATH "DuckDB install prefix")

find_path(DUCKDB_INCLUDE_DIR
        NAMES duckdb.h
        HINTS "${DUCKDB_ROOT}/include"
        REQUIRED
)

find_library(DUCKDB_LIBRARY
        NAMES duckdb
        HINTS "${DUCKDB_ROOT}/lib"
        REQUIRED
)

if(NOT TARGET DuckDB::DuckDB)
    add_library(DuckDB::DuckDB UNKNOWN IMPORTED)
    set_target_properties(DuckDB::DuckDB PROPERTIES
            IMPORTED_LOCATION "${DUCKDB_LIBRARY}"
            INTERFACE_INCLUDE_DIRECTORIES "${DUCKDB_INCLUDE_DIR}"
    )
endif()