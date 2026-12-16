# Lab 7 – Task 8: Clean a source of our project

**My source:** Q3, FFA cinema tickets in Germany 2001–2025 (team repository: [data-integration-projekt](https://github.com/chaymaeloukili/data-integration-projekt))

**My pull requests:**
- [#41 Q3: cleaning log, column rule and failing rule demo](https://github.com/chaymaeloukili/data-integration-projekt/pull/41)
- [#23 Q3: validation rules](https://github.com/chaymaeloukili/data-integration-projekt/pull/23)

**Pull request I reviewed:** [#33](https://github.com/chaymaeloukili/data-integration-projekt/pull/33)

## What I found and decided

On the real data no rule fired: all 7 rules pass, and every step of the cleaning log keeps 25 rows.
To show that a rule can fail, I added the year 2020 a second time to a copy, and the rule "a year appears twice" stopped it, so the rule works.
I removed the arthouse columns, because the FFA changed its definition of arthouse cinemas in 2009, so the numbers before and after 2009 are not comparable.
There are no missing values, so I did not fill or invent any numbers.