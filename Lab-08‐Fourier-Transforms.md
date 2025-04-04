# Goals
The goal of this lab was to gain a general understanding of Fourier Transforms, and develop some intuition for how to make use of them. This was done by making a Fourier Transform of a summed wave, analyzing the number of sunspots, and determining the frequencies and harmonics of multiple instruments.

# Overview
## Part 1: Summing Cosine Functions:
Starting with the general form of a cosine function: 

$f(t) = A cos(\omega t + \phi)$

We graphed three cosine curves:
``` python 
t = np.linspace(0,4,100)

omega = [np.pi, 2 * np.pi, 4 * np.pi]
A = [0.5, 1, 0.75]
phi = [np.pi/2, np.pi, 3 * np.pi/2]

plt.figure()

y1 = A[0] * np.cos(omega[0] * t + phi[0])
y2 = A[1] * np.cos(omega[1] * t + phi[1])
y3 = A[2] * np.cos(omega[2] * t + phi[2])

plt.plot(t, y1, label='Cosine 1')
plt.plot(t, y2, label='Cosine 2')
plt.plot(t, y3, label='Cosine 3')

sum_wave = y1 + y2 + y3
plt.plot(t, sum_wave, ls = '--', label='Sum Wave') #added comma

plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.title('Cosine Functions and their Sum Wave')

plt.legend()
plt.show()
```
This created this figure, where the red dashed line is the Summed Wave:

![image](https://github.com/user-attachments/assets/575a2528-5868-4287-b8b3-65b7eb4965f3)

## Part 2: Compute the Fourier Transform of Your Summed Wave

We then used numpy's fft function to create the Fourier Transform of the Summed Wave
``` python
Y = np.fft.rfft(sum_wave)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n= len(t)

# calculate the time step between data points
dt = t[1] - t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure()
plt.plot(freq, power)
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.grid(True)
plt.show()
```
Which produced this plot:

![image](https://github.com/user-attachments/assets/f39824d8-6241-421f-8151-5a70ffd05172)

We then computed the inverse of this Fourier Transform by using numpy's irfft function. We expected this to return the original sumwave graph, which is shown in the plot.
``` python
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t

plt.figure()

plt.plot(t, Yinv)
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.title('Inverse Fourier Transform')

# overplot sumwave vs t using a dashed line
plt.plot(t, sum_wave, ls = '--')

plt.show()
```
![image](https://github.com/user-attachments/assets/61c62306-a437-426e-892b-67d184989665)


From these plots we can gather that the frequencies of 0.5, 1, and 2 have a significant amplitude. These frequencies match the frequencies of the original cosine waves. The amplitude of each large Fourier coefficient is proportional to the amplitude of the original cosine wave.

## Part 3: Analyzing the Periodicity in Sunspots
First, we read in a file that contained the number of sunspots for each month since January 1749, and plotted the data:
``` python 
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt

# code to read in file
filename = 'sunspots.txt'
# save the month as month and the number of sunspots as nspots
month, nspots = np.loadtxt(filename,unpack=True)

plt.plot(month, nspots)
plt.xlabel('Month')
plt.ylabel('Number of Sunspots')
plt.title('Number of Sunspots Over Time')
plt.show()
```
![image](https://github.com/user-attachments/assets/2759b8e4-dc3c-4c46-8478-96d0904e4c83)

Then we analyzed the number of sunspots using a Fourier Transform:
``` python
Y2 = np.fft.rfft(nspots)

power = np.abs(Y2) # the power

n= len(month)

# calculate the time step between data points
dt = month[1] - month[0]

# use rfftfreq to get the array of frequencies
frequency = np.fft.rfftfreq(n, d = dt)


# calculate the period corresponding to each frequency
period = 1/frequency


# plot the power versus period, rather than versus frequency

plt.figure()

plt.plot(period, power)
plt.xlabel('Period')
plt.ylabel('Power')
plt.grid(True)

plt.show()
```
![image](https://github.com/user-attachments/assets/a7a69910-a396-4374-a6ea-ed2855ea11de)

From this plot we can see that the period looks to be about 130 months, so about 11 years. The known average is approximately 132 months, confirming the period shown by the Fourier Transform.

## Part 4: Build a Square Wave from Cosine Functions
In part 4 we created a square wave by summing sine waves of various frequencies and amplitudes. This was difficult because it required the frequencies and amplitudes of subsequent waves to decrease in a specific pattern.
``` python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
sumwave = a0*np.sin(w0*T)
# let the frequency increase each time, and
frequency = np.arange(1,100,2) * w0
# let the amplitude decrease as the frequency increases
amp = 1/np.arange(1,100,2)

for i in range(len(frequency)):
  # compute a new sine function
  newsine = amp[i]*np.sin(frequency[i]*t)

  # plot the sine versus time
  plt.plot(t, newsine)

  # add the new function to the sum
  sumwave += newsine

# plot the sumwave vs time
plt.plot(t, sumwave, color='k', lw=3)
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.title('Square Wave')
plt.show()
```
![image](https://github.com/user-attachments/assets/57f31515-76e5-46c9-82a9-0960aa7f1be8)

## Part 5: Analyzing Sound of Musical Instruments






