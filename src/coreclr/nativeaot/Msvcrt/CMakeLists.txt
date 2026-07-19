project(msvcrt)

# The import libraries must use the *target* architecture.  NativeAOT builds
# x86 on an x64 host, so selecting by host architecture produces x64 import
# libraries in the win-x86 SDK.
if (CLR_CMAKE_TARGET_ARCH_ARM64)
  set(LIB_MACHINE_FLAG arm64)
  set(MATH_DEF_ARCH arm64)
elseif (CLR_CMAKE_TARGET_ARCH_I386)
  set(LIB_MACHINE_FLAG x86)
  # The x64 definition set contains the x86 CRT exports. lib.exe applies the
  # required x86 name decoration while producing the import library.
  set(MATH_DEF_ARCH x64)
elseif (CLR_CMAKE_TARGET_ARCH_AMD64)
  set(LIB_MACHINE_FLAG x64)
  set(MATH_DEF_ARCH x64)
else()
  message(FATAL_ERROR "Unsupported Windows NativeAOT target architecture")
endif()

add_custom_command(
  OUTPUT combase.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/combase.def /out:combase.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/combase.def
  VERBATIM)
add_custom_target(combaselib ALL
    DEPENDS combase.lib
    VERBATIM)
add_dependencies(nativeaot combaselib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/combase.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-conio-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-conio-l1-1-0.def /out:api-ms-win-crt-conio-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-conio-l1-1-0.def
  VERBATIM)
add_custom_target(coniolib ALL
    DEPENDS api-ms-win-crt-conio-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot coniolib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-conio-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-convert-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-convert-l1-1-0.def /out:api-ms-win-crt-convert-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-convert-l1-1-0.def
  VERBATIM)
add_custom_target(convertlib ALL
    DEPENDS api-ms-win-crt-convert-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot convertlib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-convert-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-environment-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-environment-l1-1-0.def /out:api-ms-win-crt-environment-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-environment-l1-1-0.def
  VERBATIM)
add_custom_target(environmentlib ALL
    DEPENDS api-ms-win-crt-environment-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot environmentlib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-environment-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-filesystem-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-filesystem-l1-1-0.def /out:api-ms-win-crt-filesystem-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-filesystem-l1-1-0.def
  VERBATIM)
add_custom_target(filesystemlib ALL
    DEPENDS api-ms-win-crt-filesystem-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot filesystemlib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-filesystem-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-heap-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-heap-l1-1-0.def /out:api-ms-win-crt-heap-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-heap-l1-1-0.def
  VERBATIM)
add_custom_target(heaplib ALL
    DEPENDS api-ms-win-crt-heap-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot heaplib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-heap-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-locale-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-locale-l1-1-0.def /out:api-ms-win-crt-locale-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-locale-l1-1-0.def
  VERBATIM)
add_custom_target(localelib ALL
    DEPENDS api-ms-win-crt-locale-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot localelib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-locale-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-multibyte-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-multibyte-l1-1-0.def /out:api-ms-win-crt-multibyte-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-multibyte-l1-1-0.def
  VERBATIM)
add_custom_target(multibytelib ALL
    DEPENDS api-ms-win-crt-multibyte-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot multibytelib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-multibyte-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-process-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-process-l1-1-0.def /out:api-ms-win-crt-process-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-process-l1-1-0.def
  VERBATIM)
add_custom_target(processlib ALL
    DEPENDS api-ms-win-crt-process-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot processlib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-process-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-runtime-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-runtime-l1-1-0.def /out:api-ms-win-crt-runtime-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-runtime-l1-1-0.def
  VERBATIM)
add_custom_target(runtimelib ALL
    DEPENDS api-ms-win-crt-runtime-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot runtimelib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-runtime-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-stdio-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-stdio-l1-1-0.def /out:api-ms-win-crt-stdio-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-stdio-l1-1-0.def
  VERBATIM)
add_custom_target(stdiolib ALL
    DEPENDS api-ms-win-crt-stdio-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot stdiolib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-stdio-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-string-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-string-l1-1-0.def /out:api-ms-win-crt-string-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-string-l1-1-0.def
  VERBATIM)
add_custom_target(stringlib ALL
    DEPENDS api-ms-win-crt-string-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot stringlib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-string-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-time-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-time-l1-1-0.def /out:api-ms-win-crt-time-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-time-l1-1-0.def
  VERBATIM)
add_custom_target(timelib ALL
    DEPENDS api-ms-win-crt-time-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot timelib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-time-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-utility-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-utility-l1-1-0.def /out:api-ms-win-crt-utility-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/api-ms-win-crt-utility-l1-1-0.def
  VERBATIM)
add_custom_target(utilitylib ALL
    DEPENDS api-ms-win-crt-utility-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot utilitylib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-utility-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)

add_custom_command(
  OUTPUT api-ms-win-crt-math-l1-1-0.lib
  COMMAND lib.exe /machine:${LIB_MACHINE_FLAG} /def:${CMAKE_CURRENT_SOURCE_DIR}/${MATH_DEF_ARCH}/api-ms-win-crt-math-l1-1-0.def /out:api-ms-win-crt-math-l1-1-0.lib
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/${MATH_DEF_ARCH}/api-ms-win-crt-math-l1-1-0.def
  VERBATIM)
add_custom_target(mathlib ALL
    DEPENDS api-ms-win-crt-math-l1-1-0.lib
    VERBATIM)
add_dependencies(nativeaot mathlib)
install (FILES ${CMAKE_CURRENT_BINARY_DIR}/api-ms-win-crt-math-l1-1-0.lib DESTINATION aotsdk COMPONENT nativeaot)
