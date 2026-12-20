Apps for music makers and players, for iPhone and iPad.

## Contents

| | App | For | Links |
|---|---|---|---|
| <img src="images/midi-mind-manager-logo.jpg" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover;"> | **[Midi Mind Manager](#midi-mind-manager)**<br>Program the Midi Mind hardware MIDI processor | iPhone, iPad | [App Store](https://apps.apple.com/us/app/midi-mind-manager/id6747541316) · [Help](MidiMindHelp.html) |
| <img src="midiloom/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover;"> | **[MidiLoom](#midiloom)**<br>Visual MIDI routing and processing | iPad | [App Store](https://apps.apple.com/us/app/midiloom/id6755164197) · [Support](midiloom/) |
| <img src="loopsong/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover;"> | **[LoopSong](#loopsong)**<br>A song-structured live looper | iPad | [App Store](https://apps.apple.com/us/app/loopsong/id6813758592) · [Support](loopsong/) |
| <img src="mazemage/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover;"> | **[MazeMage](#mazemage)**<br>Maze running with treasure, hazards, keys and portals | iPhone, iPad | [App Store](https://apps.apple.com/us/app/mazemage-labyrinth-puzzle/id6814596604) · [Support](mazemage/) |
| <img src="unlit/images/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover;"> | **[Unlit: Find Your Way Back](#unlit)**<br>A memory game in the dark | iPhone, iPad | Coming soon · [Website](unlit/) |

---

# Midi Mind Manager
**Professional MIDI Processing & Transformation**

<img src="gifs/midi-mind-device.gif" alt="Midi Mind Device" style="width: 30%;">

*The Midi Mind hardware processor with MIDI TRS-A I/O and USB-C power*

## Overview

The **Midi Mind** is a compact, professional MIDI processor designed for live performance, studio recording, and creative experimentation. Featuring MIDI TRS-A input and output with USB-C power, it transforms MIDI messages in real-time using a powerful yet intuitive programming language.

**Key Features:**
- **Hardware-based processing** with ultra-low latency
- **Real-time MIDI transformation** for live performance
- **Intuitive programming language** for complex routing and effects
- **Professional connectivity** via MIDI TRS-A standard
- **USB-C powered** for reliable operation
- **Bluetooth configuration** via Midi Mind Manager app

### Hardware
The Midi Mind device sits between your MIDI controller and sound modules, processing every MIDI message according to your programmed rules:

**Input:** MIDI TRS-A from keyboards, controllers, DAWs, or other MIDI sources  
**Processing:** Real-time transformation using custom rule language  
**Output:** MIDI TRS-A to synthesizers, DAWs, effects processors, or other MIDI devices  
**Power:** USB-C for stable, reliable operation  
**Configuration:** Wireless via Bluetooth using the Midi Mind Manager app  

### Programming Language
Create powerful MIDI transformations with an expressive rule-based language:

```
// Route piano split - bass and treble to different channels
noteOn(ch, note, vel) & note < 60 -> noteOn(1, note, vel);     // Bass channel
noteOn(ch, note, vel) & note >= 60 -> noteOn(2, note, vel);    // Piano channel

// Add automatic harmony
noteOn(ch, note, vel) -> 
  noteOn(ch, note, vel),        // Original note
  noteOn(3, note + 4, vel),     // Add major third
  noteOn(4, note + 7, vel);     // Add perfect fifth
```

## Use Cases

### Live Performance
- **Keyboard splits** for bass/piano combinations
- **Dynamic layering** controlled by velocity or controllers
- **Effect routing** to different outputs
- **Real-time harmonization** and chord generation
- **Failsafe MIDI routing** between multiple devices

### Studio Recording
- **Velocity curves** for consistent dynamics
- **Channel mapping** for multi-timbral setups
- **MIDI effects processing** before reaching your DAW
- **Controller remapping** for different instruments
- **Automatic chord and melody generation**

### Creative/Experimental
- **Complex arpeggiation** with custom patterns
- **Algorithmic composition** using global variables and logic
- **Time-based effects** like echoes and delays
- **Interactive control systems** that respond to playing style
- **Live-coded MIDI manipulation** during performance

## Midi Mind Manager App

<img src="images/midi-mind-manager-logo.jpg" alt="Midi Mind Manager" style="width: 30%;">

*The Midi Mind Manager provides a complete development environment for MIDI rules*

The **Midi Mind Manager** iOS and Android app is your control center for one or more Midi Mind devices:

### Rule Development
- **Syntax-highlighted editor** with intelligent error detection
- **Real-time testing** on connected hardware
- **Comprehensive examples** for every use case
- **File organization** with folders and tagging

### Device Management
- **Multi-device support** with custom naming
- **Wireless rule deployment** via Bluetooth
- **Firmware updates** for new features and improvements
- **Connection monitoring** with signal strength indication

### Testing & Monitoring
- **Live MIDI logging** to see exactly what's happening
- **Rule validation** with automated testing sequences
- **Performance monitoring** for complex rule sets
- **Troubleshooting tools** for connection and rule issues

## Getting Started

**[→ Quick Start Guide](MidiMindHelp.html#quick-start)** - Connect your device and write your first rules in 5 minutes

1. **Hardware Setup:** Connect MIDI input/output via TRS-A cables, power via USB-C
2. **Download App:** Get Midi Mind Manager from the [App Store](https://apps.apple.com/us/app/midi-mind-manager/id6747541316) or Google Play  
3. **Connect & Configure:** Pair via Bluetooth and follow the Quick Start Guide
4. **Deploy Rules:** Write transformations and deploy to your device

## Documentation & Support

### 📖 Complete Documentation
**[→ Interactive Help System](MidiMindHelp.html)**

Comprehensive documentation with search, examples, and step-by-step guides.

### 🚀 Quick Access
- **[Getting Started Guide](MidiMindHelp.html#quick-start)** - Your first rules in 5 minutes
- **[Route & Filter MIDI](MidiMindHelp.html#route-filter-midi)** - Channel routing and filtering examples  
- **[Transform Notes & Controllers](MidiMindHelp.html#transform-notes-controllers)** - Transpose, velocity, chord generation
- **[Language Reference](MidiMindHelp.html#language-reference)** - Complete syntax documentation
- **[Testing Your Rules](MidiMindHelp.html#testing-basics)** - How to validate your rules work
- **[Troubleshooting](MidiMindHelp.html#troubleshooting)** - Connection and rule problems

### 📧 Technical Support
For technical support and questions: **jared.smythe.innovation@gmail.com**

---

*Midi Mind transforms MIDI in real-time with professional reliability and creative flexibility. From simple channel routing to complex algorithmic processing, unlock new possibilities in your MIDI workflow.*

---

## More apps

<a id="midiloom"></a>
### <img src="midiloom/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover; vertical-align: middle; margin-right: 10px;"> MidiLoom
A visual MIDI processor for iPad. Build a graph of nodes on a canvas to route, filter, transform and generate MIDI between your USB and Bluetooth devices, other apps and its built-in sounds, in real time.

**[App Store](https://apps.apple.com/us/app/midiloom/id6755164197)** · **[Support](midiloom/)**

<a id="loopsong"></a>
### <img src="loopsong/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover; vertical-align: middle; margin-right: 10px;"> LoopSong
A song-structured live looper for iPad.

**[App Store](https://apps.apple.com/us/app/loopsong/id6813758592)** · **[Support](loopsong/)**

<a id="mazemage"></a>
### <img src="mazemage/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover; vertical-align: middle; margin-right: 10px;"> MazeMage: Labyrinth Puzzle
Guide your mage from the start to the glowing portal before time runs out, gathering coins and treasure along the way. Coins buy permanent upgrades and one-use abilities, and weekly mazes put you on a leaderboard. For iPhone and iPad.

**[App Store](https://apps.apple.com/us/app/mazemage-labyrinth-puzzle/id6814596604)** · **[Support](mazemage/)**

<a id="unlit"></a>
### <img src="unlit/images/icon.png" alt="" style="width: 48px; height: 48px; border-radius: 11px; object-fit: cover; vertical-align: middle; margin-right: 10px;"> Unlit: Find Your Way Back
A memory game in the dark, for iPhone and iPad. The lights lead you in; then they go out, and you find your way back from memory. Coming soon to the App Store.

**[Website](unlit/)**
