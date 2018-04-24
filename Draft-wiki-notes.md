## Yaw Spin Recovery Notes

This new feature, enabled by default in betaflight 3.4 for all gyro types, is intended to reduce the severity and duration of un-commanded severe yaw spins, particularly for FPV pilots with MPU60x0 gyros.  

If a quadcopter clips a gate, tree, branch or other object in such a way as to cause a high rate yaw spin, it may go into a 'never-ending' uncontrollable spin, making a distinctive warbling noise and climbing rapidly. If they seemed to go on forever, they were called Yaw Spin To The Moon (YSTTM) events.

LOS acro pilots who use high yaw rates may prefer to disable this code.

It works best with MPU60x0 gyros, and is much less useful for ICM gyros (see below).

### Usage

yaw_spin_recovery can be enabled or disabled in the CLI (```set yaw_spin_recovery = ON``` or set ```yaw_spin_recovery = OFF```).  

The 'threshold' value is the spin rate, in degrees per second, at which the spin protection kicks in.  The default threshold of 1950 was chosen to minimise false triggering.  A lower value, e.g.  around 800-1000,  or 100-200 above your maximum configured yaw rate is recommended for FPV.  

Too low a threshold may cause false triggering, and delay return to normal control.

### How does it work?

yaw_spin_recovery gets triggered as soon as filtered gyro yaw rate exceeds the threshold.  

It then assigns full motor authority to the correction of the spin.  One pair of motors goes full on, the others go to minimum.  All unrelated PID and throttle authority stops.  FPV pilots should cut throttle and centre sticks when this happens.  When the yaw spin rate falls 100 degrees per second *below* threshold, and stays there for 20ms, full control is returned to the pilot.  

### Should I lower the threshold?

If set to 1000, the total time spent in a typical out of control yaw spin will be approximately halved compared to a threshold of 1950.  1950 was chosen purely to avoid false triggering by LOS acro pilots.  A threshold of about 1000 should result in a return to normal control in only about 300-500ms, even with very high rate spins.  Values of say 600 will trigger even earlier, further shortening total recovery time, but they won't 'let go' until the spin rate gets below 500.

False triggering will occur if the quad's yaw rate exceeds the threshold during normal flying.  It is very unusual for FPV pilots to exceed 500 in normal racing, including during very quick turns.  Exceeding 500 typically requires the pilot to perform 'tricks' involving sustained commanded yaw spins.  

Personally, I run 800 and find that works very well for me.  My maximum yaw rate is configured to 830 but even if I do a deliberate full yaw spin, I don't see anything suggesting that I hit the limit.

### What should I do, with this code active, if I clip a gate spin?

For most gate clips, no specific actions are required by the pilot.  The safest thing to do is to cut throttle, centre sticks, and mentally prepare for either re-gaining control, or disarming.  When triggered, the quad effectively gets driven with 50% effective throttle.  It will accelerate briefly in the axis of the spin, but control should be returned to the pilot quickly, and without a large change in altitude.  Hence there should be no need to increase throttle manually.  If the spin is prolonged, there may be a gyro overflow, a badly bent prop or some other hardware problem.

Control will be returned to the pilot once the spin rate falls below threshold.  Typically the quad will still be spinning quite fast at that instant, but since all PIDs will be active, they will quickly finish stabilising the quad.    By the time the pilot can see which way the quad is pointing, they should be back in control.  

### I have an ICM gyro, will this work with gyro_overflow_detect = ON

If gyro_overflow_detect is ON and you clip a gate and spin fast, and if you have an ICM or other overflow-susceptible type of gyro, the overflow protection will kick in and disable all PIDs.  This will happen at any spin rate above 1980 degrees/second.  Because the FC then won't know which the actual direction of the spin, it will slow down all motors to their minimum / idle throttle value, and hold them there until the spin resolves passively.  This can take several seconds.  Normal behaviour only returns when all axes fall below 1950 degrees per second.  Although it is slowing down, 1950 degrees/second is still a very fast spin.  From this point it can take quite a while to recover if there is mixed pitch and roll wobble as well as the spin.  yaw_spin_recovery, if configured at a low threshold (say 800) will speed up this final recovery stage, but not make a big overall difference.

### I have an ICM gyro and want the quickest possible spin resolution, should I set gyro_overflow_detect = OFF?

There is no way to reliably achieve quick spin resolution with ICM gyros until Invensense fixes the overflow bug.

If gyro_overflow_detect is enabled, infinite flyways should not happen.  But passive spin resolution can take a long time, and yaw_spin_protection has to wait for the gyro overflow problem to resolve before it will become active.  Overall this means some quite slow recoveries, even with yaw_spin_protection ON and the threshold set low.

On the other hand, if gyro_overflow_detect is disabled, and yaw_spin_recovery enabled at a low threshold (e.g. 800-000), the majority of spins will be caught by yaw_spin_recovery and will resolve quickly.  However, some spins may be fast enough to trigger gyro sign reversal, leading to a permanent, irrecoverable spin, the only solution to which would be to disarm mid-air.

Neither solution is ideal for the race pilot, unfortunately.  A reasonable pilot could test behaviour with gyro_overflow_detect = OFF and yaw_spin_recovery = ON at a low yaw_spin_threshold.  If it mostly recovers quickly from typical crashes, the gyro_overflow detection point has not been hit.  But if it fails to recover quickly, most likely the quad is in a never-ending inversion spin, and must be disarmed.

### Why can't the quad re-orient itself to the original heading and attitude

That would require valid accelerometer and mag sensor data, which could be inaccurate immediately after a crash.  In any case, it would take time, may interfere with more accurate pilot inputs, might glitch at the point of transfer back to acro mode and may point you the wrong way in absolute terms.