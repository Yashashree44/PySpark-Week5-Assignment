# Spark Assignment - Week 5

## Objective
Understand Spark fundamentals and perform data cleaning, transformation, and aggregation using DataFrames.

## Steps Performed
1. Understood limitations of MapReduce vs advantages of Spark.
2. Learned Spark DataFrame concepts and immutability.
3. Loaded the Sample Superstore dataset.
4. Performed data cleaning (duplicates, nulls).
5. Applied filtering conditions.
6. Transformed schema (renaming, casting).
7. Used aggregation functions.
8. Grouped data using groupBy().
9. Understood wide transformations and shuffle.
10. Built a complete pipeline.

## Dataset
`data/dataset.csv` — Sample Superstore dataset.

## Output
Final pipeline result saved at `output/results.csv`.

## Observations
- Quantity column had messy values, fixed using try_cast().
- DataFrames are immutable, so results must be reassigned.
- groupBy() triggers a shuffle.

## Tools Used
- PySpark
- Databricks Notebook (Serverless)