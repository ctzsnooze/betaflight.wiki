# CTzSnooze's test pages

This is where I share my Betaflight code ideas.

## Yaw Spin Recovery Notes

This is a new feature, enabled by default in betaflight 3.4 for all gyro types, intended to reduce the severity and duration of un-commanded severe yaw spins.  These can happen if a quadcopter clips a gate, tree branch or other object in such a way as to cause a high rate yaw spin.  Then a quad might go into a 'never-ending' uncontrollable spinning chaotic climb, making a distinctive warbling noise. These became known as Yaw Spin To The Moon (YSTTM) events. Some were due to a hardware issue in ICM gyros; they require separate gyro_overflow_detect protection to prevent infinite spins due to gyro overflow.  But even MPU60x0 gyros that do not have the overflow bug can still get prolonged yaw spins.  

This function provides the most effective way to quickly deal with severe yaw spins, regardless of gyro type.

It is intended primarily for FPV pilots, especially racers or people who fly close to obstacles.  LOS acro pilots who use high yaw rates may prefer to disable it.

yaw_spin_recovery can be disabled in the CLI (set yaw_spin_recovery = OFF).  
The 'threshold' value is the spin rate, in degrees per second, at which the spin protection kicks in.
The default threshold of 1950 means it is only triggered in very severe yaw spins.  
A threshold value around 1000 (or 100-200 above your maximum configured yaw rate) is recommended for FPV.  
Too low a threshold may cause false triggering, and delay return to normal control.

## How does it work?

yaw_spin_recovery gets triggered as soon as filtered gyro yaw rate exceeds the threshold.  

Immediately, full motor authority is assigned to the correction of the spin.  One pair of motors goes full on, the others go to minimum.  All unrelated PID and throttle authority stops.  An FPV user should cut throttle and centre sticks. When the yaw spin rate falls 100 degrees per second *below* threshold for 20ms, full control is returned to the pilot.  

## Should I lower the threshold?

This function results in the fastest possible resolution of a severe unintended spin and any associated pitch/roll disturbance.  The default threshold was set high, at 1950, so as to not falsely trigger on any setup.  However, this means that it will be slower to trigger and also less effective overall.  If set to 1000, the total time spent in an out of control spin will be about halved compared to a threshold of 1950.  A threshold of about 1000 results in a return to normal control in only about a quarter of a second, even with very high rate spins. Values lower than 1000 will trigger earlier, but take longer to restore control to the pilot, since they won't 'let go' until the spin rate gets quite low. 

I personally run 800 and find that works very well for me.  

If you set the threshold just above your maximum yaw rate you should not get false triggering.

## What should I do if I clip a gate and it spins?

When triggered, the quad briefly gets 50% effective throttle.  It will 'take off' momentarily in the axis of the spin, but this should quickly stop and control should be returned to the pilot.  The pilot should be ready to disarm if the spin is prolonged, this usually means there is a badly bent prop or other hardware problem.

If the spin is not prolonged, typically it will spin for only a very brief amount of time, quickly correct, and pass control back to the pilot.  Control will be returned while still spinning.  Typically, with a threshold of 1000, by the time the pilot can see which way the quad is pointing, they will have control back, and the PID system will be dealing with any remaining residual spin or wobble as it normally would.  

## I have an ICM gyro and have set gyro_overflow_detect = ON

If gyro_overflow_detect is ON and you clip a gate and spin, the overflow protection will typically take over and disable all PIDs.  Because we don't know which way the quad is spinning, the motors will all be set at minimum throttle.  There will be no active attempt by the flight controller to control the spin, which therefore can take a fair time to resolve.  Once all axes fall below 2000 degrees per second of spin, normal behaviour returns.  If you have enabled yaw_spin_recovery (at any threshold) it will do very little useful to any spin that would initiate gyro_overflow_detect.  

If the yaw_spin_recovery is threshold to 1000, and gyro_overflow_detect OFF, it will help resolve the residual spin once gyro_overflow_detect terminates, but overall it won't do much.  Your spins may take a long time to resolve.

## I have an ICM gyro and want quick spin resolution

There is no way to reliably achieve quick spin resolution for ICM gyros.

If gyro_overflow_detect is enabled, a fast spin just takes a long time to slow down enough for normal control to return.

If gyro_overflow_detect is disabled, and yaw_spin_recovery enabled at a lower threshold (e.g. 1000), the majority of spins will be caught by yaw_spin_recovery and will resolve quickly.  However, there is the risk that a fast spin may result in gyro sign reversal, leading to a permanent, irrecoverable spin, the only solution to which being to disarm mid-air.

Neither solution is ideal for the race pilot, unfortunately.
