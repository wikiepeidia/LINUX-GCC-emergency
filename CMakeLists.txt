cmake_minimum_required(VERSION 3.5)

project(QtTest)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_executable(QtTest main.cpp mainwindow.cpp)
target_link_libraries(QtTest Qt5::Widgets)
