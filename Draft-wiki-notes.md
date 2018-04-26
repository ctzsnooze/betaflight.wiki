## Yaw Spin Recovery Notes

This new feature, enabled by default in betaflight 3.4 for all gyro types, reduces the severity and duration of un-commanded severe yaw spins.  It is intended primarily for FPV pilots and works best with MPU gyros.  

If a quadcopter clips a gate, tree, branch or other object in such a way as to cause a high rate yaw spin, it may go into a 'never-ending' uncontrollable spin, making a distinctive warbling noise and climbing rapidly. Some seemed to never end, and were called Yaw Spin To The Moon (YSTTM) events.

LOS acro pilots who use high yaw rates may prefer to disable this function.

It works best with MPU gyros, and is much less useful for ICM gyros, due to their need for overflow protection (see below).

### Usage

yaw_spin_recovery can be enabled or disabled in the CLI (```set yaw_spin_recovery = ON``` or set ```yaw_spin_recovery = OFF```).  

The 'threshold' value is the spin rate, in degrees per second, at which the spin protection kicks in.  The default threshold of 1950 was chosen to minimise false triggering.  A lower value, e.g.  around 800-1000,  or 100-200 above your maximum configured yaw rate is recommended for FPV.  

Too low a threshold may cause false triggering, and delay return to normal control.

### How does it work?

yaw_spin_recovery gets triggered as soon as filtered gyro yaw rate exceeds the threshold.  

It then assigns full motor authority to the correction of the spin.  One pair of motors goes full on, the others go to minimum.  All unrelated PID and throttle authority stops.  FPV pilots should cut throttle and centre sticks when this happens.  When the yaw spin rate falls 100 degrees per second *below* threshold, and stays there for 20ms, full control is returned to the pilot.  

### Should I lower the threshold?

If set to 1000, the total time spent in a typical out of control yaw spin will be approximately halved compared to a threshold of 1950.  

1950 was chosen purely to avoid false triggering by LOS acro pilots.  

A threshold of about 800 - 1000 is better for FPV pilots.  It should result in a return to normal control in about a quarter of a second.

False triggering will occur if the quad's yaw rate exceeds the threshold during normal flying.  It is very unusual for FPV pilots to exceed 500 in normal racing, including during very quick turns.  Exceeding 500 typically requires the pilot to perform 'tricks' involving sustained commanded yaw spins.  

Personally, I run 800 and find that works very well for me.  My maximum yaw rate is configured to 830 but even if I do a deliberate full yaw spin, I don't see anything suggesting that I hit the limit.

### What should I do if I clip a gate and spin?

No specific actions are required by the pilot.  The safest thing to do is to cut throttle, centre sticks, and mentally prepare for either re-gaining control, or disarming.  

When yaw spin protection is triggered, the quad gets driven with 50% effective throttle.  It will accelerate briefly in the direction of the spin axis, but control should be returned to the pilot quickly, and should not climb much.  There is no need to increase throttle manually.  

Control will be returned to the pilot 20ms after the spin rate falls to 100 degrees/sec below threshold.  Although the quad will still be spinning, all PIDs will be active, and they will quickly finish stabilising the quad.  By the time the pilot can see which way the quad is pointing, the quad should be easy to control. 

If the spin is prolonged, for example lasts more than half a second, there may be a gyro overflow, a badly bent prop or some other hardware problem, and the pilot should disarm.

 

### I have an ICM gyro, will this work with gyro_overflow_detect = ON?

If gyro_overflow_detect is ON and you clip a gate and spin fast with an ICM or other overflow-susceptible type of gyro, the overflow protection will kick in and disable all PIDs.  This will happen above 1950 degrees/second.  Because the FC then won't know which the actual direction of the spin, it just slows down all motors to their minimum / idle throttle value until the spin resolves passively.  This can take several seconds.  Normal behaviour only returns when all axes fall below 1850 degrees per second.  Although it is slowing down, 1850 degrees/second is still a very fast spin.  From this point it can take quite a while to recover if there is mixed pitch and roll wobble as well as the spin.  yaw_spin_recovery, if configured at a low threshold (say 800) will speed up this final recovery stage, but not make a big overall difference.

### I have an ICM gyro and want the quickest possible spin resolution, should I set gyro_overflow_detect = OFF?

There is no way to reliably achieve quick spin resolution with ICM gyros until Invensense fixes the overflow bug.

If gyro_overflow_detect is enabled, infinite flyways should not happen.  But passive spin resolution can take a long time, and yaw_spin_protection has to wait for the gyro overflow problem to resolve before it will become active.  Overall this means some quite slow recoveries, even with yaw_spin_protection ON and the threshold set low.

On the other hand, if gyro_overflow_detect is disabled, and yaw_spin_recovery enabled at a low threshold (e.g. 800-000), the majority of spins will be caught by yaw_spin_recovery and will resolve quickly.  However, some spins may be fast enough to trigger gyro sign reversal, leading to a permanent, irrecoverable spin, the only solution to which would be to disarm mid-air.

Neither solution is ideal for the race pilot, unfortunately.  A reasonable pilot could test behaviour with gyro_overflow_detect = OFF and yaw_spin_recovery = ON at a low yaw_spin_threshold.  If it mostly recovers quickly from typical crashes, the gyro_overflow detection point has not been hit.  But if it fails to recover quickly, most likely the quad is in a never-ending inversion spin, and must be disarmed.

### Why can't the quad re-orient itself to the original heading and attitude

That would require valid accelerometer and mag sensor data, which could be inaccurate immediately after a crash.  In any case, it would take time, may interfere with more accurate pilot inputs, might glitch at the point of transfer back to acro mode and may point you the wrong way in absolute terms.