# MIDI in Pharo: the guide (2026)

Everything you need to send and receive MIDI from Pharo 14 with **pharo-sound**: devices, messages, input, output, timing, threads, and recipes.
For a step-by-step application (on-screen keyboard plus a message log), see the [Handling MIDI events tutorial](Tutorial-HandlingMidiEvents.md).

---

## 1. Overview

```
 your code ──► MIDIOutput ─┐                         ┌─► MIDIInput ──► whenMessageDo: [ :msg | … ]
                           │      MIDI-PortMidi      │      ▲
 MIDIMessage (MIDI-Core) ◄─┴── PortMidiFFI / Session ┴──────┘ PortMidiPoller (background)
                                       │
                         PortMidi C library (CoreMIDI · ALSA · WinMM)
```

| Package | Contents | Needs FFI? |
|---|---|---|
| **MIDI-Core** | MIDI messages as objects (`MIDINoteOn`, `MIDIControlChange`…), the byte-stream parser, visitors | no |
| **MIDI-PortMidi** | devices, `MIDIInput` / `MIDIOutput`, polling, filters, the PortMidi binding | yes |
| **MIDI-Tests** | unit tests and loopback tests | |
| **PortMidiDemo** | the older `PortMidiApi`, now a thin layer over MIDI-PortMidi (kept for compatibility) | |
| **MIDI-Tutorial** | the tutorial app: keyboard state, keyboard morph, monitor | |

---

## 2. Installation

```smalltalk
Metacello new
    baseline: 'PharoSound';
    repository: 'github://lucretiomsp/pharo-sound';
    load: #( 'MIDI' ).          "add 'Tests' and 'Tutorial' if you like"
```

Put the PortMidi binary **next to the image**:

| OS | File | Prebuilt in |
|---|---|---|
| macOS | `libportmidi.2.0.3.dylib`. On Apple Silicon it must be an **arm64** build. | `portmidiBuild/` |
| Windows | `portmidi.dll` | `portmidiBuild/` |
| Linux | `libportmidi.so` (or `apt install libportmidi-dev`) | `portmidiBuild/portmidi-ubuntu-latest/` |

**No hardware?** Create a loopback port; everything in this guide works with it.
- **macOS:** *Audio MIDI Setup* → *Window* → *Show MIDI Studio* → *IAC Driver* → tick *Device is online*. This gives you `IAC Driver Bus 1`.
- **Windows:** [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html), which gives you `loopMIDI Port 1`.

---

## 3. Quick start

```smalltalk
"Listen"
in := MIDIInput named: 'IAC Driver Bus 1'.
in whenMessageDo: [ :msg | msg traceCr ].

"Play"
out := MIDIOutput named: 'IAC Driver Bus 1'.
out send: (MIDINoteOn key: 60 velocity: 100 channel: 1).
out send: (MIDINoteOff key: 60 channel: 1) in: 500.       "half a second later (needs latency, see §6)"

"Clean up"
in close. out close.
```

The Transcript shows `Note on C3 Velocity 100 Channel 1`.

---

## 4. Devices

```smalltalk
MIDIDeviceInfo all.          "every device"
MIDIDeviceInfo inputs.       "an Array(IAC Driver Bus 1 (input, CoreMIDI) …)"
MIDIDeviceInfo outputs.

dev := MIDIDeviceInfo inputs first.
dev name.        "'IAC Driver Bus 1'"
dev interface.   "'CoreMIDI'"
dev identifier.  "'CoreMIDI/input/IAC Driver Bus 1'  stays stable, unlike #id"
dev isVirtual.
```

There are four ways to open a port, and they work the same for `MIDIInput` and `MIDIOutput`:

```smalltalk
MIDIInput named: 'IAC Driver Bus 1'.          "by name (signals NotFound if absent)"
MIDIInput open: MIDIDeviceInfo inputs first.  "from a MIDIDeviceInfo"
MIDIInput default.                            "the system default"
MIDIOutput createVirtual: 'Pharo Out'.        "a new port other apps can see (macOS/Linux)"
```

`port isOpen`, `port device`, `port close`. A virtual port is deleted when you close it.

> ⚠️ **A device can be open only once per image.** Opening it a second time fails with
> `PortMidiError: Invalid device ID (-9999)`. Close the old port first;
> `PortMidiSession current ports` lists what is open.

**Hot-plug:** PortMidi sees new devices only after re-initialisation. `PortMidiSession current refresh` rescans the devices, which **closes every open port**.

---

## 5. Messages

### 5.1 One class per kind

```
MIDIMessage
├── MIDIChannelMessage
│   ├── MIDINoteMessage ── MIDINoteOn, MIDINoteOff
│   ├── MIDIControlChange   MIDIProgramChange   MIDIPitchBend
│   └── MIDIPolyAftertouch  MIDIChannelPressure
├── MIDISystemCommon ── MIDISysEx, MIDISongPosition, MIDISongSelect, MIDIQuarterFrame, MIDITuneRequest
├── MIDIRealtime ── MIDIClock, MIDIStart, MIDIStop, MIDIContinue, MIDIActiveSense, MIDIReset
└── MIDIUndefined
```

### 5.2 Creating messages

```smalltalk
MIDINoteOn key: 60 velocity: 100 channel: 1.
MIDINoteOff key: 60 channel: 1.
MIDIControlChange controller: 7 value: 100 channel: 1.       "volume"
MIDIControlChange allNotesOff: 1.     "also: allSoundOff:, resetAllControllers:"
MIDIProgramChange program: 5 channel: 10.
MIDIPitchBend value: 8192 channel: 1.                          "0..16383, 8192 = centre"
MIDIPitchBend semitones: 2 range: 12 channel: 1.               "+2 semitones on a ±12 wheel"
MIDIPolyAftertouch key: 60 pressure: 40 channel: 1.
MIDIChannelPressure pressure: 40 channel: 1.
MIDISysEx data: #[ 16r7E 16r7F 16r06 16r01 ].                  "F0 … F7 are added for you"
MIDISongPosition beat: 16.
MIDIClock new.  MIDIStart new.  MIDIStop new.  MIDIContinue new.
```

Channels are **1–16**. Keys, velocities and controller values are 0–127.

### 5.3 Reading messages

```smalltalk
msg := MIDINoteOn key: 69 velocity: 64 channel: 2.
msg key.            "69"
msg velocity.       "64"
msg floatVelocity.  "0.5039…"
msg noteName.       "'A3'  (middle C = C3, as in JUCE)"
msg frequency.      "440.0"
msg channel.        "2"
msg bytes.          "#[145 69 64]"
msg timestamp.      "PortTime ms. 0 for messages you build yourself"
msg description.    "'Note on A3 Velocity 64 Channel 2'"
msg label.          "'NoteOn'"

msg isNoteOn.  msg isController.  msg isRealtime.  msg isForChannel: 2.
(MIDIControlChange controller: 64 value: 127 channel: 1) isSustainPedalOn.

(MIDIPitchBend value: 9000 channel: 1) bend.   "808  (signed, −8192..8191)"
msg withChannel: 5.                            "a copy on channel 5"
msg withTimestamp: 1234.                       "a copy with another timestamp"
```

Messages are compared by **class and bytes**; the timestamp is ignored.

Note helpers on the class side:

```smalltalk
MIDIMessage noteName: 60.                        "'C3'"
MIDIMessage noteName: 60 octaveForMiddleC: 4.    "'C4'  (scientific pitch)"
MIDIMessage frequencyOf: 60.                     "261.6…"
MIDIMessage frequencyOf: 69 tuning: 432.         "432.0"
```

### 5.4 Parsing bytes

```smalltalk
MIDIMessage fromBytes: #[ 16r90 60 100 ].   "Note on C3 …"
MIDIMessage fromBytes: #[ 16r90 60 0 ].     "a MIDINoteOff: velocity 0 means note-off"
```

To parse a raw byte stream (from a file, a socket, or serial) use `MIDIStreamParser`. It handles running status, SysEx spread over several chunks, and realtime bytes mixed in:

```smalltalk
parser := MIDIStreamParser onMessage: [ :msg | msg traceCr ].
parser parse: #[ 16r90 60 100  62 100  16rF8  64 100 ] at: 0.
"Note on C3 …, Note on D3 … (running status), Clock, Note on E3 …"
```

---

## 6. Sending

```smalltalk
out := MIDIOutput named: 'IAC Driver Bus 1'.
out send: (MIDINoteOn key: 60 velocity: 100 channel: 1).
out sendAll: { MIDIProgramChange program: 0 channel: 1. MIDINoteOn key: 64 velocity: 90 channel: 1 }.
out send: (MIDISysEx data: #[ 16r7E 16r7F 16r06 16r01 ]).    "SysEx works the same way"
out allNotesOff.     "CC 123 on all 16 channels"
out panic.           "All Sound Off + All Notes Off + Reset Controllers on all channels"
out close.
```

### Scheduled output (latency)

By default an output has **latency 0**: PortMidi sends at once and **ignores timestamps**. Open it with a latency to schedule messages on the PortTime clock. PortMidi does the timing, not Smalltalk, so it stays accurate even when the image is busy.

```smalltalk
out := MIDIOutput
    open: (MIDIOutput devices detect: [ :d | d name = 'IAC Driver Bus 1' ])
    latency: 10.                                     "ms"
t := out now.                                        "PortTime ms"
out send: (MIDINoteOn key: 60 velocity: 100 channel: 1) at: t + 100.
out send: (MIDINoteOff key: 60 channel: 1) at: t + 600.
out send: (MIDINoteOn key: 67 velocity: 100 channel: 1) in: 1000.  "relative"
out abort.                                           "drop everything still pending"
```

Timestamps must be **non-decreasing** within a port. A message stamped earlier than one already sent goes out after it.

---

## 7. Receiving

### 7.1 Three kinds of subscriber

`whenMessageDo:` accepts anything that understands `value:`.

**A block**, for quick jobs:

```smalltalk
in whenMessageDo: [ :msg | msg isNoteOn ifTrue: [ msg noteName traceCr ] ].
```

**A `MIDIMessageHandler`**, which maps message classes to blocks. A class also matches its subclasses, and the most specific match wins:

```smalltalk
in whenMessageDo: (MIDIMessageHandler new
    on: MIDINoteOn do: [ :note | synth play: note key velocity: note floatVelocity ];
    on: MIDINoteOff do: [ :note | synth release: note key ];
    on: MIDIControlChange do: [ :cc | synth set: cc controller to: cc value / 127.0 ];
    yourself).
```

**A `MIDIMessageVisitor` subclass**, for real objects with their own state. Override only the `visit…:` methods you need. Everything else falls back through the hierarchy (`visitNoteOn:` → `visitNoteMessage:` → `visitChannelMessage:` → `visitMessage:`, which does nothing).

```smalltalk
MIDIMessageVisitor << #NoteCounter
    slots: { #count };
    package: 'MyMidi'.

NoteCounter >> visitNoteOn: aNote
    count := (count ifNil: [ 0 ]) + 1

NoteCounter >> count
    ^ count ifNil: [ 0 ]

counter := NoteCounter new.
in whenMessageDo: counter.
```

### 7.2 Many subscribers, unsubscribing, errors

```smalltalk
handler := [ :msg | msg traceCr ].
in whenMessageDo: handler.          "any number of subscribers"
in unsubscribe: handler.            "the object you subscribed is the key"
in whenErrorDo: [ :err | err traceCr ].    "read errors, e.g. a buffer overflow"
```

An error inside a subscriber **does not stop input** or the other subscribers. It is logged, and the last one is kept in `PortMidiPoller current lastFailure`.

### 7.3 Filtering at the source

PortMidi can drop messages before Pharo ever sees them:

```smalltalk
in filter: MIDIFilter clock , MIDIFilter activeSensing.   "combine with #,"
in filter: MIDIFilter realtime.     "all realtime and SysEx noise"
in filter: MIDIFilter none.         "receive everything"
in channels: #( 1 10 ).             "only channel messages on channels 1 and 10"
```

Available filters: `activeSensing aftertouch channelAftertouch clock control mtc note pitchBend play polyAftertouch program realtime reset songPosition songSelect sysEx systemCommon tick tune undefined`.
**By default an input filters active sensing only.**

---

## 8. Time

All timestamps use **PortTime**: milliseconds since PortMidi started.

```smalltalk
PortMidiSession current time.     "now"
out now.                          "the same clock"
msg timestamp.                    "when the message arrived, stamped by the driver"
```

Use `msg timestamp`, **not** the time your handler happens to run. Handlers run a little later (see §9), but the timestamp is exact. Incoming timestamps and `send:at:` use the same clock, so recording and playing back line up.

---

## 9. Processes and the UI

```
PortMidiPoller poll process      timingPriority - 1   reads, parses, enqueues. Never runs your code.
MIDI delivery process            userSchedulingPriority   runs your whenMessageDo: subscribers
Morphic UI process               userSchedulingPriority   draws, handles events
```

- Subscribers may be slow or fail without losing input; the poll process keeps reading.
- Subscribers do **not** run in the UI process. Before touching Morphic or Spec objects, hand the work over:

```smalltalk
in whenMessageDo: [ :msg | UIManager default defer: [ myList addItem: msg ] ].
"or, from MIDI-Tutorial, wrap any subscriber:"
in whenMessageDo: (MIDIDeferredHandler on: [ :msg | myList addItem: msg ]).
```

- Polling every 1 ms is the default; change it with `PortMidiPoller current interval: 2`.
- Latency is poll interval + scheduling, a few ms on an idle image. Fine for control and recording. For live synth playing, see [MIDI-input-delivery.md](MIDI-input-delivery.md).

---

## 10. Lifecycle and errors

- **Starting:** `PortMidiSession` starts PortMidi on first use; you never call `Pm_Initialize` yourself.
- **Image save and restart:** open ports become invalid after a restart, and the session invalidates them so the VM cannot crash. Reopen your ports after startup. On quit, every port is closed and PortMidi is terminated.
- **Errors:** every PortMidi failure becomes a `PortMidiError`, with `code`, `messageText` and the driver's `hostText` when there is one.

```smalltalk
[ MIDIInput named: 'IAC Driver Bus 1' ]
    on: PortMidiError do: [ :e | e messageText traceCr ].
[ MIDIOutput named: 'Nope' ] on: NotFound do: [ :e | 'no such device' traceCr ].
```

---

## 11. Recipes

### MIDI thru with transposition

```smalltalk
in := MIDIInput named: 'Keyboard'.
out := MIDIOutput named: 'Synth'.
in whenMessageDo: (MIDIMessageHandler new
    on: MIDINoteMessage do: [ :n |
        out send: (n class key: n key + 12 velocity: n velocity channel: n channel) ];
    on: MIDIMessage do: [ :m | out send: m ];          "everything else unchanged"
    yourself).
```

### Channel router (keyboard split)

```smalltalk
in whenMessageDo: [ :m |
    m isNoteOnOrOff ifTrue: [
        out send: (m withChannel: (m key < 60 ifTrue: [ 2 ] ifFalse: [ 1 ])) ] ].
```

### Follow an external clock (BPM)

MIDI clock runs at 24 pulses per quarter note.

```smalltalk
| last |
in whenMessageDo: [ :m |
    m isClock ifTrue: [
        last ifNotNil: [ bpm := 60000 / ((m timestamp - last) * 24) ].
        last := m timestamp ].
    m isStart ifTrue: [ 'start' traceCr ].
    m isStop ifTrue: [ 'stop' traceCr ] ].
```

(Averaging over a few pulses gives a steadier value.)

### Record and play back

```smalltalk
take := OrderedCollection new.
in whenMessageDo: [ :m | m isChannelMessage ifTrue: [ take add: m ] ].
"… play …  then:"
out := MIDIOutput open: (MIDIOutput devices detect: [ :d | d name = 'Synth' ]) latency: 10.
start := out now + 200.
t0 := take first timestamp.
take do: [ :m | out send: m at: start + (m timestamp - t0) ].
```

### A metronome, scheduled in advance

```smalltalk
out := MIDIOutput open: (MIDIOutput devices detect: [ :d | d name = 'IAC Driver Bus 1' ]) latency: 10.
t := out now + 100.
0 to: 15 do: [ :beat | | time |
    time := t + (beat * 500).                    "120 BPM"
    out send: (MIDINoteOn key: (beat \\ 4 = 0 ifTrue: [ 76 ] ifFalse: [ 77 ]) velocity: 100 channel: 10) at: time.
    out send: (MIDINoteOff key: 76 channel: 10) at: time + 50.
    out send: (MIDINoteOff key: 77 channel: 10) at: time + 50 ].
```

### MIDI learn

```smalltalk
learned := nil.
in whenMessageDo: [ :m | (learned isNil and: [ m isController ]) ifTrue: [ learned := m controller ] ].
"move a knob, then:"
in whenMessageDo: [ :m | (m isController and: [ m controller = learned ]) ifTrue: [ volume := m value / 127.0 ] ].
```

### Let other apps send MIDI to Pharo (macOS/Linux)

```smalltalk
in := MIDIInput createVirtual: 'Pharo In'.       "shows up as a destination in your DAW"
in whenMessageDo: [ :m | m traceCr ].
```

---

## 12. Testing your MIDI code

- Keep logic in plain objects (visitors, models) and feed them messages directly, without any port:

  ```smalltalk
  counter := NoteCounter new.
  counter value: (MIDINoteOn key: 60 velocity: 1 channel: 1).
  self assert: counter count equals: 1.
  ```

- For end-to-end tests, send to the loopback port and wait for the messages. Copy the pattern from `MIDILoopbackTest` (it skips itself when no loopback port exists).
- Always close ports in `tearDown`; a port left open makes the next test's open fail (see §4).

---

## 13. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Could not find symbol … in module libportmidi…` | The library is missing, in the wrong place, or the wrong architecture. Put it next to the image; on Apple Silicon use the arm64 build (`file libportmidi.2.0.3.dylib`). |
| `Invalid device ID (-9999)` | The device is already open in this image (a forgotten window or Playground). Close it; check `PortMidiSession current ports`. |
| `NotFound` from `named:` | The name is wrong or the device is offline. Check `MIDIDeviceInfo inputs`; after plugging in, use `PortMidiSession current refresh`. |
| Nothing received | Is the IAC bus online? Is a filter or channel mask active? Is the subscriber still subscribed? |
| `send:at:` timing ignored | The output was opened with latency 0. Use `MIDIOutput open:latency:`. |
| UI glitches or a debugger in a handler | You touched Morphic/Spec from the delivery process. Use `UIManager default defer:` or `MIDIDeferredHandler`. |
| Messages lost while flooding | Filter clock and active sensing; check `whenErrorDo:` for buffer overflows. |

---

## 14. Cheat sheet

```smalltalk
MIDIDeviceInfo inputs / outputs / all
MIDIInput  named: | open: | default | createVirtual:
MIDIOutput named: | open: | open:latency: | default | createVirtual:
port close | isOpen | device

in whenMessageDo: aBlockOrVisitorOrHandler   in unsubscribe: it
in whenErrorDo: [ :e | ]                     in filter: MIDIFilter clock , MIDIFilter activeSensing
in channels: #( 1 2 )

out send: m | send: m at: t | send: m in: ms | sendAll: ms | now | abort | allNotesOff | panic

MIDINoteOn key:velocity:channel:   MIDINoteOff key:channel:   MIDIControlChange controller:value:channel:
MIDIProgramChange program:channel:  MIDIPitchBend value:channel: | semitones:range:channel:
MIDISysEx data:   MIDIClock new   MIDIStart new   MIDIStop new
MIDIMessage fromBytes:   MIDIStreamParser onMessage: [ :m | ]   parser parse: bytes at: t

m key velocity channel controller value program bend bytes timestamp description noteName frequency
m isNoteOn isNoteOff isController isPitchBend isSysEx isRealtime isClock isForChannel:
m withChannel: | withTimestamp:

PortMidiSession current time | ports | refresh        PortMidiPoller current interval: | lastFailure
```

---

## 15. Legacy API

Code written for the original `PortMidiApi` still works. It now runs on MIDI-PortMidi:

```smalltalk
PortMidiApi inputPortNames.
port := PortMidiApi inputPortNamed: 'IAC Driver Bus 1'.
port onMessageReceiveDo: [ :bytes | bytes traceCr ].     "raw bytes"
(PortMidiApi outputPortNamed: 'IAC Driver Bus 1') sendMessage: #[ 144 60 100 ].
```

For new code, prefer `MIDIInput` / `MIDIOutput` and message objects.

---

**See also:** [Tutorial: Handling MIDI events](Tutorial-HandlingMidiEvents.md) · [MIDI input delivery design](MIDI-input-delivery.md) · [PortMidi](https://github.com/PortMidi/portmidi)
