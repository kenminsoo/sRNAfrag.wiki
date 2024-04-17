# Overview

Scripts can be accessed from the command line by entering the directory, scripts, using the following syntax.

```
python analyze_srnafrag.py <function> <args>
```

Functions that are available will continually be updated with different functions. Improvements will include optimization, increased functionality, and better visualizations. 

# Functions

## `count_and_cluster_with_reference`

This function processes RNA sequencing data to attribute reads to both precursor and mature RNA forms based on a reference. It allows differentiation between isoform-specific counts and general counts, accommodating variations in transcript isoforms and mapping ambiguity.

### Parameters:
- `filtered_corrected_counts` (str): Path to the file containing filtered and corrected read counts.
- `reference` (str): File path for the reference data which maps origins to potential RNA fragments.
- `range_acceptable` (int): Acceptable range (in nucleotides) to extend beyond the reference cut points for mapping reads.
- `outname` (str): Base name for the output files.
- `isoform_status` (int): Set to 1 if using isoform-specific analysis, otherwise 0.
- `divide` (str, optional): If specified, divides counts by the number of reads mapping to multiple locations. (set to anything not empty)

### Outputs:
Generates several CSV files containing the counts of reads mapped to mature and precursor RNA forms. If `isoform_status` is set to 1, isoform-specific files are also generated. Files are named based on the `outname` parameter with suffixes indicating the type of data (`_mature.csv`, `_precursor.csv`, `_mature_isoform.csv`, `_precursor_isoform.csv`).

### Usage Example:
```bash
python analyze_srnafrag.py build_annotation_gff3 "/path/to/file.gff3" "Derives_from" "ID" "Name" "Name" "output.csv" "miRbase"
```

## `build_annotation_gff3`

Processes a GFF3 file to build an annotation that relates precursor RNA forms to their mature products, adjusting names and positions based on specified parameters. Note that we expect the following edge to be drawn: Child (this points to) --derived from--> Parent (this thing). 

### Parameters:
- `gff3` (str): Path to the GFF3 file containing the annotations.
- `this_points_to` (str): Identifier for the child annotation in the GFF3 data.
- `this_thing` (str): Identifier for the parent annotation in the GFF3 data.
- `this_points_to_alias` (str, optional): Alias to use for renaming child annotations in the output.
- `this_thing_alias` (str, optional): Alias to use for renaming parent annotations in the output.
- `outfile` (str): File name for saving the processed annotation data.
- `type` (str, optional): Include annotation stating where this generated annotation came from i.e. predicted, miRbase, etc.

### Outputs:
Generates a CSV file that maps precursors to their mature forms, including start and end positions relative to the precursor. The file is saved with the specified `outfile` name.

### Usage Example:
```bash
python analyze_srnafrag.py build_annotation_gff3 "/path/to/file.gff3" "Derives_from" "ID" "Name" "Name" "output_reference.csv" "miRbase"
```
## `mean_peak_dev_score` (loci variance score, mean peak deviation score)

### Description
`mean_peak_dev_score` calculates the mean peak deviation score for each merged fragment in a corrected counts table. The function identifies the closest peak for each fragment and computes a score based on the distance from this peak. It performs this calculation for both start and end positions of the fragments. The results are saved in two separate CSV files, one for start and one for end positions.

### Parameters
- `filtered_corrected_counts` (str): Path to the CSV file with filtered and corrected counts data.
- `peak_table` (str): Path to the CSV file containing peak data.
- `merged_counts` (str): Path to the CSV file with merged count data.
- `output` (str): Base path for the output CSV files. The function will append `_start.csv` and `_end.csv` to this base path for the respective output files.

### Output
- Two CSV files are generated:
  - One for start position scores (`output` + "_start.csv")
  - One for end position scores (`output` + "_end.csv")
- Each file contains columns for sample IDs, transcripts, mean proportions, variance in proportions, mean reads, and other relevant data.

#### Usage
```bash
python analyze_srnafrag.py mean_peak_dev_score "/path/to/filtered_corrected_counts.csv" "/path/to/peak_table.csv" "/path/to/merged_counts.csv" "/path/to/output/base_filename"
```

### Additional Insights
- The function is complex, involving multiple steps of data processing, including filtering, distance calculations, and proportion-based scoring.
- It is particularly useful for genomic studies where understanding the distribution and variation of sequences relative to specific peaks is crucial. The detailed output can aid in downstream analysis and interpretation of genomic data.

## `nucleotide_list_filter` (to be used directly in conjunction with `add_nucleotide_list_n`

### Description
The `nucleotide_list_filter` function filters a given CSV file (containing sequence data) to retain only those sequences that meet specific criteria based on nucleotide additions at the start and end. The function checks for sequences that have additional nucleotides of a specified length at both ends. Lines meeting this criterion are written to a new output file.

### Parameters
- `filtered_counts` (str): Path to the input CSV file with sequence data.
- `length` (int): Length of the nucleotide sequences added at each end of the original sequences.
- `output` (str): Path for the output CSV file where filtered data will be saved.

### Output
- Generates an output CSV file containing only those sequences that have the specified length of nucleotide additions at both ends.

#### Usage
```bash
python analyze_srnafrag.py nucleotide_list_filter "/path/to/filtered_counts.csv" 3 "/path/to/output/file.csv"
```

#### Additional Insights
- The function processes each line of the input file, excluding sequences that do not have the specified length of nucleotide additions at both the start and end.
- This filtering is crucial for analyses focusing on sequences modified in specific ways, particularly in studies involving nucleotide extensions and their effects on the overall sequence properties.

## `add_nucleotide_list_n`

The add_nucleotide_list_n function is designed to modify sequences in a counts table by adding nucleotide sequences at both ends, based on a specified list of nucleotides and a length parameter. This modified data is then used to generate a new GTF (Gene Transfer Format) file with custom annotations for each modified sequence.

### Parameters:
- filtered_counts (str): Path to the CSV file containing the counts data with sequences.
- residue_list (list): List of nucleotides (e.g., ['A', 'T', 'C', 'G']) to be added to the sequences.
- length (int): Length of the nucleotide sequences to be added at each end of the original sequences.
- output (str): Path for the output GTF file.

### Output:
- Generates a GTF file with new annotations based on the modified sequences.
- The file contains columns typical for GTF format, including source, feature, start, end, score, strand, frame, and attributes like transcript ID and sequence information.

### Usage:
```bash
python analyze_srnafrag.py add_nucleotide_list_n "/path/to/filtered_counts.csv" "['A', 'T', 'C', 'G']" 3 "/path/to/output/file.gtf"
```

## `plot_merged_length_distribution_by_sample`

The plot_merged_length_distribution_by_sample function creates a density plot showing the distribution of transcript lengths across different sample categories. It processes merged and filtered count data along with a sample sheet to categorize samples based on a specified metadata column. The function calculates the chi-square statistic for the data and adds its p-value to the plot title.

### Parameters:
- merged_id (str): The identifier used to select a specific row from the merged counts data.
- merged_counts (str): File path to the CSV file containing merged count data.
- filtered_counts (str): File path to the CSV file containing filtered count data.
- sample_sheet (str): File path to the CSV file containing sample metadata.
- meta_column (str): The column name in the sample sheet that contains metadata used for categorizing samples.
- plot_title (str): The title to be used for the plot. It will also be used as part of the filename for the saved plot image.

### Output:
Generates and saves a density plot as a PNG file. The plot visualizes transcript length distributions across different sample categories and includes the chi-square p-value in the title.

### Usage:
``` bash
python analyze_srnafrag.py plot_merged_length_distribution_by_sample "merged_id_value" "path/to/merged_counts.csv" "path/to/filtered_counts.csv" "path/to/sample_sheet.csv" "meta_column_name" "Plot Title"
```

## `run_wgcna`

Runs weighted gene coexpression analysis on specified tables. 

`pip install PyWGCNA`

## `create_msa_summary_not_end`

Generates a summary of multiple sequence alignment (MSA) that includes information on the 3' and 5' ends of small RNA fragments, and represents the results in a pie chart.

### Parameters:
- `gtf` (str): Path to the GTF file containing gene annotations.
- `filtered_counts` (str): Path to the CSV file containing filtered counts of fragments.
- `ref_table` (str): Path to the reference table containing fragment information.
- `outdir` (str): Path to the directory where the output files will be saved.

### Output:
- A pie chart (`piechat.jpeg`) saved in the specified output directory, depicting the classification of fragments based on their alignment characteristics.
- A CSV file (`3p5p_labeled.csv`) saved in the specified output directory, containing a summary of the merged fragments and their types.

### Usage:
After entering the directory containing the necessary scripts, you can execute the function using the following command line syntax:

```bash
python analyze_srnafrag.py create_msa_summary_not_end "/path/to/gtf_file.gtf" "/path/to/filtered_counts.csv" "/path/to/ref_table.csv" "/path/to/output/directory"
```

This function primarily analyzes small RNA fragments in next-generation sequencing data, and its output provides insights into the characteristics of these fragments, such as whether they align at the 3' or 5' ends. By interpreting the GTF file and other input data, it calculates various metrics and visualizes them in a concise summary.

## `create_msa_summary`

Generate summary plots for isoforms in the provided dataset. It visualizes the most consistent/highest counted fragments at 3p and 5p ends, and organizes the data into a pie chart. Additionally, it generates a CSV file containing labeled information.

### Parameters:
- `gtf` (str): Path to the input GTF file containing gene annotations.
- `filtered_counts` (str): Path to the filtered counts file.
- `ref_table` (str): Path to the reference table containing the unique and original IDs of the fragments.
- `outdir` (str): Output directory where the generated plots and CSV file will be saved.

### Output:
- A pie chart saved as a JPEG file that illustrates the distribution of the types of isoforms in the data.
- A CSV file (`3p5p_labeled.csv`) that lists the merged IDs with corresponding labels for each isoform type.

### Usage:
Run the function from the command line as part of the `analyze_srnafrag.py` script. Navigate to the directory containing the script, and use the following command:

```
python analyze_srnafrag.py create_msa_summary "/path/to/gtf_file" "/path/to/filtered_counts" "/path/to/ref_table" "/path/to/output_directory"
```

This function is used for summarizing and visualizing the multiple sequence alignments (MSAs) of isoforms in next-generation sequencing data, and it helps in understanding the distribution of cleavage.

## `create_msa_plot`

Create a multiple sequence alignment (MSA) plot for given small RNA fragments using data from GTF files, filtered counts, and reference tables. The function identifies the sources and fragments, builds temporary FASTA files, and then generates an MSA visualization using the MsaViz library.

### Parameters:
- `gtf` (str): Path to the GTF file containing information about transcripts and their sequences.
- `filtered_counts` (str): Path to the CSV file containing filtered counts and source data.
- `ref_table` (str): Path to the CSV file containing reference table data.
- `merged_id` (str): Identifier for merged fragments.
- `outdir` (str): Output directory for the resulting PNG images of the MSA plots.

### Output:
- PNG images of MSA plots depicting the alignment of fragments, stored in the specified output directory.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```bash
python analyze_srnafrag.py create_msa_plot "/path/to/gtf_file.gtf" "/path/to/filtered_counts.csv" "/path/to/ref_table.csv" "merged_id_value" "output/directory/path"
```

Note: This utilizes the MsaViz library to create the visualization and thus requires it to be installed in your environment. The temporary FASTA files used for visualization are removed after processing.

## `cpm_norm`

Performs normalization of merged counts data to Counts Per Million (CPM). This function reads the merged counts and number of reads from given files, and then applies a normalization step based on the total number of reads in each sample. The normalized data is saved to a CSV file.

### Parameters:
- `merged_counts` (str): Path to the merged counts file.
- `num_reads` (str): Path to the file containing the number of reads for each sample. (num_reads_bam.csv from pipeline output)
- `outname` (str): Output file name for the normalized data.

### Output:
- A CSV file containing the CPM normalized merged counts.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:

```
python analyze_srnafrag.py cpm_norm "/path/to/merged_counts.csv" "/path/to/num_reads.csv" "output_file_name.csv"
```

## `generate_merged_fragments_ratio_norm`

Generates a normalized ratio of merged fragments in relation to miRNA controls. This function reads both miRNA counts and merged counts files, calculates normalization factors, and then applies these to the merged counts to create a new table with the normalized data.

### Parameters:
- `mir_counts` (str): Path to the miRNA counts file.
- `merged_counts` (str): Path to the merged counts file.
- `outname` (str): Output file name for the normalized data.
- `remove_part` (bool, optional): If `True`, a specified query is removed from the sample name; Default is `False`.
- `query` (str, optional): The string to be removed from the sample name if `remove_part` is `True`; Default is an empty string.

### Output:
- A CSV file with the normalized merged fragments, considering the given miRNA controls.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```
python analyze_srnafrag.py generate_merged_fragments_ratio_norm "/path/to/mir_counts.csv" "/path/to/merged_counts.csv" "output_file_name.csv"
```
If you want to use the optional parameters `remove_part` and `query`, include them in the command:
```
python analyze_srnafrag.py generate_merged_fragments_ratio_norm "/path/to/mir_counts.csv" "/path/to/merged_counts.csv" "output_file_name.csv" True "query_string"
```

## `generate_mirna_controls_hsa`

Generates miRNA controls using AASRA counting for human samples. The function first copies necessary files into the sample directory and checks if any samples are compressed (in gzip format). If they are, they are decompressed. Then, it applies AASRA for processing the reads, followed by featureCounts to generate the miRNA control data.

### Parameters:
- `sample_dir` (str): Directory path where the sample files are located.
- `outname` (str): Output file name for the miRNA control data.

### Output:
- miRNA control data is generated in the specified sample directory with the given output name.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```
python analyze_srnafrag.py generate_mirna_controls_hsa "/path/to/sample_dir" "output_file_name"
```

Note: The referenced files (with `.bt2` and `.saf` extensions) must be present in the `pub_figs` directory, and the [AASRA](https://github.com/biogramming/AASRA) tool should be installed in the system for this function to work correctly.

## `tpm_norm`

Performs the Transcripts Per Million (TPM) normalization for small RNA fragments in next-generation sequencing data. It first reads all the required files, calculates fragment lengths, normalizes the counts by length, and scales them using miRNA control data. Finally, it saves the result in a CSV file.

### Parameters:
- `merged_sources_tables` (str): Path to the CSV file containing the merged source tables.
- `ref_table` (str): Path to the reference table CSV file.
- `filtered_corrected_counts` (str): Path to the CSV file containing filtered and corrected counts.
- `cluster_peak_relation` (str): Path to the CSV file containing the cluster peak relations.
- `merged_counts` (str): Path to the CSV file containing the merged counts.
- `mirna_control` (str): Path to the file containing the miRNA control data, tab-delimited.
- `outname` (str): Output file name with the ".csv" extension, where the final result will be saved.

### Output:
- A CSV file with normalized counts, scaled according to miRNA control data, saved with the given output name.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```
python analyze_srnafrag.py tpm_norm "merged_sources_tables.csv" "ref_table.csv" "filtered_corrected_counts.csv" "cluster_peak_relation.csv" "merged_counts.csv" "mirna_control.txt" "output.csv"
```

Note that this function should be called from the command line, inside the script `analyze_srnafrag.py`, where all the necessary packages and functions are imported.

## `add_primary_source_to_ref`

Add the primary source information to the reference table. This function reads various CSV files related to merged sources, filtered counts, reference tables, and cluster peaks. It then processes this data to identify primary sources based on specific criteria and adds a new column to the merged sources table containing these primary sources.

### Parameters:
- `merged_sources_tables` (str): Path to the CSV file containing the merged sources table.
- `ref_table` (str): Path to the CSV file containing the reference table.
- `filtered_corrected_counts` (str): Path to the CSV file containing filtered and corrected counts of fragments.
- `cluster_peak_relation` (str): Path to the CSV file containing information about the relationship between clusters and peaks.
- `outname` (str): Output name for the saved CSV file, containing the merged sources table with the added primary sources column.

### Output:
- A CSV file saved with the specified output name, containing the original merged sources table with an additional "primary_sources" column. This new column lists the primary sources for each merged ID.

### Usage:
To use this function, navigate to the directory containing the scripts and execute the following command in the terminal:

```
python analyze_srnafrag.py add_primary_source_to_ref "/path/to/merged_sources.csv" "/path/to/ref_table.csv" "/path/to/filtered_corrected_counts.csv" "/path/to/cluster_peak_relation.csv" "output_file.csv"
```

Replace the paths with the appropriate values for your specific use case.

## `plot_merged_ids_distribution`

Plot the distribution of merged identifiers (IDs) across different sources, capturing the small RNA fragments relationship in next-generation sequencing data. The function reads various CSV files, extracts the required information, and generates a plot illustrating the fragments' distribution.

### Parameters:
- `merged_sources_tables` (str): Path to the CSV file containing the merged sources table.
- `merged_id` (str): The specific ID representing the merged entities to be plotted.
- `ref_table` (str): Path to the CSV file containing the reference table.
- `filtered_corrected_counts` (str): Path to the CSV file containing filtered and corrected counts of fragments.
- `cluster_peak_relation` (str): Path to the CSV file containing information about the relationship between clusters and peaks.
- `outname` (str): Output name for the saved plot image.

### Output:
- A scatter plot saved as an image file showing the distribution of merged identifiers across different sources. The plot includes details such as start and end positions of fragments within each source.

### Exceptions:
- Raises a `ValueError` if only one source is associated with the merged ID.

### Usage:
To use this function, navigate to the directory containing the scripts and execute the following command in the terminal:

```
python analyze_srnafrag.py plot_merged_ids_distribution "/path/to/merged_sources.csv" "merged_id_value" "/path/to/ref_table.csv" "/path/to/filtered_corrected_counts.csv" "/path/to/cluster_peak_relation.csv" "output_image.png"
```

Replace the paths and `"merged_id_value"` with the appropriate values for your specific use case.

## `merged_sources_table`

Detect the sources from which merged sequences originate and create a table that associates the merged sequences with their respective sources.

### Parameters:
- `ref_table` (str): Path to the reference table file in CSV format, which must include the "original_id" column.
- `filtered_corrected_counts` (str): Path to the filtered and corrected counts file in CSV format, which must include the "ID" column.
- `output_name` (str): Output file name, where the table associating merged sequences with sources will be saved. The resulting file is in CSV format with "merged_id" and "source_set" columns.

### Output:
- CSV file with two columns: "merged_id" and "source_set". The "merged_id" column lists the merged sequences, and the "source_set" column contains the corresponding set of sources, separated by semicolons.

### Example Usage:
Assuming the required Python script is located in the "scripts" directory, the function can be invoked using the following command-line syntax:
```
cd scripts
python analyze_srnafrag.py merged_sources_table "ref_table.csv" "filtered_corrected_counts.csv" "output_name.csv"
```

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

# For Comparisons and Experiments


## `inner_plot_fragment_ratio_norm`

This function analyzes the normalized fragment ratio data, divides it into two groups, and calculates the mean values for each fragment. It utilizes the Wilcoxon rank-sum test to determine the statistical differences between the two groups and applies FDR correction. The results are compiled into a DataFrame and exported as a CSV file.

### Parameters:
- `norm_table` (str): Path to the merged count CSV file containing the fragment data.
- `sample_sheet` (str): Path to the sample sheet CSV file that includes sample information.
- `out_name` (str): Output file name for the analyzed CSV file.
- `group1` (str): The identifier for the first group in the sample sheet.
- `group2` (str): The identifier for the second group in the sample sheet.

### Output:
- A CSV file containing the analyzed results with columns for fragment ID, mean values for both groups, p-values from the Wilcoxon rank-sum test, and FDR (false discovery rate) corrected p-values.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```bash
python analyze_srnafrag.py inner_plot_fragment_ratio_norm "/path/to/norm_table.csv" "/path/to/sample_sheet.csv" "output_file_name.csv" "group1_name" "group2_name"
```

Note: The function assumes specific data structure in the provided normalized table and sample sheet. Ensure that the input files follow the expected format, and that necessary packages such as Pandas and SciPy are installed in your environment.

## `generate_blank_sample_sheet`

Generates a blank sample sheet based on the structure of a normalized table. The function reads the column names from the provided table, excluding specific columns (`new_id`, `original_id_set`, `outside_maps`), and writes them to a new CSV file with a blank `info` column.

### Parameters:
- `norm_table` (str): Path to the merged count CSV file.
- `outname` (str): Output file name for the blank sample sheet, with a ".csv" extension.

### Output:
- A CSV file containing the blank sample sheet with columns `sample` and `info`, with the `info` column left blank.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:

```
python analyze_srnafrag.py generate_blank_sample_sheet "/path/to/norm_table.csv" "output_file_name.csv"
```

## `generate_joined_sample_sheet`

Joins a normalized table with a sample sheet based on specified columns, and writes the result to a new CSV file. The function iterates through the samples in the normalized table and matches them with corresponding entries in the sample sheet, joining the relevant information into a new output file.

### Parameters:
- `norm_table` (str): Path to the merged count CSV file.
- `sample_sheet` (str): Path to the sample sheet CSV file containing sample information.
- `colname` (str): Name of the column in the sample sheet containing the attributes to join.
- `sampcol` (str): Name of the column in the sample sheet containing the sample identifiers to match with the normalized table.
- `outname` (str): Output file name for the joined sample sheet, with a ".csv" extension.

### Output:
- A CSV file containing the joined sample sheet with columns `sample` and `info`.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```bash
python analyze_srnafrag.py generate_joined_sample_sheet "/path/to/norm_table.csv" "/path/to/sample_sheet.csv" "colname" "sampcol" "output_file_name.csv"
```

Note: Ensure that the specified paths to the normalized table and sample sheet are correct, and that the column names specified are present in the corresponding CSV files. The function expects specific columns to be excluded in the normalized table (`new_id`, `original_id_set`, `outside_maps`), so the input files must adhere to this structure. 