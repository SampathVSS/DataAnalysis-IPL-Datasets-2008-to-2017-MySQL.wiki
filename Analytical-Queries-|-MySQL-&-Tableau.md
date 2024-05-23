# Tournament Wise Analysis

## 1. Listing out the number of matches conducted in each year and the time period of each tournament

***
![image](https://github.com/SampathVSS/Data-Analysis-MySQL/assets/170193799/a3e0bbf7-5309-4cd1-ba59-4a9d83274a77)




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








