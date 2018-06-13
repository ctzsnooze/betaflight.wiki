## Anti Gravity Test Code

# WARNING - EXPERIMENTAL TEST CODE ONLY

Intended to better stabilise pitch during throttle bobble inputs.

Current anti-gravity code is an all or none thing triggered by RC input throttle step height.  When any throttle step height exceeds threshold, I accumulation is multiplied by the anti gravity gain factor.  Below threshold nothing happens.  Step height depends on rate of throttle stick movement and on how frequently the RC steps occur.  A default of 300 will trigger on very fast inputs with SBus 9ms wide steps.  200 triggers earlier.  For faster TBS protocols, a proportional reduction in threshold is needed.  Because TBS protocols change RC step interval dynamically, this will be problematic.

This code smoothly adjusts iTerm accumulation in proportion to an high-pass filtered step height.  Threshold is not required and is ignored.  I just re-use the throttle boost method of generating the control value. The code is only active if throttle boost is enabled - i.e. the feature must be active on your board, and throttle boost itself must be set to 1 or higher.  

Please read the notes below before trying this out:

## Notes:

- throttle boost must be ON to enable this code - it can be set at 1 to just make this code work or your usual value > 0.
- AG threshold is ignored; the effect is smooth and related to how quickly throttle stick is moved 
- I honestly have no idea what the optimal gain value would be - start with your usual AG gain value, that should be close, but be prepared to go up and down in BIG steps (like half or double) until you get a handle on what it does
- First do a trial run with AG gain of 0 to check out what it’s like with nothing.  Just fly forward and blip throttle up and down with no other input
- Then try your usual AG gain and see what happens :-)
- Then try double or half your usual AG gain
- the least gain consistent with adequate stability would be prefered
- some residual twitch at start and end of super fast throttle blips is inevitable with this code, no matter how high you push the gain,  that will remain until P is boosted, which this code does not do.