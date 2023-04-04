## NOTES

EP

- This guide is up to date with [0.7.0](https://github.com/p-chan5/EasyPulse/releases/tag/0.7.0)

EE

- For versions prior to `7.0.0` skip the multi-instance steps (2nd / 3rd).

PE

- `MDA.LV2` Loudness is not compatible with our setting. Skip this step unless it is [LSP Loudness Compensator Stereo](https://lsp-plug.in/?page=manuals&section=loud_comp_stereo).

## EASYEFFECTS

1. Add them in the following order: Crossfeed > 1st Equalizer > 2nd Equalizer > Loudness > Reverberation > Delay > Autogain > Maximizer (reset each to its default values).

<img src=https://user-images.githubusercontent.com/123143444/216802921-bbd53003-2f54-477f-8a96-534f4ea7b6fa.png>

2. Select Crossfeed. Set the following values:

Cutoff|Feed
:---:|:---:
2000 Hz|1.0 dB

3. Select 1st Equalizer. Set the following values:

Bands
:---:
10

1|2|3|4|5|6|7|8|9|10
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
25 Hz|50 Hz|100 Hz|200 Hz|400 Hz|800 Hz|1600 Hz|3200 Hz|6400 Hz|12800 Hz

Band|Mode|Slope|Quality
:---:|:---:|:---:|:---:
All|RLC (MT)|x4|5.00

4. Select 2nd Equalizer. Take the values of 1st and set the following:

Split Channels
:---:
Enable

Channel|25 Hz|50 Hz|100 Hz|200 Hz|400 Hz|800 Hz|1600 Hz|3200 Hz|6400 Hz|12800 Hz
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
Left|0.00|-3.00|0.00|0.00|3.00|0.00|3.00|0.00|3.00|0.00
Right|0.00|-3.00|0.00|0.00|0.00|3.00|0.00|3.00|0.00|3.00

5. Select Loudness. Set the following values:

Output Volume
:---:
-24.0 dB

6. Select Reverberation. Set the following values:

High Frequency Damping|Room Size|Diffusion|Pre Delay|Decay Time|Wet Level|Bass Cut|Treble Cut
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
12800 Hz|Large/smooth|0.00|25.00 ms|0.40 s|-6.0 dB|200 Hz|12800 Hz

7. Select Delay. Set the following values:

Right
:---:
25.00 ms

8. Select Autogain. Set the following values:

Target|Reference
:---:|:---:
-10.0 dB|Integrated

9. Turn off Crossfeed > 2nd Equalizer > Loudness > Reverberation > Delay > Autogain
10. Save as `custom`
11. Select 1st Equalizer. Reduce band gain and save each setting according to its name. Load `custom` to start over.

Name|25 Hz|50 Hz|100 Hz|200 Hz|400 Hz|800 Hz|1600 Hz|3200 Hz|6400 Hz|12800 Hz
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
classical 🎻️|0.00|-3.00|-6.00|-9.00|-12.00|-9.00|-6.00|-3.00|0.00|0.00
custom 🎨|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00
edm 🎹|0.00|0.00|0.00|-9.00|-9.00|-9.00|-9.00|-9.00|0.00|0.00
hifi 💥️|0.00|0.00|0.00|-15.00|-12.00|-12.00|-12.00|-15.00|0.00|0.00
kpop 🎤️|0.00|0.00|0.00|-3.00|-6.00|-9.00|-6.00|-3.00|0.00|0.00
lofi 🍃️|0.00|0.00|0.00|-15.00|-12.00|-12.00|-15.00|0.00|0.00|0.00
podcast 🎙|0.00|0.00|-3.00|-6.00|-9.00|-9.00|-6.00|-3.00|0.00|0.00
rock 🎸️|0.00|0.00|-3.00|-6.00|-9.00|-12.00|-9.00|-6.00|-3.00|0.00

## PULSEFFECTS

1. Sort them in the following order: Crossfeed > Equalizer > Loudness Compensator > Reverberation > Delay > Auto Gain > Maximizer (reset each to its default values).

<img src=https://user-images.githubusercontent.com/123143444/216802921-bbd53003-2f54-477f-8a96-534f4ea7b6fa.png>

2. Select Crossfeed. Set the following values:

Cutoff|Feed
:---:|:---:
2000 Hz|1.0 dB

3. Select Equalizer. Set the following values:

Bands
:---:
10

1|2|3|4|5|6|7|8|9|10
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
25 Hz|50 Hz|100 Hz|200 Hz|400 Hz|800 Hz|1600 Hz|3200 Hz|6400 Hz|12800 Hz

Band|Mode|Slope|Quality
:---:|:---:|:---:|:---:
All|RLC (MT)|x4|5.00

4. Select Loudness Compensator. Set the following values:

Output
:---:
-24.0 dB

5. Select Reverberation. Set the following values:

Diffusion|Room Size|High Frequency Damping|Pre Delay|Decay Time|Amount|Bass Cut|Treble Cut
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
0.00|Large/smooth|12800 Hz|25.00 ms|0.40 s|-6.0 dB|200 Hz|12800 Hz

6. Select Delay. Set the following values:

Right
:---:
25.00 ms

7. Select Auto Gain. Set the following values:

Use Geometric Mean|Target|Integrated
:---:|:---:|:---:
Disable|-10.0 dB|100

8. Turn off Crossfeed > Loudness Compensator > Reverberation > Delay > Auto Gain
9. Save as `custom`
10. Select Equalizer. Reduce band gain and save each setting according to its name. Load `custom` to start over.

Name|25 Hz|50 Hz|100 Hz|200 Hz|400 Hz|800 Hz|1600 Hz|3200 Hz|6400 Hz|12800 Hz
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
classical 🎻️|0.00|-3.00|-6.00|-9.00|-12.00|-9.00|-6.00|-3.00|0.00|0.00
custom 🎨|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00
edm 🎹|0.00|0.00|0.00|-9.00|-9.00|-9.00|-9.00|-9.00|0.00|0.00
hifi 💥️|0.00|0.00|0.00|-15.00|-12.00|-12.00|-12.00|-15.00|0.00|0.00
kpop 🎤️|0.00|0.00|0.00|-3.00|-6.00|-9.00|-6.00|-3.00|0.00|0.00
lofi 🍃️|0.00|0.00|0.00|-15.00|-12.00|-12.00|-15.00|0.00|0.00|0.00
podcast 🎙|0.00|0.00|-3.00|-6.00|-9.00|-9.00|-6.00|-3.00|0.00|0.00
rock 🎸️|0.00|0.00|-3.00|-6.00|-9.00|-12.00|-9.00|-6.00|-3.00|0.00