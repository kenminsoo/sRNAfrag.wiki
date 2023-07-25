# Overview

Scripts can be accessed from the command line by entering the directory, scripts, using the following syntax.

```
python analyze_srnafrag.py <function> <args>
```

Functions that are available will continually be updated with different functions. Improvements will include optimization, increased functionality, and better visualizations. 

# Functions

## `rna_fold`

Ensure that ViennaRNA is added to your path before running this command. This will table a merged_id (from the merged_counts.csv file) and will output all secondary structure locations where the fragment could have originated from. 

### Parameters:
- `merged_id` (str): path to merged id from the merged_counts.csv file.
- `gtf` (str): filtered gtf used with the pipeline (from your fragments of interest)
- `ref` (str): path to annotated_ref_table.csv file. 
- `filtered` (str): path to filtered_corrected_counts.csv. 
- `cluster_tab` (str): path to cluster_peak_relationship_table.csv
- `out_dir` (str): out directory to output secondary structures with source transcript location. 

### Output:
- RNAfold images of all fragment points of originations.

* The directory is specified because of the case where there are multiple sources. 

### Usage:
```
cd scripts
python analyze_srnafrag.py rna_fold merged_1 gtf_filtered.gtf annotated_ref_table.csv filtered_corrected_counts.csv cluster_peak_relationship.csv out/dir/location
```

## `compare_merged`

Compare merged counts datasets between multiple runs to detect if there are clusters that exist in compared datasets. Users can expect one to many relationships. Handling can be done by grouping by one merged ID, and combining the counts in R or Python.

### Parameters:
- `dictionary_of_counts` (dict): input as argument with format, '{"run_name": "full_path_to_merged_counts", ...}'
- `output` (str): output name, add suffix ".csv"

### Output:
- csv file that depicts merged clusters that share fragments between datasets
- heatmap showing overlapping fragments between runs

### Usage:
```
cd scripts
python analyze_srnafrag.py compare_merged '{"human1":"/home/usr/data/merged_counts.csv", "human2":"/home/usr/data/run2/merged_counts.csv"}' comp_1.csv
```


## `compare_merged_hamming`

Compare merged counts datasets between multiples runs within a certain hamming distance. Note that it is slow as it loops as opposed to using license plates & pandas, which is much faster and is utilized in `compare_merged`.

### Parameters:
- `dictionary_of_counts` (dict): input as argument with format, '{"run_name": "full_path_to_merged_counts", ...}'
- `output` (str): output name, add suffix ".csv"
- `hamming_max` (int): max hamming distance acceptable. 

### Output:
- csv file that depicts merged clusters that share fragments between datasets
- heatmap showing overlapping fragments between runs

### Usage:
```
cd scripts
python analyze_srnafrag.py compare_merged_hamming '{"human1":"/home/usr/data/merged_counts.csv", "human2":"/home/usr/data/run2/merged_counts.csv"}' comp_1.csv 3
```
