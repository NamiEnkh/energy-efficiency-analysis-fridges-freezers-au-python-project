# Energy Efficiency of Australian Fridges and Freezers

A personal Python project analysing how storage capacity, energy star ratings,
and appliance design relate to annual electricity use and estimated running costs.

[View the full analysis notebook](scripts/Energy_Efficiency_Analysis_of_Household_Fridges_and_Freezers_in_Australia.ipynb)

## Data and approach

I used the Australian Government's [Fridges and Freezers dataset](https://data.gov.au/data/dataset/559708e5-480e-4f94-8429-c49571e82761).
I checked for missing values, duplicates and outliers, compared energy use per
litre of storage, and used K-means clustering to group appliances by performance.

## Key findings

- Fridges and freezers with similar storage capacity can use substantially
  different amounts of electricity.
- Higher star ratings were generally associated with lower average electricity use.
- Comparing annual energy use and estimated running costs helps shoppers
  evaluate similar-sized models.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn and Google Colab.
