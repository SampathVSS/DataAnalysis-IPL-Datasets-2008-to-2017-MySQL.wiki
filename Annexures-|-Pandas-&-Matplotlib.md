This section will provide all the MySQL queries used to achieve the desired results

# 1. Quick Insights

## 1.1 Number of Matches conducted in each year and the period of the tournament



**Code:**

import pandas as pd  
import matplotlib.pyplot as plt  
from sqlalchemy import create_engine  

-- Database Credentials  
host = '127.0.0.1'  
database = 'ipl'  
user = 'root'  
password = 'sampu'  
-- Connecting to the database  
connection_string = f"mysql+pymysql://{user}:{password}@{host}/{database}"  
-- With syntax is used to automatically close the connection  
with create_engine(connection_string).connect() as connection:  
    query = '''  [Enter the Query](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/wiki/Annexures-%7C-MySQL#1-quick-insights) '''  
    df = pd.read_sql(query, connection)  

-- Create a single figure and axis  
fig, ax = plt.subplots(figsize=(10, 6))  
-- Define the width of each bar group  
bar_width = 0.35  
  
-- Plotting the bar graph for total matches  
bars1 = ax.bar(df["Season_Year"] - bar_width/2, df["total_matches"], color="teal", width=bar_width, label="Total Matches")  

-- Adding labels for total matches  
for bar in bars1:  
    bar_height = bar.get_height()  
    ax.text(bar.get_x() + bar.get_width() / 2, bar_height, round(bar_height, 2), ha="center", va="bottom", fontweight="bold")  

-- Plotting the bar graph for tournament period  
bars2 = ax.bar(df["Season_Year"] + bar_width/2, df["period_of_tournament"], color="blue", width=bar_width, alpha=0.5, label="Tournament Period")  
-- Adding labels for tournament period  
for bar in bars2:  
    bar_height = bar.get_height()  
-- Setting labels and title  
ax.set_xlabel("Season Year")  
ax.set_ylabel("Count")  
ax.set_title("Total Matches and Tournament Period Over Seasons")  
ax.legend()  

-- Manually set the x-axis ticks and labels  
plt.xticks(df["Season_Year"])  
  
-- Show the combined graph  
plt.tight_layout()  
plt.show()  


## 1.2 Number of matches conducted in each year and in each stadium

**Code :**

import pandas as pd  
import matplotlib.pyplot as plt  
from sqlalchemy import create_engine  

-- Database Credentials   
host = '127.0.0.1'  
database = 'ipl'  
user = 'root'  
password = 'sampu'  

-- Connecting to database  
connection_string = f"mysql+pymysql://{user}:{password}@{host}/{database}"  

with create_engine(connection_string).connect() as connection:  
    query = ''' [Enter the Query](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/wiki/Annexures-%7C-MySQL#12--number-of-matches-conducted-in-each-year-and-in-each-stadium) '''
    df = pd.read_sql(query, connection)


-- Sort the DataFrame by total_matches in descending order  
df_sorted = df.sort_values(by='total_matches', ascending=True)  

-- Creating Horizontal Bar Graph  
plt.figure(figsize=(10,6))  
bars = plt.barh(df_sorted["venue_name"], df_sorted["total_matches"], color="teal")  
plt.xlabel("Total Matches")   
plt.ylabel("Venue Name")  
plt.title("Number of Matches conducted in each venue")  

-- Adding data labels to the bars  
for bar in bars:  
    bar_width = bar.get_width()  
    plt.text(bar_width, bar.get_y() + bar.get_height()/2, round(bar_width), ha="left", va="center", fontweight="bold")  

plt.tight_layout()  
plt.show()  


## 1.4 Demographics of the Players

**Code :**

`import pandas as pd  
import matplotlib.pyplot as plt  
from sqlalchemy import create_engine  
 

-- Database Credentials  
host = '127.0.0.1'  
database = 'ipl'  
user = 'root'  
password = 'sampu'  

-- Connecting to database  
connection_string = f"mysql+pymysql://{user}:{password}@{host}/{database}"  
with create_engine(connection_string).connect() as connection:  
    query = ''' [Enter the Query](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/wiki/Annexures-%7C-MySQL#14-demographics-of-the-players) '''
    df = pd.read_sql(query, connection)  

print(df)  

-- Creating a pie chart  
plt.figure(figsize=(10,6))  
plt.pie(df["total_players"],autopct="%1.0f%%",startangle=140)  
plt.title("Player Demographics")  
plt.legend(df["Country_Name"])  
plt.axis("equal")  
plt.show()  

-- Creating a bar graph  
plt.figure(figsize=(12,12))  
bars=plt.bar(df["Country_Name"],df["total_players"],color="teal")  
  
for bar in bars:  
    bar_height = bar.get_height()  
    plt.text(bar.get_x()+bar.get_width()/2,bar_height,round(bar_height),fontweight="bold",ha="center",va="bottom")  

plt.xlabel("Country Name")  
plt.ylabel("Number of Players")  
plt.title("Player Demographics")  
plt.xticks(df["Country_Name"],rotation=45)  
plt.show()`  


# 2. Key Performance Metrics


## 2.1 Tournament wise Key Metrics

`import pandas as pd  
import matplotlib.pyplot as plt  
from sqlalchemy import create_engine  

# Database Credentials  
host = '127.0.0.1'  
database = 'ipl'  
user = 'root'  
password = 'sampu'  

# Connecting to the database  
connection_string = f"mysql+pymysql://{user}:{password}@{host}/{database}"  

# With syntax is used to automatically close the connection  
with create_engine(connection_string).connect() as connection:  
    query = ''' [Enter the Query](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/wiki/Annexures-%7C-MySQL#21-tournament-wise-key-metrics) '''  
    df = pd.read_sql(query, connection)  

print(df)  

# Create a single figure and axis  
fig, ax1 = plt.subplots(figsize=(10, 6))  
# Define the width of each bar group  
bar_width = 0.35  

# Plotting the bar graph for total runs  
bars1 = ax1.bar(df["Season_year"], df["total_runs"], color="teal", width=bar_width, label="Total Runs")  

# Adding labels for total runs  
for bar in bars1:  
    bar_height = bar.get_height()  
    ax1.text(bar.get_x() + bar.get_width()/2, bar_height, round(bar_height), ha="center", va="bottom", fontweight="bold")  

# Setting labels and title for primary y-axis  
ax1.set_xlabel("Season Year")  
ax1.set_ylabel("Total Runs")  
ax1.set_title("Total Runs and Average Strike Rate per Season")  

# Creating a secondary y-axis  
ax2 = ax1.twinx()  

# Plotting the line graph for average strike rate on the secondary y-axis  
line2, = ax2.plot(df["Season_year"], df["avg_strike_rate"], color="orange", marker='o', label="Average Strike Rate")  

# Adding labels for average strike rate points  
for i, txt in enumerate(df["avg_strike_rate"]):  
    ax2.annotate(txt, (df["Season_year"][i], df["avg_strike_rate"][i]), textcoords="offset points", xytext=(0,10), ha='center', fontweight="bold")  

# Setting labels for secondary y-axis  
ax2.set_ylabel("Average Strike Rate")  

# Combining the legends of both axes  
bars = [bars1, line2]  
labels = [bar.get_label() for bar in bars]  
ax1.legend(bars, labels)  

# Manually set the x-axis ticks and labels  
plt.xticks(df["Season_year"])  

# Show the combined graph  
plt.tight_layout()  
plt.show()`  









