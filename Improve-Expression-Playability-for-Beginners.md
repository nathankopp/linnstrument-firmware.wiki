# Overview

Achieving accuracy for the Y and Z expression on the Linnstrument can sometimes be difficult for beginners.  It can be difficult for players to hit pads consistently in the center (Y) and it may also be difficult for players to exert a consistent pressure (Z), especially while when playing a sequence of notes using multiple fingers.

Disabling expression or reducing the range of expression control (by changing Low and High values) can make things easier for beginners, but it reduces the level of expression that can be achieved. I've customized the firmware of my Linnstrument to make both of these expression inputs more forgiving, so that I (and hopefully other beginners) can more easily achieve great-sounding performances without sacrificing expression control.

# More Forgiving Control of Timbre/Y

Especially for beginners, consistently hitting the vertical center of a pad can be difficult.  The Linnstrument provides a "relative" mode for Timbre/Y that is intended to help with this, but I found that "relative" mode did not meet my needs.  Relative mode suffers from three issues: 1) The Y coordinate of the initial finger press is not necessarily the Y coordinate where the pressure will be once the note is fully pressed; 2) I can't start the note with a value other than the relative-mode's center; and 3) If my initial press is too high in the pad, the upper range is clipped, whereas if my initial press is too low in the pad, some of the lower range is clipped.

My solution is to introduce two additional curves/modes for the Timbre/Y output.

To activate these new curves, you use row 4 for the "Timbre/Y" column in the "Per-Split Settings".  For my firmware, the default is to use the cubic curve.  Tapping the cell will cycle through the settings:
Cell=Off: Normal linear curve
Cell=Main: Cubic curve
Cell=Accent: Aftertouch curve


## Cubic Timbre/Y - "the sweet spot"

The first output curve creates "sweet spot" in the center of the pad by using a piecewise cubic curve.  The setup for the user is similar to "relative" in that the user can choose the "neutral" output CC value that should be output when the sweet spot is pressed.  This mode also complies with the "low" and "high" CC values chosen by the user, which will correspond to the bottom or top of the pad, respectively.

Cubic Timbre/Y mode works especially well if you are modulating a LPF cutoff with your Y axis to add expression over mostly-consistent notes.  This curve makes it easy to achieve consistency at the neutral setting for your cutoff for the majority of your played notes, while still allowing you to easily push the cutoff up or down while sustaining a note, or even play notes with the cutoff starting anywhere within the selected range.

You can also couple this with the "CC Fader Interactions" feature below to adjust the "neutral" CC value during your performance!

Note that a third configuration parameter has been added to the Low and High ("L" and "H" CC values). The new configuration parameter is labeled "N" for Neutral.  This is a redundant place to control the value that is selected when long-pressing the "relative" switch when using the standard firmware.  This redundant method of controlling this setting was introduced to create more consistency in the UX, especially with respect to the additions to Pressure/Z (see below).

## Aftertouch Timbre/Y - "only the top"

The second output curve acts more like the pressure "aftertouch" mode.  Only the top 20% or so of the pad matters.  The lower 80% of the pad always sends the "low" CC value, and the top 20% of the pad provides a linear response from "low" to "high".

Aftertouch-style Timbre/Y mode works especially well if you are modulating effects that are normally ZERO and commonly modulated by the "Mod Wheel", such as vibrato.  In this mode, it's very easy to ensure that you are sending zero by trying to hit the bottom half of the pad.  But once the note is playing, you can easily push into the upper range to engage the connected effect.

The "neutral/center" value is ignored for this mode, but "low" and "high" are obeyed.

# More-Forgiving Loudness/Z

Just as hitting the center of the pad can be difficult for consistent Timbre/Y expression, it can be difficult (especially for beginners) to achieve a consistent pressure for controlling the Loudness/Z expression parameter.

To activate these new curves, you use row 4 for the "Loudness/Z" column in the "Per-Split Settings".  For my firmware, the default is to use the cubic curve.  Tapping the cell will cycle through the settings:
Cell=Off: Normal linear curve
Cell=Main: Cubic curve
Cell=Accent: Aftertouch curve


## Cubic Loudness/Z - "the sweet spot"

Just as with Timbre/Y, I've implemented a piecewise-cublic curve to create a center sweet-spot.  The actual amount of pressure needed to find the the sweet spot is controlled by the global Pressure Sensitivity setting.  (As such, this curve works in conjunction with the existing sensitivity curves and is not actually a replacement for that feature.)

The addition of the curve requires that the user select center/neutral output CC value, which will be sent when we are in the sweet spot.  To achieve this, a third configuration parameter has been added to the Low and High ("L" and "H" CC values). The new configuration parameter is labeled "N" for Neutral.

## Aftertouch Timbre/Y - "after the press"

This option is nearly redundant with the global aftertouch setting.  However, I think this is preferred, since it allows aftertouch to be enabled on a per-split basis.  Thus, you can have one split that uses a standard linear pressure to control volume (such as for an ambient pad), and a different split with a constant volume that uses aftertouch-style pressure to introduce a layered effect, such as adding bit-crush or distortion to a lead synth.

# Downsides and Other Considerations

## Downsides

There are a few downsides to these new curves.

First, some precision is lost, producing "stepping" in the output.  Internally, the Linnstrument computes a value of 0..127 (a total of 128 steps) for each cell's vertical span when controlling Timbre/Y.  When one of these custom output curves is applied, we do not fully utilize all 128 steps. For example, with the "aftertouch" mode, the bottom 80% or so are completely ignored, and the top 20% are mapped to the CC output range.  Similarly, when a sweet spot is created in the center, the top and bottom have fewer raw steps to work with.  This can lead to some "stepping" in the output.  In my experience, it is worth it to lose this precision in order to gain consistency in note output.

The Loudness/Z parameter suffers less from this problem, because a 10-bit number is used instead of only 7 bits.  The curves are applied to the 10-bit input and only converted down to 7-bit when necessary.  This reduces the stepping problem.

The second downside is that these curves allow "sloppy" playing.  I argue that this improves the playability of the instrument, making it more accessible to beginners.

A third downside is a potentially-confusing user experience. There are now two independent places where the user configures the pressure response curve. The user can choose a global sensitivity curve (low, medium, high), and secondly the can choose the shape (linear, cubic, and after-touch) of the output curve. This might be confusing for some users.  Also, this currently creates an incompatible redundancy with the global aftertouch setting.


## Other Considerations

I'm considering adding a "parabolic" curve, which will produce a smaller sweet spot. This might be a good happy compromise between the default linear response and the loss of precision caused by the piecewise-cubic curve.


# Technical Details

In the standard Linnstrument firmware, Timbre/Y responds linearly to the input, while Loudness/Z responds to one of three sensitivity curves (low, medium, and high).  The new output curves occur later in the chain, when the MIDI values are sent.  As such, these new options work together with the global pressure sensitivity setting, and should not be considered to be a replacement for that setting.

## Piecewise Cubic Curve

The Piecewise Cubic Curve creates a "sweet spot" at the center of the input, and slowly blend into progressively more slope as the input increases or decreases.

The basic formula is: f(x) = (c-b)/(a^3) * (a-x)^3 + b
where:
* x = input (actually this is the Y or Z value)
* a = desired center of input (such as 508 for Pressure/Z or 64 for Timbre/Y)
* b = desired center for output
* c = desired output when input == 0

This produces the first half of the piecewise curve (from input=0 to input=a).  To produce the second half, this formula is mirrored around the center point (a,b), such that a' = max-a; b'=max-b; c'=max-c and input' = max-input.

If "relative" is enabled for the Timbre/Y axis, then the initial touch Y location is used for "a" in the formula.  For pressure, the center point of 508 is currently always used.

Like with the "relative" mode for Timbre/Y, the cubic curve allows the user to select a desired center or neutral for the output.  Because of this, a Neutral (N) setting has been added to the Low (L) and High (H) settings for both axes.  For Timbre/Y, this value is the same as the relative center. For Loudness/Z, this is a new value.  Now, when you access the "Range Limits" hidden settings, you will see L, N, and H (for Low, Neutral, and High) instead of only L and H.

## Low-Row XYZ Control

Due to the current method of implementation (and because of the way the currently Linnstrument code is structured), there is some inconsistency with how the Low Row is handled when set to "XYZ=CC16=18" mode.  In this mode, the Y expression of the low row takes into account relative mode, low/high CC value range, and the selected per-split output curve.  However, the Z expression of the low row will NOT take into account low/high CC value range or the selected per-split output curve.

This is an area for improvement, but making the behavior consistent for Y and Z will likely require breaking backwards compatibility with the standard Linnstrument firmware.  In the standard firmware, the low/high range affects the the low row regarding Y, but not regarding Z.  The new curves are computed in the same part of the code where the low/high range is applied, which is why they share the same inconsistency.  Making this behavior consistent for curves will also need to affect whether or not the low/high CC value range affects bot Y and Z or neither Y and Z for low row XYZ mode.

