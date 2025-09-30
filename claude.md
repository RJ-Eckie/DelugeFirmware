# Deluge Firmware - Developer Notes

## Instructions for Claude

**IMPORTANT**: The user does NOT want time estimates, time management, scheduling estimates, or duration projections in any responses. Focus only on technical content.

---

## Overview

**Deluge Community Firmware** - Open-source firmware for the Synthstrom Audible Deluge, a portable sequencer, synthesizer, and sampler.

### Hardware Platform
- **Processor**: Renesas RZ/A1L (ARM Cortex-A9, 400MHz)
- **Memory**: 3MB on-chip SRAM, 64MB SDRAM
- **Display**: 7-Segment or OLED screen
- **Architecture**: Bare metal (no OS), written in C/C++ with some assembly
- **Codebase Size**: ~164,000 lines of C++ in src/deluge/

### Current Release
- Latest: v1.2.x "Chopin" (release/1.2 branch)
- Main development branch: `community`
- Git is clean (no uncommitted changes)

---

## Repository Structure

### Top-Level Directories

```
/src/
  ├── deluge/          # Main application code
  ├── RZA1/            # RZ/A1L hardware drivers
  ├── OSLikeStuff/     # Task scheduling, fault handlers, timers
  ├── fatfs/           # FAT filesystem implementation
  ├── NE10/            # ARM NEON optimizations
  └── RTT/             # Real-time tracing

/docs/               # Documentation (features, menus, dev guides)
/tests/              # Unit tests, integration tests, fuzz tests
/scripts/            # Build scripts, toolchain, debug utilities
/contrib/            # Community contributions (midi2deluge, dx7 tools, etc.)
/assets/             # Images, fonts, resources
/toolchain/          # Build toolchain components
```

---

## Core Architecture

### 1. Application Entry Point
- **File**: `src/main.c`, `src/deluge/deluge.cpp`
- **Main Loop**: `deluge_main()` - handles main event loop
- **Key Functions**:
  - `routineForSD()` - SD card operations
  - `routineWithClusterLoading()` - audio sample streaming
  - `midiAndGateTimerGoneOff()` - MIDI/gate timing

### 2. Hardware Abstraction (RZA1/)
Low-level drivers for RZ/A1L peripherals:
- **bsc/** - Bus state controller
- **cache/** - Cache management
- **gpio/** - General-purpose I/O
- **intc/** - Interrupt controller
- **mtu/** - Multi-function timer
- **oled/** - OLED display driver
- **ostm/** - OS timer
- **rspi/** - Renesas SPI
- **sdhi/** - SD host interface
- **ssi/** - Serial sound interface (audio I/O)
- **uart/** - Serial communication
- **usb/** - USB host/device

### 3. Operating System-Like Components (OSLikeStuff/)
- **task_scheduler/** - Cooperative task scheduling
- **timers_interrupts/** - Timer and interrupt management
- **fault_handler/** - Exception and fault handling

---

## Main Application Modules (src/deluge/)

### Model Layer (model/)
Core data structures representing musical concepts:

#### Song & Arrangement
- **song/song.{cpp,h}** (21k lines) - Top-level song structure
  - Manages clips, instruments, global effects
  - Session vs. Arranger mode
  - Tempo, swing, scale management

#### Clips (model/clip/)
- **clip.{cpp,h}** - Base clip class
- **instrument_clip.{cpp,h}** (171k lines) - MIDI/synth note sequences
- **audio_clip.{cpp,h}** (51k lines) - Audio sample playback and recording
- **clip_instance** - Clip instances in arranger
- **clip_minder** - Clip lifecycle management

#### Instruments (model/instrument/)
- **instrument.h** - Base instrument interface
- **melodic_instrument** - Synth/melodic instruments
- **kit** (62k lines) - Drum kits
- **midi_instrument** (40k lines) - External MIDI devices
- **cv_instrument** - CV/Gate output
- **non_audio_instrument** - MIDI/CV base class

#### Other Model Components
- **action/** - Undo/redo action system
- **consequence/** (46 types) - Action consequences for undo
- **note/** - Note data structures
- **sample/** - Audio sample metadata
- **drum/** - Individual drum sounds
- **voice/** - Voice allocation and management
- **scale/** - Musical scale definitions
- **settings/** - User settings

### Processing & Audio Engine (processing/, dsp/)

#### Audio Engine (processing/engines/)
- **audio_engine.{cpp,h}** (58k lines) - Main audio rendering
  - Sample rate: 44.1kHz/48kHz
  - Processes all voices, effects, mixing
  - Real-time audio callback
- **cv_engine** - CV/Gate output generation

#### Sound Generation (processing/sound/)
- **sound.{cpp,h}** (179k lines) - Core sound synthesis
  - Oscillators (subtractive, FM, wavetable)
  - Filter routing and processing
  - Unison/chorus
- **sound_instrument** - Melodic instrument rendering
- **sound_drum** - Drum sound rendering

#### Voice Management (model/voice/)
- **voice.{cpp,h}** (118k lines) - Individual voice state
  - Envelope generators (ADSR)
  - LFOs
  - Pitch tracking
- **voice_sample** (69k lines) - Sample playback voices
- **voice_unison_part** - Unison voice layers

#### DSP Components (dsp/)
- **filter/** - Various filter types (LP, HP, BP, ladder, SVF, comb)
- **delay/** - Delay effects (analog, digital, pingpong)
- **reverb/** - Reverb algorithms (freeverb, Mutable)
- **compressor/** - Compressor/sidechain
- **timestretch/** - Time-stretching and pitch-shifting
- **granular/** - Granular synthesis
- **dx/** (20 files) - DX7-compatible FM synthesis
- **convolution/** - Convolution reverb
- **oscillators/** - Oscillator implementations
- **fft/** - FFT utilities
- **interpolation/** - Sample interpolation (linear, sinc, etc.)

### Modulation System (modulation/)
- **params/** - Modulation parameter system
- **patch/** - Patch cable modulation matrix
- **automation/** - Parameter automation recording/playback
- **midi/** - MIDI CC learning and mapping
- **arpeggiator** (31k lines) - Arpeggiator engine
- **lfo** - Low-frequency oscillators
- **envelope** - Envelope generators
- **sidechain/** - Sidechain modulation

### MIDI & I/O (io/)

#### MIDI System (io/midi/)
- **midi_engine** (37k lines) - Core MIDI processing
- **midi_device_manager** (23k lines) - USB MIDI device handling
- **midi_device** (19k lines) - MIDI device abstraction
- **midi_follow** (38k lines) - MIDI follow mode (external control)
- **learned_midi** - MIDI learn functionality
- **midi_takeover** - Parameter takeover modes
- **sysex** - SysEx message handling
- **device_specific/** - Device-specific MIDI implementations

#### Debug I/O (io/debug/)
- Debug output, RTT integration

### GUI & User Interface (gui/)

#### Views (gui/views/)
Main screens and interfaces:
- **session_view** (144k lines) - Session view (clip launcher grid)
- **arranger_view** (106k lines) - Arranger/timeline view
- **instrument_clip_view** (213k lines) - Note/step sequencer
- **audio_clip_view** (24k lines) - Audio clip editor
- **automation_view** (217k lines) - Automation lane editor
- **performance_session_view** (79k lines) - Performance mode
- **view** - Base view class
- **timeline_view** - Timeline base class

#### UI Components (gui/ui/)
- **browser/** - File browser
- **keyboard/** - On-screen keyboard
- **load/** - Load dialog
- **save/** - Save dialog
- **rename/** - Rename dialog

#### Menu System (gui/menu_item/)
70+ menu types organized by category:
- Sound parameters (osc, filter, envelope, lfo, fx)
- Sequence settings (arpeggiator, swing, note settings)
- MIDI/CV settings
- Song/clip settings
- Runtime features
- Each menu item handles display and user interaction

#### Display (hid/display/)
- **numeric_layer/** - 7-segment display driver
- **oled_canvas/** - OLED graphics rendering

### Human Interface Devices (hid/)
- **buttons** - Button handling and shortcuts
- **encoders** - Rotary encoder input
- **led/** - LED matrix control (main grid, sidebar)
- **matrix/** - Button matrix scanning
- **hid_sysex** - HID over SysEx

### Storage & File Management (storage/)

#### Storage Manager
- **storage_manager** (47k lines) - File I/O coordination
  - Song/preset loading/saving
  - Sample library management
  - XML parsing (songs, presets)

#### Audio Loading (storage/audio/)
- Sample file loading (WAV, AIFF)
- Streaming from SD card
- Sample cache management

#### Other Storage
- **cluster/** - Audio sample cluster loading
- **wave_table/** - Wavetable management
- **flash_storage** (37k lines) - Flash memory settings
- **multi_range/** - Multi-sample range handling
- **DX7Cartridge** - DX7 patch bank loading

### Playback System (playback/)
- **playback_handler** (111k lines) - Master playback controller
  - Transport control (play/stop/record)
  - Tempo/sync
  - Section/clip launching
  - Loop management
- **mode/** - Playback modes (session, arranger)

### Memory Management (memory/)
- **general_memory_allocator** - Custom allocator
- **memory_region** (30k lines) - Memory region management
- **cache_manager** - Audio sample cache
- **stealable.h** - Stealable resource interface

### Utility Libraries (util/)
- **container/** - Custom containers (vector, list, hashtable, array)
- **algorithm/** - Algorithms and data structures
- **lookuptables/** - Precalculated lookup tables (sin, exp, etc.)

---

## Key Features (Recent)

### Sound Engine
- **DX7 Synthesis**: Full DX7 FM synth with patch import (.syx)
- **Filters in FM Mode**: Filters now available for FM synths
- **Audio Clip Track Recording**: Record from specific track outputs
- **Compressor Blend Control**: Parallel compression support
- **Reverb HPF**: High-pass filter for reverb

### MIDI
- **MPE Support**: Multi-dimensional polyphonic expression
- **MIDI Follow**: External controller integration with automation feedback
- **MIDI Takeover**: Pickup/scale modes for parameter control
- **SysEx Identity**: Universal SysEx device identification

### UI/UX
- **Audio Export**: Automated clip/track bouncing (SAVE + RECORD)
- **Extended Zoom**: Zoom to entire timeline in single view
- **OLED Improvements**: Better fonts, status display, menu indicators
- **Quick Toggle**: Press SELECT on toggle menus to toggle without entering
- **Launch Event Playhead**: Visual indicator for scheduled clip launches
- **Accessibility Shortcuts**: Alternative shortcuts for mobility restrictions

### Localization (gui/l10n/)
- Multi-language support
- String resource management

---

## Testing Infrastructure

### Test Types
- **tests/unit/** - Unit tests
- **tests/integration/** - Integration tests
- **tests/32bit_unit_tests/** - 32-bit specific tests
- **tests/spec/** - Specification tests
- **tests/fuzz/** - Fuzz testing

---

## Build System

### CMake
- **CMakeLists.txt** - Main build configuration
- Cross-compilation for ARM Cortex-A9
- **dbt.py** - Deluge build tool wrapper

### Toolchain (toolchain/)
- ARM GCC toolchain
- Linker script: `linker_script_rz_a1l.ld`

---

## Development Patterns

### Coding Patterns Observed
1. **Bare Metal**: Direct hardware access, no OS abstractions
2. **Real-Time Safe**: Careful memory management in audio callback
3. **Object-Oriented C++**: Heavy use of inheritance (instruments, clips, views)
4. **Custom Memory Management**: Regions, pools, stealable resources
5. **Large Monolithic Classes**: Some files are very large (200k+ lines)
6. **Callback-Heavy**: Event-driven architecture for UI and MIDI

### Important Conventions
- **ModelStack**: Used throughout for passing context (song, clip, note row, etc.)
- **Action/Consequence**: Undo system pattern
- **Output**: Base class for anything that produces audio (instruments, clips)
- **TimelineCounter**: Base for entities that advance with playback

### Performance Considerations
- **Audio Thread**: Must complete in ~1ms (44.1kHz, buffer size dependent)
- **SD Card Access**: Yielding routines for blocking I/O
- **Sample Streaming**: Cluster-based loading from SD
- **Memory Constraints**: Limited RAM, aggressive caching and stealing

---

## Key Entry Points for Common Tasks

### Adding a New Synth Feature
1. Update `processing/sound/sound.cpp` (rendering)
2. Add parameters to `model/mod_controllable/`
3. Create menu items in `gui/menu_item/`
4. Update XML serialization in `storage/`

### Adding a New View
1. Subclass `gui/views/view.h`
2. Implement button handlers, rendering
3. Register in view manager

### Adding a New MIDI Feature
1. Update `io/midi/midi_engine.cpp`
2. Handle in `midi_device.cpp` or `midi_instrument.cpp`
3. Add UI in menus if needed

### Modifying Playback Behavior
1. Main logic in `playback/playback_handler.cpp`
2. Clip-specific in `model/clip/*.cpp`
3. Transport/timing in `model/song/song.cpp`

---

## External Dependencies

### Libraries
- **FatFs**: FAT filesystem (src/fatfs/)
- **NE10**: ARM NEON math library (src/NE10/)
- **Mutable Instruments DSP**: Reverb code (dsp/reverb/mutable/)

### Drivers (src/deluge/drivers/)
- **dmac/** - DMA controller
- **pic/** - PIC microcontroller (button scanning)
- **ssi/** - SSI audio interface
- **sd/** - SD card driver
- **usb/** - USB host driver
- **oled/** - OLED display
- **uart/** - Debug UART

---

## Documentation Resources

- **docs/features/** - Feature documentation
- **docs/menus/** - Menu hierarchy
- **docs/dev/** - Developer guides
- **docs/CONTRIBUTING.md** - Contribution guidelines
- **docs/community_features.md** - Community feature list
- **docs/ux_principles.md** - UX design principles

---

## Notes for Future Development

### Architecture Strengths
- Well-organized domain separation (model/view/processing)
- Extensive modulation system
- Flexible instrument/clip architecture
- Rich DSP library

### Areas of Complexity
- Some very large source files (200k+ lines in single files)
- Deep inheritance hierarchies
- Memory management requires careful attention
- Real-time constraints throughout audio path

### Common Patterns to Follow
- Use ModelStack for context passing
- Respect audio thread constraints (no allocations, blocking)
- Follow Action/Consequence for undo
- Add menu items for user-facing features
- Update XML serialization for saved state

---

## Quick Reference: File Locations

| Functionality | Location |
|--------------|----------|
| Audio rendering | `processing/engines/audio_engine.cpp` |
| Synth voice | `model/voice/voice.cpp` |
| Synth rendering | `processing/sound/sound.cpp` |
| MIDI processing | `io/midi/midi_engine.cpp` |
| Song structure | `model/song/song.cpp` |
| Clip sequencing | `model/clip/instrument_clip.cpp` |
| Audio clips | `model/clip/audio_clip.cpp` |
| Main UI views | `gui/views/*.cpp` |
| Menu system | `gui/menu_item/**/*.cpp` |
| Playback/transport | `playback/playback_handler.cpp` |
| File I/O | `storage/storage_manager.cpp` |
| Memory allocation | `memory/general_memory_allocator.cpp` |
| DSP effects | `dsp/*/*.cpp` |
| Hardware drivers | `deluge/drivers/` and `RZA1/` |

---

*Last updated: 2025-09-30*
*Firmware Version: c1.2.0 (Chopin)*
*Repository: https://github.com/SynthstromAudible/DelugeFirmware*
