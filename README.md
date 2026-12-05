 ## Energy Efficiency of Australian Fridges and Freezers

## Overview

This analysis examined an open dataset of household fridges and freezers published by data.gov.au to assess energy efficiency, long-term operating costs, and environmental impact. Using Python-based data analysis, the study evaluated how storage capacity, energy consumption, and efficiency metrics interact across appliance models, with the goal of supporting informed consumer choices and evidence-based energy efficiency policy.

## Data and approach

I used the Australian Government's [Fridges and Freezers dataset](https://data.gov.au/data/dataset/559708e5-480e-4f94-8429-c49571e82761).
I checked for missing values, duplicates and outliers, compared energy use per
litre of storage, and used K-means clustering to group appliances by performance.



## Key Insights

Size alone does not determine energy efficiency
While larger appliances generally consume more electricity in absolute terms, capacity is not the sole driver of energy use. Models with similar storage volumes often show substantial differences in annual energy consumption, indicating that appliance design and technology play a critical role in efficiency outcomes. This means consumers do not necessarily need to compromise on size to achieve lower energy use.

Energy efficiency varies widely within the market
Normalising energy consumption by storage capacity (kWh per litre) reveals significant variation in efficiency across models. The most efficient appliances consume less than half the energy per litre compared to the least efficient models. This highlights a substantial opportunity for reducing household energy demand through informed appliance selection.

Star ratings are effective
Higher star ratings are generally associated with lower average energy consumption, confirming that the energy rating scheme is an effective consumer guidance tool.

Long-term costs differ significantly between models
When annual energy consumption is translated into lifetime electricity costs, differences between appliances become substantial. Over a typical 10-year lifespan, inefficient models can cost households thousands of dollars more in electricity than efficient alternatives. Appliances with lower upfront efficiency often represent a false economy despite appearing similar in size and function.

Appliance choice has a measurable climate impact
Energy consumption differences between models translate directly into carbon emissions. Selecting high-efficiency appliances can reduce household emissions by hundreds of kilograms of CO₂ each year, accumulating to several tonnes over an appliance’s lifetime. Appliance efficiency therefore represents a practical and accessible pathway for reducing residential emissions.

Distinct performance-based product segments exist
Product segmentation analysis identified clear groupings of appliances based on size, energy use, and efficiency. These segments distinguish between smaller low-consumption units, larger appliances with moderate efficiency, and higher energy-intensity models. This segmentation supports targeted consumer guidance and highlights where efficiency improvements would deliver the greatest impact.

 ## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn and Google Colab.

