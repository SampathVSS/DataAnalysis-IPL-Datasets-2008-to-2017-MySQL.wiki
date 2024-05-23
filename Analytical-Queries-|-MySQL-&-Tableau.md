# Tournament Wise Analysis

## 1. Listing out the number of matches conducted in each year and the time period of each tournament

***
![image](https://github.com/SampathVSS/Data-Analysis-MySQL/assets/170193799/95db3757-df5e-41b5-92da-1a4195745680)

* On average in each tournament 63 matches were played
* 2011 - 2013 is the most lengthy tournament period compared to the average.




![image](https://github.com/SampathVSS/Data-Analysis-MySQL/assets/170193799/95162631-9184-4e20-9cff-1fcbe73e200b)


**Query :**

_Matches table will be considered to list out the matches conducted in each tournament._
_The output will be arrived by using the Grouping and count function_
  
> SELECT  
> Season_Year,  
> count(*) as total_matches,  
> min(match_date) as start_date,  
> max(match_date) as end_date,  
> DATEDIFF(max(match_date),min(match_date)) as period_of_tournament  
> FROM matches  
> GROUP BY season_year  


## 2. Listing out the team names and number of matches played in each tournament and marking their first and last match in the  tournament along with the period of the tournament









