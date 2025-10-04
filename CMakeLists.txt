file(GLOB srcs "${CMAKE_CURRENT_LIST_DIR}/src/*.cpp")

set(include_dirs . Fonts lib8tion) 
set(priv_include_dirs . Fonts lib8tion)

add_prefix(include_dirs "${CMAKE_CURRENT_LIST_DIR}/src/" ${include_dirs})
add_prefix(priv_include_dirs "${CMAKE_CURRENT_LIST_DIR}/src/" ${priv_include_dirs})

message(STATUS "DEBUG: Use component folder: ${CMAKE_CURRENT_LIST_DIR}.")

set(requires)
set(priv_requires)

idf_component_register(SRCS "${srcs}"
                        INCLUDE_DIRS "${include_dirs}"
                        PRIV_INCLUDE_DIRS "${priv_include_dirs}"
                        REQUIRES ${requires} 
                        PRIV_REQUIRES ${priv_requires})
project(GFX_Lite)