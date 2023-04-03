• **What equipment do you use?**

I use `sony-mdr-zx110` headphones.

• **Why is Crossfeed at the beginning of the pipeline?**

Because it affects the whole stereo signal (by mixing both channels) doing random things that I still don't understand XD But they tend to alter the behavior of other effects like Delay or L/R EQ making them sound weird (only if this one is in front of them).

• **Why is Auto Gain before the Maximizer?**

Because it works as a volume normalizer, that is, it doesn't matter if the volume is low or high enough to break your eardrums o_O it will correct it so that it is not. Just don't think it's capable of clipping peaks above `0 dB` that's the Maximizer's job.

• **Why did you replace the Limiter with the Maximizer?**

Due Automated Level Regulation (ALR), this happens for both limiters (Calf/LSP). You can check this with [my most accurate setting](https://github.com/p-chan5/EasyPulse/wiki/ARCHIVE#limiter-setting).

• **Why isn't it possible to have `Split Channels` running on a single Equalizer?**

It's possible, but the result sucks! Since a single EQ would have to deal with more than one task at the same time: cleaning the signal and boosting it using L/R (ie, it would not have a clear purpose). I came to this conclusion after several tests (all failed) that seriously affected my mental health :) so unless someone has a different proposal, the solution is an extra equalizer that takes care of this alone.

• **Could they be included by default in the application?**

I have worked hard to make it so, however that is the development team's decision, not mine :')

• **It's a good project! Can I collaborate with you?**

Of course! It's always good to work as a team :D Contact me by opening a [New Issue](https://github.com/p-chan5/EasyPulse/issues/new/choose).