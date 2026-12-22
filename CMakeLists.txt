# This module is included by the Bok root build.
set(sources
    flow/func.cpp
    flow/synthesize.cpp
)
add_library(bok_flow STATIC ${sources})
target_include_directories(bok_flow PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_flow PUBLIC bok_verilog bok_arithmetic bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/synthesize.cpp
    )
    if(test_sources)
        add_executable(bok_flow_test ${test_sources})
        target_include_directories(bok_flow_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_flow_test PRIVATE bok_flow bok_interpret_verilog bok_interpret_chp bok_interpret_flow bok_interpret_arithmetic bok_chp bok_verilog bok_petri bok_arithmetic bok_parse_cog bok_parse_dot bok_parse_expression bok_parse_bok bok_parse_verilog bok_parse bok_common GTest::gtest_main)
        add_test(NAME flow COMMAND bok_flow_test)
    endif()
endif()
