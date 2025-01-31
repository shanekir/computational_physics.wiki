# Goals
The main goal of this lab was to review basic concepts of python such as lists, loops, and functions. Many of these problems served as a refresher of python for students who have not used it recently.

# Overview
The important parts of the lab were the last few sections: Loops, Functions, and Plotting. These sections synthesized the earlier sections (lists, syntax, and arithmetic) with the problem solving elements of writing functions. Here is an example of a function we made which we then tested, and multiplied with an array we made.
``` python
def feet2miles (feet):
  """Takes # of feet and returns the equivalent # number of miles"""

  return feet/5280
  feet = 100

# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)

# Make an array of values in feet, ranging from 1000 to 20000, in steps of 1000
# using the np.arange function

myfeet = np.arange(1000,20001,1000)
print(myfeet)

mymiles = feet2miles(myfeet)
print(mymiles)

```

 We solved kinematics problems and graphed them using matplotlib. Here is an example of a function we made, and the graph that accompanied it:
``` python
x = np.linspace(0,5,100)
y = []
for t in x:
  y.append(height(t))
print(y)
plt.xlabel("Time (s)")
plt.ylabel("Height (m)")
plt.title("Position vs. Time")
plt.plot(x,y)
plt.show
```
![image](https://github.com/user-attachments/assets/b360a7f1-99ec-414f-982d-01020dea89d4)


We reviewed formatted printing by using Markdown and LateX. Here is an example of a kinematics equation we wrote using LateX:

$h(t) = h_0 + (v_0t)+1/2(at^2)$

Here is a loop we made to calculate the first 1,0000 multiples of 13, which we then verified by checking the length of the list:

 ``` python
list = []
for f in range (1,1001):
  list.append(f*13)
print(list)

len(list)
```



# Important Figures
- Using the function we made to convert feet to miles, we found that 1 foot is equivalent to 0.0001893939393939394 miles, and 1,000 feet is equivalent to 0.1893939393939394 miles.

- We solved a kinematics equation based on an object falling from a cliff. The graphs show that the ball hit the ground after 5 seconds, and reached a top speed of 35 m/s downward.

These values are important because they show that our functions are working as we intended them to.


