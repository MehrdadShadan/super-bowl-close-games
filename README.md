# Do close Super Bowls have more viewers?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Do more people watch when the game is close?

- How did the number of viewers change from 2000 to 2026?
- What does an advert cost per 1,000 viewers?

## 2. Data and source
27 Super Bowls, 2000 to 2026. Scores from [nflverse](https://github.com/nflverse/nfldata), viewers and advert prices from [Wikipedia](https://en.wikipedia.org/wiki/Super_Bowl_television_ratings) (CC BY-SA 4.0).

## 3. Tools
R, dplyr, ggplot2

## 4. What I did
- Joined the scores with the viewers by year.
- Calculated the score gap and marked games with 8 points or less as close.
- Tested the correlation between the gap and the viewers.
- Calculated the advert price per 1,000 viewers.

## 5. What I found
**Close games:** they do not have more viewers. Close games had 102.8 million on average and the others 102.9 million (correlation -0.02, p = 0.94).

![Gap and viewers](images/gap_viewers.png)

**Viewers:** the record is 127.7 million in 2025.

![Viewers](images/viewers.png)

**Adverts:** the price per 1,000 viewers went from 24 dollars in 2000 to 58 in 2024.

![Advert price](images/ad_cost.png)

## 6. What was tricky in this project
- Super Bowls are played in January or February, but the NFL season is named after the year before. Joining by season would match the wrong games, so the tables are joined by the year of the game.
- The advert price for 2025 and 2026 is only given as a range, so it is left empty.

## 7. Limits
- There are only 27 games.
- The average number of viewers does not show when people stopped watching.
- The way viewers are counted changed over the years, and prices are not corrected for inflation.

## 8. How to run it
Open `close_super_bowls.ipynb` in Jupyter with the R kernel, or in Kaggle or Google Colab (choose the R runtime), and run all cells. It needs the packages ggplot2, dplyr, readr and tidyr.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
