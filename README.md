# Bengaluru Restaurant Market Analysis

An analysis of ~12,500 Bengaluru restaurants from a Zomato dataset, looking at where restaurant engagement is high but quality lags behind, and what that means for a new mid-range restaurant.

**Live dashboard:** https://public.tableau.com/views/BengaluruRestaurantAnalysis/BengaluruRestaurantsWhereDoesQualityLagBehindDemand?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

![Dashboard](dashboard.png)

## Question
Which Bengaluru areas look most promising for a new mid-range restaurant, and what price level and cuisine would face the weakest competition?

## Data
- Source: Zomato Bangalore Restaurants dataset (Kaggle), collected around 2019.
- Raw data: 51,717 rows, with the same restaurant repeated once per Zomato listing category.
- Not included in this repo because of file size; download it from Kaggle.

## Tools
Python (pandas, NumPy, matplotlib) in a Kaggle notebook; Tableau Public for the dashboard.

## Method
1. **Cleaned the data.** Removed duplicate listings (51,717 rows down to 12,499 unique restaurants, using name + address); converted text ratings like "4.1/5" and "3.9 /5" to numbers; treated "NEW" and "-" ratings as missing, not zero; removed commas from cost values; kept restaurants with no rating but excluded them from rating averages.
2. **Standardised areas.** Merged 9 Koramangala block variants and 3 Whitefield variants into single areas; grouped vague labels (such as "North Bangalore") and missing locations as "Unspecified" and excluded them. This reduced 93 location names to 79.
3. **Built area metrics** for the 59 areas with at least 30 restaurants: restaurant count, median cost, average rating, votes per restaurant, total votes.
4. **Measured quality against engagement.** Areas with more votes per restaurant tend to have higher ratings (correlation 0.81, stable at 0.79 to 0.81 when the minimum area size is 20, 30 or 50). I fitted a trend line (rating vs log of votes per restaurant) and computed each area's gap from that trend.
5. **Built an opportunity score** combining percentile ranks of engagement per restaurant, total market size and the rating gap. I tested five different weightings to see which areas stay at the top.
6. **Drilled into price bands and cuisines** for the top areas.

## Findings
- The number of restaurants in an area says almost nothing about engagement per restaurant (correlation 0.05), so crowded areas are not automatically strong or weak.
- Marathahalli, Indiranagar and Sarjapur Road stayed in the top 5 under all five weightings. Koramangala and Whitefield appeared in 3 of 5; Whitefield's fifth place is tied with Brigade Road.
- In Marathahalli, the 230 mid-range restaurants (Rs 401-800 for two) average a 3.43 rating, below the 391 budget restaurants (3.49).
- Within Marathahalli's mid-range, North Indian (150 restaurants, 3.37) and Chinese (101, 3.33) are the most crowded and weakly rated cuisines, while Andhra (30 restaurants, 3.65) is rated higher.
- Indiranagar's competition is strongest at the top: premium restaurants average 4.14.

## Limitations
- The data is from around 2019, so conclusions may no longer hold.
- Votes are a proxy for demand, and they build up over time, so older areas and restaurants have an advantage.
- Rating gaps are small (about 0.1 to 0.2 stars), so these are leads for further checking, not conclusions.
- The score weights and the price-band cut-offs are my own choices.
- No rent, population, footfall or sales data. Ranks that are close (such as Whitefield and Brigade Road) are not meaningfully different.

## Files
- `zomato_bangalore_analysis.ipynb`: cleaning and analysis
- `area_summary.csv`, `price_band_summary.csv`, `cuisine_summary.csv`: tables used in the dashboard
- `dashboard.png`: screenshot of the Tableau dashboard

## Author
Priyadarshan Nayak
