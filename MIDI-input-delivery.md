How incoming MIDI travels from PortMidi to your code, why it is built this way,
and the direct real-time callback we may add later.

## Current design: queued announcements

```
CoreMIDI / ALSA / WinMM
        │  (PortMidi's own buffer, 1024 events per input)
        ▼
PortMidiPoller ── process at Processor timingPriority - 1, every `interval` ms (default 1)
   for each open MIDIInput:
      Pm_Read → PmEvents (packed bytes + PortTime ms timestamp)
      MIDIStreamParser → MIDIMessage (sysex reassembled, realtime split out)
      enqueue MIDIMessageReceived  ─┐
                                    │  SharedQueue
MIDI delivery ── process at Processor userSchedulingPriority
      announcer announce: …   ◄────┘
        ▼
whenMessageDo: [ :msg | … ]  /  a MIDIMessageVisitor  /  a MIDIMessageHandler
```

```smalltalk
in := MIDIInput named: 'IAC Driver Bus 1'.
in whenMessageDo: [ :msg | msg traceCr ].
in whenMessageDo: (MIDIMessageHandler new
	on: MIDINoteOn do: [ :note | synth play: note key ];
	on: MIDIControlChange do: [ :cc | synth set: cc controller to: cc value ];
	yourself).
in whenErrorDo: [ :error | error traceCr ].   "e.g. PortMidi buffer overflow"
in filter: MIDIFilter clock , MIDIFilter activeSensing.
in channels: #(1 10).
```

Why it is split in two processes:

- **The poller never runs user code.** It only reads, parses and enqueues, so a
  slow or blocking handler cannot make PortMidi's buffer overflow and lose
  input, and a handler error cannot stop polling for every port. Read errors
  become `MIDIInputError` announcements, so polling goes on.
- **Handlers run at user priority.** They may touch the UI, allocate, log or
  open a debugger without starving the timing-priority processes (Delay
  scheduling, audio).
- **Failures are contained.** `whenMessageDo:` wraps each subscriber, and the
  delivery loop has its own guard as a last resort. A failing handler is
  written to the Transcript and kept in `PortMidiPoller current lastFailure`,
  and the other subscribers still get the message.
- **Timestamps are kept.** Every `MIDIMessage` has the PortMidi timestamp
  (PortTime ms, the same clock as `MIDIOutput>>now`), so queueing delay does
  not distort timing information. Use `msg timestamp`, not the time you
  received it.

Cost: latency = poll interval (≤ 1 ms) + the wait until the user-priority
process gets scheduled. On an idle image this is well under a few ms. Under
heavy UI load it can grow, because handlers run behind the UI process. That is
fine for recording, sequencing and controllers. It is not ideal for
playing a synth live with the tightest possible feel.

## Possible addition: a direct real-time callback

JUCE delivers input through `MidiInputCallback::handleIncomingMidiMessage`,
called **on the MIDI thread** as soon as a message is parsed. It is fast, and
the rules come with it: no blocking, no allocation, no UI.

If we need that, it would be opt-in, per input, and coexist with
announcements:

```smalltalk
in realtimeHandler: [ :msg | dsp noteOn: msg ].   "called from the poller process"
```

Sketch:

- `MIDIInput` gets a `realtimeHandler` slot whose default is a null object
  (an object that answers `value:` by doing nothing), so there is no
  `ifNil:` on the hot path.
- The parser's action becomes `[ :msg | realtimeHandler value: msg. self enqueue: msg ]`.
  The handler runs at `timingPriority - 1` inside `pollOnce`. Its errors are
  caught there and announced as `MIDIInputError`, so polling survives.
- Documented contract: return quickly, don't wait on semaphores held by
  lower-priority processes, don't touch Morphic/Spec. Hand work to another
  process with a SharedQueue if needed.
- Lower latency still would need event-driven input rather than polling:
  for example a PortMidi callback via `FFICallback` (only safe with a threaded
  FFI), or a `Semaphore` signalled from C. That is a bigger step and not
  planned.

We start with announcements only. The direct callback is worth adding when a
live-playing use case (Phausto/Coypu synths) shows the queued latency matters.
