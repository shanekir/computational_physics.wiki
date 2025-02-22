# Goals
The main goal of this lab was to gain a deeper understanding of the Euler method. We used the Euler Method to model a cannon ball flying through the air. This is a 2D Projectile Motion problem, where a system that changes with time. By using small intervals of time(dt), we can determine how the system changes with time.

# Overview

## Projectile motion
Using the Euler Method for 2D Projectile Motion is a bit more complicated than radioactive decay, because we will need to keep track of both the position and velocity versus time in both the x and y direction.
Here are the equations we will use to do this: 

$x[i] = x[i-1] + vx[i-1]*dt$
$vx[i] = vx[i-1] + ax(input_parameters)*dt$

$y[i] = y[i-1] + vy[i-1]*dt$
$vy[i] = vy[i-1] + ay(input_parameters)*dt$

## Air Resistance 
First, we set initial conditions
``` python
# enter the mass, radius of cannon ball
m =  10
r = 0.5

# enter acceleration
g = -9.8

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = 0.05
```
Then, we calculated the coefficient air resistance (B2) using this equation:
 $$B_2 = \frac{1}{2} C \rho A$$.
``` python
myB2 = (0.5)*0.5*(1.225)*(np.pi*0.5**2)
```
## Acceleration Functions
We used this Giordano and Nakanashi equation to create our first function:
  $$a_{drag,y} = -\frac{B_2}{m} v ~v_y.$$
This function calculates the vertical acceleration:
``` python
# write your function to calculate the vertical acceleration
def accy(v,vy,m,myB2):
  '''
  calculate acceleration in vertical direction
  '''
  ay = g + (-myB2/m) * v * vy
  return ay
```
This function calculates the horizontal acceleration:
``` python
# write your function to calculate the horizontal acceleration
def accx(v,vx,m,myB2):
  '''
  calculate acceleration in horizontal direction
  '''
  ax = (-myB2/m)*v*vx
  return ax
```
## Calculate Function
Then we wrote a function that initialized our variables and calculated arrays for x/y position, x/y velocities, and time:
``` python
def calculate(x,y,v0x,v0y,dt,myB2):
  '''
  calculate the position and velocity using the Euler method
  '''
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  t = [0]
  i = 0
  while y[i] >= 0:
      i += 1
      ax = accx(np.sqrt(vx[-1]**2+vy[-1]**2),vx[-1],m,myB2)
      ay = accy(np.sqrt(vx[-1]**2+vy[-1]**2),vy[-1],m,myB2)
      t.append(t[i-1]+dt)
      vx.append(vx[i-1]+ax*dt)
      vy.append(vy[i-1]+ay*dt)
      x.append(x[i-1] + vx[i-1]*dt)
      y.append(y[i-1] + vy[i-1]*dt)

  return x,y,vx,vy,t
```
## Motion Plot
Using this function, we created a plot that displayed the motion of the cannon ball:
``` python 
plt.plot(x,y)
plt.xlabel("x position (m)")
plt.ylabel("y position (m)")
plt.title("Cannon Ball Motion")
plt.show()
```
![image](https://github.com/user-attachments/assets/80583eb4-4660-4380-b843-052084d697fd)

## Exploring Range
We explored how the launch angle impacted the cannon ball motion. We used a for loop to create a an array of launch angles, then ran these values through the calculate function:
``` python
# Range Loop
theta0_deg = np.arange(15,90,15)
for theta0_deg in theta0_deg:
  theta0 = np.radians(theta0_deg)
  v0x = v0*np.cos(theta0)
  v0y = v0*np.sin(theta0)
  x,y,vx,vy,t = calculate(x0,y0,v0x,v0y,dt,myB2)
```
Finally, we plotted the ouput:
``` python
# plotting the range values
  plt.plot(x,y,label=f"{theta0_deg} degrees")
  plt.xlabel("x position (m)")
  plt.ylabel("y position (m)")
  plt.title("Cannon Ball Motion")
  plt.legend()
```
![image](https://github.com/user-attachments/assets/9ce1fe9e-c15f-4609-aaec-9367cf2f206d)
 
## Questions
### How does the range vary with the initial angle of the projectile?
The range values initially increase as they approach 45, peak at 45, then decrease after 45.
### Compare the range values for with and without air resistance.
 With no drag complementary angles like 30 degrees and 60 degrees should have the same range. When air resitance is involved, 60 would have less range than 30 because the ball is spending more time in the air. Also, with no drag the peak angle to achieve maximum range is 45. With drag the peak angle would shift a bit lower than 45.



 
