# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION
### Date: 4-12-26


### AIM:
To perform time series analysis and seasonal decomposition on the New Car Sales by Make dataset to identify the trend, seasonal variations, and residual components of monthly car sales.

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

data = pd.read_csv('/content/New Car Sales by Make.csv')

data['Date'] = pd.to_datetime(
    data[['Year', 'Month']].assign(Day=1)
)

monthly_sales = data.groupby('Date')['Quantity'].sum()

monthly_sales = monthly_sales.sort_index()

monthly_sales = monthly_sales.asfreq('MS')

monthly_sales = monthly_sales.interpolate()

decomposition = seasonal_decompose(
    monthly_sales,
    model='additive',
    period=12
)

plt.figure(figsize=(12, 12))

plt.subplot(411)
plt.plot(monthly_sales, label='Car Sales', color='blue')
plt.title('Original New Car Sales Data')
plt.legend(loc='upper left')

plt.subplot(412)
plt.plot(decomposition.trend, label='Trend', color='orange')
plt.title('Trend Plot')
plt.legend(loc='upper left')

plt.subplot(413)
plt.plot(decomposition.seasonal, label='Seasonality', color='green')
plt.title('Seasonality Plot')
plt.legend(loc='upper left')

plt.subplot(414)
plt.plot(decomposition.resid, label='Residual', color='red')
plt.title('Residual Plot')
plt.legend(loc='upper left')

plt.tight_layout()
plt.show()

```
e
### OUTPUT:

PLOTTING THE DATA:
<img width="1166" height="286" alt="Screenshot 2026-12-04 214526" src="https://github.com/user-attachments/assets/feffa344-0a49-44b2-b5bf-7160dcb696f6" />


TREND PLOT REPRESENTATION :
<img width="1171" height="284" alt="Screenshot 2026-12-04 214536" src="https://github.com/user-attachments/assets/b24f94e8-c87b-476f-9bd5-6de5682813cd" />


SEASONAL PLOT REPRESENTATION :
<img width="1170" height="292" alt="Screenshot 2026-12-04 214548" src="https://github.com/user-attachments/assets/7b3917c4-100a-4747-b758-ff73f2c117b8" />


OVERAL REPRESENTATION:
<img width="1176" height="285" alt="Screenshot 2026-12-04 214603" src="https://github.com/user-attachments/assets/864a26f9-d6dd-4a8c-92ba-1f7c349698b2" />




### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
