# Welcome to the ARM wiki!

This repository contains different projects around ARM technology.

These projects use the GNU tools and libopencm3 and sometimes FreeRTOS.

## For the STM32f429I-DISC1 board
### blink1 
Blink1 is a small "hello world !" project. It only makes a led blink. It uses the libopencm3 library.
To build it, just do:

`make CM3_DIR=your_libopencm3_path flash`

That is all !
;-)