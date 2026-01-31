add_library(xinanjiang_lib
    Confluence.cpp
    Data.cpp
    Evapotranspiration.cpp
    Muskingum.cpp
    Runoff.cpp
    Source.cpp
    Watershed.cpp
)

target_include_directories(xinanjiang_lib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../include)
