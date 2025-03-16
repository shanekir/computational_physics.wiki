# Goals
The goal of this lab was to model the motion of a two-body system. In this case, a planet orbiting a star. We wrote the code in such a way that it can be easily applied to other two-body systems.

# Overview
First we created a function that initialized arrays for position, velocity, and time:
``` python
def initialize(x0,y0,v0x,v0y,tmax,dt):
  '''
  create arrays for time, x/y position, and x/y velocity
  '''
  nsteps = int(tmax/dt)
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)

  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y

  return tarr, xarr, yarr, vxarr, vyarr
```
Next, we wrote a function to calculate the distance between the Earth and the Sun given position:
``` python
def distance(x,y):
  '''
  calculate the distance given x and y
  '''
  r = np.sqrt(x**2 + y**2)
  return r
```
We then wrote a function that calculates position, velocity, and time using the Euler-Cromer method:
``` python
def calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer = True):
  '''
  calculate time, position, and velocity arrays
  using the Euler method
  '''
  accarrx = np.zeros(len(tarr))
  accarry = np.zeros(len(tarr))
  for i in range(1,len(tarr)):
    tarr[i] = tarr[i-1] + dt
    r = distance(xarr[i-1],yarr[i-1])
    if cromer == True:
      accarrx[i] = -GM*xarr[i-1]/r**3
      accarry[i] = -GM*yarr[i-1]/r**3
      vxarr[i] = vxarr[i-1] + accarrx[i] * dt
      vyarr[i] = vyarr[i-1] + accarry[i] * dt
      xarr[i] = xarr[i-1] + vxarr[i] * dt
      yarr[i] = yarr[i-1] + vyarr[i] * dt
    else:
      accarrx[i] = -GM*xarr[i-1]/r**3
      accarry[i] = -GM*yarr[i-1]/r**3
      xarr[i] = xarr[i-1] + vxarr[i-1] * dt
      yarr[i] = yarr[i-1] + vyarr[i-1] * dt
      vxarr[i] = vxarr[i-1] + accarrx[i] * dt
      vyarr[i] = vyarr[i-1] + accarry[i] * dt

  return tarr, xarr, yarr, vxarr, vyarr
```
Then we made a function that plots our data:
``` python
def make_plots(tarr, xarr, yarr, vxarr, vyarr):
  '''
  make plots of position, velocity, and time
  '''
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  plt.subplot(1,3,1)
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.plot(0,0,'yo',label='Sun')
  plt.legend()
  plt.xlabel('x (AU)')
  plt.ylabel('y (AU)')

  plt.subplot(1,3,2)
  plt.plot(tarr,xarr,label='x')
  plt.plot(tarr,yarr,label='y')
  plt.plot(tarr,np.sqrt(xarr**2+yarr**2),label='r')
  plt.xlabel('Time (yr)')
  plt.ylabel('Position (AU)')
  plt.legend()

  plt.subplot(1,3,3)
  plt.plot(tarr,vxarr,label='vx')
  plt.plot(tarr,vyarr,label='vy')
  plt.plot(tarr,np.sqrt(vxarr**2+vyarr**2),label='v')
  plt.xlabel('Time (yr)')
  plt.ylabel('Velocity (AU/yr)')
  plt.legend()
  plt.show()

  return
```
Finally, we wrote a main function that calls all of our previous functions:
``` python
def main(x0,y0,v0x,v0y,tmax,dt,cromer = True):
  '''
  call initialize, calculate, and make_plots
  '''
  tarr, xarr, yarr, vxarr, vyarr = initialize(x0,y0,v0x,v0y,tmax,dt)
  calctarr, calcxarr, calcyarr, calcvxarr, calcvyarr = calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer)
  plots = make_plots(calctarr, calcxarr, calcyarr, calcvxarr, calcvyarr)

  return plots
```
Next we set initial conditions and called our main function:
``` python
x0 = 1  # initial x position in AU
y0 = 0  # initial y position in AU
v0x = 1 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years
GM = 4*np.pi**2 # gravitational constant in AU**3/yr**2

# call main
main(x0,y0,v0x,v0y,tmax,dt)
```
![image](https://github.com/user-attachments/assets/5b8a05dc-8e90-4cb0-8765-8365e842c840)

This plot makes it clear that:

- The Earth follows an elliptical orbit around the Sun.

- The radial distance between the Earth and Sun changes through the year, it increases and decreases as the Earth follows its orbital path.

- The magnitude of the speed varies based on Earths distance from the Sun. Earth moves faster when it is closer to the Sun and slower when it is farther away.

Next we increased Earth's velocity to see if it would change it's orbit:

``` python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 2  # initial x velocity in AU/yr
v0y = 1+(2*np.pi) # initial y velocity in AU/yr
tmax = 2.3 # time in years
dt = 0.01 # time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt)
```
![image](https://github.com/user-attachments/assets/8e318c05-3cb8-4381-ac8f-03195f5bd289)

Then we decreased Earth's velocity:
``` python
x0 = 1 # initial x position in AU
y0 = 0  # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi - 1 # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01# time step in years

# call main
main(x0,y0,v0x,v0y,tmax,dt)
```
![image](https://github.com/user-attachments/assets/a18fdc63-a83e-485e-b135-21a9342eb50c)

From these plots we see that:

- When Earths initial velocity is increased the eccentricity also increases. The distance between Earth and Sun will also increase. As Earth moves away from the Sun it's speed decreases. speed decreases as distance from the Sun increases. Speed increases as distance from the Sun decreases

- When the initial velocity is decreased the ellipse would be smaller. The maximum distance would decrease. Speed decreases. Relationship with speed and distance is the same.

- The orbit remains elliptical.

- The Earth moves faster when it is closer to the Sun, and slower when it is farther away.

Next we increased the total time:
``` python
x0 = 1  # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt)
tmax = 3 # time in years
main(x0,y0,v0x,v0y,tmax,dt)
tmax = 4 # time in years
main(x0,y0,v0x,v0y,tmax,dt)
```
![image](https://github.com/user-attachments/assets/1639f5af-2bef-49c0-a095-6a98a9b94e63)

From this we deduce that the Earth's orbit remains stable.

Here, we used the Euler method rather than the Euler-Cromer method:
``` python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 1 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 3# time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer = False)


