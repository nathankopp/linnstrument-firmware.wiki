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
* b = desired center of output
* c = desired output when input == 0

This produces the first half of the piecewise curve (from input=0 to input=a).  To produce the second half, this formula is mirrored around the center point (a,b), such that a' = max-a; b'=max-b; c'=max-c and input' = max-input.

If "relative" is enabled for the Timbre/Y axis, then the initial touch Y location is used for "a" in the formula.  For pressure, the center point of 508 is currently always used.

### Aftertouch Curve

The Aftertouch Curve allows aftertouch-style behavior to be applied on a per-split basis, instead of globally. It also allows similar behavior for the Timbre/Y axis, where only the top 21% of the pad will send Y signals.  For Loudness/Z, this curve uses the top 25% of the pressure sensitivity, compared to the global setting that uses the top 20%.

## CC Fader Interactions

CC Faders are now linked 

