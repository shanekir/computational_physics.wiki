## Goals 
An ordinary differential equation relates a function to its derivative, which describes how it changes with respect to an independent variable (in this case, time). The goal of this lab was to use a Taylor Expansion and the Euler Method to analyze the half-life of Uranium. A Taylor Expansion expresses a function as an infinite sum of it's derivatives. This is useful when using numerical methods like the Euler Method because it allows us to analyze how a complex function evolves over a certain number of small time steps. The Euler Method can solve ordinary differential equations using the first order Taylor Expansion, this is useful because it provides a way to estimate solutions when analytical solutions are impossible to achieve.

## Overview 

First we created a function that calculated the number of steps, and made arrays for time and the number of nuclei:

``` python
def initialize(N0,tao,tmax,dt):
  '''
  calculate nsteps, make sure nsteps is an integer.
  '''

  n_steps = int(tmax/dt)
  t = np.zeros(n_steps)
  n_nuclei = np.zeros(n_steps)
  n_nuclei[0] = N0
  return t,n_nuclei
```
We then created a function that utilized the Euler Method to calculate how the number of Uranium atoms declines as a function of time.
``` python
def calculate(t,n_nuclei,dt,tau):
  '''
calculate n_nuclei[i] and t[i]
'''
  for i in range(1,len(t)):
    n_nuclei[i] =n_nuclei[i-1]-n_nuclei[i-1]/tau*dt
    t[i] = t[i-1]+dt
  return t,n_nuclei
```

For this particular problem an analytical solution exists, however, this problem is a good introduction to solving problems using the Euler Method which is why we solved it both ways. It also gives us an opportunity to see how varying our numerical values effects the output. We plotted the analytical solution versus the values we achieved from our functions, with a time step of 0.05(s).

Here is the code and the plot we achieved:
``` python
plt.plot(tp05,np05,'bs')
plt.xlabel('time')
plt.ylabel('number of nuclei')
plt.title('number of nuclei versus time')

# plot the analytic solution using a solid black line
plt.plot(a,N0*np.exp(-a/tau), color = 'black')
plt.legend(['dt = 0.05','analytic'])
```
![image](https://github.com/user-attachments/assets/c0748d26-c03c-40ed-9bdd-95b57be98ce6)

The values we achieved are pretty close to the analytical solution, as seen on the graph. This is due to the small time step. The greater the time step, the more orders of the Taylor Expansion are being used, which causes more errors to accrue. This is seen in the graph below, where a time step of 0.2(s) deviates farther from the analytical solution than a timestep of 0.5(s) and 0.05(s).
``` python

plt.plot(tp05,np05,'bs')
plt.plot(tp2,np2,'r^')
plt.plot(tp5,np5,'go')

# code to plot the analytic solution
plt.plot(tp05,N0*np.exp(-tp05/tau), color = 'black')

# include a legend
plt.legend(['dt = 0.05', 'dt = 0.2', 'dt = 0.5', 'analytic'])

# label your axes
plt.xlabel('time')
plt.ylabel('number of nuclei')

# add a title
plt.title('number of nuclei vs time')
```
![image](https://github.com/user-attachments/assets/7f036e33-21c4-4bb3-ae22-9eff3745ac7e)

## Air Resistance Lecture

We modeled air resistance of a bicycle rider by utilizing the Euler method. First we created a function to find the acceleration:
``` python 
def acc(p,m,v):
  '''
  find acceleration given power, mass, and velocity
  '''
  a = p/(m*v)
  return a
```

Then we made functions to initialize our variables and calculate the time and velocity:
``` python
def initialize(v0,tmax,dt):
  '''
  find time and velocity arrays
  '''
  nsteps = int(tmax/dt)
  v=np.zeros(nsteps)
  t=np.zeros(nsteps)
  v[0]=v0

  return t, v

# your calculate function here
def calculate(t,v,dt,p,m):
  '''
  calculate velocity and time array
  '''
  for i in range(1,len(t)):
    v[i] = v[i-1] + acc(p,m,v[i-1])*dt
    t[i] = t[i-1]+dt
  return t, v
```
After acquiring our data we plotted it:
``` python
P =400
m =70
v0 =4
dt =0.1
tmax =200

# call initialize and save output as t,v
t,v = initialize(v0,tmax,dt)

# call calculate, and save output as tnoair,vnoair
tnoair, vnoair = calculate(t,v,dt,P,m)


# plot velocity vs time with a line
# be sure to label the x and y axes
# include a legend and figure title

plt.figure()
plt.plot(tnoair,vnoair)
plt.xlabel('time (s)')
plt.ylabel('velocity (m/s)')
plt.title('Velocity vs Time')
plt.legend(['no air resistance'])
plt.show()
```
![image](https://github.com/user-attachments/assets/2f5bc885-b86b-4bff-b750-f979bdc70d5f)


This gave us a graph that displayed the velocity of the bicycle rider without any air resistance. 

To find how the velocity changed with air resistance, we modified the acceleration and calculate functions by incorporating another variable, B2 (the coefficient of air resistance)
``` python
def accel_resist(p,m,v,B2):
  '''
  find acceleration given power, mass, velocity, and B2
  '''
  a = (p/(m*v)) - (B2/m)*v**2
  return a

# your calculate_resist function
def calculate_resist(t,v,dt,p,m,B2):
  '''
  calculate velocity and time array
  '''
  for i in range(1,len(t)):
    v[i] = v[i-1] + accel_resist(p,m,v[i-1],B2)*dt
    t[i] = t[i-1]+dt
  return t, v
```
Finally, we plotted our results and created a graph that displays the bicycle rider's velocity with air resistance and without air resistance.

``` python 
P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
rho = 1.225
C = 0.5
A = 0.33

# calculate B2
B2 =(0.5)*C*rho*A

# call intialize from Part 1, save output as tnoair,vnoair
tnoair, vnoair = initialize(v0,tmax,dt)

# call calculate_resist, save output as tair,vair
tair, vair = calculate_resist(tnoair,vnoair,dt,P,m,B2)

# calculate the Euler method with no air resistance
# save output as tnoair, vnoair
tnoair, vnoair = calculate(tnoair,vnoair,dt,P,m)

# call intialize, save output as tair,vair
tair, vair = initialize(v0,tmax,dt)

# calculate the Euler method WITH air resistance
# save output as tair, vair
tair, vair = calculate_resist(tair,vair,dt,P,m,B2)


# plot velocity vs time with a line
# be sure to label the x and y axes
# include a legend and figure title


###############################################################
# PLOT YOUR RESULTS
###############################################################

# open a figure, and make your figure size (6,6)
plt.figure(figsize=(6,6))

# plot velocity with no air resistance vs time with a solid line
plt.plot(tnoair,vnoair,label='no air resistance')

# plot velocity with air resistance vs time with a dashed line
plt.plot(tair,vair,label='air resistance', linestyle = 'dotted')

# be sure to label the x and y axes
plt.xlabel('time')
plt.ylabel('velocity')

# include a legend and figure title
plt.title('velocity vs time')
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/cd61dc27-c661-461b-9b41-97341a7eeaba)
