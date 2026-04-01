# Developer Activity Analytics using Apache Spark

This project analyzes developer commit logs using Apache Spark to extract meaningful activity patterns.

## Features

* Commits per day analysis
* Most active contributors
* Peak coding hours detection
* Activity heatmap (day vs hour)
* Inactive days detection
* Activity spike detection

## Tech Stack

* Apache Spark (PySpark)
* Python
* Pandas / Matplotlib (for visualization)

## Project Structure

```
developer-activity-analysis/
 ├── data/
 │    └── commits.csv
 ├── src/
 │    ├── analysis.py
 │    └── test_spark.py
 ├── README.md
```

## How to Run

1. Install dependencies:

```
pip install pyspark pandas matplotlib
```

2. Run the project:

```
python src/analysis.py
```

## Dataset

Synthetic commit dataset with fields:

* user_id
* repo
* commit_time
* message

## Future Improvements

* Cassandra integration for storage
* Real-time streaming support
* Dashboard visualization

## Contributors

Abhinav Vaidya
Gauri Joshi
