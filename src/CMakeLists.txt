add_library(model
    model/value.cpp
    model/column.cpp
    model/row.cpp
    model/table.cpp
    model/database.cpp)

target_include_directories(model
    PUBLIC ${CMAKE_SOURCE_DIR}/include)

add_executable(tabula_app
    main.cpp)

target_link_libraries(tabula_app
    PRIVATE model)