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

We also learned how to display an outside image from the web. 

Here is the code we used, and the image it displayed:

``` python
# code to plot your second image here
from google.colab import files
uploaded = files.upload()

image = image.imread("22.jpg")

plt.imshow(image)
```
![image](https://github.com/user-attachments/assets/5aa0736e-c2bb-4528-b5c1-6032dab92b60)

We reviewed how to plot data using a histogram, and then placed vertical lines on the average value, and standard deviation.

Here is the code and the plot it produced:
``` python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("standard deviation = {:.2f}".format(np.std(gauss_values)))

# add code to plot a solid vertical line at the average

plt.axvline(np.mean(gauss_values),color='r')

# add code to plot a solid vertical line at the average + std

#plt.axvline(np.mean(gauss_values)+np.std(gauss_values),color='g')

# add code to plot a solid vertical line at the average - std

#plt.axvline(np.mean(gauss_values)-np.std(gauss_values),color='b')

# you can pick the color, but it should be different from the histogram
# use plt.axvline()

# add code to plot dotted vertical lines at
# you can pick the color, but it should be different from the histogram
# average + std
# average - std
plt.axvline(np.mean(gauss_values)+np.std(gauss_values),color='g',linestyle=':')
plt.axvline(np.mean(gauss_values)-np.std(gauss_values),color='b',linestyle=':')

# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
print(" As the sample size increases, the difference between the average value and the standard deviation value also increases")
```
![image](https://github.com/user-attachments/assets/40cdb8a6-0f61-49c7-8f94-ad7ffe68daa9)


# Important Figures
We did a comparison of the histogram by varying the sample size. This is important because it shows how increasing the sample size effects the mean value and standard deviation in a histogram. The histogram above had a sample size of 100, here is a sample size of 200: 

![image](https://github.com/user-attachments/assets/b1d86161-fbc2-4da4-a7bc-6eabb7bc6f2a)

We also created a 3D graph. This introduced 3D visualization, and showed how to use projection = '3d'. 
Here is an example of how we coded the 3D graph, and the visualization that accompanied it:

``` python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title("Example Plot")
```

![image](https://github.com/user-attachments/assets/23eec02a-ca09-4b2b-a888-824b06243318)

