cmake_minimum_required(VERSION 3.7...3.20)
project(wolf3dengpatch
	VERSION 1.2
	LANGUAGES C CXX
)

if(NOT CMAKE_MSVC_RUNTIME_LIBRARY)
	set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

# Support cross compiling
set(IMPORT_EXECUTABLES "IMPORTFILE-NOTFOUND" CACHE FILEPATH "Export file from native build (enables cross-compiling).")
if(IMPORT_EXECUTABLES)
	set(CMAKE_CROSSCOMPILING ON)
	include(${IMPORT_EXECUTABLES})
endif()

# Build embedded patch data
if(NOT CMAKE_CROSSCOMPILING)
	add_executable(embedfile embed.cpp)
	export(TARGETS embedfile FILE "${CMAKE_BINARY_DIR}/ImportExecutables.cmake")
endif()

add_executable(wolf3dengpatch
	bspatch.c
	main.cpp
)

if(MSVC)
	target_sources(wolf3dengpatch PRIVATE win32.manifest)
elseif(WIN32)
	target_sources(wolf3dengpatch PRIVATE win32.rc)
endif()

if(APPLE)
	configure_file(Info.plist.in ${CMAKE_CURRENT_BINARY_DIR}/Info.plist)
	target_link_options(wolf3dengpatch PRIVATE LINKER:-sectcreate,__TEXT,__info_plist,${CMAKE_CURRENT_BINARY_DIR}/Info.plist)
endif(APPLE)

set(PATCH_FILES
	aogreg/bs_aog10bsreg
	aogreg/bs_aog20bsreg
	aogreg/bs_aog21bsreg
	aogreg/bshelp10bsreg
	aogreg/bshelp20bsreg
	aogreg/bshelp21bsreg
	aogreg/bshint10bsreg
	aogreg/bshint20bsreg
	aogreg/jamerr10bsreg
	aogreg/jamerr20bsreg
	aogreg/jm_error10bsreg
	aogreg/maphead10bsreg
	aogreg/maptemp10bsreg
	aogreg/setblast21bsreg
	aogreg/svswap10bsreg
	aogreg/vgadict10bsreg
	aogreg/vgadict20bsreg
	aogreg/vgadict21bsreg
	aogreg/vgagraph10bsreg
	aogreg/vgagraph20bsreg
	aogreg/vgagraph21bsreg
	aogreg/vgahead10bsreg
	aogreg/vgahead20bsreg
	aogreg/vgahead21bsreg
	aogreg/vswap10bsreg
	aogsw/audiohed20bssw
	aogsw/audiot20bssw
	aogsw/bs_aog10bssw
	aogsw/bs_aog20bssw
	aogsw/bs_aog21bssw
	aogsw/bshelp10bssw
	aogsw/bshelp20bssw
	aogsw/bshelp21bssw
	aogsw/jamerr10bssw
	aogsw/jamerr20bssw
	aogsw/jm_error10bssw
	aogsw/maphead10bssw
	aogsw/maptemp10bssw
	aogsw/setblast21bssw
	aogsw/vgadict10bssw
	aogsw/vgadict20bssw
	aogsw/vgadict21bssw
	aogsw/vgagraph10bssw
	aogsw/vgagraph20bssw
	aogsw/vgagraph21bssw
	aogsw/vgahead10bssw
	aogsw/vgahead20bssw
	aogsw/vgahead21bssw
	aogsw/vswap10bssw
	planet/bs_fire10
	spear/gamemapsuac
	spear/mapheaduac
	spear/vswapuac
	wolf3dreg/audiohed12reg
	wolf3dreg/audiot12reg
	wolf3dreg/gamemaps11reg
	wolf3dreg/gamemaps12reg
	wolf3dreg/maphead11reg
	wolf3dreg/maphead12reg
	wolf3dreg/vgadict12reg
	wolf3dreg/vgadict14regapg
	wolf3dreg/vgadict14regid
	wolf3dreg/vgagraph12reg
	wolf3dreg/vgagraph14regapg
	wolf3dreg/vgagraph14regid
	wolf3dreg/vgahead12reg
	wolf3dreg/vgahead14regapg
	wolf3dreg/vgahead14regid
	wolf3dreg/vswap12reg
	wolf3dreg/vswap14regid
	wolf3dreg/wolf3d12reg
	wolf3dreg/wolf3d14regap
	wolf3dreg/wolf3d14regapg
	wolf3dreg/wolf3d14reggt1
	wolf3dreg/wolf3d14reggt2
	wolf3dreg/wolf3d14regid
	wolf3dsw/audiohed10sw
	wolf3dsw/audiot10sw
	wolf3dsw/audiot11sw
	wolf3dsw/gamemaps11sw
	wolf3dsw/gamemaps12sw
	wolf3dsw/maphead10sw
	wolf3dsw/maphead11sw
	wolf3dsw/maphead12sw
	wolf3dsw/maptemp10sw
	wolf3dsw/vgadict10sw
	wolf3dsw/vgadict11sw
	wolf3dsw/vgadict12sw
	wolf3dsw/vgagraph10sw
	wolf3dsw/vgagraph11sw
	wolf3dsw/vgagraph12sw
	wolf3dsw/vgahead10sw
	wolf3dsw/vgahead11sw
	wolf3dsw/vgahead12sw
	wolf3dsw/vswap10sw
	wolf3dsw/vswap11sw
	wolf3dsw/vswap12sw
	wolf3dsw/wolf3d10sw
	wolf3dsw/wolf3d11sw
	wolf3dsw/wolf3d12sw
	wolf3dsw/wolf3d14sw
)

set(PATCH_HEADER "extern \"C\" {\n")
foreach(patch ${PATCH_FILES})
	get_filename_component(FNAME ${patch} NAME)
	add_custom_command(OUTPUT "${FNAME}.c"
		COMMAND embedfile "${CMAKE_CURRENT_SOURCE_DIR}/patches/${patch}" "${FNAME}.c" ${FNAME}
		WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
		DEPENDS embedfile
	)

	target_sources(wolf3dengpatch PRIVATE "${FNAME}.c")
	string(APPEND PATCH_HEADER "extern const unsigned int ${FNAME}_size;\nextern const unsigned char ${FNAME}[];\n")
endforeach()
string(APPEND PATCH_HEADER "}\n")
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/patchdata.h" "${PATCH_HEADER}")

option(WITH_LEARN "Compiles with patch dumping capabilities." OFF)
if(WITH_LEARN)
	target_compile_definitions(wolf3dengpatch PRIVATE LEARN)
	target_sources(wolf3dengpatch PRIVATE bsdiff.c)
endif(WITH_LEARN)

find_package(BZip2 REQUIRED)
find_package(ZLIB REQUIRED)

target_include_directories(wolf3dengpatch PRIVATE ${CMAKE_CURRENT_BINARY_DIR})
target_link_libraries(wolf3dengpatch BZip2::BZip2 ZLIB::ZLIB)
