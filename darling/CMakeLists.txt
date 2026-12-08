project(libicucore)
cmake_minimum_required(VERSION 3.13)

# Darling's build of libicucore from Apple's ICU sources (icu/icu4c/source),
# with the configuration of Apple's makefile (the top-level makefile): one
# library of the common, i18n and io parts and the stub data, which loads its
# data from /usr/share/icu.

find_program(XZ_PROGRAM NAMES xz)
if (NOT XZ_PROGRAM)
	message(FATAL_ERROR "The xz compression utility was not found")
endif (NOT XZ_PROGRAM)

set(ICU_SOURCE "${CMAKE_CURRENT_SOURCE_DIR}/../icu/icu4c/source")

add_definitions(
	-DU_SHOW_CPLUSPLUS_API=1
	-DU_SHOW_INTERNAL_API=1
	-DU_DISABLE_RENAMING=1
	-DU_DEFAULT_SHOW_DRAFT=0
	-DU_SHOW_DRAFT_API
	-DU_HAVE_STRTOD_L=1
	-DU_HAVE_XLOCALE_H=1
	-DU_HAVE_STRING_VIEW=1
	-DU_COMBINED_IMPLEMENTATION=1
	-DU_ALL_IMPLEMENTATION=1
	-DU_COMMON_IMPLEMENTATION
	-DU_I18N_IMPLEMENTATION
	-DU_IO_IMPLEMENTATION
	-DU_LOCAL_SERVICE_HOOK=1
	-DU_TIMEZONE=timezone
	-DUCONFIG_NO_MF2=1
	-DSTD_INSPIRED
	-DICU_DATA_DIR=\"/usr/share/icu\"
	-DU_TIMEZONE_FILES_DIR=\"/var/db/timezone/icutz\"
	-DU_TIMEZONE_PACKAGE=\"icutz44l\"
	-D__DARWIN_UNIX03
)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -nostdinc -fno-exceptions -fvisibility=hidden -w")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -nostdinc -nostdinc++ -std=c++17 -fno-exceptions -fvisibility=hidden -fvisibility-inlines-hidden -w")

include_directories(BEFORE
	${ICU_SOURCE}/common
	${ICU_SOURCE}/i18n
	${ICU_SOURCE}/io
)

include(icucore_sources.cmake)

set(DYLIB_INSTALL_NAME "/usr/lib/libicucore.A.dylib")
set(DYLIB_COMPAT_VERSION "1.0.0")
set(DYLIB_CURRENT_VERSION "78.1.0")
add_darling_library(icucore SHARED ${icucore_SRCS})
make_fat(icucore)
set_target_properties(icucore PROPERTIES OUTPUT_NAME "icucore.A")
target_link_libraries(icucore system cxx)
# The symbols Apple's makefile keeps out of the library's exports.
target_link_options(icucore PRIVATE
	"-Wl,-unexported_symbols_list,${ICU_SOURCE}/common/common_weakexterns.unexports"
	"-Wl,-unexported_symbols_list,${ICU_SOURCE}/i18n/i18n_weakexterns.unexports"
)

# set like this to make targets that link to icucore also define it
#
# needed because Apple has modified ICU to not define it by default,
# and in fact, they discourage its use in other OS components
#
# we set it like this because darling-dmg depends on it, and it's easier
# to set it at the source and that way darling-dmg doesn't have to change its
# expectations of available ICU APIs
target_compile_definitions(icucore PUBLIC U_SHOW_CPLUSPLUS_API=1)

# The ppc slice (opt-in, see cmake/darling_ppc.cmake): the same sources, with the GCC cross toolchain
if (DARLING_PPC)
	darling_ppc_library(icucore
		SOURCES ${icucore_SRCS}
		# no C++ exceptions, as the other slices (CMAKE_CXX_FLAGS above)
		COMPILE_OPTIONS -std=gnu++17 -frtti -fno-exceptions -fvisibility=hidden -fvisibility-inlines-hidden
		OUTPUT_NAME libicucore.A.dylib
		INSTALL_NAME ${DYLIB_INSTALL_NAME}
		COMPATIBILITY_VERSION ${DYLIB_COMPAT_VERSION}
		CURRENT_VERSION ${DYLIB_CURRENT_VERSION}
		# the C++ library is the libc++ of the ppc slice
		LIBRARIES system launch system_notify system_asl system_dnssd system_kernel system_c system_malloc system_pthread platform system_dyld compiler_rt macho keymgr unwind system_m system_blocks system_info system_coreservices cxx iconv charset
		STATIC_LIBGCC)

	# The ppc is big endian: the data is the little endian package converted with the ICU tool icupkg of the
	# same ICU version (the one of the host's package is usually older and refuses the package)
	darling_ppc_merge(icucore icucore)
	# icupkg, built for the host from this ICU (the one of the host's package is older and refuses the data)
	set(icu_host_dir ${CMAKE_CURRENT_BINARY_DIR}/host-icu)
	set(icu_host_icupkg ${icu_host_dir}/bin/icupkg)
	add_custom_command(OUTPUT ${icu_host_icupkg}
		COMMAND ${CMAKE_COMMAND} -E make_directory ${icu_host_dir}
		COMMAND ${CMAKE_COMMAND} -E env CC=cc CXX=c++ "CPPFLAGS=-DU_SHOW_CPLUSPLUS_API=1 -DU_SHOW_CPLUSPLUS_HEADER_API=1"
			sh -c "cd ${icu_host_dir} && mkdir -p lib bin && ${ICU_SOURCE}/configure --disable-tests --disable-samples --disable-extras --disable-layoutex --disable-shared --enable-static > configure.log 2>&1 && make -C stubdata -j8 && make -C common -j8 && make -C i18n -j8 && make -C tools/toolutil -j8 && make -C tools/icupkg -j8 > make.log 2>&1"
		COMMENT "Building icupkg for the host"
		VERBATIM)
	add_custom_command(OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/icudt78b.dat
		COMMAND ${icu_host_icupkg} -tb ${CMAKE_CURRENT_BINARY_DIR}/icudt78l.dat ${CMAKE_CURRENT_BINARY_DIR}/icudt78b.dat
		DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/icudt78l.dat ${icu_host_icupkg}
		COMMENT "Converting the ICU data to big endian")
	add_custom_target(icu_data_ppc ALL DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/icudt78b.dat)
endif ()

# icudt78l is the data this libicucore loads, built from these sources (see
# notes/UPDATE_SOURCE.md).
set(ICU_DATA_FILES icudt78l)
set(ICU_DATA_OUTPUTS)
foreach(icu_data ${ICU_DATA_FILES})
	add_custom_command(OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/${icu_data}.dat
		COMMAND ${XZ_PROGRAM} -d -k -c ${CMAKE_CURRENT_SOURCE_DIR}/data/${icu_data}.dat.xz > ${CMAKE_CURRENT_BINARY_DIR}/${icu_data}.dat
		DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/data/${icu_data}.dat.xz
		COMMENT "Unpacking ICU data ${icu_data}")
	list(APPEND ICU_DATA_OUTPUTS ${CMAKE_CURRENT_BINARY_DIR}/${icu_data}.dat)
endforeach()
if (DARLING_PPC)
	list(APPEND ICU_DATA_OUTPUTS ${CMAKE_CURRENT_BINARY_DIR}/icudt78b.dat)
endif ()
add_custom_target(icu_data ALL DEPENDS ${ICU_DATA_OUTPUTS})

install(TARGETS icucore DESTINATION libexec/darling/usr/lib)
InstallSymlink(libicucore.A.dylib "${CMAKE_INSTALL_PREFIX}/libexec/darling/usr/lib/libicucore.dylib")

if (NOT DARLING_NO_EXECUTABLES)
	install(FILES ${ICU_DATA_OUTPUTS} DESTINATION libexec/darling/usr/share/icu)
endif (NOT DARLING_NO_EXECUTABLES)
