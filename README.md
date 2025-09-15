# IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION

### Developed By : MOENISH BAALAN G
### Reg. NO . 212223220057

### AIM:
To Illustrates how to perform time series analysis and decomposition on the India's GDP and Change in Annual Percentage Change.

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
import warnings
warnings.filterwarnings("ignore")

data = pd.read_csv("results.csv")
data['date'] = pd.to_datetime(data['date'])

yearly_scores = data.groupby(data['date'].dt.year)['home_score'].mean().reset_index()
yearly_scores.rename(columns={'date': 'year', 'home_score': 'avg_home_score'}, inplace=True)

yearly_scores['year'] = pd.to_datetime(yearly_scores['year'], format='%Y')
yearly_scores.set_index('year', inplace=True)

decomposition = seasonal_decompose(yearly_scores['avg_home_score'], model='additive', period=1)

plt.figure(figsize=(10, 12))

plt.subplot(411)
plt.plot(yearly_scores['avg_home_score'], label='Yearly Avg Home Score')
plt.legend(loc='upper left')
plt.title('Original Data')

plt.subplot(412)
plt.plot(decomposition.trend, label='Trend', color='orange')
plt.legend(loc='upper left')
plt.title('Trend')

plt.subplot(413)
plt.plot(decomposition.seasonal, label='Seasonality', color='green')
plt.legend(loc='upper left')
plt.title('Seasonality')

plt.subplot(414)
plt.plot(decomposition.resid, label='Residuals', color='red')
plt.legend(loc='upper left')
plt.title('Residuals')

plt.tight_layout()
plt.show()

```

### OUTPUT:

## Orginial data:

<img width="1206" height="372" alt="image" src="https://github.com/user-attachments/assets/ffa8cfa1-4123-45b1-8442-c373ebc250b8" />

## Trend plot:

<img width="1204" height="379" alt="image" src="https://github.com/user-attachments/assets/a1a3f446-184a-41a7-b97b-3abd873dade8" />

##  Seasonality plot:

<img width="1258" height="365" alt="image" src="https://github.com/user-attachments/assets/54e50d54-62ad-4f7f-950f-813ce4480a03" />

##  Residual plot:

<img width="1253" height="378" alt="image" src="https://github.com/user-attachments/assets/4dee3e31-54e8-45a5-8340-27c8a346ab3e" />


### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
