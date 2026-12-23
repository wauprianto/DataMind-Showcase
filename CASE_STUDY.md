# Case study: An illustrative sales analysis

This synthetic scenario documents the analytical reasoning, not a live DataMind session.

## Question
Which region generated more recorded revenue, and what should the analyst check next?

## Working dataset

| Order | Region | Revenue |
| --- | --- | ---: |
| S-01 | East | 120 |
| S-02 | West | 150 |
| S-03 | East | 90 |
| S-04 | West | 140 |

## Analysis plan
1. Validate the numeric column, missing values and duplicate order identifiers.
2. Aggregate revenue and count orders by region.
3. Compare total and mean revenue per region.
4. Report limitations alongside results.

## Illustrative result
East: 210 units across 2 orders (mean 105). West: 290 units across 2 orders (mean 145). Overall: 500 units across 4 orders (mean 125). West's recorded contribution is 58%.

This sample is too small to infer persistent regional differences. Collect a representative time window and consider seasonality, product mix, and sample composition.

[Return to DataMind showcase](README.md)
