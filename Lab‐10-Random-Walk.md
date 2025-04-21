# Goals
The goal of this lab was to model a random walk in the first and second dimension. We also analyzed diffusion, specifically Brownian motion.

# Overview

## Part 0: Random Numbers
First, we created a function that returns a random number from 1 to 6:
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
First we wrote a function called randomwalker that calculates the position of a random walker given a number of steps:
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


