# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION
### Date: 04:12:2026


### AIM:
To Illustrates how to perform time series analysis and decomposition on the monthly average temperature of a city/country and for airline passengers.

### ALGORITHM:
1. Import the required packages like pandas and numpy
2. Read the data using the pandas
3. Perform the decomposition process for the required data.
4. Plot the data according to need, either seasonal_decomposition or trend plot.
5. Display the overall results.

### PROGRAM:

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import seasonal_decompose

# Read the dataset
df = pd.read_csv('temperature.csv')

# Remove empty rows
df = df.dropna(how='all')

# Display first five rows
print("FIRST FIVE ROWS:")
print(df.head())

# Select annual temperature
data = pd.to_numeric(df['ANNUAL'], errors='coerce').dropna()

# Set year as index
year = df.loc[data.index, 'YEAR'].astype(int)
data.index = pd.to_datetime(year, format='%Y')

# Plot the data
plt.figure(figsize=(10, 5))
plt.plot(data)
plt.title('Annual Temperature Data')
plt.xlabel('Year')
plt.ylabel('Temperature')
plt.grid()
plt.show()

# Perform decomposition
result = seasonal_decompose(data, model='additive', period=10)

# Seasonal plot
plt.figure(figsize=(10, 5))
plt.plot(result.seasonal)
plt.title('Seasonal Plot Representation')
plt.xlabel('Year')
plt.ylabel('Seasonal')
plt.grid()
plt.show()

# Trend plot
plt.figure(figsize=(10, 5))
plt.plot(result.trend)
plt.title('Trend Plot Representation')
plt.xlabel('Year')
plt.ylabel('Trend')
plt.grid()
plt.show()

# Overall representation
result.plot()
plt.show()

# Display decomposition results
print("TREND:")
print(result.trend.head())

print("\nSEASONAL:")
print(result.seasonal.head())

print("\nRESIDUAL:")
print(result.resid.head())
```


### OUTPUT:
FIRST FIVE ROWS:

<img width="581" height="167" alt="image" src="https://github.com/user-attachments/assets/80267a3b-b1ac-4448-a0e9-155ec033bc34" />

PLOTTING THE DATA:

<img width="991" height="542" alt="image" src="https://github.com/user-attachments/assets/e33ab59d-0a95-4408-9d0b-8905cad4ba34" />

SEASONAL PLOT REPRESENTATION :

<img width="982" height="525" alt="image" src="https://github.com/user-attachments/assets/24d074aa-3a54-4287-9a81-97c1e7e5d3e1" />

TREND PLOT REPRESENTATION :

<img width="980" height="543" alt="image" src="https://github.com/user-attachments/assets/3cbf9ab8-8982-4212-93ae-ab4dc5ff4fe2" />

OVERAL REPRESENTATION:

<img width="790" height="602" alt="image" src="https://github.com/user-attachments/assets/e4da0fac-934e-42b1-b2a9-545b63b87c4b" />





### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
