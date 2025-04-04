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
First, we imported the sound files for a piano and trumpet playing the same note, and plotted the waveform.
``` python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt


# load files
piano = np.loadtxt('piano.txt')
trumpet = np.loadtxt('trumpet.txt')

# plot the waveforms
plt.figure()

plt.subplot(2,1,1)
plt.plot(piano)
plt.title('Piano')

plt.subplot(2,1,2)
plt.plot(trumpet)
plt.title('Trumpet')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/a27a3c16-91bb-4e2c-a993-fb8d35cf7260)

Then we fed both through the rfft function, and plotted the Fourier Transforms:
``` python
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano)

# set Ppiano to the absolute value of Ypiano
Ppiano = np.abs(Ypiano)

# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet)

# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = np.abs(Ytrumpet)

# calculate the time array
timearr = np.arange(len(piano))/44100

# calculate dt
dt = timearr[1] - timearr[0]

# calculate the frequency array
# convert the output from rfft to a frequency spectrum
freq = np.fft.rfftfreq(len(piano), d = dt)

# plot power vs frequency for piano
plt.figure(figsize=(10,5))

plt.subplot(1,2,1)
plt.plot(freq, Ppiano)
plt.title('Piano')
plt.xlabel('Frequency')
plt.ylabel('Power')

# plot power vs frequency for trumpet
plt.subplot(1,2,2)
plt.plot(freq, Ptrumpet)
plt.title('Trumpet')
plt.xlabel('Frequency')
plt.ylabel('Power')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/9fb7d2e1-876e-4863-82fd-e6748f30f431)

Based on the frequency spectra, we can deduce the instruments are playing the same note. They are likely playing middle C, which is within the audible range.

# Lab 08 Part 2: More FFTs

## Part 1: Code Your Own FFT
First we made our own version of the discrete Fourier Transform
``` python
# your function here
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  from numpy import zeros
  from cmath import exp,pi

  N = len(y)
  c = np.zeros((N//2+1),complex)

  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m]*exp(-2j*pi*m*n/N)

  return c
```
We built another sumwave and passed it through our function:
``` python
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)

plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/4765f450-b0af-45cf-8e2a-7b9b9de16eee)
``` python
# pass your y array into your dft function
Y = dft(sumwave)
# compare the output from your function with the output from np.fft.rfft
# plot the absolute value of the frequency spectrum for both
# plot your results using points

plt.figure()

plt.plot(np.abs(Y), 'co', markersize=5 )
plt.plot(np.abs(np.fft.rfft(sumwave)), 'bo', markersize=10, mfc = 'None' )
plt.xlabel('Frequency')
plt.ylabel('Amplitude')
plt.title('dft vs np.fft.rfft')

plt.show()
```
![image](https://github.com/user-attachments/assets/c139f58a-283f-42b6-a486-6ffb12f094c2)

``` python 
#time how long it takes the dft function to run
%time a = dft(sumwave)
```

CPU times: user 21.8 ms, sys: 1.03 ms, total: 22.8 ms
Wall time: 23.6 ms

``` python
# time how long it takes the fft fuction to run
%time b = np.fft.rfft(sumwave)
```

CPU times: user 116 µs, sys: 0 ns, total: 116 µs
Wall time: 122 µs

From this we see that the functions are both accurate, but the fft function is faster.

## Part 2: The Inverse Fourier Transform

``` python
Y = np.fft.rfft(sumwave)
Yinv = np.fft.irfft(Y)

# your plot here

plt.figure()

plt.plot(sumwave, label = 'Original')
plt.plot(Yinv, 'ko', label = 'Inverse')
plt.title('Original vs Inverse')
plt.xlabel('Time')
plt.ylabel('Amplitude')

plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/f66165b2-32ad-4e0f-b538-cfd7a2dd201f)

Again, this plot shows that inverse of the Fourier Transform is the same as the original wave.

## Part 4: Read in wav file and analyze it

In part 4 we explored how wave combinations can produce different timbers for different instruments.
``` python
from IPython.display import Audio,display

#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav'
url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav'

Audio(url=url)

!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav -O pianoC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav -O trumpetC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav -O violinC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav -O fluteC4.wav

from scipy.io import wavfile

samplerate, signal = wavfile.read('trumpet-C4 (2).wav')

Audio(data=signal, rate=samplerate)
```
Then we plotted the audio data:
``` python
# here is an example of how to plot the violin data
N = len(signal)
T = 1/samplerate
t = N/samplerate # length of recording
t_array = np.arange(0,t,T)
plt.plot(t_array,signal)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title("trumpet")
plt.show()
```
![image](https://github.com/user-attachments/assets/de9420de-9ef1-4e1a-adc8-6f5ac38919ec)

Then we compared and plotted a trumpet, flute, piano, and violin.
``` python
samplerate1, signal1 = wavfile.read('flute-C4 (1).wav')
samplerate2, signal2 = wavfile.read('piano-C4 (1).wav')
samplerate3, signal3 = wavfile.read('violin-C4 (1).wav')

N = len(signal1)
T = 1/samplerate1
t = N/samplerate1 # length of recording
t_array1 = np.arange(0,t,T)

N = len(signal2)
T = 1/samplerate2
t = N/samplerate2 # length of recording
t_array2 = np.arange(0,t,T)

N = len(signal3)
T = 1/samplerate3
t = N/samplerate3 # length of recording
t_array3 = np.arange(0,t,T)

# compare all 4 audio files in one figure with 4 rows and 1 column

plt.figure(figsize=(10,10))
plt.subplot(4,1,1)
plt.plot(t_array,signal)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title("trumpet")

plt.subplot(4,1,2)
plt.plot(t_array1,signal1)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title("flute")

plt.subplot(4,1,3)
plt.plot(t_array2,signal2)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title("piano")

plt.subplot(4,1,4)
plt.plot(t_array3,signal3)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title("violin")

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/bc531eaf-87c4-462e-ab3c-c0b1b8881389)

Finally we plotted the Fourier Transform for each instrument:
``` python
# plot the output from fft (plot power versus frequency) for all 4 instruments
plt.figure(figsize=(8,8))

for i in range(4):
  samplerate, signal = wavfile.read(['flute-C4 (1).wav','piano-C4 (1).wav','trumpet-C4 (2).wav','violin-C4 (1).wav'][i])

  N = len(signal)
  T = 1/samplerate
  t = N/samplerate
  t_array = np.arange(0,t,T)
  Y = np.fft.rfft(signal)
  frequency = np.fft.rfftfreq(N, d = T)

  plt.subplot(4,1,i+1)
  plt.plot(frequency[:N//2+1],np.abs(Y[:N//2+1]))
  plt.xlabel("frequency (Hz)")
  plt.ylabel("amplitude")
  plt.title(['flute','piano','trumpet','violin'][i])

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/c233ee69-97ac-4453-b6e4-da0477567abb)




