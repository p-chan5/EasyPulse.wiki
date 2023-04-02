• **What equipment do you use?**

I use `sony-mdr-zx110` headphones.

• **What songs did you use?**

Some of Spotify playlists:

EDM

- [Hardwell's Selection](https://open.spotify.com/playlist/6dBUVyjBcjtrSQ0jEURWmS)
- [Nicky Romero Favorites](https://open.spotify.com/playlist/39a8E52Aai1rHWlL6y7V8I)

K-Pop

- [K-Pop ON!](https://open.spotify.com/playlist/37i9dQZF1DX9tPFwDMOaN1)

Lofi

- [Study lofi](https://open.spotify.com/playlist/0vvXsWCC9xrXsKd4FyS8kM)

• **Why is Crossfeed at the beginning of the pipeline?**

Because it affects the stereo signal (by mixing both channels) doing random things that... I still don't understand XD But they tend to alter the behavior of effects like Delay or L/R EQ making them sound weird (only if it is in front of them).

• **Why is Auto Gain before the Maximizer?**

Because it works as a volume normalizer, that is, it doesn't matter if the volume is low or high enough to break your eardrums o_O it will correct it so that it is not. Just don't think it's capable of clipping peaks above `0 dB` that's the Maximizer's job.

• **Why did you replace the Limiter with the Maximizer?**

Both sound weird, but unlike the Maximizer, the Limiter makes you work enough to make it sound even worse :c I don't want to get into any unnecessary technicalities. Just know that dynamics in Linux are screwed (badly treated) by Calf and LSP.

• **Why isn't it possible to have `Split Channels` running on a single Equalizer?**

It is possible, however the result sounds bad! Since a single EQ would have to deal with more than one task at once: cleaning up the signal and boosting it using L/R (that is, it would not have a clear purpose). I came to this conclusion after various tests that seriously affected my mental health :) so unless someone has a different proposal, the solution is an extra EQ running exclusively this feature.

• **Could they be included by default in the application?**

I have worked hard to make it so, however that is the development team's decision, not mine :'c

• **It's a good project. Can I collaborate with you?**

Of course! It's always good to work as a team :D Contact me by opening a [New Issue](https://github.com/p-chan5/EasyPulse/issues/new/choose).