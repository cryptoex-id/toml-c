cmake_minimum_required(VERSION 3.23..3.31)
project(toml VERSION 1.0.0 LANGUAGES C)

add_library(${PROJECT_NAME} toml.c)
target_include_directories(${PROJECT_NAME} PUBLIC ${PROJECT_SOURCE_DIR})
target_compile_options(${PROJECT_NAME} PRIVATE -Wall -Wextra -Wimplicit-fallthrough)
target_compile_features(${PROJECT_NAME} PRIVATE c_std_99)
