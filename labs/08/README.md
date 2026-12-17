# Lab 8 · Data Science Packages

Task 8 only (team project "Cinema Visits in Germany 2001–2025").

## Pull requests
- My pull request: [#39 UF1 cinema visits per person](https://github.com/chaymaeloukili/data-integration-projekt/pull/39) – question answered with `groupby()`, chart saved from code
- Pull request I reviewed: [#63 Combined dataset (join)](https://github.com/chaymaeloukili/data-integration-projekt/pull/63)

## Pitch: Integration
We join our sources on `year`: FFA tickets, Destatis population, the FFA
average price and our timeline. Every join uses `validate="one_to_one"`
and `indicator=True`. One number: 25 of 25 years match in every join.
One problem: the timeline has 118 rows, several per year. Joined directly,
tickets would be counted twice, so we keep one FFA reason per year and
count the other events.

## Pitch: The dataset
One row is one year in Germany, 2001–2025: 25 rows × 12 columns with
tickets, population, tickets per person, price and the FFA reason.
One number: tickets per person fell from 2.2 (2001) to 1.1 (2025).
One problem: the population has breaks (census 2011 and 2022), so tickets
per person jump slightly without more people going to the cinema.