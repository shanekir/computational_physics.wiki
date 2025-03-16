# Goals
The goal of this lab was to model the motion of a two-body system. In this case, a planet orbiting a star. We wrote the code in such a way that it can be easily applied to other two-body systems.

# Overview
## Creating Functions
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
## Creating Plots
Next, we set initial conditions and called our main function:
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

Then, we increased Earth's velocity to see if it would change it's orbit:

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
```
![image](https://github.com/user-attachments/assets/d857e90a-2291-4acc-850c-9f4934d82306)

From this we see that the orbit does not stay stable when using the Euler method. The radius increases and and the speed does not remain periodic. This implies that the total energy is not conserved. We observed a similar problem when modeling SHM using the Euler method. The Euler method is not appropriate to use when modeling planetary motion.
## Altering Code
Then we adapted the code to model the motion of the other planets:
```python
planets =np.array(['Mercury', 'Venus', 'Earth', 'Mars', 'Jupiter', 'Saturn', 'Uranus', 'Neptune', 'Pluto'])
orbitalradius = np.array([0.39, 0.72, 1.00, 1.52, 5.20, 9.54, 19.19, 30.06, 39.53])
ecc = np.array([0.206, 0.007, 0.017, 0.093, 0.048, 0.056, 0.046, 0.010, 0.248])
mass = np.array([2.4E23, 4.9E24, 6.0E24, 6.6E23, 1.9E27, 5.7E26, 8.8E25, 1.03E26, 1.3E22])
r_max = orbitalradius*(1+ecc)
MS = 1.989e33
MP = 1.3E22
v_min = 2*np.pi*np.sqrt((1-ecc)/r_max*(1+MP/MS))
for r,v in zip(r_max,v_min):
  main(r,0,0,v,250,.001)
```
![image](https://github.com/user-attachments/assets/ea597fd2-49fb-4cb8-bfbe-fec3f11cbdc6)

## Three Body Problem
Next, we updated our code to model a three-body system (In this case, Earth, Jupiter, and the Sun). First, we adapted our functions:

``` python
def newinitialize(x0e,y0e,v0xe,v0ye,x0j,y0j,v0xj,v0yj,tmax,dt):
  '''
  create arrays for time, x/y position, and x/y velocity
  for Earth and Jupiter
  '''
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)

  xe = np.zeros(nsteps) #Earth arrays
  ye = np.zeros(nsteps)
  vxe = np.zeros(nsteps)
  vye = np.zeros(nsteps)

  xj = np.zeros(nsteps) #Jupiter arrays
  yj = np.zeros(nsteps)
  vxj = np.zeros(nsteps)
  vyj = np.zeros(nsteps)

  xe[0] = x0e #initialize Earth
  ye[0] = y0e
  vxe[0] = v0xe
  vye[0] = v0ye

  xj[0] = x0j #initialize Jupiter
  yj[0] = y0j
  vxj[0] = v0xj
  vyj[0] = v0yj

  return time, xe, ye, vxe, vye,  xj, yj, vxj, vyj

def newdistance(xe,xj,ye,yj):
  '''
  distance between Earth and Jupiter
  '''
  r = np.sqrt((xe-xj)**2 + (ye-yj)**2)
  return r

def newcalculate(t, xe, ye, xj, yj, vxe, vye, vxj, vyj, dt, cromer=True):

    for i in range(1, len(t)):
        re = distance(xe[i-1], ye[i-1]) # distance
        rj = distance(xj[i-1], yj[i-1])
        rej = newdistance(xe[i-1], xj[i-1], ye[i-1], yj[i-1])


        accxe = (-g * xe[i-1]) / re**3 # Earth acc
        accye = (-g * ye[i-1]) / re**3


        accxj = (-g * xj[i-1]) / rj**3 # Jupiter acc
        accyj = (-g * yj[i-1]) / rj**3

        accxej = (-gj * (xe[i-1] - xj[i-1])) / rej**3 # Earth x Jupiter acc
        accyej = (-gj * (ye[i-1] - yj[i-1])) / rej**3
        accxje = (-ge * (xj[i-1] - xe[i-1])) / rej**3
        accyje = (-ge * (yj[i-1] - ye[i-1])) / rej**3

        accxe_total = accxe + accxej # Earth total acc
        accye_total = accye + accyej

        accxj_total = accxj + accxje # Jupiter total acc
        accyj_total = accyj + accyje

        t[i] = t[i-1] + dt # time Euler

        vxe[i] = vxe[i-1] + accxe_total * dt # vel Euler
        vye[i] = vye[i-1] + accye_total * dt
        vxj[i] = vxj[i-1] + accxj_total * dt
        vyj[i] = vyj[i-1] + accyj_total * dt


        if cromer:
            xe[i] = xe[i-1] + vxe[i] * dt # pos Euler-Cromer
            ye[i] = ye[i-1] + vye[i] * dt
            xj[i] = xj[i-1] + vxj[i] * dt
            yj[i] = yj[i-1] + vyj[i] * dt
        else:
            xe[i] = xe[i-1] + vxe[i-1] * dt
            ye[i] = ye[i-1] + vye[i-1] * dt
            xj[i] = xj[i-1] + vxj[i-1] * dt
            yj[i] = yj[i-1] + vyj[i-1] * dt

    return t, xe, ye, xj, yj, vxe, vye, vxj, vyj

def newmake_plots(time,xe,ye,xj,yj,vxe,vye,vxj,vyj,tmax,dt):
  '''
   make plots of position, velocity, and time
  '''
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(2,3,1)
  plt.scatter(xe,ye,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(2,3,2)
  plt.plot(time,xe,label="X POS")
  plt.plot(time,ye,label="Y POS")

  r = np.sqrt(xe**2+ye**2)
  plt.plot(time,r,label = "Radius")
  plt.xlabel("Time")
  plt.ylabel("Position")
  plt.legend()

  plt.subplot(2,3,3)
  plt.plot(time,vxe, label="X Velocity")
  plt.plot(time,vye, label = "Y Velocity")

  v = np.sqrt(vxe**2+vye**2)
  plt.plot(time,v, label = "Velocity")

  plt.xlabel("Velocity")
  plt.ylabel("Time")
  plt.legend()

  plt.subplot(2,3,4)
  plt.scatter(xj,yj,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(2,3,5)
  plt.plot(time,xj,label="X POS")
  plt.plot(time,yj,label="Y POS")

  r = np.sqrt(xj**2+yj**2)
  plt.plot(time,r,label = "Radius")
  plt.xlabel("Time")
  plt.ylabel("Position")
  plt.legend()

  plt.subplot(2,3,6)
  plt.plot(time,vxj, label="X Velocity")
  plt.plot(time,vyj, label = "Y Velocity")

  v = np.sqrt(vxj**2+vyj**2)
  plt.plot(time,v, label = "Velocity")

  plt.xlabel("Velocity")
  plt.ylabel("Time")
  plt.legend()

def newmain(x0e,y0e,x0j,y0j,v0xe,v0ye,v0xj,v0yj,tmax,dt,cromer=True):
  '''
  call newinitialize, newcalculate, and newmake_plots
  '''
  time,xe,ye,xj,yj,vxe,vye,vxj,vyj = newinitialize(x0e,y0e,x0j,y0j,v0xe,v0ye,v0xj,v0yj,tmax,dt)
  time,cxe,cye,cxj,cyj,cvxe,cvye,cvxj,cvyj = newcalculate(time,xe,ye,xj,yj,vxe,vye,vxj,vyj,dt)
  plots = newmake_plots(time,cxe,cye,cxj,cyj,cvxe,cvye,cvxj,cvyj,tmax,dt)
  return plots
```

Finally, we plotted our data and found that Jupiter does not Effect Earth's orbit, unless it's mass is drastically increased:
``` python
# JUPITER EARTH PLOTS

# set initials
Mj = 1.9e27*1 # mass
Ms = 2.0e30
Me = 6.0e24

g = 4*(np.pi)**2 # gravity
gj = g*(Mj/Ms)
ge = g*(Me/Ms)

tmax = 12
dt = 0.01

# earth initials
x0e = 1  # initial earth x position in AU
y0e = 0  # initial earth  y position in AU
v0xe = 0 # initial earth  x velocity in AU/yr
v0ye = 2*np.pi # initial earth y velocity in AU/yr

# jupiter initials
x0j = 5.2
y0j = 0
v0xj = 0
v0yj = (2*np.pi) * (5.2 / 12)

# plot
newmain(x0e,y0e,x0j,y0j,v0xe,v0ye,v0xj,v0yj,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/27fe8187-3200-4e8f-88c3-a1e866ee4277)



