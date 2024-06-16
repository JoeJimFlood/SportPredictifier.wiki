On February 11, 2024, the Kansas City Chiefs and San Francisco 49ers battled in Super Bowl LVIII. Here is how SportPredictifier generated the forecasts to estimate the chances of each team winning the big game.

# Spatial Weights
First, the spatial weights for each of the past games for the Chiefs and the 49ers need to be calculated. Because the Super Bowl was played in Las Vegas, each weight will be based on how similar the distance traveled to the venue is to how far the team needs to travel to Las Vegas. The difference between the distance traveled will be taken, divided by half the earth's circumference (20,037 km/12,450 mi), which will then be subtracted by 1.

## Kansas City Chiefs
The Chiefs' home stadium of Arrowhead Stadium is 1852 km from Allegiant Stadium in Las Vegas. That will be used as the reference distance for these calculations. Note that the weight is highest when the Chiefs traveled a similar distance to the distance to Las Vegas.

|WEEK|VENUE|Distance (km)|Reference Distance (km)|Difference (km)|Difference (Half Earths)|Weight|
|----|-----|-------------|-----------------------|---------------|------------------------|------|
|1|Kansas City|0|1852|1852|0.092|0.908|
|2|Jacksonville|1523|1852|329|0.016|0.984|
|3|Kansas City|0|1852|1852|0.092|0.908|
|4|New York|1749|1852|103|0.005|0.995|
|5|Minnesota|667|1852|1185|0.059|0.941|
|6|Kansas City|0|1852|1852|0.092|0.908|
|7|Kansas City|0|1852|1852|0.092|0.908|
|8|Denver|909|1852|943|0.047|0.953|
|9|Frankfurt|7602|1852|5751|0.287|0.713|
|11|Kansas City|0|1852|1852|0.092|0.908|
|12|Las Vegas|1852|1852|0|0.000|1.000|
|13|Green Bay|807|1852|1044|0.052|0.948|
|14|Kansas City|0|1852|1852|0.092|0.908|
|15|New England|2079|1852|227|0.011|0.989|
|16|Kansas City|0|1852|1852|0.092|0.908|
|17|Kansas City|0|1852|1852|0.092|0.908|
|18|Los Angeles|2202|1852|350|0.017|0.983|
|WC|Kansas City|0|1852|1852|0.092|0.908|
|DIV|Buffalo|1382|1852|470|0.023|0.977|
|CON|Baltimore|1539|1852|313|0.016|0.984|