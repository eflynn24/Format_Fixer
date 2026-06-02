**Format Fixer**

Format Fixer is an R script designed to standardize and clean inconsistent text data in datasets. It combines manual lookup tables with fuzzy string matching to identify and correct formatting issues, misspellings, abbreviations, and other data entry inconsistencies.

**Features**

Cleans text by:

Converting to lowercase

Removing punctuation

Trimming whitespace

Standardizing spacing

Applies user-defined lookup tables for common errors and abbreviations

Uses fuzzy matching to detect and correct remaining misspellings

Standardizes categorical variables such as state names

Generates side-by-side comparisons of original and cleaned values

**Packages Used**

tidyverse

stringr

stringdist

**Workflow**

Load applicant data.

Inspect text fields for inconsistencies.

Clean and normalize text values.

Apply lookup-table corrections.

Perform fuzzy matching against valid reference values.

Export or review standardized results.

**Example Use Cases**

Standardizing state names

Cleaning city names

Correcting survey responses

Preparing data for analysis and reporting

Improving data quality in ETL pipelines
