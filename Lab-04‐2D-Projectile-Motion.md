# Goals
The main goal of this lab was to gain a deeper understanding of the Euler method. We modeled a cannonball flying through the air as a system that changes with time. By using small intervals of time, we can determine how the system changes with time.

# Overview

## Projectile motion
Using the Euler Method for 2D Projectile Motion is a bit more complicated than radioactive decay, because we will need to keep track of both the position and velocity versus time in both the x and y direction.
Here are the equations we will use to do this: 

''' LateX
x[i] = x[i-1] + vx[i-1]*dt
vx[i] = vx[i-1] + ax(input_parameters)*dt

y[i] = y[i-1] + vy[i-1]*dt
vy[i] = vy[i-1] + ay(input_parameters)*dt
'''