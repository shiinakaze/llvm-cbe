cmake_minimum_required(VERSION 3.10)
project(llvm-cbe)

find_package(LLVM REQUIRED CONFIG)

# 引入 LLVM 内部 CMake 模块（提供 add_llvm_target 等宏）
list(APPEND CMAKE_MODULE_PATH "${LLVM_DIR}")
include(AddLLVM)
include(HandleLLVMOptions)

include_directories(${LLVM_INCLUDE_DIRS})
add_definitions(${LLVM_DEFINITIONS})

# LLVM 4.0.1 libraries were compiled with old GCC C++11 ABI and no RTTI.
# GCC 5+ defaults to new ABI, so we must use the old ABI for compatibility.
add_definitions(-D_GLIBCXX_USE_CXX11_ABI=0)
add_compile_options(-fno-rtti)

add_subdirectory(lib)
add_subdirectory(tools)
