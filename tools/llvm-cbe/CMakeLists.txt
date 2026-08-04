# Support plugins.
set(LLVM_NO_DEAD_STRIP 1)

add_executable(llvm-cbe
  llvm-cbe.cpp
  )

# Directly link against LLVM libraries (excluding LTO, lld, LineEditor, TableGen)
file(GLOB llvm_libs "${LLVM_LIBRARY_DIRS}/libLLVM*.a")
list(FILTER llvm_libs EXCLUDE REGEX "libLLVMLineEditor|libLLVMLTO|libLTO|libLLVMTableGen")

target_link_libraries(llvm-cbe
  LLVMCBackendInfo
  LLVMCBackendCodeGen
  "-Wl,--allow-multiple-definition"
  "-Wl,--whole-archive"
  "-Wl,--start-group"
  ${llvm_libs}
  "-Wl,--end-group"
  "-Wl,--no-whole-archive"
  pthread
  dl
  z
  "-ltinfo"
  "-lncurses"
  )

export_executable_symbols(llvm-cbe)
