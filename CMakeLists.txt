add_executable(cjpegli cjpegli.cc)
target_link_libraries(cjpegli jpegli-static)
add_executable(djpegli djpegli.cc)
target_link_libraries(djpegli jpegli-static)
