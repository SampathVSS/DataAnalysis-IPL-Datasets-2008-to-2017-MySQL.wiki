This section will provide all the MySQL queries used to achieve the desired results

# Tournament Wise Analysis

## 1. Listing out the number of matches conducted in each year

![image](https://github.com/SampathVSS/Data-Analysis-MySQL/assets/170193799/95db3757-df5e-41b5-92da-1a4195745680)

* On average in each tournament 63 matches were played
* 2011 - 2013 is the most lengthy tournament period compared to the average.


**Query :**


![image](https://github.com/SampathVSS/Data-Analysis-MySQL/assets/170193799/95162631-9184-4e20-9cff-1fcbe73e200b)

_Matches table will be considered to list out the matches conducted in each tournament.The output will be arrived by using the Grouping and count function_
  
> SELECT  
> Season_Year,  
> count(*) as total_matches,  
> min(match_date) as start_date,  
> max(match_date) as end_date,  
> DATEDIFF(max(match_date),min(match_date)) as period_of_tournament  
> FROM matches  
> GROUP BY season_year  


## 2. Listing out the stadium names and number of matches conducted each year

![image](https://github.com/SampathVSS/Data-Analysis-MySQL/assets/170193799/a270dece-5d41-4da2-8f91-a816cf17c7e3)

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/5310791f-41c0-4b9a-9015-34b649332691)


* Chinaswamy from Bangalore, Eden from Kolkata, Feroz Shah from Delhi, Wankhede from Mumbai, Chepauk from Chennai contributes to the majority by taking the top 5 places


**Query :**

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/cb44729f-9749-44e7-91b7-b5bb31c17bf1)

_Matches table will be considered to list out the stadium names where the tournament is conducted. CTE table is created to convert a PIVOT table between season year and stadium name column._
  
> WITH cte AS  
> (SELECT  
> venue_name,  
> SUM(CASE WHEN season_year = 2008 THEN 1 ELSE 0 END) AS `2008`,  
> SUM(CASE WHEN season_year = 2009 THEN 1 ELSE 0 END) AS `2009`,  
> SUM(CASE WHEN season_year = 2010 THEN 1 ELSE 0 END) AS `2010`,  
> SUM(CASE WHEN season_year = 2011 THEN 1 ELSE 0 END) AS `2011`,  
> SUM(CASE WHEN season_year = 2012 THEN 1 ELSE 0 END) AS `2012`,  
> SUM(CASE WHEN season_year = 2013 THEN 1 ELSE 0 END) AS `2013`,  
> SUM(CASE WHEN season_year = 2014 THEN 1 ELSE 0 END) AS `2014`,  
> SUM(CASE WHEN season_year = 2015 THEN 1 ELSE 0 END) AS `2015`,  
> SUM(CASE WHEN season_year = 2016 THEN 1 ELSE 0 END) AS `2016`,  
> SUM(CASE WHEN season_year = 2017 THEN 1 ELSE 0 END) AS `2017`,  
> count(*) as total_matches  
> FROM ipl.matches  
> GROUP BY season_year,venue_name  
> ORDER BY total_matches DESC)  
 
_With referring to the above CTE table another grouping will be done to summarize the table between stadium name and season years_
  

> SELECT  
> venue_name,  
> SUM(`2008`) as `2008`,  
> SUM(`2009`) as `2009`,  
> SUM(`2010`) as `2010`,  
> SUM(`2011`) as `2011`,  
> SUM(`2012`) as `2012`,  
> SUM(`2013`) as `2013`,  
> SUM(`2014`) as `2014`,  
> SUM(`2015`) as `2015`,  
> SUM(`2016`) as `2016`,  
> SUM(`2017`) as `2017`,  
> SUM(total_matches) as total_matches  
> FROM cte  
> GROUP BY venue_name  
> ORDER BY total_matches DESC  




## 3. Listing out the team names and number of matches played in each tournament

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/75a561e8-e3f7-4439-8b65-bf72e38745d7)

* The increase in total matches played by each team has increased in the period 2011 - 2013 which resulted in making those period as the longest tournament in the given period

**Query :**

_Match table will be considered for creating CTE tables for both team 1 and team 2_

> WITH team_1 AS (  
> SELECT  
> Team1 as team_name,  
> SUM(CASE WHEN Season_year = 2008 THEN 1 ELSE 0 END) as `2008`,  
> SUM(CASE WHEN Season_year = 2009 THEN 1 ELSE 0 END) as `2009`,  
> SUM(CASE WHEN Season_year = 2010 THEN 1 ELSE 0 END) as `2010`,  
> SUM(CASE WHEN Season_year = 2011 THEN 1 ELSE 0 END) as `2011`,  
> SUM(CASE WHEN Season_year = 2012 THEN 1 ELSE 0 END) as `2012`,  
> SUM(CASE WHEN Season_year = 2013 THEN 1 ELSE 0 END) as `2013`,  
> SUM(CASE WHEN Season_year = 2014 THEN 1 ELSE 0 END) as `2014`,  
> SUM(CASE WHEN Season_year = 2015 THEN 1 ELSE 0 END) as `2015`,  
> SUM(CASE WHEN Season_year = 2016 THEN 1 ELSE 0 END) as `2016`,  
> SUM(CASE WHEN Season_year = 2017 THEN 1 ELSE 0 END) as `2017`,  
> count(match_id) as number_of_matches  
> FROM matches  
> GROUP BY team_name),  
> team_2 AS (  
> SELECT  
> Team2 as team_name,  
> SUM(CASE WHEN Season_year = 2008 THEN 1 ELSE 0 END) as `2008`,  
> SUM(CASE WHEN Season_year = 2009 THEN 1 ELSE 0 END) as `2009`,  
> SUM(CASE WHEN Season_year = 2010 THEN 1 ELSE 0 END) as `2010`,  
> SUM(CASE WHEN Season_year = 2011 THEN 1 ELSE 0 END) as `2011`,  
> SUM(CASE WHEN Season_year = 2012 THEN 1 ELSE 0 END) as `2012`,  
> SUM(CASE WHEN Season_year = 2013 THEN 1 ELSE 0 END) as `2013`,  
> SUM(CASE WHEN Season_year = 2014 THEN 1 ELSE 0 END) as `2014`,  
> SUM(CASE WHEN Season_year = 2015 THEN 1 ELSE 0 END) as `2015`,  
> SUM(CASE WHEN Season_year = 2016 THEN 1 ELSE 0 END) as `2016`,  
> SUM(CASE WHEN Season_year = 2017 THEN 1 ELSE 0 END) as `2017`,  
> count(match_id) as number_of_matches  
> FROM matches  
> GROUP BY team_name,Season_Year),  

_both cte tables will be combined to group the results. UNION ALL used intentionally to keep the duplicates_

> combined_team AS (  
> SELECT * FROM team_1  
> UNION ALL  
> SELECT * FROM team_2)  

_from the combined_table year wise columns will be created to make the summary team wise and year wise*/_

> SELECT  
> team_name,  
> SUM(`2008`) as `2008`,  
> SUM(`2009`) as `2009`,  
> SUM(`2010`) as `2010`,  
> SUM(`2011`) as `2011`,  
> SUM(`2012`) as `2012`,  
> SUM(`2013`) as `2013`,  
> SUM(`2014`) as `2014`,  
> SUM(`2015`) as `2015`,  
> SUM(`2016`) as `2016`,  
> SUM(`2017`) as `2017`,  
> sum(number_of_matches) as total_matches  
> FROM combined_team  
> GROUP By team_name  
> ORDER BY total_matches DESC  


## 4. Tournament wise Key Metrics

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/705f704f-632f-41e8-88a2-1fce1bf1eede)

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/9a6158f4-bc86-47b5-a4a4-99aca6a64ad0)

* Metrics such as total runs, total balls faced, avg strike rate in the season, sixers, fours, 50's and 100's were considered.
* 2011 - 2013 is the most explosive season with more boundaries. But the overall strike rate increase after 2014
* 2016 season witnessed most sixes, Centuries and Half Centuries. 

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/fc86408d-73d5-42b2-a9f8-35140870dcb2)

* During the period 2011 to 2013, the total dot balls bowled were highest amongst all the other seasons, and also this is the same period with highest sixes
* 2013 is the season with most wickets taken by bowled

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/7da32555-f706-4795-9e67-4ab6594372cc)

* Chinnaswamy Stadium from Bangalore, Feroz Shah stadium from Delhi, Eden from Kolkata, Wankhede from Mumbai, Chepauk from Chennai holds the maximum boundaries in the seasons conducted between the data period.


**Query :**

![image](https://github.com/SampathVSS/DataAnalysis-IPL-Datasets-2008-to-2017/assets/170193799/9a6158f4-bc86-47b5-a4a4-99aca6a64ad0)

> with match_details AS(  
> SELECT  
> match_id,  
> Striker,  
> SUM(Runs_Scored) AS total_runs,  
> (CASE WHEN (SUM(Runs_Scored)/50 > 1 AND SUM(Runs_Scored)/50 < 2) THEN 1 ELSE 0 END) AS half_century,  
> (CASE WHEN (SUM(Runs_Scored)/100 >= 1 AND SUM(Runs_Scored)/100 <= 2) THEN 1 ELSE 0 END) AS century,  
> (CASE WHEN (SUM(Runs_Scored)/200 >= 2 AND SUM(Runs_Scored)/200 <= 3) THEN 1 ELSE 0 END) AS double_century,  
> (CASE WHEN Runs_Scored = 6 THEN 1 ELSE 0 END) as sixes,  
> (CASE WHEN Runs_Scored = 4 THEN 1 ELSE 0 END) as fours,  
> (CASE WHEN Runs_Scored = 0 THEN 1 ELSE 0 END) as dot_balls,  
> count(Runs_Scored) as balls_faced,  
> (SUM(Runs_Scored)/count(Runs_Scored))*100 as strike_rate,  
> sum(Extra_runs) as extra_runs,  
> SUM(Caught) as catches,  
> (SUM(Bowled)+sum(Bowler_Wicket)) as bowled,  
> SUM(Run_out) as run_out  
> FROM  
> ipl.ball_by_ball  
> GROUP BY  
> match_id,  
> Striker  
> ORDER BY  
> total_runs DESC)  
    
> SELECT  
> m.Season_year,   
> sum(md.total_runs) as total_runs,  
> sum(md.balls_faced) as total_balls_faced,  
> ROUND((sum(md.total_runs)/sum(md.balls_faced))*100,2) as avg_strike_rate,  
> sum(md.half_century) as total_half_centuries,  
> sum(md.century) as total_centuries,  
> SUM(md.sixes) as total_sixes,  
> SUM(md.fours) as total_fours,  
> SUM(md.dot_balls) as total_dot_balls,  
> sum(md.extra_runs) as total_extra_runs,  
> sum(md.catches) as total_catches,  
> sum(md.bowled) as total_bowled,  
> sum(md.run_out) as total_run_out  
> FROM match_details md  
> JOIN matches m  
> ON md.match_id = m.match_id  
> GROUP BY m.Season_year
