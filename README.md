# Week 2 - Day 4 Data Analysis Project

## Overview
This project contains Ruby scripts for analyzing two datasets: Twitter handles from journalists and cryptocurrency prices.

## Project Structure

```
ivydata/
├── 00_journalists.rb          # Twitter handles analysis
├── 01_cryptocurrencies.rb     # Cryptocurrency price analysis
├── journalists_task_list      # Task checklist for journalist analysis
└── cryptocurrency_task_list   # Task checklist for crypto analysis
```

## Scripts

### 1. Journalists Analysis (00_journalists.rb)

Analyzes a dataset of 381 Twitter handles from journalists.

**Features:**
- Total count of handles
- Shortest handle identification
- Handles with exactly 5 characters
- Handles starting with capital letters
- Alphabetical sorting
- Sorting by handle size (smallest to largest)
- Position lookup for specific handles (e.g., @epenser)
- Breakdown of handles by character count

**Key Statistics:**
- Total handles: 381
- Shortest handle: @min (3 characters)
- Handles with 5 characters: 6
- Handles starting with capitals: 209
- Most common size: 10 characters (50 handles)
- Largest handle: 32 characters (@ceci_est_un_handle_vraiment_long)

### 2. Cryptocurrency Analysis (01_cryptocurrencies.rb)

Analyzes 1382 cryptocurrencies with their prices.

**Features:**
- Creates a hash associating each cryptocurrency with its price
- Identifies highest value cryptocurrency(ies)
- Identifies lowest value cryptocurrency(ies)
- Lists all currencies with prices below 6000
- Finds the most expensive currency below 6000

**Key Statistics:**
- Total cryptocurrencies: 1382
- Highest value: Project-X at $46,183.20
- Lowest value: Sprouts and EmberCoin at 4.5e-07
- Currencies below $6000: 1601
- Most expensive below $6000: Mixin at $517.26

## Running the Scripts

### Prerequisites
- Ruby installed

### Execution

```bash
cd ivydata

# Run journalist analysis
ruby 00_journalists.rb

# Run cryptocurrency analysis
ruby 01_cryptocurrencies.rb
```

## Output Examples

### Journalists Script Output
```
=== TWITTER HANDLES ANALYSIS ===
1. Total number of handles: 381
2. Shortest handle: @min (3 characters)
3. Handles with exactly 5 characters: 6
4. Handles starting with a capital letter: 209
```

### Cryptocurrency Script Output
```
=== CRYPTOCURRENCY PRICE ANALYSIS ===
2. Cryptocurrency(ies) with the highest value:
   Project-X: 46183.2

3. Cryptocurrency(ies) with the lowest value:
   Sprouts: 4.5e-07
   EmberCoin: 4.5e-07
```

## Data Files

- **token_name**: Array of 1382 cryptocurrency names
- **token_price**: Array of 1382 corresponding prices in USD
- **twitter_handles**: Array of 381 journalist Twitter handles

## Learning Outcomes

This project demonstrates:
- Ruby array and hash manipulation
- Data analysis and statistics
- String manipulation and sorting
- Enumerable methods (map, select, group_by, min_by, max_by)
- Data visualization through console output

## Author
Ivy - Week 2, Day 4
