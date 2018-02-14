# Indexing Documents
When indexing documents using the bigram_indexer.py script the following parameters are necessary:
* `--new-docs` 
* `--type`  Primarily this is used for categorizing the type of document that is being indexed
* `-d` This is the path of the documents that are being indexed.  These should be in plain-text with the file name matching the ID of the document
* `-m` This is the location of the mapping file which contains a mapping between the external ID (i.e. MongoDB object ID) and the document's ID

The process that runs through each batch of documents in the incoming document's directory is as follows:
* Read the mapping file and the document IDs from the file names to create an in-memory map.
* Insert records into the documents table which contains the external ID of the document
* Read through each document and insert the terms into the term table--this will create a unique ID for each term
*
