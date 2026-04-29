cmake_minimum_required(VERSION 3.13)

include(pico_sdk_import.cmake)
project(pico_w_keypad_led C CXX ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

pico_sdk_init()

add_executable(pico_w_keypad_led
  src/main.cpp
)

# NOTE:
# This project source uses Arduino APIs (setup/loop, pinMode, digitalWrite, delay)
# and Keypad.h. Build with an RP2040 Arduino-compatible toolchain,
# or adapt with an Arduino core bridge when using pure Pico SDK.

target_include_directories(pico_w_keypad_led PRIVATE
  ${CMAKE_CURRENT_LIST_DIR}/include
)

pico_add_extra_outputs(pico_w_keypad_led)
