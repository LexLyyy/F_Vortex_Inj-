add_executable(injector main.cpp)
target_compile_definitions(injector PRIVATE UNICODE _UNICODE)
set_target_properties(injector PROPERTIES OUTPUT_NAME "injector")
