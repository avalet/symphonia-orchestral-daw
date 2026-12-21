# Symphonia — Agent-Controlled Orchestral DAW

A self-contained, web-based Orchestral Digital Audio Workstation powered by the Web Audio API, designed to be controlled directly by an AI agent (or via its live JSON Score protocol & `window.DAW` API).

## Features

- **22-Track Full Symphonic Orchestra** with deep bass foundation:
  - **Strings**: Violins I, Violins II, Violas, Cellos, Contrabass (with sub-sine reinforcement)
  - **Woodwinds**: Flute, Oboe, Clarinet, Bass Clarinet, Bassoon, Contrabassoon
  - **Brass & Organ**: French Horns, Trumpets, Trombones, Bass Trombone, Tuba, Cimbasso (Sub Brass), Pipe Organ Pedal (32')
  - **Percussion & Plucked**: Concert Harp, Celesta, Timpani, Gran Cassa (Concert Bass Drum)
- **Concert Hall Convolution Reverb**: Algorithmic stereo impulse response with per-track sends and master wet/dry mix.
- **Arrangement, Piano Roll & Live Mixer Views** with real-time level meters, Mute/Solo, Pan, and articulation switching (`arco`, `staccato`, `pizzicato`, `tremolo`, `marcato`).
- **Export**: Standard MIDI File (`.mid`) and Offline 16-bit WAV audio rendering (`.wav`).
- **Zero Build Step**: Open `index.html` in any modern browser.
