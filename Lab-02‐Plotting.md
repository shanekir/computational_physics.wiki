# Goals
The goal of this lab was to become familiar with the plotting and data visualization tools we will use throughout this course, for example: color coding, polar plots, displaying an image, and histograms.

# Overview
One important section of this lab was creating a polar plot.
Here is an example of the code to make a polar plot, and the image that accompanied it:
``` python
theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

# enter code to plot cos(theta)

r = np.cos(theta)
ax.plot(theta, r)


ax.set_rticks([0.25, .5, .75,1])  # Less radial ticks
ax.grid(True)
```
![image](https://github.com/user-attachments/assets/393d65fe-a84f-455c-b143-13184cf1fc05)

We also 

``` python
# code to plot your second image here
from google.colab import files
uploaded = files.upload()

image = image.imread("22.jpg")

plt.imshow(image)
```


# Important Figures
b