## Yaw Spin Recovery Notes

This new feature, enabled by default in betaflight 3.4 for all gyro types, is intended to reduce the severity and duration of un-commanded severe yaw spins.  

If a quadcopter clips a gate, tree, branch or other object in such a way as to cause a high rate yaw spin, it may go into a 'never-ending' uncontrollable spin, making a distinctive warbling noise and climbing rapidly. These became known as Yaw Spin To The Moon (YSTTM) events.   Some resolved quickly, some took a second or two, and some seemed to go on forever.

This code is intended primarily for FPV pilots, especially racers or people who fly close to obstacles.  LOS acro pilots who use high yaw rates may prefer to disable it.

It works best with MPU60x0 gyros, and is much less useful for ICM gyros (see below).

### Usage

yaw_spin_recovery can be enabled or disabled in the CLI (```set yaw_spin_recovery = ON``` or set ```yaw_spin_recovery = OFF```).  

The 'threshold' value is the spin rate, in degrees per second, at which the spin protection kicks in.  The default threshold of 1950 was chosen to minimise false triggering.  A lower value, e.g.  around 800-1000,  or 100-200 above your maximum configured yaw rate is recommended for FPV.  

Too low a threshold may cause false triggering, and delay return to normal control.

## How does it work?

yaw_spin_recovery gets triggered as soon as filtered gyro yaw rate exceeds the threshold.  

It then assigns full motor authority to the correction of the spin.  One pair of motors goes full on, the others go to minimum.  All unrelated PID and throttle authority stops.  FPV pilots should cut throttle and centre sticks when this happens.  When the yaw spin rate falls 100 degrees per second *below* threshold, and stays there for 20ms, full control is returned to the pilot.  

## Should I lower the threshold?

If set to 1000, the total time spent in a typical out of control yaw spin will be approximately halved compared to a threshold of 1950.  1950 was chosen purely to avoid false triggering by LOS acro pilots.  A threshold of about 1000 should result in a return to normal control in only about 300-500ms, even with very high rate spins.  Values of say 600 will trigger even earlier, further shortening total recovery time, but they won't 'let go' until the spin rate gets below 500.

False triggering will occur if the quad's yaw rate exceeds the threshold during normal flying.  It is very unusual for FPV pilots to exceed 500 in normal racing, including during very quick turns.  Exceeding 500 typically requires the pilot to perform 'tricks' involving sustained commanded yaw spins.  

Personally, I run 800 and find that works very well for me.  My maximum yaw rate is configured to 830 but even if I do a deliberate full yaw spin, I don't see anything suggesting that I hit the limit.

## What should I do if I clip a gate and the quad spins?

For most gate clips, no specific actions are required by the pilot.  The safest thing to do is to cut throttle, centre sticks, and mentally prepare for either re-gaining control, or disarming.  When triggered, the quad effectively gets driven with 50% effective throttle.  It will accelerate briefly in the axis of the spin, but control should be returned to the pilot quickly, and without a large change in altitude.  Hence there should be no need to increase throttle manually.  If the spin is prolonged, there may be a gyro overflow, a badly bent prop or some other hardware problem.

Control will be returned to the pilot once the spin rate falls below threshold.  Typically the quad will still be spinning quite fast at that instant, but since all PIDs will be active, they will quickly finish stabilising the quad.    By the time the pilot can see which way the quad is pointing, they should be back in control.  

## I have an ICM gyro and I've set gyro_overflow_detect = ON

If gyro_overflow_detect is ON and you clip a gate and spin fast, the overflow protection will and disable all PIDs at a spin rate above 1980 degrees/second.  Because the FC then won't know which way the quad is spinning, it will fix all motors at their minimum / idle throttle value.  There will be no active attempt by the flight controller to control the spin.  Because the spin takes time to settle passively, this can take several seconds.  Normal  behaviour only returns when all axes fall below 2000 degrees per second.  With gyro_overflow detect = ON, yaw_spin_recovery - at any threshold - will be of hardly any benefit, even if you set the threshold quite low (e.g. say 800).

## I have an ICM gyro and want quick spin resolution, should I set gyro_overflow_detect = OFF?

There is no way to reliably achieve quick spin resolution with ICM gyros.

If gyro_overflow_detect is enabled, a fast spin takes a long time to slow down enough for normal control to return.  Adding yaw_spin_protection improves things only to a very small extent.

If gyro_overflow_detect is disabled, and yaw_spin_recovery enabled at a low threshold (e.g. 800-000), the majority of spins will be caught by yaw_spin_recovery and will resolve quickly.  However, there is the risk that a fast spin may result in gyro sign reversal, leading to a permanent, irrecoverable spin, the only solution to which would be to disarm mid-air.

Neither solution is ideal for the race pilot, unfortunately.  A reasonable approach may be to test behaviour with gyro_overflow_detect = OFF and yaw_spin_recovery = ON with a low yaw_spin_threshold.  Fly this and see how the quad behaves.  It should quickly recover from low rate spins.  Any time it fails to recover quickly, most likely the quad is in a never-ending inversion spin, and must be disarmed.  If these are common, put gyro_overflow_detect back on.