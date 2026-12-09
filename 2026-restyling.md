## Summary

In 2026 pharo-sound is being modernised: cleaned up, refactored and narrowed
down to what Pharo actually needs from a sound library today. In short:

- **New MIDI API**, modern and robust, with a design inspired by
  [JUCE](https://juce.com), the reference framework in audio software.
- **Audio file reading for both WAV and AIFF**. Before, only AIFF was supported.
- **BPM (tempo) detector**, already working well.
- **Morphic UI removed.** Its replacements are built with Bloc in
  **CoypuIDE**.
- **Legacy Squeak `Sound` synthesis classes removed.** Their job is now done
  by **Phausto** and **PhucK**.
- **FFT analysis** is the next step. It works now and will be added once the
  design is final.

The result is a smaller library that is easier to maintain and well tested,
and that fits with the rest of the Pharo audio ecosystem.

---

## 1. New MIDI API (`MIDI-Core` + `MIDI-PortMidi`)

The MIDI layer has been rewritten. The design takes ideas from JUCE's
`juce_audio_devices` / `juce_audio_basics` MIDI classes: devices, input and
output ports, and a typed hierarchy of messages. It still uses
[PortMidi](https://github.com/PortMidi/portmidi) through uFFI underneath.

**`MIDI-Core`** is independent of any platform:

- A typed message hierarchy: `MIDIMessage` → `MIDIChannelMessage`,
  `MIDINoteOn`, `MIDINoteOff`, `MIDIControlChange`, `MIDIProgramChange`,
  `MIDIPitchBend`, `MIDIPolyAftertouch`, `MIDIChannelPressure`, `MIDISysEx`,
  real-time messages (`MIDIClock`, `MIDIStart`, `MIDIStop`, `MIDIContinue`,
  `MIDIActiveSense`, `MIDIReset`), system common messages, and more.
- `MIDIStreamParser`: a parser built as a state machine that turns raw bytes
  into message objects. It handles running status, SysEx, and real-time bytes
  that arrive in the middle of another message.
- `MIDIMessageHandler` (dispatch by message class) and `MIDIMessageVisitor`.

**`MIDI-PortMidi`** is the backend:

- `MIDIDeviceInfo`, `MIDIInput`, `MIDIOutput`, `MIDIPort`, `PortMidiSession`,
  `PortMidiPoller`, `PortMidiFFI`.
- Virtual ports, so other apps can see Pharo as a MIDI source (macOS, Linux).
- Scheduled sending with latency and timestamps.
- Input filters (`MIDIFilter`) and channel filtering.
- Input is delivered safely: handlers run in their own process, and if a
  handler fails the input keeps flowing.
- Proper errors (`PortMidiError`, `MIDIInputError`), and ports are cleaned up
  when the image quits or restarts.

```smalltalk
out := MIDIOutput named: 'IAC Driver Bus 1'.
out send: (MIDINoteOn key: 60 velocity: 100 channel: 1).

in := MIDIInput default.
in whenMessageDo: (MIDIMessageHandler new
	on: MIDINoteOn do: [ :note | note key traceCr ];
	on: MIDIControlChange do: [ :cc | cc value traceCr ];
	yourself).
```

The tests are in `MIDI-Tests`: messages, the stream parser, visitors, PortMidi,
and a loopback test.
Documentation: `PortMidiApi.md`, `doc/MIDI.md`, `doc/MIDI-Guide.md`,
`doc/MIDI-input-delivery.md`, `doc/Tutorial-HandlingMidiEvents.md`.

## 2. Audio file reading: WAV and AIFF

New classes in `Sound` give one common interface for audio file formats:

- `DJAudioFormat`, the abstract format
- `DJWavAudioFormat`, new: WAV support
- `DJAiffAudioFormat`, AIFF support
- `DJAudioFileInfo`, file metadata (sample rate, channels, bit depth,
  duration…)

This work comes from the **GSoC 2026** student project. `AIFFFileReader` has
also been fixed: it no longer uses the deprecated `FileStream`.

## 3. BPM / tempo detection

- `DJOnsetEnvelope` computes an onset (novelty) envelope from the audio signal.
- `DJTempoEstimator` estimates the tempo (BPM) from that envelope.

It works very well on real material; a demo video is on the Pharo Discord.
Tests: `DJOnsetEnvelopeTest` and `DJTempoEstimatorTest`, using synthetic
signals from `DJTestSignals`.

**Next:** the FFT-based spectral analysis I have been implementing will be
added to the package once its design is final. It is already working.

## 4. Removed: Morphic user interface

The whole `SoundMorphicUserInterface` package (about 23 classes) has been
removed, along with the Morphic `WaveEditor`. Their replacements are built with
**Bloc** in the **CoypuIDE** package, in line with Pharo's move from Morphic to
Bloc.

## 5. Removed: legacy Squeak `Sound` classes

The original `Sound` package was Squeak's sound system from about 1998–2003
(`AbstractSound`, `FMSound`, `PluckedSound`, `SoundPlayer`, `SoundBuffer`,
codecs, `SoundRecorder`, …). It has gone from **44 classes to 9**. The reasons:

- **It makes no sound in Pharo 14.** The only output driver loaded is
  `NullSoundDriver`, and the C plugins it relied on (`SoundPlugin`,
  `SoundGenerationPlugin`, `FFTPlugin`, codec plugins) are not in the VM.
- **Performance was poor.** It mixes 16-bit fixed-point audio in a Smalltalk
  process, paced with `Delay`.
- **The design is out of date** compared with today's audio architectures.
- **Better tools exist:**
  - [Phausto](https://github.com/lucretiomsp/phausto): synthesis and DSP
    through Faust, running natively
  - [PhucK](https://github.com/lucretiomsp/Phuck): ChucK integration


---

## Package layout after the modernisation

| Package | Contents |
|---|---|
| `MIDI-Core` | MIDI messages, stream parser, handler/visitor |
| `MIDI-PortMidi` | PortMidi uFFI backend: devices, ports, session, polling |
| `MIDI-Tests` | MIDI tests, including loopback |
| `Sound` | WAV/AIFF formats, file info, onset envelope, tempo estimator, FFT/FWT |
| `Sound-Tests` | Onset and tempo tests with synthetic signals |
| `PortMidiDemo` | Earlier uFFI MIDI work (still present, to be reviewed) |
| `BaselineOfPharoSound` | Metacello baseline |


