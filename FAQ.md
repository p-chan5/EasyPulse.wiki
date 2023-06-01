• **What equipment do they use?**

We use `sony-mdr-zx110` headphones.

• **Why is Crossfeed at the beginning of the pipeline?**

Because it affects the stereo signal (by mixing both channels), which causes Stereo Tools or 2nd / 3rd Equalizer to sound weird (only if it's in front of them).

• **Why is Auto Gain before the Maximizer?**

Because it works as a volume normalizer, that is, it doesn't matter if the volume is low or high enough to break your eardrums o_O it will correct it so that it is not. Just don't think it's capable of clipping peaks above `0 dB` that's the Maximizer's job.

• **Why did they replace the Limiter with the Maximizer?**

Due Automated Level Regulation (ALR), this happens on both limiters (Calf / LSP). Check this out using [my most accurate setting](https://github.com/p-chan5/EasyPulse/wiki/ARCHIVE#limiter-setting).

• **Why is surround mode not available for PulseEffects users?**

Because they can't add more than one Equalizer (multiple-instance).

In the past, We tried to make it possible (using only one), however, the result was not the same... We are so sorry! (⌣̩̩́_⌣̩̩̀)

• **Could they be included by default in the application?**

We have worked hard to make it so, however, that is the dev team's decision, not ours.

• **It's a good project! Can I collaborate with you?**

Sure! Any help is appreciated. Contact me by opening a [New Issue](https://github.com/p-chan5/EasyPulse/issues/new/choose).