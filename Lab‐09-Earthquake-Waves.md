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

