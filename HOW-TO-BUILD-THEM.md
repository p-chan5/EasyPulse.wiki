This is a manual process summarized in 12 steps:

1. Add them in the following order: Crossfeed > Equalizer > Loudness > Reverberation > Delay > Auto Gain > Maximizer (reset each to its default values).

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

4. Select Reverberation. Set the following values:

High Frequency Damping|Room Size|Diffusion|Pre Delay|Decay Time|Wet Level / Amount|Bass Cut|Treble Cut
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
12800 Hz|Large/smooth|0.00|25.00 ms|0.40 s|-6.0 dB|200 Hz|12800 Hz

5. Select Delay. Set the following values:

Right
:---:
25.00 ms

6. Select Auto Gain. Set the following values:

EasyEffects:

Target|Reference
:---:|:---:
-10.0 dB|Integrated

PulseEffects:

Use Geometric Mean|Target|Integrated
:---:|:---:|:---:
Disable|-10.0 dB|100

7. Turn off Crossfeed > Reverberation > Delay > Auto Gain
8. Save as `custom`
9. Select Equalizer. Reduce band gain and save each setting according to its name. Load `custom` to start over.

Name|25 Hz|50 Hz|100 Hz|200 Hz|400 Hz|800 Hz|1600 Hz|3200 Hz|6400 Hz|12800 Hz
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
classical 🎻️|0.00|-3.00|-6.00|-9.00|-12.00|-9.00|-6.00|-3.00|0.00|0.00
custom 🎨|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00|0.00
hifi 💥️|0.00|0.00|0.00|-15.00|-12.00|-12.00|-12.00|-15.00|0.00|0.00
kpop 🎤️|0.00|0.00|0.00|-4.00|-8.00|-12.00|-8.00|-4.00|0.00|0.00
lofi 🍃️|0.00|0.00|0.00|-6.00|-12.00|-12.00|-6.00|0.00|0.00|0.00
podcast 🎙|0.00|0.00|-3.00|-6.00|-9.00|-9.00|-6.00|-3.00|0.00|0.00
rock 🎸️|0.00|0.00|-3.00|-6.00|-9.00|-12.00|-9.00|-6.00|-3.00|0.00

10. Load `hifi` > Select Equalizer. Set the following values:

Split Channels
:---:
Enable

Channel|25 Hz|50 Hz|100 Hz|200 Hz|400 Hz|800 Hz|1600 Hz|3200 Hz|6400 Hz|12800 Hz
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
Left|0.00|0.00|0.00|-15.00|-9.00|-12.00|-12.00|-12.00|0.00|0.00
Right|0.00|0.00|0.00|-12.00|-12.00|-12.00|-9.00|-15.00|0.00|0.00

11. Save as `dolby`