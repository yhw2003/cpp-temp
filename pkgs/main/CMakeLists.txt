file(GLOB SRC_CODES src/*.cc src/*.cpp)
file(GLOB UI_HEADERS include/mainwindow/*.h include/mainwindow/*.hpp)
file(GLOB UI_SOURCES ui/*.ui ui/*.cpp)

qt_add_executable(main
    ${SRC_CODES}
    ${UI_SOURCES}
    ${UI_HEADERS}
)

target_include_directories(main
    PRIVATE
        include
)

target_link_libraries(main
    PRIVATE
        Qt::Core
        Qt::Widgets
)
target_link_libraries(main PRIVATE fmt::fmt)