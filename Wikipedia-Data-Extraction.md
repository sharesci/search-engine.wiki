The English Wikipedia pages used for this project come in high volume.  The latest bz2 zip is about 15 GB and another 120 MB for the index file.  The dump used for the initial load came from https://dumps.wikimedia.org/enwiki/ using the multistream version.  This was preferable because with multistream, it is possible to get an article from the archive without unpacking the whole thing.  The utility used to extract the data was forked from Wikiforia (https://github.com/marcusklang/wikiforia).  There were several code changed necessary to get the data the was desired as well as getting the files in the correct formats and separated for later use.

To extract the data from the archive the following command was executed:

    # Plain text extraction of Wikipedia pages.  The output argument points to a directory in which
    # each article is contained in its own file.  The file name is named by the article ID which
    # will later correspond to the wiki_maping.csv for the bigram_indexer

    java -jar Wikiforia.jar -index ../wikipages/enwiki-latest-pages-articles-multistream-index.txt.bz2 -pages 
    ../wikipages/enwiki-latest-pages-articles-multistream.xml.bz2 --outputformat plain-text -o ../all_pages > pages.log

This would take in the archive and index file, and for this particular case it was using plain-text.  The plain-text modifications would extract only the text from the articles and remove any other markdown that was not needed.  The output directory would create sub-directories that each would contain files that were named by the article's page ID.  At the time of this extraction there were about 7.2 million articles.  

The plain text articles would then be fed into the bigram_indexer.py script in order to index the page contents.  Using a TF-IDF implementation, the data is stored in our PostgreSQL database. Importing this data is accomplished using the following command:

    python3 bigram_indexer --new-docs --type 5 -d ~/all_pages/files_# -m ~/page_mappings/wiki_mapping.csv

This script can be executed multiple times over different directories.  In this case, it would be ~/all_pages/files_0 ... files_n.  Another script which can execute the bigram_indexer.py over multiple processes is named parallel_indexer.sh