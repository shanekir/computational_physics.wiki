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


