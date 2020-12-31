In C0deTracker, sounds are calculated at time T with given frequencies by oscillators. To make it simple, an oscillator is the thing which generates basic waveforms such as sinus, square, triangle, sawtooth and white noise. <br/>
`C0deTracker::Oscillator` is an abstract class and thus cannot be instantiated. User must chose specialized class such as `C0deTracker::PSG` (Pulse Sound Generator).<br/>
<br/>

# Pulse Sound Generator
This is the most basic type of oscillator. PSG is defined by : 
* the type of the waveform (see enumeration `C0deTracker::Waveforms`).
* the duty cycle (from 0.f to 1.f), a value who applies a slight modification on the waveform.
* the phase, otherwise waveform shift in percentage.
* the amplitude envelope of the sound with ADSR (Attack Decay Sustain Release) components.

## Basic waveforms
There is six basic waveforms enumerated in `C0deTracker::Waveforms` supported by oscillators : sinus, square, triangle, sawtooth and two different white noises. <br/>![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/77/Waveforms.svg/350px-Waveforms.svg.png)
<br/>
_From top to bot : sinus, square, triangle, sawtooth_<br/>
<br/>
White noise is in fact the fractionnal part of a sinus.

> BEWARE! The perception of white noise sound could differ from one sample rate to an other one.
The normalized amplitude of signals, which corresponds to the maximum, goes from -0.5 to 0.5 .


## Duty cycle
The duty cycle is a floating point value that affects a slight modification on the wave form, and thus the perception of the sound. The term duty cycle is normally only reserved for square waves. For other wave form, duty cycle is only a value modifier.
C0deTracker provides two distinct oscillators for white noise : WHITENOISE and WHITENOISE2. The difference is that WHITENOISE divides the sinus part by the value of the duty cycle, whereas WHITENOISE2 divides the time by the value of the duty cycle. Thus, when the value of duty cycle equals 1, WHITENOISE and WHITENOISE2 have the same output.
> BEWARE! Duty cycle must have a value between 0 and 1. Concerning square, sawtooth and triangle waveforms, value 0 of the duty cycle will generate an empty signal (always -0.5f of amplitude). Avoid also value 1 of the duty cycle for square waveforms because it will generate an infinite amplitude of 0.5f with no variations, which means no sound.
> Default duty cycle value is 0.5f.

Here is below some examples of duty cycles for each waveform.

### Square wave

<img src="screenwave/square0.5dc.png" width=300 align="center"/>

## Phase
The phase means simply a shift applied to a signal. One famous example is sinus and cosinus. The cosinus signal is exactly like a sinus but with a phase, or shift, being a quarter, or negativ three quarters, of the period of the sinus.<br/>
![](http://laurentfh.free.fr/Math/premiere/Image/cos.gif)<br/>
_Sinus in green and cosinus in red_<br/><br/>
In C0deTracker, a unit triangle waveform by default begins the period up at 0.5f, then goes down at -0.5f which is the half of the period, and finishes whith going up to 0.5f : it is by default a phased triangle wave. If you want a classical triangle wave, chose a value of 0.5 or -0.5 for the phase.<br/>
The value of the phase represents the percentage of the period of the waveform. 0.5f means a shift of 50%, the half, of the period backward in time. -0.5 is the same but upward in time.
Default phase value is 0.f.

## ADSR amplitude envelope
To make things a bit more interesting, we can control the variation of amplitude over time with ADSR components : 
* A for Attack, this is the phase when the sound fades in. The volume goes from 0 to 1.
* D for Decay. This phase is triggered after attack's phase is finished. In decay, the volume go down untill it reaches the volume of the sustain S (see next bullet).
* S for Sustain. After decay, when the volume reaches the value of sustain, the oscillator keeps the sustain volume constantly until released R state (see next bullet) is triggered.
* R for Release. This phase is triggered when the user enter the release instruction in the code. As decay, the volume fades outbut to zero.

In C0deTracker, ADSR components are gathered in a structure. See `C0deTracker::ADSR`.
> BEWARE! Negative values are unapropriate for ADSR components. Sustain value must be superior or equal to 0 and inferior or equal to 1.

<img src="https://blog.landr.com/wp-content/uploads/2016/10/ASDR-01.jpg" width="496/1.5" height="536/1.5" align="center"/>

_A good illustration to understand ADSR_


