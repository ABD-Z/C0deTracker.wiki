In C0deTracker, sounds are calculated at time T with given frequencies by oscillators. To make it simple, an oscillator is the thing which generates basic waveforms such as sinus, square, triangle, saw and white noise. <br/>
`C0deTracker::Oscillator` is an abstract class and thus cannot be instantiated. User must chose specialized class such as `C0deTracker::PSG` (Pulse Sound Generator).<br/>
<br/>

# Pulse Sound Generator
This is the most basic type of oscillator. PSG is defined by : 
* the type of the waveform (see enumeration `C0deTracker::Waveforms`).
* the duty cycle (from 0.f to 1.f), a value who applies a slight modification on the waveform.
* the phase, otherwise waveform shift in percentage.
* the amplitude envelope of the sound in ADSR (Attack Decay Sustain Release)

### Basic waveforms
There is six basic waveforms enumerated in `C0deTracker::Waveforms` supported by oscillators : sinus, square, triangle, saw and two different white noises. <br/>![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/77/Waveforms.svg/350px-Waveforms.svg.png)
<br/>
White noise is in fact the fractionnal part of a sinus.
> BEWARE! The perception of white noises sound could differ from one sample rate to an other one.


### Duty cycle
The duty cycle is a floating point value that affects a slight modification on the wave form. The term duty cycle is normally only reserved for square waves. For other wave form, duty cycle is only a value modifier.

