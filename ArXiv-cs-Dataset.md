Contributors: Alberto Montero

# Structure of project
## arxiv-cs
Python project for the harvest of arXiv bulks.
* harvest.py: script that performs the harvest.
* utils.py: some utilities used mostly for processing and cleaning the dataset.

## data/clean
Folder containing:
* final clean dataset in json format compressed with gzip containing about 240K articles metadata from arxiv.
* sample of 100 records in csv format.

## images
Folder containing the presentation image.

## notebooks

### eda
Notebook with a very basic exploratory data analysis. We expect to create more notebooks in the future.

### experimental
Notebooks used while developing the project. They are sorted chronologically with respect the development process and have been used for testing core main functions of harvest.py.
Briefly:
* 01_get_oai_chunk.ipynb: performs a chunk request to OAI
* 02_parse_chunk.ipynb: mainly test the parse_chunk() function which transforms XML OAI responses into a list of dictionaries.
* 03_harvest_01.ipynb and 03_harvest_02.ipynb: test of harvest function.
* 04_raw2json.ipynb: test raw2json() function from utils.py which transform the compressed bulk text file into a compressed json file.
* 05_process.ipynb: move dataset from raw to processed, performing a minimal cleaning of text fields title and abstract. The function process_raw_df() can be found in utils.py
* 06_cleaning_dataset.ipynb: removes records from November, duplicates detected in title and abstract. Also we decided to remove authors attribute to save a bit of space and mainly because for text classification tasks we want to relay exclusively in text from title and abstracts, although authors might help in prediction. 

### image
Contains the notebook with which the presentation picture was generated.

