cmake_minimum_required(VERSION 3.16)
project(HelloWorld LANGUAGES CXX)

add_executable(hello_world src/main.cpp)
target_compile_features(hello_world PRIVATE cxx_std_20)
set_target_properties(hello_world PROPERTIES CXX_EXTENSIONS OFF)
