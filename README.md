# Gold Silver Prices Band Width Analysis with Multi-model Prediction
# Objective
Quantitatively analyse the price behaviour of Gold and Silver and construct price band charts that help investors understand:

•	Long-term trend
•	Volatility regimes
•	Overheated vs corrected zones

 
# Background Context 
As discussed in the article “Noble Metals in Action” (attached as a document in repo), Gold and Silver:
•	Exhibit cyclical behaviour
•	Go through periods of sharp rallies and corrections
•	Are influenced by global liquidity, inflation, and investor psychology
•	Currently show high volatility bands, requiring investor caution
Aim is to quantify this volatility and price behaviour using price bands rather than narrative opinions.
 
# Data Usage
Sources used:
•	Daily price data for:
1. Gold (INR terms for Indian Investors)
2.	Silver (INR terms for Indian Investors)
3.	12 years (2014-2026 + 3 months ahead for prediction making models)

 
# Task 1: Return & Volatility Analysis 
1.	Computing:
a.	Daily returns
b.	Rolling volatility (252-day)
2.	Comparing:
a.	Volatility of Gold vs Silver
3.	Identifying:
a.	Periods of unusually high volatility
b.	Briefly link them to macro events.

 
# Task 2: Construct Price Bands (Quantitative Research Aptitude)
Aim is to build price bands for both Gold and Silver.
Requirements
for each metal:
1. Along-term trend measure:
a.	Moving average (200-day or 365-day)
b.	Or regression-based trend
2.	Constructing upper and lower price bands using:
a.	Rolling standard deviation
b.	OR percentile bands
c.	OR z-score based bands
Justifying:
a.	Why a particular method was chosen.
b.	What the bands represent statistically.
 
# Task 3: Price Band Charts
Creating two separate charts:
1.	Gold price band chart
2.	Silver price band chart
Each chart will include:
•	Actual price
•	Central trend line
•	Upper band
•	Lower band
•	Clear labels and legend
 
# Task 4: Interpretation & Investment Insight
Using the latest available price:
1.	Answering:
a.	Is Gold currently:
a1.	Below band
a2.	Near mean
a3.	Above band
b.	Same for Silver
2.	Interpreting:
a.	Does this align with the article’s view on “high volatility periods”?
3.	Commenting:
a.	Which metal appears more volatile?
b.	Which metal shows wider deviation from trend historically?
 
# Task 5: Three-Month Prediction Model
After completion of all prior-self assigned tasks, aim is to predict prices based on the following models:
1. k-NN
2. Light GBM (HMM)
3. Ridge Regression
   
After framing each model, prepare a blend of all these methods.
Compare each of the models with respect to their accuracy in prediction, consistency, and visualise the same.
 

