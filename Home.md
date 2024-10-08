Welcome to the SAMPLETOY wiki!

Sampletoy is a open source tracker project written and designed by Fabian Lee, professional undergrad uni student!!!

This project is based on 2 very simple philosophies:

> 1. If the gameboy could do it, a modern microcontroller certainly can
> 2. Making music with your hands is NOT the same as making it on a computer
> 3. Oh my god 600 euros plus

And so i decided to put my half finished degree to work.

For an actual technical documentation see [here](https://docs.google.com/document/d/1vq5__tOnh6sTX_Z2Qn57QsTK_5m7043KzYNOpkWKwiQ/edit?usp=sharing), mind you most of the current actual documentation as to its design is being written in this wiki, and will be brought over to the TDD once the solution is finished.

This wiki covers specifically only the current software/hardware implementation. It is not intended to brief on the project, as much as be used as a reference for developers, as to the many functions and "stuff" within the software components of this project.

**CONTENTS BELOW**

# main.cpp
Design @todo

### Important functions
* void setup()
* void loop() / void realloop **!may be called realloop in a development branch**
* void testloop() **!may be void loop in a development branch**

## Other callable runtime functions and variables (in main), by assigned namespace
### sampletoyMain

sampletoymain::switchRuntimeLogic()

### interrupts 

interrupts::dacLoadNext()

### runtimeAssets (variables declared and accessed in main)
**boolean:**
_debug_
* bool first_loop_iteration
* bool temp_in_use

_control_
* bool loop_mode_play_edit

**int**
_debug_
* int temp_generic

_important, functional, memory allocations_
* uint16_t dac_buffer[DAC_BUFFER_SIZE]

**Struct based**
* playlist instance_playlist
* masterchannel session_master_channel
* channel sub_channels[TOTAL_CHANNELS]

### tests
* tests::mainTestCounterOverDACBus(double timeFactor)
* tests::mainTestAudioSynthesis()
* tests::mainTestChannelFunctionalities()
* tests::mainTestPWMIndependence()
* tests::mainTestInterruptFunctionality()
* tests::mainReportInterruptOnPin()
* tests::mainTestMathSynthesisPipeline()
* tests::mainTestPlaylistFunctionalities()

### debug
* debug::DumpChannelData(const Channel *target, uint8_t channel_number)
* debug::DumpMasterData(const MasterChannel *target)

# SampletoyChannel.c/h
## structs
* channel
* masterchannel
## functions
### intended Channel methods
* uint32_t channelGetLevelLeft(const channel* target)
* uint32_t channelGetLevelRight(const channel* target)
* uint8_t channelGetGain(const channel* target)
* uint8_t channelGetLR(const channel* target)
* uint8_t channelGetMonoSide(const channel* target)
* void reinitialiseChannel(const channel* target)
* void setChannelLevel(channel* target, uint32_t new_level_left, uint32_t new_level_right)
* void setChannelGain(channel* target, uint8_t new_gain)
* void setChannelLR(channel* target, uint8_t new_LR)
* void setChannelMS(channel* target, uint8_t new_MS)

### intended MasterChannel methods
* uint32_t masterGetLevelLeft(const masterchannel* target)
* uint32_t masterGetLevelRight(const masterchannel* target)
* uint8_t masterGetGain(const masterchannel* target)
* float masterGetPrescale(const masterchannel* target)
* uint8_t masterGetMS(const masterchannel* target)
* void masterSetLevel(masterchannel* target, uint32_t new_level_left, uint32_t new_level_right)
* void addSignalToMasterLevelLeft(masterchannel* target, uint32_t new_level)
* void addSignalToMasterLevelRight(masterchannel* target, uint32_t new_level)
* void resetMasterLevelToMiddle(masterchannel* target)
* void masterSetGain(masterchannel* target, uint8_t new_gain)
* void masterSetPrescale(masterchannel* target, float new_prescaler)
* void masterSetMS(masterchannel* target, uint8_t new_MS)
* void reinitialiseMasterChannel(masterchannel* target)




# Structs
* channel (typedef Channel)
* masterchannel (typedef MasterChannel)

# Macros

# Formatting guide (Wiki)
* nothing here right now, will add as i standardise the format of the wiki

# Fun stuff
My blog (and other projects i do)
