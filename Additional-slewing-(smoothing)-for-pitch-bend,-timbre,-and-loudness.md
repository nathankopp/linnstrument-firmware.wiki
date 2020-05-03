
# Additional Slewing(Smoothing) for Pitch-bend

When pitch quantization is enabled and pitch slide is used, there seems to be a fast jump from the initial note to the first different note.  It's as if the quantization jumps quickly. Additional slewing (smoothing) is added when sending the pitch-bend MIDI messages to avoid an unnatural quick jump.

# Additional Slewing(Smoothing) for Timbre/Y and Loudness/Z

When sending the Timbre/Y and Loudness/Z values in single-channel MIDI mode, some smoothing is added.  This especially helps to remove instant jumps that can happen when touching a new note or releasing a note.

