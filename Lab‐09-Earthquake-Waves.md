# Goals 
The goal of this lab was to analyze the seismic data from the 1985 earthquake in Mexico City. We did this by computing a Fourier Transform to find the dominant frequencies that were present during the earthquake. Then, we compared these frequencies to the natural frequency of buildings. This allowed us to gain an understanding of why buildings between six and fifteen stories were often badly damaged. Finally, we made suggestions for changes to the building code could improve the safety of future structures.

# Overview
## Part 0: Review of Discrete Fourier Transforms
First, we reviewed Discrete Fourier Transforms. This was done by reviewing time-domain data, the Nyquist frequency, and how to generate a Fourier Transform using numpys fft package.

## Part 1: Earthquakes from 1984-1986
We then pulled data from earthquakes that occurred between 1984 and 1986:
``` python
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
```
Next, we read in the file:
``` python
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
```
Then we began visualizing the data by making a scatter plot of the latitude vs longitude of the earthquakes:
``` python
plt.scatter(equakes['longitude'], equakes['latitude'], s=equakes['mag']*10)
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title('Earthquakes from 1984-1986')
```
![image](https://github.com/user-attachments/assets/26d7a387-6c31-4938-9f9c-8d3af2fb0d39)

From this plot we can see that earthquakes most commonly occur on the coasts of each continent. This is because that is where tectonic plates collide.

Next, we produced a histogram to show the distribution of the magnitude of the earthquakes:
``` python
total_eq = len(equakes)
mag8_eq = np.sum(equakes['mag'] == 8)

answer = mag8_eq / total_eq
print(answer)

mybins=np.arange(2,9,0.5)

plt.hist(equakes['mag'], bins= mybins)
plt.xlabel('magnitude')
plt.ylabel('number of earthquakes')
plt.title('Earthquakes from 1984-1986')
plt.yscale('log')
```
![image](https://github.com/user-attachments/assets/af0e3c8f-cc09-4cdb-a84b-c74c47fc93a4)

This plot shows that earthquakes with a magnitude of 8, like the one that occurred in Mexico City in 1985, are very rare. The likelihood of a magnitude 8 earthquake is 0.0001%.

## Part 2: Analyze the Seismic Waves
We read in another data set for Part 2 which contained the seismic data of the earthquake that occurred in Mexico City in 1985:
``` python
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

from astropy.table import Table
waveform = Table.read('mex1985_waveform.csv')
print(waveform)
```
We then plotted the amplitude of acceleration, velocity, and displacement versus time. We also made a second version of the plot which focused on the dominant frequencies:
``` python
plt.figure(figsize=(10,10))
plt.subplot(3,1,1)
plt.plot(waveform['time'], waveform['accel'])
plt.xlabel('time (s)')
plt.ylabel('acceleration (cm/s^2)')
plt.title('Waveform Plot')

plt.subplot(3,1,2)
plt.plot(waveform['time'], waveform['vel'])
plt.xlabel('time (s)')
plt.ylabel('velocity (cm/s)')

plt.subplot(3,1,3)
plt.plot(waveform['time'], waveform['displ'])
plt.xlabel('time (s)')
plt.ylabel('displacement (cm)')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/c5d90283-8c40-4a05-a3ec-3c299da2242d)

The figure displays oscillations with a period of approximately three seconds.

Next, we plotted the Fourier spectrum of the acceleration, velocity, and displacement data:
``` python
N = len(waveform)
dt = waveform['time'][1] - waveform['time'][0]
frequencies = np.fft.rfftfreq(N, d=dt)

Y_accel = np.fft.rfft(waveform['accel'])
Y_vel = np.fft.rfft(waveform['vel'])
Y_displ = np.fft.rfft(waveform['displ'])

plt.figure(figsize=(10,10))

plt.subplot(3,1,1)
plt.plot(frequencies, np.abs(Y_accel))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Acceleration Spectrum')

plt.subplot(3,1,2)
plt.plot(frequencies, np.abs(Y_vel))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Velocity Spectrum')

plt.subplot(3,1,3)
plt.plot(frequencies, np.abs(Y_displ))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Displacement Spectrum')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/edd3fa72-96b1-4e3f-90bc-b0f09762096c)
``` python
plt.figure(figsize=(10, 10))

plt.subplot(3, 1, 1)
plt.plot(frequencies, np.abs(Y_accel))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Acceleration')
plt.xlim(0, 0.75)

plt.subplot(3, 1, 2)
plt.plot(frequencies, np.abs(Y_vel))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Velocity')
plt.xlim(0, 0.75)

plt.subplot(3, 1, 3)
plt.plot(frequencies, np.abs(Y_displ))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Displacement')
plt.xlim(0, 0.75)

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/035be7a6-7865-4e04-a805-a987a0d877d0)

From these figures we see that the maximum amplitude is around 0.5 Hz, and the peak is the same for acceleration, velocity, and displacement. The Fourier spectrum typically shows large amplitudes between 0.1 and 0.6 Hz. The period range is approximately two to five seconds.

## Part 3: Recommending Changes in Construction Practices
In Part 3 we used the scaling relation between resonant frequency/period to determine which structures are at risk:

$f_0 = \frac{10}{N_{stories}}$ or $T_0 = 0.1 N_{stories}$

``` python
Tmin = 2
Tmax = 5

Nstories_min = Tmin / 0.1
Nstories_max = Tmax / 0.1

print(f"Buildings from {Nstories_min} to {Nstories_max} stories are at risk.")
``` 
We found that if another similar earthquake struck Mexico City, buildings between fifteen and fifty stories would resonate. To prevent this, I would recommend buildings of this size to be build with damping systems. These could shift the resonant frequency of the buildings away from the frequency of earthquakes.





