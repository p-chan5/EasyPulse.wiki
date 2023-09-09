0. Up to date with [0.12.0](https://github.com/p-chan5/EasyPulse/releases/latest)

1. Add them in the following order: Crossfeed > Loudness > 1st Equalizer > Bass Enhancer > 2nd Equalizer > 3rd Equalizer > Compressor > Reverberation > Stereo Tools > Autogain > Limiter > Level Meter (reset each to its default values).

2. Select Crossfeed. Set the following values:

Cutoff|Feed
:---:|:---:
2000 Hz|1.0 dB

3. Select Loudness. Set the following values:

Output Volume
:---:
-24.0 dB

4. Select Bass Enhancer. Set the following values:

Blend Harmonics|Amount|Harmonics|Scope|Floor
:---:|:---:|:---:|:---:|:---:
-10|-6.0 dB|10.0|233.08 Hz|Enable / 116.54 Hz

5. Select 2nd Equalizer. Set the following values:

Bands|Split Channels
:---:|:---:
5|Enable

> Left

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|392.00 Hz|1.25|3.00 dB
2|Bell|RLC (MT)|x1|783.99 Hz|1.00|-0.50 dB
3|Bell|RLC (MT)|x1|1567.98 Hz|1.25|3.00 dB
4|Bell|RLC (MT)|x1|3135.96 Hz|1.00|-0.50 dB
5|Bell|RLC (MT)|x1|6271.93 Hz|1.25|3.00 dB

> Right

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|783.99 Hz|1.25|3.00 dB
2|Bell|RLC (MT)|x1|1567.98 Hz|1.00|-0.50 dB
3|Bell|RLC (MT)|x1|3135.96 Hz|1.25|3.00 dB
4|Bell|RLC (MT)|x1|6271.93 Hz|1.00|-0.50 dB
5|Bell|RLC (MT)|x1|12543.86 Hz|1.25|3.00 dB

6. Select 3rd Equalizer. Set the following values:

Bands|Split Channels
:---:|:---:
5|Enable

> Left

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|392.00 Hz|1.50|6.00 dB
2|Bell|RLC (MT)|x1|783.99 Hz|1.00|-1.00 dB
3|Bell|RLC (MT)|x1|1567.98 Hz|1.50|6.00 dB
4|Bell|RLC (MT)|x1|3135.96 Hz|1.00|-1.00 dB
5|Bell|RLC (MT)|x1|6271.93 Hz|1.50|6.00 dB

> Right

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|783.99 Hz|1.50|6.00 dB
2|Bell|RLC (MT)|x1|1567.98 Hz|1.00|-1.00
3|Bell|RLC (MT)|x1|3135.96 Hz|1.50|6.00 dB
4|Bell|RLC (MT)|x1|6271.93 Hz|1.00|-1.00
5|Bell|RLC (MT)|x1|12543.86 Hz|1.50|6.00 dB

7. Select Compressor. Set the following values:

> Compressor

Mode|Attack Time|Attack Threshold|Release Time|Ratio|Knee
:---:|:---:|:---:|:---:|:---:|:---:
Upward|0.00 ms|0.0 dB|200.00 ms|1.50|0.0 dB

> Sidechain

Lookahead
:---:
20.00 ms

8. Select Reverberation. Set the following values:

High Frequency Damping|Room Size|Diffusion|Pre Delay|Decay Time|Wet Level|Bass Cut|Treble Cut
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
12543.86 Hz|Large/smooth|0.00|20.00 ms|0.40 s|-6.0 dB|196.00 Hz|12543.86 Hz

9. Select Stereo Tools. Set the following values:

> Stereo Matrix

Invert Phase (Right)
:---:
Enable

> Output

Delay L/R
:---:
20.00 ms

10. Select Autogain. Set the following values:

Target|Reference
:---:|:---:
-10.0 dB|Integrated

11. Select Limiter. Set the following values:

Lookahead|Attack|Release|Stereo Link|Auto Leveling (ALR)|ALR Attack|ALR Release|Knee
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
20.00 ms|20.00 ms|20.00 ms|0.00 %|Enable|0.100 ms|1000.00 ms|12.00 dB

12. Turn off Crossfeed > Loudness > Bass Enhancer > 2nd Equalizer > 3rd Equalizer > Compressor > Reverberation > Stereo Tools > Autogain > Level Meter
13. Select 1st Equalizer. Set the following values and save as `New Preset` (reset to start over):

> classical 🎻️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|392.00 Hz|0.00|-18.00 dB

> edm 🎹

Bands
:---:
3

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Low-Shelf|LRX (MT)|x1|138.59 Hz|0.00|12.00 dB
2|Low-Shelf|LRX (MT)|x1|4434.92 Hz|0.00|-12.00 dB

> hifi 💥️

Bands
:---:
3

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Low-Shelf|LRX (MT)|x1|138.59 Hz|0.00|18.00 dB
2|Low-Shelf|LRX (MT)|x1|4434.92 Hz|0.00|-18.00 dB

> kpop 🎤️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|783.99 Hz|0.00|-12.00 dB

> lofi 🍃️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|392.00 Hz|0.00|-12.00 dB

> rock 🎸️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality|Gain
:---:|:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|783.99 Hz|0.00|-18.00 dB