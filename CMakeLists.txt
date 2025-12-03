cmake_minimum_required(VERSION 3.14)
project(01_VulkanEutorial CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

find_package(Vulkan 1.3 REQUIRED)
find_package(glfw3 3.3 REQUIRED)

set(PROJECT_SOURCES
    main.cpp
    src/application.cpp
    src/keyboard_movement_controller.cpp
    src/lve_camera.cpp
    src/lve_device.cpp
    src/lve_model.cpp
    src/lve_pipeline.cpp
    src/lve_renderer.cpp
    src/lve_swap_chain.cpp
    src/lve_window.cpp
    src/simple_render_system.cpp
)

add_executable(01_VulkanEngine ${PROJECT_SOURCES})

target_include_directories(01_VulkanEngine PUBLIC 
    "${CMAKE_CURRENT_SOURCE_DIR}/src" 
    "${CMAKE_CURRENT_SOURCE_DIR}"
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    "${CMAKE_CURRENT_SOURCE_DIR}/models"
    "${CMAKE_CURRENT_SOURCE_DIR}/shaders"
)

target_link_libraries(01_VulkanEngine PRIVATE 
    Vulkan::Vulkan
    glfw
)
