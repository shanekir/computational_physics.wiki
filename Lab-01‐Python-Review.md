# Goals
We reviewed basic concepts of python such as lists, loops, and functions. We solved basic kinematics problems and graphed them using matplotlib. Here is an example of a function we made, and the graph that accompanied it:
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

We also reviewed formatted printing by using Markdown and LateX. These problems served as a refresher of python and its syntax for students who have not used it recently.


# Overview
The important parts of the lab were the last few sections: Loops, Functions, and Plotting. These sections synthesized the earlier sections(lists, syntax, and arithmetic) with the problem solving elements of writing functions. Here is an example of a function we made which we then tested, and multiplied with an array we made.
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

# Important figures
