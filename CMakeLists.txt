cmake_minimum_required(VERSION 3.18)
project(QtTooltipKit VERSION 0.1.0 LANGUAGES CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

find_package(Qt6 REQUIRED COMPONENTS Widgets)

add_library(QtTooltipKit INTERFACE)
add_library(QtTooltipKit::Tooltips ALIAS QtTooltipKit)
set_target_properties(QtTooltipKit PROPERTIES EXPORT_NAME Tooltips)
target_compile_features(QtTooltipKit INTERFACE cxx_std_17)
target_include_directories(QtTooltipKit INTERFACE
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>")
target_link_libraries(QtTooltipKit INTERFACE Qt6::Widgets)

install(TARGETS QtTooltipKit EXPORT QtTooltipKitTargets)
install(DIRECTORY include/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
install(EXPORT QtTooltipKitTargets
    FILE QtTooltipKitTargets.cmake
    NAMESPACE QtTooltipKit::
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/QtTooltipKit")

configure_package_config_file(
    cmake/QtTooltipKitConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/QtTooltipKitConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/QtTooltipKit")
write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/QtTooltipKitConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY SameMinorVersion)
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/QtTooltipKitConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/QtTooltipKitConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/QtTooltipKit")

option(QT_TOOLTIP_KIT_BUILD_TESTS "Build tooltip tests" OFF)
if(QT_TOOLTIP_KIT_BUILD_TESTS)
    enable_testing()
    add_executable(QtTooltipKitMarkupTest tests/MarkupTest.cpp)
    target_link_libraries(QtTooltipKitMarkupTest PRIVATE QtTooltipKit::Tooltips)
    add_test(NAME QtTooltipKitMarkupTest COMMAND QtTooltipKitMarkupTest)
endif()
