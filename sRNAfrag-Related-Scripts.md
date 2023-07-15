# Overview

Scripts can be accessed from the command line by entering the directory, scripts, using the following syntax.

```
python analyze_srnafrag.py <function> <args>
```

Functions that are available will continually be updated with different functions. Improvements will include optimization, increased functionality, and better visualizations. 

# Functions

## `compare_merged`

Compare merged counts datasets between multiple runs to detect if there are clusters that exist in compared datasets. Users can expect one to many relationships. Handling can be done by grouping by one merged ID, and combining the counts in R or Python.

### Parameters:
- `dictionary_of_counts` (dict): input as argument with format, '{"run_name": "full_path_to_merged_counts", ...}'
- `output` (str): output name, add suffix ".csv"

### Output:
- csv file that depicts merged clusters that share fragments between datasets
- heatmap showing overlapping fragments between runs

## ``
 
