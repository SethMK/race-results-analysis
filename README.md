# Eleven editions of a local 10 km race

An analysis of the published results of a 10 km road race held each June in a village in south-west Poland. It covers the 11 editions run on the course between 2013 and 2025: 4,127 finishes by about 2,470 runners.

I built it to prepare a fact sheet for the race announcer. Every fact in that sheet had to carry its source and a confidence level, so most of the work was cleaning and checking, not charting.

This repo holds aggregate results only. The race is not named, and there are no runner names, bib numbers or individual times.

## What the data shows

**The field is steady, and it has not grown back.** Entries climbed from 289 to 448 by 2019. After the two missing years the race returned at 333 and has stayed between 330 and 380.

![Finishers per edition](assets/finishers-per-year.png)

**The middle of the field got about two minutes slower.** The median finish was under 52 minutes in the first three editions and has been between 52.7 and 54.7 since 2022. The fastest quarter moved less than the slowest.

![Median finish time and the middle half of the field, per year](assets/finish-time-per-year.png)

**Heat does not explain it.** I expected hot years to be slow years. The hottest race day, 31.6°C in 2015, had the fastest median of all. Across the 11 editions the correlation between the day's maximum temperature and the median time is 0.09.

![Race-day maximum temperature against median finish time](assets/heat-vs-median.png)

**Most people run it once.** 68% of runners appear in a single edition. 107 have finished five or more, and three have finished all eleven.

![Number of editions finished per runner](assets/editions-per-runner.png)

## What to keep in mind

- Eleven points is a small sample. The heat result says the effect is not visible here, not that it does not exist.
- The exact race date is confirmed for 3 of the 11 editions. For the others I took the first Saturday of June, so the weather for those years may be a day or a week off.
- Runners are matched across years by name, with known surname changes mapped by hand. Two people with the same name count as one.
- 2020 was a virtual edition and 2021 was cancelled. Both are left out.

## How it was built

Python with Polars for the data, Plotly and Matplotlib for charts, Quarto for the fact sheet, pytest for the validators. Weather comes from Meteostat, from the nearest airport station, about 6 km from the course. Results come from the public results lists of each edition.

The code and the raw results are kept private, because the raw files are lists of named people.

Built by [Marcin Kokott](https://linkedin.com/in/marcinkokott).
