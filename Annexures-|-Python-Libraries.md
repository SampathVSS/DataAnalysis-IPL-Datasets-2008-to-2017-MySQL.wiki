This section will provide all the MySQL queries used to achieve the desired results

# 1. Quick Insights

## 1.1 Number of Matches conducted in each year and the period of the tournament



**Code:**

-- Importing necessary libraries  
import pandas as pd  
import matplotlib.pyplot as plt  
from sqlalchemy import create_engine  

-- Database Credentials  
host = "host name"
database =  "schema name"
user =   "user"
password = "password"

-- Connecting to the database  
-- Create the connection string using the provided credentials  
connection_string = f"mysql+pymysql://{user}:{password}@{host}/{database}"  

-- Execute the query and load the data into a pandas DataFrame  
with create_engine(connection_string).connect() as connection:  
    query = '''  [Enter the Query](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/wiki/Annexures-%7C-MySQL#11-number-of-matches-conducted-in-each-year-and-the-period-of-the-tournament) '''  
    df = pd.read_sql(query, connection)  
    
-- Print the DataFrame to verify the data  
print(df)  

**Plotting in Matplotlib:  **

-- Initialize the plot  
fig, ax = plt.subplots(figsize=(10, 8))  

-- Set the width of the bars  
bar_width = 0.35  

-- Plotting the bar for total matches  
bars1 = ax.bar(df["Season_Year"] - bar_width / 2, df["total_matches"], color="teal", width=bar_width, label="Total Matches")  

-- Adding data labels to the first set of bars (total matches)  
for bar in bars1:  
    bar_height = bar.get_height()  
    ax.text(bar.get_x() + bar.get_width() / 2, bar_height, round(bar_height), fontweight="bold", ha="center", va="bottom")  

-- Plotting the bar for the period of the tournament  
bars2 = ax.bar(df["Season_Year"] + (bar_width / 2), df["period_of_tournament"], color="darkblue", width=bar_width, label="Period of the Tournament")  

-- Adding data labels to the second set of bars (period of the tournament)  
for bar in bars2:  
    bar_height = bar.get_height()  
    ax.text(bar.get_x() + bar.get_width() / 2, bar_height, round(bar_height), fontweight="bold", ha="center", va="bottom")  

-- Setting the title and labels for the axes  
plt.title("Tournament Period vs Number of Matches")  
plt.xlabel("Season Year")  
plt.ylabel("Values")  

-- Adjust the x-axis ticks to show each season year  
plt.xticks(df["Season_Year"])  

-- Ensure a tight layout for better spacing  
plt.tight_layout()  

-- Add legend to the plot  
plt.legend()  

-- Display the plot  
plt.show()  


**Plotting in Seaborn:**

-- Importing the Libraries  
import pandas as pd  
import matplotlib.pyplot as plt  
import seaborn as sns  
from sqlalchemy import create_engine  

-- Plotting with Seaborn  
fig, ax = plt.subplots(figsize=(12, 8))  

-- Set the width of the bars  
bar_width = 0.35  

-- Positions of the bars on the x-axis  
r1 = range(len(df))  
r2 = [x + bar_width for x in r1]  

-- Plot total matches  
bars1 = ax.bar(r1, df['total_matches'], color='teal',  edgecolor='teal', label='Total Number of Matches')  

-- Plot period of the tournament    
bars2 = ax.bar(r2, df['period_of_tournament'], color='darkblue',  edgecolor='darkblue', label='Period of the Tournament (days)')  

-- Adding labels to the bars for total matches    
for bar in bars1:  
    height = bar.get_height()  
    ax.text(bar.get_x() + bar.get_width() / 2, height, round(height), ha='center', va='bottom', fontweight='bold')  

-- Adding labels to the bars for period of the tournament  
for bar in bars2:  
    height = bar.get_height()  
    ax.text(bar.get_x() + bar.get_width() / 2, height, round(height), ha='center', va='bottom', fontweight='bold')  
  
-- Setting titles and labels  
ax.set_title('Number of Matches vs Period of the Tournament')  
ax.set_xlabel('Season Year')  
ax.set_ylabel('Values')  
ax.set_xticks(range(len(df)))  
ax.set_xticklabels(df['Season_Year'])  

-- Adding legend  
ax.legend()  
  
plt.tight_layout()  
plt.show()  





**Explanation:**

**Importing Libraries:** The necessary libraries for data manipulation (pandas), data visualization (matplotlib.pyplot), and database connection (sqlalchemy) are imported.  

**Database Credentials:** Variables for database connection details such as host, database, user, and password are defined.  

**Connecting to the Database:**  
* A connection string is created using the provided credentials.  
* Using a context manager (with), a connection to the database is established.  
* A SQL query is executed to fetch data, which includes the season year, total number of matches, start and end dates of the matches, and the period of the tournament (difference between end and start dates).  
* The fetched data is stored in a pandas DataFrame (df), which is then printed to verify its contents.  
  
**Creating a Multi-Stack Bar Graph:**  

* A figure and axis are created using plt.subplots.  
* The width of the bars (bar_width) is defined.  
* **Two sets of bars are plotted:**  
  The first set (bars1) represents the total number of matches per season.  
  The second set (bars2) represents the period of the tournament per season.  
* Data labels are added on top of each bar to display their respective heights.  
* Titles and labels for the x and y axes are set.  
* The x-axis ticks are set to display each season year.  
* The layout is adjusted using plt.tight_layout for better spacing.  
* A legend is added to differentiate between the two sets of bars.  
* Finally, the plot is displayed using plt.show.  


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

## 1.3 Number of matches played by each team in each year in each stadium

**Code :**

-- Importing the necessary libraries  
import pandas as pd  
import matplotlib.pyplot as plt  
from sqlalchemy import create_engine  

-- Database Credentials  
host = 'Host'  
database = 'Schema Name'  
user = 'user name'  
password = 'password'  

-- Constructing the connection string for the database  
connection_string = f"mysql+pymysql://{user}:{password}@{host}/{database}"  

-- Establishing a connection to the database  
with create_engine(connection_string).connect() as connection:  
    
   -- SQL query to fetch the number of matches played by each team per year  
    query = '''[Enter the Query](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/wiki/Annexures-%7C-MySQL#13--number-of-matches-played-by-each-team-in-each-year-in-each-stadium) '''  
    
   -- Executing the query and loading the data into a pandas DataFrame  
    df = pd.read_sql(query, connection)  

-- Printing the DataFrame to verify the data  
print(df)  

-- Creating a horizontal bar graph to visualize the number of matches played by each team  
plt.figure(figsize=(15, 12)) -- Setting the figure size  
bar_width = 0.35  # Defining the bar width  

-- Sorting the DataFrame by total matches in ascending order  
df_sorted = df.sort_values(by="total_matches", ascending=True)  

-- Creating horizontal bars  
bars = plt.barh(df_sorted["team_name"], df_sorted["total_matches"], color="teal")  

-- Adding data labels to each bar  
for bar in bars:  
    bar_width = bar.get_width()  -- Getting the width of each bar  
    plt.text(bar_width, bar.get_y() + bar.get_height() / 2, round(bar_width), fontweight="bold", ha="left", va="center")  

-- Adding labels and title to the plot  
plt.xlabel("Total Matches")  
plt.ylabel("Team Name")  
plt.title("Matches Played by Each Team")  
plt.tight_layout() -- Adjusting the layout for better fit  

-- Displaying the plot  
plt.show()  




## 1.4 Demographics of the Players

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
plt.show()  


# 2. Key Performance Metrics


## 2.1 Tournament wise Key Metrics

-- Importing the Libaries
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
    query=''' [Enter the Query](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/wiki/Annexures-%7C-MySQL#21-tournament-wise-key-metrics) '''
    df=pd.read_sql(query,connection)
print(df)

--Creating Bar Graph

fig, ax1=plt.subplots(figsize=(15,10))
bar_width = 0.35
bars=ax1.bar(df["Season_year"],df["total_runs"],color="teal",width=bar_width,label="Total Runs")

-- Creating Data Labels
for bar in bars:
    bar_height=bar.get_height()
    ax1.text(bar.get_x()+bar.get_width()/2,bar_height,round(bar_height),ha="center",va="bottom",fontweight="bold")
ax1.set_xlabel("Season Year")
ax1.set_ylabel("Total Runs")
ax1.set_title("Total Runs and Average Strike Rate per Season")

-- Creating Line Graph
ax2=ax1.twinx()
line = ax2.plot(df["Season_year"],df["avg_strike_rate"],color="darkblue",marker="o",label="Average Strike Rate")

-- Adding labels in line graph

for i, txt in enumerate(df["avg_strike_rate"]):
    ax2.annotate(txt,(df["Season_year"][i],df["avg_strike_rate"][i]),textcoords="offset points",ha="center",xytext=(0,10),fontweight="bold")

ax2.set_ylabel("Avearage Strike Rate")

--Combining the legends of both graphs
bars=[bars,line]
legend1 = ax1.legend(loc="upper left", bbox_to_anchor=(0.05, 0.95))
legend2 = ax2.legend(loc="upper left", bbox_to_anchor=(0.05, 0.90))
plt.xticks(df["Season_year"])
plt.tight_layout()
plt.show()



*****

-- Importing the Libraries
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
    query = ''' 
    WITH match_details AS (
        SELECT
            match_id,
            Striker,
            SUM(Runs_Scored) AS total_runs,
            (CASE WHEN (SUM(Runs_Scored) / 50 > 1 AND SUM(Runs_Scored) / 50 < 2) THEN 1 ELSE 0 END) AS half_century,
            (CASE WHEN (SUM(Runs_Scored) / 100 >= 1 AND SUM(Runs_Scored) / 100 <= 2) THEN 1 ELSE 0 END) AS century,
            (CASE WHEN (SUM(Runs_Scored) / 200 >= 2 AND SUM(Runs_Scored) / 200 <= 3) THEN 1 ELSE 0 END) AS double_century,
            (CASE WHEN Runs_Scored = 6 THEN 1 ELSE 0 END) as sixes,
            (CASE WHEN Runs_Scored = 4 THEN 1 ELSE 0 END) as fours,
            (CASE WHEN Runs_Scored = 0 THEN 1 ELSE 0 END) as dot_balls,
            count(Runs_Scored) as balls_faced,
            (SUM(Runs_Scored) / count(Runs_Scored)) * 100 as strike_rate,
            sum(Extra_runs) as extra_runs,
            SUM(Caught) as catches,
            (SUM(Bowled) + sum(Bowler_Wicket)) as bowled,
            SUM(Run_out) as run_out
        FROM
            ipl.ball_by_ball
        GROUP BY
            match_id,
            Striker
        ORDER BY
            total_runs DESC
    )

    SELECT
        m.Season_year,
        sum(md.total_runs) as total_runs,
        sum(md.balls_faced) as total_balls_faced,
        ROUND((sum(md.total_runs) / sum(md.balls_faced)) * 100, 2) as avg_strike_rate,
        sum(md.half_century) as total_half_centuries,
        sum(md.century) as total_centuries,
        SUM(md.sixes) as total_sixes,
        SUM(md.fours) as total_fours,
        SUM(md.dot_balls) as total_dot_balls,
        sum(md.extra_runs) as total_extra_runs,
        sum(md.catches) as total_catches,
        sum(md.bowled) as total_bowled,
        sum(md.run_out) as total_run_out
    FROM
        match_details md
    JOIN
        matches m
    ON
        md.match_id = m.match_id
    GROUP BY
        m.Season_year   
    '''

    df = pd.read_sql(query, connection)

-- Creating Scatter Plot with Color Differentiation for Season_year
plt.figure(figsize=(10, 6))
-- Unique season years
season_years = df["Season_year"].unique()
  
-- Iterating over each season year to plot points with different colors
for year in season_years:
    data = df[df["Season_year"] == year]
    plt.scatter(data["total_runs"], data["avg_strike_rate"], label=str(year))

plt.title("Total Runs vs. Average Strike Rate")
plt.xlabel("Total Runs")
plt.ylabel("Average Strike Rate")
plt.grid(True)

-- Adding Legend
plt.legend(title="Season Year")
plt.tight_layout()
plt.show()









