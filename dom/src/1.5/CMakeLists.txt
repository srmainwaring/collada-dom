file(GLOB dom_files ${CMAKE_CURRENT_SOURCE_DIR}/dom/*.cpp)
add_library(colladadom150 STATIC ${dom_files})
target_include_directories(colladadom150 PRIVATE
  ${MINIZIP_INCLUDE_DIR}
  ${COLLADA_INTERNAL_INCLUDE}
  ${LIBXML2_INCLUDE_DIR})
set_target_properties(colladadom150 PROPERTIES COMPILE_FLAGS "${COLLADA_COMPILE_FLAGS}" LINK_FLAGS "${libpcrecpp_LDFLAGS_OTHERS}")
