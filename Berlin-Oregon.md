# Berlin vs Oregon

[Home](README.md)

I wanted to compare the winning times from Berlin in 1936 and Oregon in 2022. Rather than just subtracting the times, I decided to calculate the percentage difference. A second in the 100m is quite different from a second in the 400m.

The math I used was:

`((old time - new time) / old time) * 100`

For the 100m this would be:

`((10.3 - 9.86) / 10.3) * 100 = 4.27%`

| Event | Berlin | Oregon | Reduction |
| --- | --- | --- | --- |
| 100m | 10.30 | 9.86 | 4.27% |
| 200m | 20.70 | 19.31 | 6.71% |
| 400m | 46.50 | 44.29 | 4.75% |
| 110m hurdles | 14.20 | 13.03 | 8.24% |

My original approach to R had the data hard coded into the script. Separating the data into a CSV file means the numbers can be changed without having to rewrite the script.

[View my CSV file](R.csv)

One thing I have to be careful about is what these numbers actually mean. The methods used to time races have changed, as have training and track surfaces. I can't attribute these percentage differences to spikes alone.

[Sources](Sources.md)

[Home](README.md)
