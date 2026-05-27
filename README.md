# Algorithm Analysis & Optimization Study

## Overview

This project compares brute-force and greedy approaches for solving an investment optimization problem.

Both algorithms load stock market data from CSV files, calculate the most profitable investment combination within a fixed budget,
display execution time and profitability results.

The project was completed as part of the OpenClassrooms Python Developer program.

## Features

- Python implementations of brute-force and greedy algorithms
- Presentation comparing both approaches
- Performance and profitability comparison
- Big O complexity analysis

## Tech Stack

- Python

## Installation

### Clone the Repository

- `git clone https://github.com/fabroyer/algorithm-optimization-project.git`
- `cd algorithm-optimization-project`

## Usage

### Select Dataset

Select the dataset to analyze by modifying the following line in the script:

```python
csv_data = "actions.csv"
```

Available datasets:
actions.csv
dataset1.csv
dataset2.csv

### Run program

Run the brute-force algorithm:

```bash
python bruteforce.py
```

Run the greedy optimization algorithm:

```bash
python optimized.py
```
