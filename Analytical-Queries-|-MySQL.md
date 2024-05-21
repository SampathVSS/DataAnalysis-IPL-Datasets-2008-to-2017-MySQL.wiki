**## Tournament Wise Analysis**

### _1. Listing out the number of matches conducted in each year and the time period of each tournament_

***

**Query :**

_Matches table will be considered to list out the matches conducted in each tournament._
_The output will be arrived by using the Grouping and count function_
  
`SELECT
Season_Year,
count(*) as total_matches,  
min(match_date) as start_date,  
max(match_date) as end_date,  
ROUND(DATEDIFF(max(match_date),min(match_date))/30,2) as period_of_tournament  
FROM matches
GROUP BY season_year`

**Output: **


![image](https://github.com/SampathVSS/Data-Analysis-MySQL/assets/170193799/8c5ec144-efde-4ce6-a3c0-823de4854bbd)




