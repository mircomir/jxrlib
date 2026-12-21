## CMake build for the JPEG XR Porting Kit (jxrlib)
##
## Copyright © 2026 Mirco Miranda
## SPDX-License-Identifier: BSD-2-Clause (same license as the jxrlib sources)
##
## The build layout follows the CMake files provided by the distros
## (Debian's usecmake.patch, Copyright Mathieu Malaterre <malat@debian.org>,
## and the vcpkg jxrlib port), which this file is intended to supersede.
##
## Transition build system alongside the Makefile. It produces the same
## artifacts:
##   - libjpegxr.{a|so}  codec (image/sys + image/decode + image/encode)
##   - libjxrglue.{a|so} glue + test library (jxrgluelib + jxrtestlib)
##   - JxrEncApp / JxrDecApp
##   - libjxr.pc (pkg-config)
## and, unlike the Makefile, also a CMake package (find_package(jxrlib)).
##
## The install layout follows the one used by the distro CMake builds
## (Debian, vcpkg): the public headers are installed flat into
## include/jxrlib. That is also the layout searched by the find modules
## of the consumers (e.g. KImageFormats' FindLibJXR.cmake:
## find_path NAMES JXRGlue.h PATH_SUFFIXES jxrlib).
##
## Note: do not use the same build directory for make and cmake.

cmake_minimum_required(VERSION 3.16)

## Default to Release when no build type is specified. This must happen
## before project(): with the MSVC compiler, project() pre-sets
## CMAKE_BUILD_TYPE to Debug for the single-config generators, which
## would otherwise survive a post-project check. An explicit
## -DCMAKE_BUILD_TYPE=... on the command line is honored.
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
    set(JXR_BUILD_TYPE_DEFAULTED 1)
endif()

## Version defined in the sources (same source of truth as the Makefile)
file(STRINGS jxrgluelib/JXRVersion.h JXR_VERSION_LINES
     REGEX "^#define[ \t]+JXR_VERSION_(MAJOR|MINOR|PATCH)[ \t]+[0-9]+$")
set(JXR_VERSION_MAJOR 0)
set(JXR_VERSION_MINOR 0)
set(JXR_VERSION_PATCH 0)
foreach(JXR_VERSION_LINE IN LISTS JXR_VERSION_LINES)
    string(REGEX MATCH "JXR_VERSION_(MAJOR|MINOR|PATCH)[ \t]+([0-9]+)" _ ${JXR_VERSION_LINE})
    set(JXR_VERSION_${CMAKE_MATCH_1} ${CMAKE_MATCH_2})
endforeach()

project(jxrlib
    VERSION ${JXR_VERSION_MAJOR}.${JXR_VERSION_MINOR}.${JXR_VERSION_PATCH}
    DESCRIPTION "A library for reading JPEG XR images."
    LANGUAGES C
)

## Default install prefix, as in the Makefile (DIR_INSTALL)
if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    set(CMAKE_INSTALL_PREFIX "/usr/lib/jxrlib-${PROJECT_VERSION}"
        CACHE PATH "Install prefix (Makefile: DIR_INSTALL)" FORCE)
endif()

## Persist the default in the cache so re-configures keep it (the MSVC
## pre-set would otherwise leave a stale Debug cache entry behind).
if(JXR_BUILD_TYPE_DEFAULTED)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

## Offer the build types in the CMake GUIs. Multi-config generators
## (Visual Studio) ignore CMAKE_BUILD_TYPE; build them with
## --config Release, or use a single-config generator such as Ninja.
set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS Debug Release RelWithDebInfo MinSizeRel)

##--------------------------------
##
## Options
##
## BUILD_SHARED_LIBS mirrors the Makefile variable SHARED (make SHARED=1).
option(BUILD_SHARED_LIBS "Build shared libraries (Makefile: SHARED=1)" OFF)

## The Makefile builds the command line tools unconditionally.
option(JXR_BUILD_APPS "Build the JxrEncApp and JxrDecApp tools" ON)

## The Makefile builds with -w (warnings suppressed); keep that as the
## transition default.
option(JXR_QUIET "Suppress compiler warnings (Makefile: -w)" ON)

## The Makefile honors BIG_ENDIAN=1; by default the endianness is
## auto-detected.
include(TestBigEndian)
test_big_endian(JXR_IS_BIG_ENDIAN)
option(BIG_ENDIAN "Build for a big-endian target (Makefile: BIG_ENDIAN=1)" ${JXR_IS_BIG_ENDIAN})

##--------------------------------
##
## Compile settings
##
## The Makefile compiles with -w; keep it by default during the transition.
if(JXR_QUIET AND CMAKE_C_COMPILER_ID MATCHES "^(GNU|Clang)$")
    add_compile_options(-w)
endif()

## NDEBUG follows the build type, as in the Makefile for optimized
## builds: it is defined for the release configurations (Release,
## RelWithDebInfo, MinSizeRel - the latter two via their standard flag
## sets) and not for Debug, where the assertions stay active. It is
## build-only: it is not part of the pkg-config Cflags nor of the
## exported CMake interface.
if(NOT MSVC)
    ## GCC/Clang ship Release as -O3; pin -O2, the conservative
    ## distro-standard level. MSVC Release is already /O2 /Ob2 /DNDEBUG.
    set(CMAKE_C_FLAGS_RELEASE "-O2 -DNDEBUG")
endif()

## Compile definitions shared by all the targets and carried by the
## consumers (same set as the pkg-config Cflags). __ANSI__ is only
## defined on non-Windows platforms (the Windows build uses the WIN32
## code path), as in the distro CMake builds.
set(JXR_DEFINITIONS DISABLE_PERF_MEASUREMENT)
if(NOT WIN32)
    list(PREPEND JXR_DEFINITIONS __ANSI__)
endif()
if(BIG_ENDIAN)
    list(APPEND JXR_DEFINITIONS _BIG__ENDIAN_)
endif()

##--------------------------------
##
## Install directories
##
## The variable names match the CMake files used by the distros (Debian
## rules, vcpkg port) so those keep working unchanged.
include(GNUInstallDirs)

if(NOT JXRLIB_INSTALL_BIN_DIR)
    set(JXRLIB_INSTALL_BIN_DIR ${CMAKE_INSTALL_BINDIR})
endif()
if(NOT JXRLIB_INSTALL_LIB_DIR)
    set(JXRLIB_INSTALL_LIB_DIR ${CMAKE_INSTALL_LIBDIR})
endif()
if(NOT JXRLIB_INSTALL_INCLUDE_DIR)
    set(JXRLIB_INSTALL_INCLUDE_DIR ${CMAKE_INSTALL_INCLUDEDIR}/jxrlib)
endif()

##--------------------------------
##
## JPEG XR library
##

add_library(jpegxr
    image/sys/adapthuff.c
    image/sys/image.c
    image/sys/strcodec.c
    image/sys/strPredQuant.c
    image/sys/strTransform.c
    image/sys/perfTimerANSI.c
    image/sys/memory_lim.c
    image/decode/decode.c
    image/decode/postprocess.c
    image/decode/segdec.c
    image/decode/strdec.c
    image/decode/strInvTransform.c
    image/decode/strPredQuantDec.c
    image/decode/JXRTranscode.c
    image/encode/encode.c
    image/encode/segenc.c
    image/encode/strenc.c
    image/encode/strFwdTransform.c
    image/encode/strPredQuantEnc.c
)

target_include_directories(jpegxr
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/common/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/image/sys>
        $<INSTALL_INTERFACE:${JXRLIB_INSTALL_INCLUDE_DIR}>
)
target_compile_definitions(jpegxr PUBLIC ${JXR_DEFINITIONS})
if(UNIX)
    target_link_libraries(jpegxr PUBLIC m)
endif()

##--------------------------------
##
## JPEG XR Glue library
##
## Note: the glue library also contains the sources of the test library
## (jxrtestlib), exactly as the Makefile and the distro builds do.

add_library(jxrglue
    jxrgluelib/JXRGlue.c
    jxrgluelib/JXRMeta.c
    jxrgluelib/JXRGluePFC.c
    jxrgluelib/JXRGlueJxr.c
    jxrtestlib/JXRTest.c
    jxrtestlib/JXRTestBmp.c
    jxrtestlib/JXRTestHdr.c
    jxrtestlib/JXRTestPnm.c
    jxrtestlib/JXRTestTif.c
    jxrtestlib/JXRTestYUV.c
)

target_include_directories(jxrglue
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/jxrgluelib>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/jxrtestlib>
        $<INSTALL_INTERFACE:${JXRLIB_INSTALL_INCLUDE_DIR}>
)
target_compile_definitions(jxrglue PUBLIC ${JXR_DEFINITIONS})
target_link_libraries(jxrglue PUBLIC jpegxr)

## Debian ABI (libjxr0t64): libjpegxr.so.0.<version>
if(BUILD_SHARED_LIBS)
    set_target_properties(jpegxr jxrglue PROPERTIES
        VERSION ${PROJECT_VERSION}
        SOVERSION 0
    )
endif()

## In-tree aliases
add_library(jxr::jpegxr ALIAS jpegxr)
add_library(jxr::jxrglue ALIAS jxrglue)

##--------------------------------
##
## Command line tools
##

if(JXR_BUILD_APPS)
    add_executable(JxrEncApp jxrencoderdecoder/JxrEncApp.c)
    add_executable(JxrDecApp jxrencoderdecoder/JxrDecApp.c)
    target_link_libraries(JxrEncApp PRIVATE jxrglue)
    target_link_libraries(JxrDecApp PRIVATE jxrglue)
endif()

##--------------------------------
##
## Install
##

install(TARGETS jpegxr jxrglue
    EXPORT jxrlibTargets
    RUNTIME DESTINATION ${JXRLIB_INSTALL_BIN_DIR}
    LIBRARY DESTINATION ${JXRLIB_INSTALL_LIB_DIR}
    ARCHIVE DESTINATION ${JXRLIB_INSTALL_LIB_DIR}
)

if(JXR_BUILD_APPS)
    install(TARGETS JxrEncApp JxrDecApp
        RUNTIME DESTINATION ${JXRLIB_INSTALL_BIN_DIR}
    )
endif()

## Public headers (flat layout, same set as the Debian/vcpkg packages)
install(FILES
    jxrgluelib/JXRGlue.h
    jxrgluelib/JXRMeta.h
    jxrgluelib/JXRVersion.h
    jxrtestlib/JXRTest.h
    image/sys/windowsmediaphoto.h
    DESTINATION ${JXRLIB_INSTALL_INCLUDE_DIR}
)
install(DIRECTORY common/include/
    DESTINATION ${JXRLIB_INSTALL_INCLUDE_DIR}
    FILES_MATCHING PATTERN "*.h"
)

## Documentation (Makefile: share/doc/jxr-VERSION)
install(DIRECTORY doc/
    DESTINATION share/doc/jxr-${PROJECT_VERSION}
)

## pkg-config file (same module name as the Makefile: libjxr)
if(IS_ABSOLUTE "${JXRLIB_INSTALL_LIB_DIR}")
    set(JXR_PC_LIBDIR ${JXRLIB_INSTALL_LIB_DIR})
else()
    set(JXR_PC_LIBDIR ${CMAKE_INSTALL_PREFIX}/${JXRLIB_INSTALL_LIB_DIR})
endif()

if(JXRLIB_INSTALL_INCLUDE_DIR STREQUAL "${CMAKE_INSTALL_INCLUDEDIR}/jxrlib")
    set(JXR_PC_CFLAGS_INCLUDE "-I\${includedir}/jxrlib")
elseif(IS_ABSOLUTE "${JXRLIB_INSTALL_INCLUDE_DIR}")
    set(JXR_PC_CFLAGS_INCLUDE "-I${JXRLIB_INSTALL_INCLUDE_DIR}")
else()
    set(JXR_PC_CFLAGS_INCLUDE "-I\${prefix}/${JXRLIB_INSTALL_INCLUDE_DIR}")
endif()

set(JXR_PC_CFLAGS_DEFINES "-DDISABLE_PERF_MEASUREMENT")
if(NOT WIN32)
    set(JXR_PC_CFLAGS_DEFINES "-D__ANSI__ ${JXR_PC_CFLAGS_DEFINES}")
endif()
if(BIG_ENDIAN)
    set(JXR_PC_CFLAGS_DEFINES "${JXR_PC_CFLAGS_DEFINES} -D_BIG__ENDIAN_")
endif()

configure_file(libjxr.pc.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/libjxr.pc
    @ONLY
)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/libjxr.pc
    DESTINATION ${JXRLIB_INSTALL_LIB_DIR}/pkgconfig
)

## CMake package (transition endpoint: find_package(jxrlib))
install(EXPORT jxrlibTargets
    FILE jxrlib-targets.cmake
    NAMESPACE jxr::
    DESTINATION ${JXRLIB_INSTALL_LIB_DIR}/cmake/jxrlib
)

include(CMakePackageConfigHelpers)
write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/jxrlib-config-version.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY AnyNewerVersion
)
configure_package_config_file(cmake/jxrlib-config.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/jxrlib-config.cmake
    INSTALL_DESTINATION ${JXRLIB_INSTALL_LIB_DIR}/cmake/jxrlib
)
install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/jxrlib-config.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/jxrlib-config-version.cmake
    DESTINATION ${JXRLIB_INSTALL_LIB_DIR}/cmake/jxrlib
)
