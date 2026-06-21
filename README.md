# Water Park Discrete-Event Simulation

## Overview

This repository contains an academic discrete-event simulation project that models the daily operations of a water park. The project evaluates visitor flow, queueing behavior, food court activity, customer satisfaction, abandonment behavior, confidence intervals, and operational alternatives for improving park performance.

The main analysis is implemented in a Google Colab/Jupyter notebook:

`notebooks/Simulation_Project_Group_9.ipynb`

## Business Case

Water parks must balance service capacity, visitor experience, operating costs, and revenue opportunities. Long queues, limited attraction capacity, and food court congestion can reduce visitor satisfaction and affect repeat visits. This simulation supports operational decision-making by comparing investment alternatives and measuring their effect on key business and service metrics.

## Simulation Approach

The project uses a discrete-event simulation approach. Events are processed over a simulated operating day, including visitor arrivals, ticket purchase, queue entry, attraction service completion, food court decisions, abandonment, and final park-level performance calculations.

The notebook also includes statistical analysis for selected input distributions, simulation replications, confidence intervals, and comparison of alternatives.

## Main Model Components

- Visitor arrival process
- Ticket purchase and reception process
- Attraction queues
- Service-time sampling
- Food court activity and profitability
- Visitor satisfaction tracking
- Queue abandonment behavior
- Multi-run simulation comparison
- Confidence interval estimation

## Visitor Types

The model considers several visitor segments:

- Families
- Teen visitors
- Single visitors

Each visitor type may differ in behavior, routing decisions, attraction preferences, and contribution to park performance metrics.

## Attractions and Service Processes

The simulation includes water park attractions and service points such as:

- Large tube slide
- Small tube slide
- Snorkel attraction
- Other attraction queues represented in the simulation logic
- Ticket/reception service
- Food court service

Queues, service times, capacity constraints, and visitor decisions are modeled to estimate the operational effect of congestion and resource changes.

## Alternatives Compared

The project compares three operational scenarios:

1. **Baseline** - Current park operation.
2. **Alternative 1** - Website implementation, kitchen improvement, and marketing.
3. **Alternative 2** - Website implementation and increased large tube slide capacity.

## Key Performance Metrics

The main performance metrics include:

- Average visitor satisfaction
- Daily number of visitors entering the park
- Food court profit
- Queue behavior and visitor flow
- Abandonment behavior
- Confidence intervals for selected metrics

## Main Conclusion

Alternative 2 is the preferred investment option when the primary focus is visitor satisfaction and the daily number of visitors. Alternative 1 performs better in food court profitability, but Alternative 2 provides stronger overall operational value by improving visitor flow, increasing daily visitors, and supporting long-term customer satisfaction.

## Tools and Technologies

- Python
- Jupyter Notebook / Google Colab
- NumPy
- pandas
- SciPy
- Matplotlib
- Seaborn
- IPython display utilities

## Repository Structure

```text
.
├── data/
│   └── README.md
├── notebooks/
│   └── Simulation_Project_Group_9.ipynb
├── outputs/
│   └── README.md
├── .gitignore
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook notebooks/Simulation_Project_Group_9.ipynb
   ```

   Alternatively, upload the notebook to Google Colab and run the cells there.

## Data Availability Note

The notebook currently loads project data from Google Sheets using CSV export links. Users may need access to the original Google Sheets dataset or should replace the data-loading cells with their own CSV files.

If using local data, place it in the `data/` directory and update the notebook paths accordingly.

## Author

Roi Laniado
