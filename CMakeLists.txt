cmake_minimum_required(VERSION 4.1)
project(FutureValueCalculator)

set(CMAKE_CXX_STANDARD 20)

add_executable(FutureValueCalculator main.cpp interface.cpp FutureValue.cpp
        DoubleMoney.cpp)


