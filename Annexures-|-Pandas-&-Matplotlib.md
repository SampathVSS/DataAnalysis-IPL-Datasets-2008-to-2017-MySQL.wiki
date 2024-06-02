This section will provide all the MySQL queries used to achieve the desired results

# 1. Quick Insights

## 1.1 Number of Matches conducted in each year and the period of the tournament



**Code:**

import pandas as pd  
from sqlalchemy import create_engine  
import matplotlib.pyplot as plt  

-- Setup the Database Parameters  
host = '127.0.0.1'  
database = 'ipl'  
user = 'root'  
password = 'sampu'  

-- Create a connection string  
connection_string = f'mysql+pymysql://{user}:{password}@{host}/{database}'  

-- Use a context manager to ensure the engine is disposed of properly  
with create_engine(connection_string).connect() as connection:  
    -- Define the Query using triple quotes for readability  
    query = '''  
    ** Enter the query here**  
    '''  

    -- Fetch the data using pandas  
    df = pd.read_sql(query, connection)  

-- Set the width for each bar  
bar_width = 0.35  

-- Create a figure and axis object  
fig, ax = plt.subplots(figsize=(10, 6))  

-- Plot bars for total matches  
bars_matches = ax.bar(df['Season_Year'], df['total_matches'], bar_width, label='Total Matches', color='blue')  

-- Plot bars for period of tournament with an offset  
bars_period = ax.bar(df['Season_Year'] + bar_width, df['period_of_tournament'], bar_width, label='Period of Tournament', color='green')  

-- Adding labels on top of the bars for total matches  
for bar in bars_matches:  
    yval = bar.get_height()  
    ax.text(bar.get_x() + bar.get_width()/2, yval, int(yval), ha='center', va='bottom')  

-- Adding labels on top of the bars for period of tournament  
for bar in bars_period:  
    yval = bar.get_height()  
    ax.text(bar.get_x() + bar.get_width()/2, yval, int(yval), ha='center', va='bottom')  

-- Set labels and title  
ax.set_xlabel('Season Year')  
ax.set_ylabel('Count')  
ax.set_title('Total Matches and Period of Tournament per Season')  

-- Set x-axis ticks  
ax.set_xticks(df['Season_Year'] + bar_width / 2)  
ax.set_xticklabels(df['Season_Year'])  

-- Rotate x-axis tick labels for better readability  
plt.xticks(rotation=45)  

-- Add legend  
ax.legend()  

-- Display the plot  
plt.grid(False)  
plt.tight_layout()  
plt.show()  
