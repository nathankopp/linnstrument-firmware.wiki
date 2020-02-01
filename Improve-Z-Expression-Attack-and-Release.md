# Overview

While using the Linnstrument to control a variety of software instruments, I discovered that using the Pressure/Z parameter to control an expressive element of the sound would work very well for some software instruments, but was inappropriate for other sounds.  I found this to be especially true for sounds that have a sharp attack and a ringing release, such as a trumpet.  When I mapped Pressure/Z to the software instrument's gain, I found it difficult to get a sharp attack, and I found that the release sounded very unnatural. When playing such sounds, I usually found that I needed to disable Pressure/Z completely, or reduce it's range, or use global aftertouch and modulate a different parameter other than volume.

To regain the ability to use gain with such sounds, I made a few modifications to the firmware running on my Linnstrument to affect how note Attack and Release are handled.

# Attack

One obvious mapping for pressure (Z expression) is the gain or volume of for the core sample or oscillator in the early stange of the sound chain, allowing the musician to fade sounds in and out.  Using the standard Linnstrument firmware (v 2.22), this mapping works well well for sounds that have a slow attack.  However, when I used this pressure mapping is used with samples or sounds that have a fast attack, such as plucks or sharp brass sounds, the attack sounded dulled.

I've made a few changes to allow the Linnstrument to work with fast-attack sounds:

1. Reset cell's pressure slew before starting new note
2. Improved velocity consistency
3. Velocity-to-Volume
4. Pressure Attack Curve

## Reset cell's slew before starting new note

With the standard Linnstrument firmware, when a new note is started, the Z and Y values will start slewing from the value of the previous note that was played on the same cell. This is especially problematic when using pressure to control gain or filter cutoff, leading to dull attacks as the pressure value slews from the previous note's low to the new note's initial value.

This is fixed by resetting the "previous" values for the cell when a new note is started.

## Improved Velocity Consistency

I've experienced some inconsistency of note velocities when using the velocity calculation of the standard firmware (v 2.22). Occasionally, the official formula creates velocity values that are much too small. To improve the situation (at least for my Linnstrument 128 device), I've implemented a minor change where the current pressure measured at note-on time is used as a lower limit for the note velocity.  In other words, new_velocity = max( old_velocity, velocity_from_pressure), where velocity_from_pressure = pressure*1.25.  The constant 1.25 is just a guess. Probably a better value can be found with more experimentation.

For my Linnstrument, this results in much more consistency of velocities when I'm tapping out repeated notes on the same pad.

## Send Pressure Before Note-On

In the standard Linnstrument firmware, a Loudness/Z value of zero is sent just prior to sending the note-on message, and the actual Loudness/Z value is sent after the note-on message.  This can also lead to a dulled attack, since the note starts playing before the gain value has been set to the initial value.  The actual result depends on how quicklky the software instrument processes the actual Loudness/Z and whether or not the software instrument performs its own slewing from the initial zero value to the secondary actual value.

To address this, the actual (non-zero) initial pressure value is sent both immediately before and immediately after the note-on message. (Specifically for the note-on message, the new logic also bypasses and older check that skipped sending loudness if the new value matched the last-sent value for the channel, so that we always send loudness just before and just after note-on. In practice, this helps for some synths, and does not greatly increase the data throughput of the Linnstrument, since it only impacts note-on events.)

## Velocity-to-Volume

The Linnstrument's hit-detection code is very fast. By calcuating the slope (derivative) of the pressure change, the Linnstrument accurately estimates the velocity without needing to wait for maximum pressure. This produces quick response, ut it also means that the Z pressure sometimes has not yet reached musician's intended value at the time that "note-on" is sent.  This can also lead to dulled attacks.

To address this, the calculated velocity value is used to estimate the desired pressure for the first moments of the note, as defined by the pressure attack curve (below).

## Pressure Attack Curve

Using velocity to estimate pressure works well for the initial attack, but eventually we need to actually use the real pressure.

1. For the first stage (currently 50ms), if the value is over 50%, always use the maximum pressure that was detected during the first stage.  The pressure estimated from velocity is also considered for choosing the max.
2. For the second stage (currently 100ms), interpolate to the current pressure (if we used a max during the first stage).
3. For the remaining note duration, simply use the current pressure.

Note: if the pressure is under 50%, the attack curve is not used.

# Release

## Changes to Pressure Note-Off and Slew

In the standard Linnstrument firmware, changes to Loudness/Z are sent very rapidly.  This means that as a pad is released, the Loudness/Z value is reduced zero, and all of those decreasing values are sent to the software instrument.  This has the effect of negating the "release" part of the software instrument's ADSR release curve.  While this might be desired in some software instruments, it is likely not desired for most software instruments, especially when Loudness/Z is mapped to volume/gain or filter cutoff.

Two changes were made to the release behavior.

1. Do not reset pressure to zero upon note release
2. Reduce the slew rate for Loudness/Z when the value is decreasing, and further reduce the slew rate when the value is decreasing and below 50%.

Combined, this voids setting the Loudness/Z parameter to zero during note release.

## Considerations

While these modifications work very well for the instruments that I use, I have not tested these changes extensively for all kinds of software instruments and setups. I suspect that these changes will be positive and desired in all circumstances, so did not bother to create any way to enable or disable these modifications. As such, there might be side effects that negatively impact how existing Linnstrument musicians use the controller. If these changes were to be embraced by the official firmware, it would require significant testing by the community, and maybe some changes would need to be configurable to allow reverting to the previous behavior in some circumstances.

