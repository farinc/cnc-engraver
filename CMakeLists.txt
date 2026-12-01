cmake_minimum_required(VERSION 3.19)
project(cnc-engraver LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets)

qt_standard_project_setup()

qt_add_executable(cnc-engraver
    WIN32
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
    exportdialog.ui
    machineprofiledialog.ui
    toolbiteditordialog.ui
    toollibrarydialog.ui
)

target_link_libraries(cnc-engraver
    PRIVATE
        Qt::Core
        Qt::Widgets
)

install(TARGETS cnc-engraver
    BUNDLE DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

qt_generate_deploy_app_script(
    TARGET cnc-engraver
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
