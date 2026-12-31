add_library(payload SHARED dllmain.cpp)
target_link_libraries(payload PRIVATE minhook)
target_compile_definitions(payload PRIVATE UNICODE _UNICODE)
set_target_properties(payload PROPERTIES OUTPUT_NAME "payload" PREFIX "")
