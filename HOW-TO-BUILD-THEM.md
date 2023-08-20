## NOTES

EP

- Up to date with [0.11.0](https://github.com/p-chan5/EasyPulse/releases/latest)

EE

- For versions prior to:

  - `7.0.0` skip the multi-instance steps (2nd / 3rd Equalizer).
  - `7.0.5` skip the Level Meter step.

PE

- `MDA.LV2` Loudness is not supported. Skip this step unless it is [LSP Loudness Compensator Stereo](https://lsp-plug.in/?page=manuals&section=loud_comp_stereo).

## EASYEFFECTS

1. Add them in the following order: Crossfeed > Loudness > 1st Equalizer > Bass Enhancer > 2nd Equalizer > 3rd Equalizer > Compressor > Reverberation > Stereo Tools > Autogain > Limiter > Level Meter (reset each to its default values).

<img src=https://user-images.githubusercontent.com/123143444/216802921-bbd53003-2f54-477f-8a96-534f4ea7b6fa.png>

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
-10|-6.0 dB|10.0|250 Hz|Enable / 120 Hz

5. Select 2nd Equalizer. Set the following values:

Bands
:---:
5

Split Channels
:---:
Enable

> Left

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|480 Hz|1.25
2|Bell|RLC (MT)|x1|960 Hz|1.00
3|Bell|RLC (MT)|x1|1920 Hz|1.25
4|Bell|RLC (MT)|x1|3840 Hz|1.00
5|Bell|RLC (MT)|x1|7680 Hz|1.25

480 Hz|960 Hz|1920 Hz|3840 Hz|7680 Hz
:---:|:---:|:---:|:---:|:---:
3.00|-0.50|3.00|-0.50|3.00

> Right

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|960 Hz|1.25
2|Bell|RLC (MT)|x1|1920 Hz|1.00
3|Bell|RLC (MT)|x1|3840 Hz|1.25
4|Bell|RLC (MT)|x1|7680 Hz|1.00
5|Bell|RLC (MT)|x1|15360 Hz|1.25

960 Hz|1920 Hz|3840 Hz|7680 Hz|15360 Hz
:---:|:---:|:---:|:---:|:---:
3.00|-0.50|3.00|-0.50|3.00

6. Select 3rd Equalizer. Set the following values:

Bands
:---:
5

Split Channels
:---:
Enable

> Left

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|480 Hz|1.50
2|Bell|RLC (MT)|x1|960 Hz|1.00
3|Bell|RLC (MT)|x1|1920 Hz|1.50
4|Bell|RLC (MT)|x1|3840 Hz|1.00
5|Bell|RLC (MT)|x1|7680 Hz|1.50

480 Hz|960 Hz|1920 Hz|3840 Hz|7680 Hz
:---:|:---:|:---:|:---:|:---:
6.00|-1.00|6.00|-1.00|6.00

> Right

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|960 Hz|1.50
2|Bell|RLC (MT)|x1|1920 Hz|1.00
3|Bell|RLC (MT)|x1|3840 Hz|1.50
4|Bell|RLC (MT)|x1|7680 Hz|1.00
5|Bell|RLC (MT)|x1|15360 Hz|1.50

960 Hz|1920 Hz|3840 Hz|7680 Hz|15360 Hz
:---:|:---:|:---:|:---:|:---:
6.00|-1.00|6.00|-1.00|6.00

7. Select Compressor. Set the following values:

> Compressor

Mode|Attack Time|Attack Threshold|Ratio|Knee
:---:|:---:|:---:|:---:|:---:
Upward|0.00 ms|0.0 dB|1.50|0.0 dB

8. Select Reverberation. Set the following values:

High Frequency Damping|Room Size|Diffusion|Pre Delay|Decay Time|Wet Level|Bass Cut|Treble Cut
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
12800 Hz|Large/smooth|0.00|25.00 ms|0.40 s|-6.0 dB|200 Hz|12800 Hz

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

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|400 Hz|0.00

400 Hz
:---:
-18.00

> edm 🎹

Bands
:---:
2

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Low Shelf|LRX (MT)|x1|140 Hz|0.00
2|Low Shelf|LRX (MT)|x1|4480 Hz|0.00

140 Hz|4480 Hz
:---:|:---:
12.00|-12.00

> hifi 💥️

Bands
:---:
2

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Low Shelf|LRX (MT)|x1|140 Hz|0.00
2|Low Shelf|LRX (MT)|x1|4480 Hz|0.00

140 Hz|4480 Hz
:---:|:---:
18.00|-18.00

> kpop 🎤️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|800 Hz|0.00

800 Hz
:---:
-12.00

> lofi 🍃️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|400 Hz|0.00

400 Hz
:---:
-12.00

> rock 🎸️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|800 Hz|0.00

800 Hz
:---:
-18.00

## PULSEFFECTS

1. Sort them in the following order: Crossfeed > Loudness Compensator > Equalizer > Bass Enhancer > Compressor > Reverberation > Stereo Tools > Auto Gain > Limiter (reset each to its default values).

<img src=https://user-images.githubusercontent.com/123143444/216802921-bbd53003-2f54-477f-8a96-534f4ea7b6fa.png>

2. Select Crossfeed. Set the following values:

Cutoff|Feed
:---:|:---:
2000 Hz|1.0 dB

3. Select Loudness Compensator. Set the following values:

Output
:---:
-24.0 dB

4. Select Bass Enhancer. Set the following values:

Blend Harmonics|Amount|Harmonics|Scope|Floor
:---:|:---:|:---:|:---:|:---:
-10|-6.0 dB|10.0|250 Hz|Enable / 120 Hz

5. Select Compressor. Set the following values:

> Compressor

Compression Mode|Attack|Threshold|Ratio|Knee
:---:|:---:|:---:|:---:|:---:
Upward|0.00 ms|0.0 dB|1.50|0.00 dB

6. Select Reverberation. Set the following values:

Diffusion|Room Size|High Frequency Damping|Pre Delay|Decay Time|Amount|Bass Cut|Treble Cut
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
0.00|Large/smooth|12800 Hz|25.00 ms|0.40 s|-6.0 dB|200 Hz|12800 Hz

7. Select Stereo Tools. Set the following values:

> Channels

Invert Phase (Right)
:---:
Enable

> Output

Delay L/R
:---:
20.00 ms

8. Select Auto Gain. Set the following values:

Use Geometric Mean|Target|Integrated
:---:|:---:|:---:
Disable|-10.0 dB|100

9. Select Limiter. Set the following values:

Automatic Leveling|Automatic Smooting Control (ASC)
:---:|:---:
Enable|Enable

10. Turn off Crossfeed > Loudness Compensator > Bass Enhancer > Compressor > Reverberation > Stereo Tools > Auto Gain
11. Select Equalizer. Set the following values and save as `New Preset` (reset to start over):

> classical 🎻️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|400 Hz|0.00

400 Hz
:---:
-18.00

> edm 🎹

Bands
:---:
2

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Low Shelf|LRX (MT)|x1|140 Hz|0.00
2|Low Shelf|LRX (MT)|x1|4480 Hz|0.00

140 Hz|4480 Hz
:---:|:---:
12.00|-12.00

> hifi 💥️

Bands
:---:
2

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Low Shelf|LRX (MT)|x1|140 Hz|0.00
2|Low Shelf|LRX (MT)|x1|4480 Hz|0.00

140 Hz|4480 Hz
:---:|:---:
18.00|-18.00

> kpop 🎤️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|800 Hz|0.00

800 Hz
:---:
-12.00

> lofi 🍃️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|400 Hz|0.00

400 Hz
:---:
-12.00

> rock 🎸️

Bands
:---:
1

#|Type|Mode|Slope|Frequency|Quality
:---:|:---:|:---:|:---:|:---:|:---:
1|Bell|RLC (MT)|x1|800 Hz|0.00

800 Hz
:---:
-18.00