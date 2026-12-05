cmake_minimum_required(VERSION 3.21)
project(GDVersusMod)

# This is a starter scaffold. Configure with a compatible Geode SDK/toolchain.
add_library(${PROJECT_NAME} SHARED
    src/main.cpp
)
