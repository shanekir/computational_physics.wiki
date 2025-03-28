# Goals 
The goal of this lab was to use the trapezoid method to solve integrals. We wrote a function to that integrates using the trapezoid method, then compared it to python's built-in numerical integrators.

# Overview 

## Function to Implement the Trapezoid Method
First, we wrote a function that integrates using the trapezoid method. When given y, x it is able to return the integral of f(x) from xmin to xmax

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
## Area Under Half Circle
Next, we wrote a function that return the y value of a circle given its radius
``` python
def mycircle(x, r=2):
  '''
  return the y values of a circle
  '''
  return np.sqrt(r**2 - x**2)
```

