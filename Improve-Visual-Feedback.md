# Overview

# CC Fader Interactions

With these customization, CC Faders that control the same CC value are now linked with each other, so that if the a fader is used to change a CC value, it will affect the display of a fader in a different spit that is tied to the same CC+channel.  Also, the center points for both Timbre/Y and Loudness/Z will be automatically updated if they are linked to the same CC+channel as the fader.

This allows you to use the low row (or a fader in a different split) to adjust the center (neutral output) for Timbre/Y or Loudness/Z while you are playing.  Because the links are respected across splits (as long as the output channels match up for both splits, this also allows you to set up a set up a split of faders that control the neutral outputs for both Timbre/Y and Loudness/Z of the other split.

One great way to use this feature with Cubic Curves (sweet-spot output curves) is to create a split with one side showing faders.  You really only need to allocate 2-3 rows to the split, because the Linnstrument gives sub-cell resolution.  Configure the faders to match the same CC as your Timbre/Y and Pressure/Z sends. Then, when you move the faders, it will set the "neutral" point for the CC output value.  This is especially useful when controlling filter cutoff (74) with the Y axis. With the slider you control the value of cutoff for all notes played in the neutral "sweet-spot", and then use the Y expression to adjust each individual note above or below the neutral value.

## Cell Animations

Animations provide a great opportunity to visualize current Z and Y values.  The modulation speed in the standard firmware is very subtle, though, and may go unnoticed.  This modified firmware increases the effect by both adjusting the size of the animation, as well as speeding up the high-end speed and reducing the low-end speed of the animations.

* If we are sending Y, then use Y for speed and Z for size of animation.
* If only sending Z, use Z for both size and speed.
* If only sending Y, use Y for speed only and use constant size.
* If sending neither Y or Z, use constant size and constant speed.
* Idea for a further improvement: If not sending Y or Z, it might be nice to use velocity to affect size, speed, or both.

Also, the "same note" highlighting is enabled for all animations except "note".
