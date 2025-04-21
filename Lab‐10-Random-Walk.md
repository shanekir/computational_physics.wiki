# Goals
The goal of this lab was to model a random walk in the first and second dimensions. We also analyzed diffusion, specifically Brownian motion.

# Overview

## Part 0: Random Numbers
First, we created a function called rolldie that simulates a dice roll(it returns a random number from 1 to 6):
``` python
def rolldie():
  '''
  generate random number from 1 to 6
  '''
  number = np.random.randint(low= 1, high = 7, size = 10)
  number2 = np.random.randint(low= 1, high = 7, size = 100)
  number3 = np.random.randint(low= 1, high = 7, size = 1000)
  return number, number2, number3
```
We then called the function and plotted the data:
``` python
number, number2, number3 = rolldie()

plt.figure(figsize=(10,5))

plt.subplot(1,3,1)
plt.hist(number)
plt.title('10 rolls')

plt.subplot(1,3,2)
plt.hist(number2)
plt.title('100 rolls')

plt.subplot(1,3,3)
plt.hist(number3)
plt.title('1000 rolls')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/ec6875fa-67bb-4578-9ac2-d110e878c219)

From this plot we can see that the distribution evens out as the number of rolls increases.

## Part 1: Random Walkers in One Dimension
We wrote a function called randomwalker that calculates the position of a random walker given a number of steps:
``` python
def randomwalker(Nsteps = 100, stepsize = 1):
  '''
  calculate the position of a random walker for Nsteps
  '''
  x = np.zeros(Nsteps)
  for i in range(Nsteps):
    r = np.random.random()
    if r < 0.5:
      x[i] = x[i-1] - stepsize
    else:
      x[i] = x[i-1] + stepsize
  return x
```
Then, we called the function twice and plotted the results:
``` python
x1 = randomwalker(100, 1)
x2 = randomwalker(100, 1)

plt.figure()

plt.scatter(range(len(x1)), x1, marker='^', color='k', label = 'walker 1')
plt.scatter(range(len(x2)), x2, marker='o', color='b', label = 'walker 2')
plt.xlabel('step number')
plt.ylabel('position')

plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/e9c03cc5-2d48-44c7-aee1-02577ff749e4)

Next, we calculated the mean square distance for a large amount of walkers. We did this by finding the average of the squared distance, then calculated this for 500 walkers. Finally we fit the squared distance as a function of step number and plotted the best-fit relation with the data:
``` python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsum = np.zeros(Nsteps)

# create a loop to call your function 500 times (or Nwalkers times)
for i in range(500):
  x = randomwalker(100,1)

# after each call, square the x values that are returned and add them to xsum
  xsq = x**2
  xsum += xsq


# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave = xsum/500

# create a plot of xsq_ave versus the number of steps.

plt.figure()

plt.scatter(range(len(xsq_ave)), xsq_ave, marker='o', color='r', label = 'walker 1')
plt.xlabel('step number')
plt.ylabel('position')

# fit a polynomial to your data

x_values = np.arange(len(xsq_ave))

coeff = np.polyfit(x_values, xsq_ave, 2)

fitted_values = np.polyval(coeff, x_values)

# plot the best-fit polynomial with the data

plt.plot(x_values, fitted_values, color='b', label = 'best fit line', lw = 3)

plt.legend()
plt.show()

print(f"The best fit function is: ⟨x²⟩ = ({coeff[0]:.4f}) × step number + ({coeff[1]:.4f})")
```
![image](https://github.com/user-attachments/assets/25e024df-7759-42b3-ad49-9028fdde89d1)

The best fit function is: ⟨x²⟩ = (-0.0018) × step number + (1.2192)

We then repeated the calculation for step sizes 2, 3, and 4.:
``` python
step_sizes = [2, 3, 4]

for stepsize in step_sizes:
    xsum = np.zeros(Nsteps)
    for i in range(500):
        x = randomwalker(100, 1)
        xsum += x**2
    xsq_ave = xsum / 500

    x_values = np.arange(Nsteps)
    coeff = np.polyfit(x_values, xsq_ave, 1)

    print(f"Step size: {stepsize}, Slope: {coeff[0]:.4f}")
```
Step size: 2, Slope: 0.9913

Step size: 3, Slope: 1.0872

Step size: 4, Slope: 0.9631

From this we see that the slope scales with the square of the step size, and the root-mean-square distance grows with the root of time.

## Part 2: Random Walk in 2D
In Part 2 we simulated a walk in two dimensions by allowing the walker to make a step in any direction. Then, we tested the function and plotted the results:

``` python
def randomwalker2d(Nsteps = 100, stepsize = 1):
  '''
  simulate a random walk in two dimensions
  '''
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)

  for i in range(1,Nsteps):
        theta = np.random.random() * 2 * np.pi
        x[i] = x[i-1] + stepsize * np.cos(theta)
        y[i] = y[i-1] + stepsize * np.sin(theta)
  return x, y

x1, y1 = randomwalker2d()

plt.figure()

plt.scatter(x1, y1, marker='^', c = 'c', label = 'walker 1')

plt.xlabel('x pos')
plt.ylabel('y pos')

plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/21013c4d-5b97-4e04-af46-904d41d339b8)

We then determined the mean square distance, similar to what we did in Part 1:
``` python
xsum = np.zeros(Nsteps)

for i in range(500):
  x, y = randomwalker2d(100,1)
  xsq = x**2 + y**2
  xsum += xsq

xsq_ave = xsum/500

# plot

plt.figure()

plt.scatter(range(Nsteps), xsq_ave, color='r', label='⟨r^2⟩ data')
plt.xlabel('Step number')
plt.ylabel('Mean squared distance')
plt.title('2D Random Walk vs. Time')


steps = np.arange(Nsteps)
coeff = np.polyfit(steps, xsq_ave, 1)
fit = np.polyval(coeff, steps)
plt.plot(steps, fit, color='b', label='Best fit line', lw=3)

plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/392001a7-da69-4990-8589-b6303b8a5f68)

## Part 3: Brownian Motion:
In Part 3 we modeled the motion of a particle in a gas as it randomly collides with gas molecules. First, we created a function that simulates Brownian motion of a particle in a box.
``` python
def brownian(Nsteps=100, stepsize=1, box_size=10):
    '''
    Simulate brownian motion of a particle in a box
    '''

    x = np.zeros(Nsteps)
    y = np.zeros(Nsteps)
    x[0] = box_size / 2
    y[0] = box_size / 2

    for i in range(1, Nsteps):
        theta = np.random.random() * 2 * np.pi
        x_new = x[i-1] + stepsize * np.cos(theta)
        y_new = y[i-1] + stepsize * np.sin(theta)

        while x_new < 0 or x_new > box_size or y_new < 0 or y_new > box_size:
            theta = np.random.random() * 2 * np.pi
            x_new = x[i-1] + stepsize * np.cos(theta)
            y_new = y[i-1] + stepsize * np.sin(theta)

        x[i] = x_new
        y[i] = y_new

    return x, y
```
We then plotted the position of the particle over 100 steps, and 1000 steps:
``` python
x100, y100 = brownian(Nsteps=100, stepsize=0.5, box_size=10)

plt.plot(x100, y100, marker='o', linestyle='-', color='blue')

plt.title('100 Steps')
plt.xlabel('x position')
plt.ylabel('y position')

plt.show()
```
![image](https://github.com/user-attachments/assets/83f12fd7-6624-44a2-b950-707136e060fb)
``` python
x1000, y1000 = brownian(Nsteps=1000, stepsize=0.5, box_size=10)

plt.plot(x1000, y1000, marker='o', linestyle='-', color='blue')

plt.title('1000 Steps')
plt.xlabel('x position')
plt.ylabel('y position')

plt.show()
```
![image](https://github.com/user-attachments/assets/829b9fae-f5dc-4cbc-b619-f9348265ab7f)

## Part 4: Animate your Brownian Motion!
We animated Brownian motion of a particle using our randomwalker2D function to gather motion data. Then we set the number of steps, and the length of the box.
``` python
# ANIMATION CODE
# number of steps of random walker
nsteps = 100
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = randomwalker2d(nsteps, 1)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = [xrand[i]]
    ypos = [yrand[i]]
    point.set_data(xpos, ypos)
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()

# Run the animation here
rc('animation', html='jshtml')
anim_walker
```
![image](https://github.com/user-attachments/assets/111f5fa4-dd5d-445e-9ad4-e62d7373faa8)






