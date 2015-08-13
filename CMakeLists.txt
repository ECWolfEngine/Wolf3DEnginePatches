cmake_minimum_required(VERSION 2.8.7)

# Build embedded patch data
add_executable(embedfile embed.cpp)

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

set(PATCH_SOURCES "")
set(PATCH_HEADER "extern \"C\" {\n")
foreach(patch ${PATCH_FILES})
	get_filename_component(FNAME ${patch} NAME)
	add_custom_command(OUTPUT "${FNAME}.c"
		COMMAND embedfile "${CMAKE_CURRENT_SOURCE_DIR}/patches/${patch}" "${FNAME}.c" ${FNAME}
		WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
		DEPENDS embedfile
	)

	set(PATCH_SOURCES ${PATCH_SOURCES} "${FNAME}.c")
	set(PATCH_HEADER "${PATCH_HEADER}extern const unsigned int ${FNAME}_size;\nextern const unsigned char ${FNAME}[];\n")
endforeach()
set(PATCH_HEADER "${PATCH_HEADER}}\n")
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/patchdata.h" "${PATCH_HEADER}")

option(WITH_LEARN "Compiles with patch dumping capabilities." OFF)

find_package(BZip2 REQUIRED)
find_package(ZLIB REQUIRED)

include_directories(${BZIP2_INCLUDE_DIR} ${ZLIB_INCLUDE_DIR} ${CMAKE_CURRENT_BINARY_DIR})

if(WITH_LEARN)
	add_definitions(-DLEARN)
	set(ADDITIONAL_FILES bsdiff.c)
endif(WITH_LEARN)

add_executable(patchutil
	${PATCH_SOURCES}
	${ADDITIONAL_FILES}
	bspatch.c
	main.cpp
)

target_link_libraries(patchutil ${BZIP2_LIBRARIES} ${ZLIB_LIBRARIES})
