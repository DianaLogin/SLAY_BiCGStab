cmake_minimum_required(VERSION 3.20)
project(SLAY_BiCGStab VERSION 1.0 LANGUAGES CXX)

# ===================== Подключение Eigen =====================
include(FetchContent)

FetchContent_Declare(
    eigen
    GIT_REPOSITORY https://gitlab.com/libeigen/eigen.git
    GIT_TAG 3.4.0
)
FetchContent_MakeAvailable(eigen)

# ===================== Библиотека SLAY_BiCGStab =====================
add_library(SLAY_BiCGStab
    STATIC
    src/BiCGStab.cpp
)

target_include_directories(SLAY_BiCGStab
    PUBLIC ${PROJECT_SOURCE_DIR}/include
)

target_compile_features(SLAY_BiCGStab PUBLIC cxx_std_17)

# Добавляем Eigen
target_link_libraries(SLAY_BiCGStab PUBLIC eigen)

# Алиас для подключения в других проектах
add_library(SLAY_BiCGStab::SLAY_BiCGStab ALIAS SLAY_BiCGStab)

# ===================== Пример executable =====================
add_executable(example main.cpp)
target_link_libraries(example PRIVATE SLAY_BiCGStab::SLAY_BiCGStab)

# ===================== Настройка установки =====================
include(CMakePackageConfigHelpers)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/SLAY_BiCGStabConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY AnyNewerVersion
)

install(TARGETS SLAY_BiCGStab
    EXPORT SLAY_BiCGStabTargets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
    INCLUDES DESTINATION include
)

install(DIRECTORY include/ DESTINATION include)

install(EXPORT SLAY_BiCGStabTargets
    FILE SLAY_BiCGStabTargets.cmake
    NAMESPACE SLAY_BiCGStab::
    DESTINATION lib/cmake/SLAY_BiCGStab
)
