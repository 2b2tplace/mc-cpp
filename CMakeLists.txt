cmake_minimum_required(VERSION 3.25)
project(mc_cpp)
if(POLICY CMP0167)
    cmake_policy(SET CMP0167 NEW)
endif()

set(CMAKE_CXX_STANDARD 23)
set(BOTCRAFT_BUILD_DOC OFF)
set(BOTCRAFT_GAME_VERSION "1.21.4" CACHE STRING "Minecraft game version")
set(PROTOCOLCRAFT_STATIC ON)

file(GLOB_RECURSE LIBS "include/*.hpp" "include/*.h" "include/*.cpp" "include/*.c")
include_directories(mc_cpp ${CMAKE_CURRENT_SOURCE_DIR}/include)

find_package(Boost REQUIRED COMPONENTS iostreams)
if(WIN32)
    # Bare `z`/`crypto` are Unix `-l` names that don't resolve on Windows: the
    # crypto import lib is libcrypto.lib (not crypto.lib), and the provider's lib
    # dir generally isn't on the linker's search path (so even a correctly-named
    # zlib import lib wouldn't be found by bare name). find_package imported
    # targets supply the resolved paths and correct names.
    find_package(ZLIB REQUIRED)
    find_package(OpenSSL REQUIRED)
    link_libraries(ZLIB::ZLIB OpenSSL::Crypto ws2_32)
else()
    link_libraries(z crypto)
endif()

include(FetchContent)
set(FETCHCONTENT_UPDATES_DISCONNECTED TRUE)

FetchContent_Declare(fmt
        GIT_REPOSITORY https://github.com/fmtlib/fmt
        GIT_TAG 12.1.0
        GIT_PROGRESS TRUE
        GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(fmt)

FetchContent_Declare(Botcraft
        GIT_REPOSITORY https://github.com/adepierre/Botcraft
        GIT_TAG master
        GIT_PROGRESS TRUE
        GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(Botcraft)

FetchContent_Declare(abseil
        GIT_REPOSITORY https://github.com/abseil/abseil-cpp.git
        GIT_TAG        master
        GIT_PROGRESS TRUE
        GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(abseil)

FetchContent_Declare(result
        GIT_REPOSITORY https://github.com/2b2tplace/result-cpp.git
        GIT_TAG        main
        GIT_PROGRESS TRUE
        GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(result)

add_library(mc_cpp ${LIBS})
target_compile_definitions(mc_cpp PUBLIC $<$<CONFIG:Debug>:DEBUG_MODE> BOTCRAFT_GAME_VERSION="${BOTCRAFT_GAME_VERSION}")
target_include_directories(mc_cpp PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_link_libraries(mc_cpp
        PUBLIC absl::flat_hash_map
        PUBLIC protocolCraft
        PUBLIC fmt
        PUBLIC result_cpp
        PUBLIC Boost::iostreams
)

add_executable(mc_cpp_run main.cpp)
target_link_libraries(mc_cpp_run
        PUBLIC mc_cpp
)