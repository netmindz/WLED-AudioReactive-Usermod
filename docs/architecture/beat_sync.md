# Experiment: a beat that stays in step

**AI use:** written with Claude Code. The idea is Will's.

Instead of sending beats over UDP sync, every device runs its own beat all the time. The sender shares its tempo and the time of its latest beat 4 times a second, and receivers gently correct their own beat. Lost or late packets don't matter, because the beat simply continues.

There is no beat detection: the tempo comes from the settings. This only tests whether devices stay in step.

## Try it on two devices

1. In the AudioReactive settings of both, enable `beat`. No microphone or music is needed.
2. Give them a different `BPM`, for example 128 on the sender and 100 on the receiver.
3. Set the sound sync mode to "send" on one, and "receive" on the other. The microphone type of the sender must not be "none".
4. All LEDs flash white on each beat. The receiver should change to the sender's tempo, and be in step within about 10 seconds.
5. Switch the sender off. The receiver should keep the tempo.

The LEDs only change when WLED draws a frame, so expect the flashes to differ by up to about one frame.

## How it works

- A packet contains the sender's clock, the time of its latest beat, and the length of a beat (18 bytes).
- Network delay only ever makes packets late. So the fastest packet of the last 8 seconds shows the difference between both clocks.
- Corrections make the beat run at most a tenth faster or slower, so it never jumps.

Older receivers don't know this packet. They may skip an audio packet, or briefly show an unknown format.
