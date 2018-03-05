# Schema for indexing

`document` - Contains information for each indexed document.
`term` - Contains the unique terms of all documents.
`gram` - Contains the grams for a document.  Either uni- or bi-grams.
`idf` - 
`tf` - Cross-reference table for a document and its terms/grams

When indexing a document, one row will be inserted into the document table.

# Table indexes

# Table Partitioning 

# Parallel Processing