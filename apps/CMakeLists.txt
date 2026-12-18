cmake_minimum_required(VERSION 3.28)
project(cli/src LANGUAGES CXX)
add_executable(cli cli/src/main.cpp)
target_compile_features(cli PRIVATE cxx_std_26)


