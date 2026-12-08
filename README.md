# Do Higher Minimum Wages Reduce Employment?
ECON 3015A | Programming for Economics and Analytics
Cal Poly | Fall 2026
Fernando Gomez

## Project Overview
This project explores how the minimum wage increase in New Jersey affected the employment in fast food compared to Pennsylvania in 1992. 
This matters as minimum wage changes directly affect businesses hiring and workers.

## Data and Methodology
The data used is coming from Card and Krueger's study from 1994, taking 410 fast food spots in New Jersey and Pennsylvania.
I used Pandas and Python to find the full time employment of the workers and found the difference-in-difference(DiD) estimates to be used to compare the changes in employment between New Jersey and Pennsylvania.

## My Contribution
I was able to extend the baseline analysis by comparing the changes across the four fast-food chains, changing part-time employment from 0.5 to 0.4, creating a graph to visually see the difference that happened across the four chains, and verifying DiD calculations.

## Results

| Analysis | DiD Estimate |
|---|---:|
| Baseline (0.5) | 2.750 |
| Modified (0.4) | 2.818 |

Changed the part-time employment from 0.5 to 0.4. This change did not have a big change on the conclusion. 

| Chain | PA Restaurants | NJ Restaurants | DiD |
|---|---:|---:|---:|
| Burger King | 33 | 126 | 4.390 |
| KFC | 12 | 67 | -1.594 |
| Roy Rogers | 17 | 77 | 2.488 |
| Wendy's | 13 | 39 | 3.417 |

![Employment Changes Across Fast-Food Chains](chain_results.png)
Burger King had the highest DiD (4.39) and KFC had the lowest with -1.594. The employment in KFC did rise in both New Jersey and Pennsylvania, but Pennsylvania had the higher increase.

## Conclusions and Limitations
Overall, the results found do suggest that a higher minimum wage does not reduce employment and can actually do the opposite and give a positive affect. However, we did see that the employment changes across the four chains did differ.
A limitation in this study is that some of the sample sizes from the fast-food chains were small. This can lead to the outcomes being less precise. Another limitation is that 26 of the fast-food restaurants were excluded due to having missing data. 
Explain what you learned about your research
question and identify important limitations.

## Project Resources
- [Jupyter Notebook](http://localhost:8889/notebooks/ECON_3015A_Minimum_Wage_Final.ipynb)
- [Original Project](https://github.com/AnthonyPuggs/CardKrueger1994Replication)
- [Data Source](https://davidcard.berkeley.edu/data_sets/njmin.zip)
- [Card and Krueger Research Paper](https://www.jstor.org/stable/2118030?utm_source=chatgpt.com)
This project was completed as part of ECON 3015A
at California Polytechnic State University.
