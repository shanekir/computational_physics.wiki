# Goals
The goals of this lab were to visualize the motion of a simple harmonic oscillator, in this case a mass on a spring. Also, to implement and gain a better understanding of the Euler method and the Euler-Cromer method.

# Overview
In this lab we explored a simple harmonic oscillator. We started by analyzing a mass on a spring. We first found the analytical solution and plotted this on top of our experimental data. Then we utilized the Euler method, modeled the motion using it and compared it to the analytical solution. Finally, we modeled the motion using the Euler-Cromer method, and compared this to the analytical solution.

## Part 1: Visualize Data and Plot Solution for Simple Harmonic Oscillator
We wanted to visualize the data for the position of a mass oscillating on a spring as a function of time using this equation:

$x(t) = A cos(\omega t - \phi)$

Where x is the position, A is the amplitude, Omega is the frequency of oscillation, and Phi is the shift within the sinusoidal function.

First, we fetched the data using wget:
``` python
!pip install wget
import wget

!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv

from astropy.io import ascii

data = ascii.read("shm_mass_spring_good.csv",delimiter=',')

print(data)
```
The data contained columns for position, velocity and time.
We plotted the data using a Position vs Time graph:
``` python
plt.figure(figsize=(6,4))
plt.plot(time,pos)
plt.title('Position vs Time')
plt.xlabel('time (s)')
plt.ylabel('position (m)')
plt.show()
```
![image](https://github.com/user-attachments/assets/ed8e0dc3-1d2f-4b51-aa4a-b85ffd829fad)

Using this plot I estimated the values for the amplitude and period. Omega was calculated using the estimated T value.
``` python
A = 0.043 # amplitude in m
T = 0.75 # period in sec
omega = 2*np.pi/T
```
Then we made a function to compute the theoretical position of the oscillator:
``` python
def sho(A,omega,phi,t):
  '''
  calculate the position of the SHO
  '''
  position = A*np.cos(omega*t + phi)
  return position
```
Using this function and our analytical solution we created this plot where the experimental data is the blue dots and the analytical solution is the solid line:
``` python 
time = np.linspace(0,5,101)

plt.figure(figsize=(6,4))
plt.plot(time,pos, 'bo')
plt.plot(t,sho(A,omega,0.8,time),label='Analytic')
plt.title('Position vs Time')
plt.xlabel('time (s)')
plt.ylabel('position (m)')
plt.show()
```
![image](https://github.com/user-attachments/assets/08b4a04f-1c4f-431b-a9b2-d8ca198268c9)

## Part 2: Model Motion with Euler Method

First we defined a function to compute acceleration using Hooke's law:
``` python 
def acceleration(k,m,x):
  """
  description: calculates the acceleration of a mass on a spring

  parameters: spring constant k, mass m, equilibrium displacement x

  return: acceleration
  """
  # your code here
  acc = (-k*x)/m

  return acc
```
Then we created functions to initialize arrays for position and velocity, and calculate the numerical solution using the Euler method.
``` python
def initialize(x0,v0,tmax,dt):
  """
  description: creates and initializes position and velocity arrays

  parameters: initial position, initial velocity, total time, time step

  return: time array, position array, velocity array
  """
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)

  position[0] = x0
  velocity[0] = v0


  return time, position, velocity
```

``` python
def calculate(t,p,v,k,m,dt):
  """
  description: calculates position and velocity using the Euler method

  parameters: time array, position array, velocity array, spring constant, mass, time step

  return: time array, position array, velocity array
  """
  # your code here
  i = 0
  for i in range(1, len(t)):
    time[i] = time[i-1] + dt
    position[i] = position[i-1] + velocity[i-1]*dt
    velocity[i] = velocity[i-1] + acceleration(k,m,position[i-1]) * dt
  return time, position, velocity
```
We then wrote the main program which defined variables, called our functions, and plotted the Euler solution over the analytical solution:
``` python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = pos[0]
vx0 = velocity[0]

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.15 #mass in kilograms
k = koverm*m

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
time, position, velocity = initialize(x0,vx0,tmax,dt)


# call calculate
time, position, velocity = calculate(time, position, velocity, k, m, dt)


# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8,6))
plt.plot(time, position)
plt.title('Position vs Time')
plt.xlabel('time (s)')
plt.ylabel('position (m)')
plt.legend(['Euler'])

# overplot your analytic solution from Part 1
plt.plot(t,sho(A,omega,0.8,t))
plt.show()
```
![image](https://github.com/user-attachments/assets/ecb68ca0-0773-4de1-8aec-e3247e79d51e)

We then explored the conservation of energy of the Euler method, and plotted it to observe how the Euler method conserves energy:
$ E = \frac{1}{2}m v_x^2 + \frac{1}{2} k x^2 $
``` python
plt.figure(figsize=(8,6))
toteng = 0.5*m*velocity**2 + 0.5*k*position**2
plt.plot(time, toteng)
plt.title('Total Energy vs Time')
plt.xlabel('time (s)')
plt.ylabel('energy (J)')
plt.show()
```
![image](https://github.com/user-attachments/assets/c8b1cb2e-a1ce-485f-b8d5-4d7e1bf7b442)

## Part 3: Model Motion with the Euler-Cromer method
First we adjusted the original calculate function to fit the Euler-Cromer Method:
``` python
def euler_cromer_calculate(time,position,velocity,k,m,dt):
  '''
  description:calculates position and velocity using the Euler method

  parameters: time array, position array, velocity array, spring constant, mass, time step

  return: time array, position array, velocity array
  '''

  for i in range(1, len(time)):
    time[i] = time[i-1] + dt
    velocity[i] = velocity[i-1] + acceleration(k,m,position[i-1]) * dt
    position[i] = position[i-1] + velocity[i]*dt

  return time, position, velocity
```
The Euler method updates position and velocity using the values from the previous step, while the Euler-Cromer method updates velocity first, then uses the new velocity to update position. The Euler-Cromer method is better for modeling simple harmonic motion because it conserves energy more effectively than the standard Euler method.
``` python
plt.figure()
plt.scatter(ti, po,c=ti)
plt.title('Position vs Time')
plt.xlabel('time (s)')
plt.ylabel('position (m)')
plt.legend(['Euler-Cromer'])
```
![image](https://github.com/user-attachments/assets/08796c06-0a4d-405b-ac74-b0e7c59c70b3)


Finally, we plotted Velocity vs Position. The elliptical shape shows that the motion is periodic and the energy remains conserved.
![image](https://github.com/user-attachments/assets/0e0fccb6-d461-44df-bae8-557bc960998c)

# Lecture: Damped and Driven Motion and Chaos
## Part 1: Euler-Cromer Method for Simple Harmonic Oscillator with Damping
Using the equation for a mass on a spring with a damping force:
$ a_x = - \omega^2 x - q v_x $
We created functions to compute the acceleration, initialize arrays, and calculate the Euler-Cromer solution:
``` python
def acc(omega, x, q=0, vx=0):
  """
  description: calculates acceleration

  parameters: omega, x, q, vx

  return: acceleration
  """
  # your code here
  a = -omega**2*x - q*vx
  return a

def initialize(x0,v0,tmax,dt):
  """
  description: creates and initializes position and velocity arrays

  parameters: initial position, initial velocity, total time, time step

  return: time array, position array, velocity array
  """
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)

  position[0] = x0
  velocity[0] = v0


  return time, position, velocity

def calculate(t,p,v,omega,dt,q=0):
  """
  description: Calculates the position and velocity as a function
  of time using the Euler method

  parameters: t,p,v,omega,dt,q

  return: time, position, velocity
  """
  # your code here
  for i in range(1, len(t)):
    t[i] = t[i-1] + dt
    v[i] = velocity[i-1] + mass_acc(omega, position[i-1], q, velocity[i-1], FD, Omega_D,t[i]) * dt
    p[i] = position[i-1] + velocity[i] * dt

  return t, p, v
```
We then wrote the main program which defined variables, called our functions, and plotted the data with different levels of damping
```python
# enter parameters from above
# set the amplitude, mass and spring constant to the values from Part 1
A = .05
m = 1
k = 1
x0 = A
vx0 = 0
phi = 0

# calculate omega from k and m
omega = np.sqrt(k/m)

# calculate the period from omega
T = 2*np.pi/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 3x the period
tmax = T*3

# create figure and set the figure size to (10,4)
plt.figure(figsize=(10,4))

# adjust spacing between subplots
plt.subplots_adjust(wspace=.3)

# choose 3 different values of q to create the damping scenarios shown above
qvals = [0, 0.5, 2, 5]
colors = ['blue', 'orange', 'g', 'r']

# initialize subplots
plt.subplot(1, 2, 1)
for myq, color in zip(qvals, colors):

  # call initialize
  t,p,v = initialize(x0,vx0,tmax,dt)

  # call calculate
  time, position, velocity = calculate(t,p,v,omega,dt,myq)

  # plot position versus time
  plt.plot(time, position, label=f'q = {myq}', color=color)

# overplot your analytic solution from Part 1
t_analytic = np.linspace(0, tmax, 1000)
xeqn = A * np.cos(omega * t_analytic)
plt.plot(t_analytic, xeqn, label='Analytic Solution', linestyle='--', color='purple')

# label axes for subplot(1,2,1) using 16 point font
plt.xlabel('Time (s)',fontsize=16)
plt.ylabel('Position (m)',fontsize=16)

# add a title and legend for suplot(1,2,1)
plt.title('Position vs. Time',fontsize=16)
plt.legend()

# plot velocity vs time
plt.subplot(1, 2, 2)
for myq, color in zip(qvals, colors):

    # initialize
    t, p, v = initialize(x0, vx0, tmax, dt)

    # calculate
    time, position, velocity = calculate(t, p, v, omega, dt, myq)

    # plot
    plt.plot(position, velocity, label=f'q = {myq}', color=color)

# label axes for subplot(1,2,2) using 16 point font
plt.xlabel('Position (m)',fontsize=16)
plt.ylabel('Velocity (m/s)',fontsize=16)

# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title('Phase Space Diagram',fontsize=16)
plt.legend()

# Make sure everything fits nicely
plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/c610dbfd-f5f9-409e-b8aa-e671557979b2)
## Part 2 Damped and Driven Mass on Spring

We then added a driving force which altered the acceleration function:
$ a_x = -\frac{k}{m} x - q v_x  + F_D sin(\Omega_D t)$

we altered our previous functions to fit this equation:
``` python 
def mass_acc(omega, x, q=0, vx=0, FD=0, Omega_D=0, t=0):
  """
  description: calculates acceleration with damping and driving force

  parameters: omega, x, q, vx, FD, Omega_D

  return: acceleration
  """
  # your code here
  a = -omega**2*x - q*vx
  if Omega_D != 0:
        a += FD * np.sin(Omega_D * t)

  return a

def mass_calculate(q,FD,t,p,v,omega,dt,Omega_D=0):
  """
  description: Calculates the position and velocity as a function
  of time using the Euler method, incorporates damping and driving force

  parameters: t,p,v,omega,dt,q

  return: time, position, velocity
  """
  # your code here
  for i in range(1, len(t)):
    t[i] = t[i-1] + dt
    v[i] = velocity[i-1] + mass_acc(omega, position[i-1], q, velocity[i-1], FD, Omega_D,t[i]) * dt
    p[i] = position[i-1] + velocity[i] * dt

  return t, p, v
```
Using these updated functions we created another Position vs Time plot, and a Phase Space Diagram:
``` python
# enter the parameters listed above


# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = 2*np.pi/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 15x the period
tmax = 15 * T

# add a figure with a figsize = (10,4)
plt.figure(figsize=(10,4))

# adjust the spacing between plots
plt.subplots_adjust(wspace=.3)

# use q = 0.5 while we vary the values of FD
myq = 0.5

# set the frequency of the damping force, OmegaD, to 1/3 of the
# natural frequency omega
OmegaD = 1/3*omega

# create a list of values to loop over
FDlist = [0, 0.5, 1.2]
for FD in FDlist:
  # call initialize and save returned arrays as t, x, and v
  time, position, velocity = initialize(x0, vx0, tmax, dt) # Assuming initialize takes q and FD

  # call calculate, passing time, position, velocity instead of t, x, v
  mass_time, mass_position, mass_velocity = mass_calculate(myq, FD, time, position, velocity, omega, dt, OmegaD) #Assuming calculateP takes q,FD, t, x, v

  # plot position versus time, label each plot with value of q and FD
  plt.subplot(1,2,1)
  plt.plot(mass_time, mass_position, label=f'q = {myq}, FD = {FD}')

  # plot velocity vs position to create a phase-space diagram
  # label each plot with value of q and FD
  plt.subplot(1,2,2)
  plt.plot(mass_position, mass_velocity, label=f'q = {myq}, FD = {FD}')

# overplot your analytic solution from Part 1
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=1,label='Analytic Solution')

# add legend, labels and title for the left plot
plt.subplot(1,2,1)
plt.xlabel('Time (s)', fontsize=16)
plt.ylabel('Position (m)', fontsize=16)
plt.title('Position vs. Time', fontsize=16)
plt.legend()

# add legend, labels and title for the right plot
plt.subplot(1,2,2)
plt.xlabel('Position (m)', fontsize=16)
plt.ylabel('Velocity (m/s)', fontsize=16)
plt.title('Phase Space Diagram', fontsize=16)
plt.legend()

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/c04e5485-e0d3-4717-8187-0e1bfc8379db)

## Part 3: Damped and Driven Pendulum
Finally, we modeled and Damped and Driven Pendulum using this acceleration equation:
$ a_\theta = -\omega^2 sin(\theta) - q \omega  + F_D sin(\Omega_D t)$
``` python
We altered our functions to incorporate this equation:
# your accelerationP function here
def accelerationP(omega, theta, q=0, v0x=0, FD=0, OmegaD=0, t=0):
  """
  description: calculates the acceleration of a pendulum

  parameters: omega, theta, q, vtheta, FD, OmegaD, t

  return: acceleration
  """
  a = -omega**2 * np.sin(theta) - q * omega * v0x
  if OmegaD != 0:
      a += FD * np.sin(OmegaD * t)

  return a
def calculateP(t,x,v0x, omega, dt, q=0, FD=0, OmegaD=0):
  """
  description: calculates the position and velocity of a pendulum

  parameters: t, x, vx, omega, dt, q, FD, OmegaD

  return: time, position, velocity
  """
  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    v[i] = v[i-1] + accelerationP(omega, x[i-1], q=q, v0x=v[i-1], FD=FD, OmegaD=OmegaD, t=t[i-1]) * dt
    x[i] = x[i-1] + v[i] * dt
#if i == 1:
# print(i, x[i])
  if (x[i] > np.pi):
    x[i] = x[i] - 2*np.pi
  if (x[i] < -np.pi):
    x[i] = x[i] + 2*np.pi
#if i == 1:
# print(i, x[i])
  return t, x, v
``` 
Again we wrote the main program, and plotted Position vs Time and Velocity vs Time:
``` python
#your main code here

# parameters from above
theta0 = np.pi/6
omega0 = 0
g = 9.8
l = 9.8
omega = np.sqrt(g/l)

# calculate period T from omega
T = 2*np.pi/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 10x the period
tmax = 10 * T

# we will use a damping constant of 0.5 and explore the impact of
# different driving forces
myq = 0.5

# we set the frequency of the driving force to 2/3 of the natural frequency
OmegaD = 2/3*omega
A = theta0

###   PLOTTING
# make a figure with figsize=(10,4)
plt.figure(figsize=(10,4))

# adjust spacing between plots
plt.subplots_adjust(wspace=.3)


# calculate the result for the following damping forces
FDlist = [0, 0.5, 1.2]

# loop over values of FD
for FD in FDlist:
  # call initialize
  t,x,v = initialize(theta0, omega0, tmax, dt)

  # call calculateP
  pend_time, pend_position, pend_velocity = calculateP(t, x, v, omega, dt, q=myq, FD=FD, OmegaD=OmegaD)


  # plot position versus time in plt.subplot(1,2,1)
  plt.subplot(1,2,1)
  plt.plot(pend_time, pend_position, label=f'q = {myq}, FD = {FD}')

  # plot velocity vs time in plt.subplot(1,2,2)
  plt.subplot(1,2,2)
  plt.plot(pend_position, pend_velocity, label=f'q = {myq}, FD = {FD}')

# overplot your analytic solution
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic, xeqn, label='Analytic Solution', linestyle='--')

# label axes for subplot(1,2,1) using 16 point font
plt.subplot(1, 2, 1)
plt.xlabel("Time (s)", fontsize=16)
plt.ylabel("Position (m)", fontsize=16)

# add a title and legend for suplot(1,2,1)
plt.title("Position vs Time")
plt.legend()

# label axes for subplot(1,2,2) using 16 point font
plt.subplot(1, 2, 2)
plt.xlabel("Position (m)", fontsize=16)
plt.ylabel("Velocity (m/s)", fontsize=16)

# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title("Phase Space Diagram")
plt.legend()

plt.show()
```
![image](https://github.com/user-attachments/assets/52c48296-38ea-4e7b-9eaf-139b221198d5)

## Conclusion 
Through analyzing the mass on a spring plots it is clear that as the damping constant increases the oscillations become slower and will eventually stop. With a low damping constant the oscillations will continue. For the damped and driven pendulum, motion is repeating when the driving force is low. The motion becomes more chaotic as the driving force increases.










