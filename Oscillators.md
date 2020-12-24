In C0deTracker, sounds are calculated at time T with given frequencies by oscillators. To make it simple, an oscillator is the thing which generates basic waveforms such as sinus, square, triangle, sawtooth and white noise. <br/>
`C0deTracker::Oscillator` is an abstract class and thus cannot be instantiated. User must chose specialized class such as `C0deTracker::PSG` (Pulse Sound Generator).<br/>
<br/>

# Pulse Sound Generator
This is the most basic type of oscillator. PSG is defined by : 
* the type of the waveform (see enumeration `C0deTracker::Waveforms`).
* the duty cycle (from 0.f to 1.f), a value who applies a slight modification on the waveform.
* the phase, otherwise waveform shift in percentage.
* the amplitude envelope of the sound in ADSR (Attack Decay Sustain Release)

### Basic waveforms
There is six basic waveforms enumerated in `C0deTracker::Waveforms` supported by oscillators : sinus, square, triangle, sawtooth and two different white noises. <br/>![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/77/Waveforms.svg/350px-Waveforms.svg.png)
<br/>
_From top to bot : sinus, square, triangle, sawtooth_
<br/>
White noise is in fact the fractionnal part of a sinus.
> BEWARE! The perception of white noise sound could differ from one sample rate to an other one.
The normalized amplitude of signals, which corresponds to the maximum, goes from -0.5 to 0.5 .


### Duty cycle
The duty cycle is a floating point value that affects a slight modification on the wave form, and thus the perception of the sound. The term duty cycle is normally only reserved for square waves. For other wave form, duty cycle is only a value modifier.
C0deTracker provides two distinct oscillators for white noise : WHITENOISE1 and WHITENOISE2. The difference is that WHITENOISE1 divides the sinus part by the value of the duty cycle, whereas WHITENOISE2 divides the time by the value of the duty cycle. Thus, when the value of duty cycle equals 1, WHITENOISE1 and WHITENOISE2 have the same output.
> BEWARE! Duty cycle must have a value between 0 and 1. Concerning square wave, sawtooth wave and triangle wave, value 0 of the duty cycle will generate an empty signal (always -0.5 of amplitude). Avoid also value 1 of the duty cycle for square waves because it will generate an infinite 0.5 of amplitude with no variation, which means no sound.

### Phase
The phase means simply a shift applied to a signal. One famous example is sinus and cosinus. The cosinus signal is exactly like a sinus but with a phase, or shit, being a quarter, or negativ three quarters, of the period of the sinus.<br/>
![](http://laurentfh.free.fr/Math/premiere/Image/cos.gif)<br/>
_Sinus in green and cosinus in red_<br/>
In C0deTracker, a unit triangle waveform by default begins the period up at 0.5, then goes down at -0.5 which is the half of the period, and finishes whith going up to 0.5 : it is by default a phased triangle wave. If you want a classical triangle wave, chose a value of 0.5 or -0.5 for the phase.<br/>
The value of the phase represents the percentage of the period of the waveform. 0.5 means a shift of 50%, the half, of the period backward in time. -0.5 is the same but upward in time.

### ADSR amplitude envelope
To make things a bit more interesting, we can control the variation of amplitude over time with ADSR components : 
* A for Attack, this is the phase when the sound fades in. The volume goes from 0 to 1.
* D for Decay. This phase is triggered after attack's phase is finished. In decay, the volume go down untill it reaches the volume of the sustain S (see next bullet).
* S for Sustain. After decay, when the volume reaches the value of sustain, the oscillator keeps the volume, having sustain value, constant.
* R for Release. This phase is triggered when the user enter the release instruction in the code. As decay, the volume fades out to zero.
In C0deTracker, ADSR components are gathered in a structure. See `C0deTracker::ADSR`.
> BEWARE! Negative values are unapropriate for ADSR components. Sustain value must be superior or equal to 0 and inferior or equal to 1?
<img src="https://blog.landr.com/wp-content/uploads/2016/10/ASDR-01.jpg" width="496/2" height="536/2" align="center"/>
 

