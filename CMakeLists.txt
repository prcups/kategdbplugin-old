cmake_minimum_required(VERSION 3.16 FATAL_ERROR)
project(kategdbplugin-old)

set(KF6_DEP_VERSION "6.19")

find_package(ECM ${KF6_DEP_VERSION} QUIET REQUIRED NO_MODULE)

list(APPEND CMAKE_MODULE_PATH ${ECM_MODULE_PATH})

include(KDEInstallDirs)
include(KDECMakeSettings)

find_package(Qt6Widgets CONFIG REQUIRED)

find_package(KF6 ${KF6_DEP_VERSION}
    REQUIRED COMPONENTS
        CoreAddons # Core addons on top of QtCore
        I18n # For localization
        TextEditor # The editor component
)

function (kate_add_plugin name)
kcoreaddons_add_plugin(${name} INSTALL_NAMESPACE "kf6/ktexteditor")
endfunction()

kate_add_plugin(kategdbplugin-old)
target_compile_definitions(kategdbplugin-old PRIVATE TRANSLATION_DOMAIN="kategdbplugin-old")
target_link_libraries(kategdbplugin-old PRIVATE KF6::I18n KF6::TextEditor KF6::KIOGui KF6::KIOWidgets)

ki18n_wrap_ui(kategdbplugin-old advanced_settings.ui)

target_sources(
  kategdbplugin-old
  PRIVATE
    plugin_kategdb.cpp
    debugview.cpp
    configview.cpp
    ioview.cpp
    localsview.cpp
    advanced_settings.cpp
    plugin.qrc 
)

