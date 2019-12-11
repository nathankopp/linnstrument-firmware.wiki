# Linnstrument Firmware Customizations

## Additional Curves for Timbre/Y and Loudness/Z

Both Timbre/Y and Loudness/Z by default respond to a linear curve. This makes it difficult to play consistently, since it is difficult to consistently hit the same place on each pad, and it is difficult to press all keys with equal pressure. This is especially true when using multiple fingers.

The Timbre/Y axis provides some help with the "relative mode" toggle. However, it is likely that the finger playing a note will eventually come to rest such that the ongoing pressure will not be exactly in the same Y location as the initial hit.  Also, if the initial hit is close to the top or bottom of the pad, it may not be possible to reach the top or bottom of the range with the remaining linear curve, as you will reach the top of the pad before the highest value is achieved.

The Loudness/Z axis also provides the global aftertouch option, but this only works if you want the default value to be zero (0).  If you want to use pressure to control volume for note fade in and fade out, this option is not effective.  Also, with this being a global setting, it is not useful if it is desired in one split but not the other split.

This custom firmware provides two custom curves that are more forgiving than the standard linear curve, and more flexible than the global aftertouch option.

### Piecewise Cubic Curve

The purpose of this curve is to create a "sweet spot" at the center pressure, and slowly blend into progressively more slope as the pressure increases or decreases.

The basic formula is: f(x) = (c-b)/(a^3) * (a-x)^3 + b
where:
* x = input (actually this is the Y or Z value)
* a = desired center of input (such as 508 for Pressure/Z or 64 for Timbre/Y)
* b = desired center for output
* c = desired output when input == 0

This produces the first half of the piecewise curve (from input=0 to input=a).  To produce the second half, this formula is mirrored around the center point (a,b), such that a' = max-a; b'=max-b; c'=max-c and input' = max-input.

If "relative" is enabled for the Timbre/Y axis, then the initial touch Y location is used for "a" in the formula.  For pressure, the center point of 508 is currently always used.

Like with the "relative" mode for Timbre/Y, the cubic curve allows the user to select a desired center or neutral for the output.  Because of this, a Center (C) setting has been added to the Low (L) and High (H) settings for both axes.  For Timbre/Y, this value is the same as the relative center. For Loudness/Z, this is a new value.  Now, when you access the "Range Limits" hidden settings, you will see L, C, and H (for Low, Center, and High) instead of only L and H.

### Aftertouch Curve

The Aftertouch Curve allows aftertouch-style behavior to be applied on a per-split basis, instead of globally. It also allows similar behavior for the Timbre/Y axis, where only the top 21% of the pad will send Y signals.  For Loudness/Z, this curve uses the top 25% of the pressure sensitivity, compared to the global setting that uses the top 20%.

## CC Fader Interactions

CC Faders are now linked, so that if the fader for a particular CC is changed in one split, it can affect the display of a fader in a different spit that is tied to the same CC+channel.  Also, the center points for both Timbre/Y and Loudness/Z will be automatically updated if they are linked to the same CC+channel as the slider.

This allows you to use the low row to adjust the center (neutral output) for Timbre/Y or Loudness/Z while you are playing.  Because the links are respected across splits (as long as the output channels match up for both splits, this also allows you to set up a set up a split of faders that control the neutral outputs for both Timbre/Y and Loudness/Z of the other split.

## Changes to Pressure Neutral Values and Slew

In the standard Linnstrument firmware (v 2.22), the Loudness/Z value is reset to zero at note release and also prior to sending the note-on message. The actual non-zero pressure value is then sent immediately following the note-on message. For many software synthesizers, this blunts the attack when Loudness is controlling oscillator gain (volume) or filter cutoff frequency, because in many synths the linked modulation does not respond quickly enough.  Also, when the key is released, the gain gets pushed to zero or the filter is completely closed, instead of following the synth patch's default ADSR release curve.

Three changes were made to the firmware to improve this behavior.

1. Send pressure before note-on
2. Do NOT reset pressure to zero upon note release
3. Reduce the slew rate for Pressure for decreasing values, and further reduce it when it is below 50% and decreasing

Combined, this allows the Loudness parameter to stay high after note release, and generally fixes the blunted-attack problem caused by software that is slow to respond to inputs.

## Improved Velocity Consistency

I've experienced some inconsistency of note velocities when using the velocity calculation of the standard firmware (v 2.22). Occasionally, the official formula creates velocity values that are much too small. To improve the situation (at least for my Linnstrument 128 device), I've implemented a minor change where the current pressure measured at note-on time is used as a lower limit for the note velocity.  In other words, new_velocity = max( old_velocity, velocity_from_pressure), where velocity_from_pressure = pressure*1.25.  The constant 1.25 is just a guess. Probably a better value can be found with more experimentation.

For my Linnstrument, this results in much more consistency of velocities when I'm tapping out repeated notes on the same pad.

## Pressure Attack Curve

Because of the hard surface of the Linnstrument, the finger can bounce back, creating a rather unnatural curve in the Z axis, affecting the Loudness parameter.  To accommodate this, a pressure attack envelope is implemented, with the following 3 stages:

1. For the first stage (currently 100ms), if the value is over 50%, only the maximum Z value is kept, including velocity/1.25 as a possible input for choosing the maximum, or use the current pressure if we have not ever exceeded 50%.
2. For the second stage (currently 200ms), if the value during stage one was over 50%, interpolate from that maximum to the current pressure, or use the current pressure if the current pressure is greater than the max from stage one.
3. For the third stage (any thing after 300ms after note-on), simply use the current pressure.

