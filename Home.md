Welcome to the SAMPLETOY wiki!

Sampletoy is a open source tracker project written and designed by Fabian Lee, professional undergrad uni student!!!

This project is based on 2 very simple philosophies:

> 1. If the gameboy could do it, a modern microcontroller certainly can
> 2. Making music with your hands is NOT the same as making it on a computer
> 3. Oh my god 600 euros plus

And so i decided to put my half finished degree to work.

For an actual technical documentation see [here](https://docs.google.com/document/d/1vq5__tOnh6sTX_Z2Qn57QsTK_5m7043KzYNOpkWKwiQ/edit?usp=sharing), mind you most of the current actual documentation as to its design is being written in this wiki, and will be brought over to the TDD once the solution is finished.

This wiki covers specifically only the current software/hardware implementation. It is not intended to brief on the project, as much as be used as a reference for developers, as to the many functions and "stuff" within the software components of this project.

CONTENTS
=======================

## main.cpp
Design @todo

### Important functions
void setup()
void loop() / void realloop **!may be called realloop in a development branch**
void testloop() **!may be void loop in a development branch**

## Other callable runtime functions (in main), by assigned namespace
### sampletoyMain @todo MAKE THIS LOWERCASE [update, fixed in fabian 8/10 branch]

sampletoymain::switchRuntimeLogic()

### interrupts 

interrupts::dacLoadNext()

## runtimeAssets (variables declared and accessed in main)



### boolean
_debug_
bool first_loop_iteration
bool temp_in_use

_control_
bool loop_mode_play_edit

### int

## Structs

## Macros

## Fun stuff
My blog (and other projects i do)
