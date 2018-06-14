## Anti Gravity Test Code

# WARNING - EXPERIMENTAL TEST CODE ONLY

Intended to better stabilise pitch during throttle bobble inputs.

**Current anti-gravity code** is an all or none thing triggered by RC input throttle step height.  When any throttle step height exceeds threshold, I accumulation is multiplied by the anti gravity gain factor.  Below threshold nothing happens.  Step height depends on rate of throttle stick movement and on how frequently the RC steps occur.  A default of 300 will trigger on very fast inputs with SBus 9ms wide steps.  200 triggers earlier.  For faster TBS protocols, a proportional reduction in threshold is needed or it will never trigger.  Because TBS protocols change RC step interval dynamically, this will be problematic, triggering sometimes and not other times.

**This code smoothly increases rate of iTerm accumulation** in proportion to rate of throttle change.  Threshold is not required and is ignored.  It does not care much about RC step interval.  

**It also amplifies P slightly during rapid throttle change.**  P can be increased up to 50%.  The factor applied to P is 1/4 of the factor applied to I.  

The implementation re-uses the throttle boost method of generating the control value, using a high-pass on throttle to generate the 'derivative'.  Hence this code can only work if throttle boost is enabled - i.e. the feature must be active on your board, and throttle boost itself must be set to 1 or higher.  

If you have item_relax enabled, debug 0 and 1 have been hijacked to show the high-pass on throttle, and the amount ending up being used to modify I and P.

There is no way to run the old code if you build this code.  So maybe fly your usual 3.4 installation first, then flash this and compare, or compare to an identical quad.  It should be obvious if this is doing a better job - if it's not obviously better no matter how high you push anti gravity gain, let me know, and don't use it.

Note this is a bit of a hack code, not suitable for a pull request, but it does fly well and appears very stable.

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