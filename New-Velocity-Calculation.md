# Overview

This firmware introduces a completely new way to calculate note velocity.

# Official Firmware Velocity Calculation

The official Linnstrument firmware takes 8 samples of pressure over a very short period of time, and then uses linear regression to calculate the average slope of those points. This is very fast and produces nearly zero latency, but there are two downsides.

The first downside is that while the Linnstrument is gathering samples for one pad, it ignores all other pads.  Therefore, it is not possible to ever press two notes simultaneously.  Whichever pad it notices first is processed completely and the note-on message is sent. Only after that does the Linnstrument start estimating the next pad's velocity.

This leads to the second downside, which is that the pad material becomes less compressible the deeper you are in the stroke, which I think will have an affect on the pressure slope.  Thus, if the Linnstrument notices a pad being hit right at the beginning of the strike, it will probably compute a different slope compared to if it picks up the action half-way through the strike, when the pad is already partially compressed.  In other words, the position where the 8 samples are taken during the strike will likely affect the slope, and thus affect the estimated velocity.

# New Velocity Calculation

The new calculation simply calculates the maximum pressure that happens during the note attack.  It also calculates note attacks across all pads simultaneously, instead of working on one pad at a time, to hopefully allow better simultaneous key strikes.

# Result

In my testing, the resulting velocities are much more consistent and predictable velocity values for notes.  I find it easier to play the desired velocity, for both low and high velocities.

Latency for note-on messages might be slightly higher when compared to original firmware, but I don't notice any lag when playing virtual piano samples.

Overall, to me the velocity response for this new calculation "feels" much better, so I consider it to be an improvement. I'm curious if others agree, or if they prefer the original

# Technical Notes

Because velocity is calculated across all pad simultaneously, the main loop is scanning all cells during velocity calculation.  This could introduce significant latency.  Therefore, a modified version of the 'shortcut' mechanism is employed.  In this new calculation, if any cell (one or more) has velocity being calculated, we shortcut the latter part of handleXYZUpdate(), to avoid sending any MIDI messages.  We also skip performContinuousTasks() in the main loop.  By combining both of these shortcuts, we can scan through all cells with very minimal lag.  In this case, though, cells that have new notes (newVelocity) don't get their MIDI messages sent when the velocity calculation is complete, and therefore must be flagged so that the note-on message can be sent immediately once all velocity calculations are complete.

