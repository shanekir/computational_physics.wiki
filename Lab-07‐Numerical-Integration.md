# Goals 
The goal of this lab was to use the trapezoid method to solve integrals. We wrote a function that integrates using the trapezoid method, then compared it to python's built-in numerical integrators.

# Overview 

## Part 1: Write a Function to Implement the Trapezoid Method
First, we wrote a function that integrates using the trapezoid method. When given y, x it is able to return the integral of f(x) from xmin to xmax:

``` python
def trap(y, x):
  '''
  Integrate using the trapezoid method
  '''
  sum = 0
  for i in range(1,len(x)):
    sum += (x[i] - x[i-1]) * (y[i] + y[i-1]) / 2
  return sum
```
### Area Under Half Circle
Next, we wrote a function that returns the y value of a circle given its radius:
``` python
def mycircle(x, r=2):
  '''
  return the y values of a circle
  '''
  return np.sqrt(r**2 - x**2)
```
We then used both of these functions to calculate the area under the circle:
``` python
x = np.linspace(-2, 2, 100)
y = mycircle(x)

area = trap(y, x)

print(f'The area under the circle is {area:.5f}')
```
### Accuracy of the Integral 
We calculated the percent error of our data, which was 0.11%:
``` python 
accepted_value = np.pi * 2**2 / 2
percent_error = (accepted_value - area) / accepted_value * 100
print(f'The percent error is {percent_error:.2f}%')
```
### Impact of the Spacing of the X Array
In an attempt to decrease this value, we increased the spacing of our x array. This decreased our percent error to 0.00%
``` python
x = np.linspace(-2, 2, 1000)
y = mycircle(x)

area = trap(y, x)

accepted_value = np.pi * 2**2 / 2
percent_error = (accepted_value - area) / accepted_value * 100
print(f'The percent error is {percent_error:.2f}%')
```
We were able to deduce from this that the accuracy of the integral becomes less accurate as the step size in the x direction decreases.

## Part 2: Integral of the Gaussian Distribution
The Gaussian function is:

$$f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2}$$

Which we wrote as:
``` python
ygauss(x, mean, sigma):
  '''
  calculate the gaussian function
  '''
  fx = 1 / (np.sqrt(2 * np.pi) * sigma) * np.exp(-(x - mean)**2 / (2 * sigma**2))
  return fx
```
Then, we compared the output of this to python's own scipy.integrate.trapezoid function:
``` python
x = np.linspace(-1, 1, 500)

mean = 0

sigma = 1

y = mygauss(x, mean, sigma)

area = trap(y, x)

plt.figure()
plt.plot(x, y)
plt.show()

import scipy.integrate
print(f'The area under the gaussian is {area:.5f}')
print(f'The accepted value using scipy is {scipy.integrate.trapezoid(y,x):.5f}')
```
![image](https://github.com/user-attachments/assets/6d3ee6ef-4ac1-4585-a0b5-904acdc38cfc)


From this we found that:

The area under the gaussian is 0.68269
The accepted value using scipy is 0.68269

Next we calculated the integral for $-2\sigma \le x \le 2\sigma$:
``` python
x = np.linspace(-1 * 2, 1 * 2, 100)

mean = 0

sigma = 1

y = mygauss(x, mean, sigma)

area = trap(y, x)

plt.figure()
plt.plot(x, y)
plt.show()

import scipy.integrate
print(f'The area under the gaussian is {area:.5f}')
print(f'The accepted value using scipy is {scipy.integrate.trapezoid(y,x):.5f}')
```
![image](https://github.com/user-attachments/assets/8b0b9228-6c04-4442-8d43-866f4771f994)

From this we found that:

The area under the gaussian is 0.95447
The accepted value using scipy is 0.95447

Then, we calculated the integral for $-3\sigma \le x \le 3\sigma$:
``` python
x = np.linspace(-1 * (3), 1 * (3), 100)

mean = 0

sigma = 1

y = mygauss(x, mean, sigma)

area = trap(y, x)

plt.figure()
plt.plot(x, y)
plt.show()

import scipy.integrate
print(f'The area under the gaussian is {area:.5f}')
print(f'The accepted value using scipy is {scipy.integrate.trapezoid(y,x):.5f}')
```
![image](https://github.com/user-attachments/assets/0cae3f2a-d566-45f7-912d-b52b904d0201)

From this we found that:

The area under the gaussian is 0.99729
The accepted value using scipy is 0.99729

## Part 3: Using Python Built-In Functions

In Part 3 we used scipy.integrate.trapezoid to perform the integration:
``` python
# set up x and y arrays for the half circle
x = np.linspace(-2, 2, 100)
y = mycircle(x)
area4 = trap(y,x)

# call scipy.integrate.trapezoid to perform the integration
scipy.integrate.trapezoid(y,x)

# print your result and the expected answer in a formatted print statement
print(f'The area under the circle is {area4:.5f}')
print(f'The accepted value using scipy is {scipy.integrate.trapezoid(y,x):.5f}')

# set up x and y arrays for the gaussian
x = np.linspace(-1, 1, 100)
y = mygauss(x, 0, 1)
area5 = trap(y,x)

# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
scipy.integrate.trapezoid(y,x)

# print your result and the expected answer in a formatted print statement
print(f'The area under the gaussian is {area5:.5f}')
print(f'The accepted value using scipy is {scipy.integrate.trapezoid(y,x):.5f}')
```

From this we found that the values were identical:

The area under the circle is 6.27644
The accepted value using scipy is 6.27644

The area under the gaussian is 0.68267
The accepted value using scipy is 0.6826

## Part 4: Calculating Area Using Monte Carlo
We then wrote a function that utilized the Monte Carlo method to visualize our data:
``` python
def mcintegrate(r, visualize=False):
    '''
    Integrate using the monte carlo method
    '''
    x = np.random.uniform(-r, r, 3000)
    y = np.random.uniform(0, r, 3000)
    fx = np.linspace(-r,r,1000)
    fy = np.sqrt(r**2 - fx**2)

    I = 0
    A = 0

    for i in range(len(x)-1):
      if y[i] <= np.sqrt(r**2-x[i]**2):
        I+=1
        if visualize == True:
          plt.plot(x[i],y[i],'bo')
      else:
          if visualize == True:
            plt.plot(x[i],y[i],'ro')

    A = I/len(x) * (2 * r**2)
    plt.plot(fx,fy,'k-')
    plt.title(f'The area is {A}')
    return A
```
Finally, we called the function which produced this plot:
``` python
mcintegrate(2, visualize = True)
```
![image](https://github.com/user-attachments/assets/d86fe112-f971-48c9-944f-bd6b6329c87f)








