cmake_minimum_required(VERSION 3.28)
project(example LANGUAGES CXX)

set(Python_FIND_VIRTUALENV ONLY)
add_subdirectory(extern/pybind11)

pybind11_add_module(example example.cpp)
install(TARGETS example DESTINATION cmake_example_minimal)
