This section will provide all the MySQL queries used to achieve the desired results

# 1. Quick Insights

## 1.1 Number of Matches conducted in each year and the period of the tournament



**Code:**

import pandas as pd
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
    query = '''
    SELECT
        Season_Year,
        count(*) as total_matches,
        min(match_date) as start_date,
        max(match_date) as end_date,
        DATEDIFF(max(match_date),min(match_date)) as period_of_tournament
    FROM matches
    GROUP BY season_year    
    '''
    df = pd.read_sql(query, connection)

# Create a single figure and axis
fig, ax = plt.subplots(figsize=(10, 6))

# Define the width of each bar group
bar_width = 0.35

# Plotting the bar graph for total matches
bars1 = ax.bar(df["Season_Year"] - bar_width/2, df["total_matches"], color="teal", width=bar_width, label="Total Matches")

# Adding labels for total matches
for bar in bars1:
    bar_height = bar.get_height()
    ax.text(bar.get_x() + bar.get_width() / 2, bar_height, round(bar_height, 2), ha="center", va="bottom", fontweight="bold")

# Plotting the bar graph for tournament period
bars2 = ax.bar(df["Season_Year"] + bar_width/2, df["period_of_tournament"], color="blue", width=bar_width, alpha=0.5, label="Tournament Period")

# Adding labels for tournament period
for bar in bars2:
    bar_height = bar.get_height()
    ax.text(bar.get_x() + bar.get_width() / 2, bar_height, round(bar_height, 2), ha="center", va="bottom", fontweight="bold")

# Setting labels and title
ax.set_xlabel("Season Year")
ax.set_ylabel("Count")
ax.set_title("Total Matches and Tournament Period Over Seasons")
ax.legend()

# Manually set the x-axis ticks and labels
plt.xticks(df["Season_Year"])

# Show the combined graph
plt.tight_layout()
plt.show()