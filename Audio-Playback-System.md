# Overview
The audio playback in CARL is implemented as a toggle-able, low-latency, PPQN-based system. Voices (colloquially "samples") are stored in and loaded from a SPIFFS partition in the ESP32's flash memory. On playback, for each beat, a sample is queued to be played. The audio system then combines samples as necessary and sends them out to the amplifier via I2S.

# The beat clock
CARL uses the [uClock](https://github.com/midilab/uClock) library for timing. uClock supplies very accurate, interrupt-based timing and was built specifically for music instruments. uClock allows defining the clock and its callbacks using [PPQN](https://en.wikipedia.org/wiki/MIDI_beat_clock#Pulses_per_quarter_note) and BPM, allowing future MIDI compatibility.

# Loading and playing voices/samples
The ESP32 communicates with the amplifier chip (MAX98357) over I2S using the ESP_I2S library provided by arduino-esp. The I2S write functions are blocking, so all writes to the I2S bus are done in a separate task. The voice samples are standard WAV files, which are easily parsed. The data stored in a WAV is standard LPCM, so no decoding is necessary. Samples are sent to be written in frames, or collections of samples (default of 64 at a time). Each of the sent samples can be a combination of samples from different voices, allowing polyphony. Clipping is handled in the standard method: tanh(sample).

## Mixing PCM Samples
Mixing any waveform is simple - add the amplitude! CARL uses the WAV format for sample storage, which in turn _usually_ stores the data as LPCM (IEEE float and some forms of compression are also possible, but unsupported by this project). PCM data has a sample rate, i.e. at what interval samples are taken of the audio, and a sample depth, i.e. how many bits are used to encode that sample. Samples are amplitudes, and can be added to combine the sounds.

It is readily apparent that summing two samples could overflow the bit depth. Most computer systems process audio mixing using 32 bit floating point, and so does CARL. It is therefore unrealistic the value could overflow while being processed. However, it must be packed back into the bit depth for output. There are several possible methods.

1. Sum N signals and divide by N (["headroom"](https://en.wikipedia.org/wiki/Headroom_(audio_signal_processing)))

Disadvantage: the final signal will be 1/Nth as loud. This is essentially requantizing and would (ideally) require dithering.
Note: to prevent overflow, it is also possible to divide each sample by N *before* summing (or using carry, see the section [Mixing Stereo to Mono](https://www.c64os.com/post/pcmaudioplayback)). Bit shift shortcut: sample = (sample_a >> 1) + (sample_b >> 1)
2. Sum the signals and clamp to a min and max value: sample = max(-32768, min(+32767, sample_a + sample_b))

Disadvantage: prone to clamping!
3. Sum two signals by the formula A + B - AB

This is a common method, but causes distortion of the final signal.
4. More complex dynamic compression techniques. Look ahead for peaks and handle them _dynamically_ -- too complex for this project!

Ultimately CARL uses an alternative clamping: tanh
The floating point sample can be clamped by interpreting it as a ratio (sample / sample_max_possible_value) and passing it to tanh():

`tanh( ( sample / sample_max_possible_value ) )`

This will "clamp" the signal, while generally maintaining a smooth wave. Some people even compare this to how analog systems handle it, if that means anything.

A few useful discussions:
[Hydrogen Audio forum](https://hydrogenaudio.org/index.php/topic,72491.0.html)
[DSP StackExchange - Mixing without clipping](https://dsp.stackexchange.com/questions/3581/algorithms-to-mix-audio-signals-without-clipping)
[StackOverflow - mixing pcm audio samples](https://stackoverflow.com/questions/21508372/mixing-pcm-audio-samples)
[Some random ycombinator thread](https://news.ycombinator.com/item?id=8642859)