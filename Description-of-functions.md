This IPEDS project uses a set of functions to compile IPEDS files. Below is a brief description of each function and its role within the larger project. 

### merge_IPEDS_data
This will be your favorite function of the project and is designed to generate your compiled longitudinal peer file with one line of code. This function takes **IPEDS_data_location** (the location of your specific survey folder containing "Data" and "Dictionary" files) and peer_UNITIDs (the list of UNITIDs from your peer file .csv) and returns a compiled file with your institutions of interest.

### acad_year
Function to assign academic (fiscal) year to IPEDS data file based on the survey type and filename. These assignments are manually managed based on knowledge of IPEDS data. Given a survey filename and type of survey (TABLE_TRIM), this function returns a 4 digit year that indicates the spring of the academic/fiscal year.

### add_values
This function adds value labels to longitudinal files where value labels exist. When value labels exist, they appear in the .xslx dictionary file on a sheet labeled "Frequencies". It takes as input a data table, valuesets table from the "Frequencies" sheet of a dictionary file, and a boolean over whether to ignore the size of the file. Large files may break the IPEDS compile function or cause it to run very slowly. For this reason, it is recommended that you include a peer file to subset the data needed.

### change_varnames_vartitles
This function changes the variable names to variables labels using the IPEDS dictionary file. the labels are more understandable and useful when trying to work with the data. 

### compile_IPEDS_survey
This wrapper functions uses the other component functions of this project. The function requires 4 inputs to create a compiled peer comparison data file.

1. **IPEDS_data_location_general** is the general filepath to general IPEDS data location. Within the general location are files for the specific survey files, each of which contains folder for "Data" and "Dictionary" subfolders with the data downloaded directly from IPEDS. 
1. **surveyFolder** is the specific survey you wish to compile. Combined with IPEDS_data_location_general, surveyFolder points to the specific "Data" and "Dictionary" folders that form the basis of the compiled longitudinal peer file.
1. **peer_df** is a .csv with UNITDs and Institution Names of your peer comparison group. It is recommended that you download your peer file from the IPEDS Data Center to ensure they appear in the correct format.
1. **ignore_size_warnings** is a boolean specifying whether or not to ignore the warning for extremely large files. By default, this is set to "False" and the function will stop if your omit a peer file and your data files are too large.

### compile_lookup_list
This function is used to compile lookup lists both for value labels and for valuesets from the "Frequencies" sheet of data dictionaries. It takes data from each year's dictionary file and compiles into a full list with all the data.

### IPEDS_peers_from_file


### lookup_unique
This function takes a lookup list generated using **compile_lookup_list** and **sheetName** to determine whether this is a the value labels or "frequencies" valuesets. The unique list will have one of each variable name or variable values by de-duplicating values that appear in multiple years.

### read_clean_data
This function reads in the IPEDS data file .csv and cleans it for use with the longitudinal merge. within merge_IPEDS_data, read_clean_data uses the filepath location of the desired "Data" folder, an index to the specific year of data, a dictionary list created using compile_lookup_list and lookup_unique, and a list of Peer UNITDs pulled from the peer data frame. Cleaning each year of data involves subsetting the data to include only the desired peer institutions, removing imputation columns, and adding columns to describe the specific IPEDS file and academic/fiscal year of the data, 

### replace_varname_ID
This function replaces variable names with variable IDs. On occasion, IPEDS has recycled variable names. For consistency and reliability, we have chosen to instead use variable IDs.

### table_from_file
This function identifies the survey based on the name of the first data file. To identify the table, we remove any "_RV" indicating that a data file has been revised, remove the ".csv" file type, and remove the years digits.