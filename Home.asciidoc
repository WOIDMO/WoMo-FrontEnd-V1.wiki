Welcome to the WoMo-FrontEnd-V1 wiki!

How excess mortality is calculated:

Data, historic and current is aggregated by week (52 weeks in a year).

From the historic data (usually 10 years and omit pandemic years), calculate for every week the mean and standard deviation.

The excess mortality for each week is Mean[week x] - Current_mortality[week x]


An example with mortality numbers:

          Week 1       W...x
2015      300
2016      150
2017      180
2018      190
2019      240
2020      230
------------------------
Mean      215
Std        48

2021      500
-----------------------
Excess from mean         :  500 -  215           = 285 (have died above the historic mean)
Excess from mean + 1 std :  500 - (215 + 48)     = 237 (have died above the historic mean + 1 std)
Excess from mean + 2 std :  500 - (215 + 48 * 2) = 189 (have died above the historic mean + 2 std)

Z score is               : (500 - 215) / 48      = 5.9 (this tells us how normal or abnormal the mortality number is)

Z-score is calculated as follows:
   z = (W1 - mean[week 1]) / std[week 1]
  
