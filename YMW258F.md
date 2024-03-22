# Address map

| Address | Description |
|:--- | :--- |
| 0x0 | PCM data write |
| 0x1 | [PCM channel latch](#pcm-channel-latch) |
| 0x2 | PCM register latch |
| 0x3 | Unknown |
| 0x4 | Unknown |
| 0x5 | Unknown |
| 0x6 | Unknown |
| 0x7 | Unknown |
| 0x8 | Unknown |
| 0x9 | Unknown |
| 0xA | LDSP command register |
| 0xB | Unknown |
| 0xC | Unknown |
| 0xD | Unknown |
| 0xE | Unknown |
| 0xF | Unknown |

> [!NOTE]
> Hardware tests are needed to validate the unknown address locations

## PCM data write

## PCM channel latch

Writing to this address will select the channel to use. Channels are mirrored at every 0x20 address, this is used by Virtua Racing.

`ChannelNr &= 0x1F;`

Here is how the channels are mapped:

| Value | Channel Nr. | Value | Channel Nr. | Value | Channel Nr. | Value | Channel Nr. |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x00 | 00 | 0x08 | 07 | 0x10 | 14 | 0x18 | 21 |
| 0x01 | 01 | 0x09 | 08	| 0x11 | 15 | 0x19 | 22 |
| 0x02 | 02 | 0x0A | 09	| 0x12 | 16 | 0x1A | 23 |
| 0x03 | 03 | 0x0B | 10	| 0x13 | 17 | 0x1B | 24 |
| 0x04 | 04 | 0x0C | 11	| 0x14 | 18 | 0x1C | 25 |
| 0x05 | 05 | 0x0D | 12	| 0x15 | 19 | 0x1D | 26 |
| 0x06 | 06 | 0x0E | 13	| 0x16 | 20 | 0x1E | 27 |
| 0x07 | -- | 0x0F | --	| 0x17 | -- | 0x1F | -- |

# PCM register map

**PCM Register 0x00: Pan / DSP send level**
b7-4: Pan pot level. Works as documented in the OPL4 manual
b3-0: DSP send level. I believe the range to be 0 - 8 (as per TG100 MIDI documentation),with 0 = not sending data to the LDSP, and 8 = maximum send level.
I'm not entirely sure how to apply this send level to the PCM sample data, but my implementation looks like this:

`DspAccmL += Channel.OutputL >> (16 - (Channel.DspSendLvl << 1));`

`DspAccmR += Channel.OutputR >> (16 - (Channel.DspSendLvl << 1));`

Basically the YMW accumulates the send level converted data for each PCM channel (both L and R channels), before sending the 16-bit data to the LDSP.

**PCM Register 0x01: Wave table number [7:0]**

**PCM Register 0x02: Frequency [5:0] / Wave table number [8]**

**PCM Register 0x03: Octave / Frequency [9:6]**

**PCM Register 0x04: Channel control**
b7: Key on/off. As documented in the OPL4 manual.
b6: LFO reset or LFO hold. 1 = LFO hold/reset, 0 = LFO active
The TG100 sets this bit during startup and clears it once done. It's either to hold or reset the LFO (I'm assuming hold, as this is hinted at by the TG100 MIDI implementation)
b3: This control flag is related to the envelope generator. It could be pseudo-reverb, damp, hold or something other. Most interestingly it is only set by the TG100 for ALL drum channels. If this bit turns out to control pseudo-reverb or damp, I will assume both features to exist in the YMW as this will match the OPL4 PCM features.

**PCM Register 0x05: Total level / Level direct**

**PCM Register 0x06: LFO Frequency / Vibrato (PM) depth**

**PCM Register 0x07: Attack rate / Tremolo (AM) depth**
b7-4: Attack rate. Yes, you can manually control the attack rate, overwriting the wave preset value.
b2-0: Tremolo depth. Works as documented in the OPL4 manual

**PCM Register 0x08: Decay level / Decay rate***
b7-4: Decay level
b3-0: Decay rate
Both are educated guesses, as I have never seen a write to this register. I've just filled in the blanks.

**PCM Register 0x09: Rate correction / Release rate**
b7-4: Rate correction
b3-0: Release rate

**PCM Register 0x0A: Sustain rate**
b3-0: Sustain rate.
This is another guess, but based on writes done by both Virtua Racing and the TG100.
Virtua Racing writes 0x07 for some channel.
The TG100 writes 0x01 and 0x02 for some channels

Based on the above PCM register information, we can conclude that you can overwrite all envelope generator related parameters just like the OPL4 can... not relying on the preset values from the wave bank. I might have some registers wrong/swapped, but I'm 100% sure about the attack and release rates as those are MIDI controllable parameters of the TG100.