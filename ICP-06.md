# ICP 6: Parallel Indexing : Solr and Lucene
## Overview 
Solr is highly reliable, scalable and fault tolerant, providing distributed indexing, replication and load-balanced querying, automated failover and recovery, centralized configuration and more. Solr powers the search and navigation features of many of the world's largest internet sites.

## Objectives


1.   Film Dataset
     Dataset: https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv

         ICP question: Execute any 5 queries on the given dataset 

2.   Books Dataset
     Dataset: https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv

         ICP question: Execute any 5 queries on the given dataset 


***
## 1.   Film Dataset

* solrctl instancedir --generate /tmp/films 

* gedit  /tmp/films/conf/schema.xml& 

   
   Add the following attributes to the schema.

   
`    <field name="id" type="string" indexed="true" stored="true" required="true" /> `

    `<field name="genre" type="text_general" indexed="true" stored="true" /> `

    `<field name="directed_by" type="text_general" indexed="true" stored="true" /> `

    `<field name="initial_release_date" type="text_general" indexed="true" stored="true" /> `

    `<field name="type" type="text_general" indexed="true" stored="true" /> `


* solrctl instancedir --create films  /tmp/films

* solrctl collection --create films

**How to load data using solr:**
1. Click on solr on the explorer
2. Select the dataset from the dropdown menu on the left side of the page.
3. Click on the Documents tab on the left side in the next page and select the csv file in the documents type
4. Copy and paste the content of the films in the document(s)
5. Submit document
6. Select the query icon on the left side of the page to create some queries on the data.

## Queries on Films Dataset
**Query 1:**

**Query 2:**

**Query 3:**

**Query 4:**

**Query 5:**

## 2.   Books Dataset

*  solrctl instancedir --generate /tmp/books 
*  gedit  /tmp/books/conf/schema.xml&  
   
   Add the following attributes to the schema.

`   <field name="series_t" type="text_general" indexed="true" stored="true"/>`

   `<field name="sequence_i" type="text_general" indexed="true" stored="true"/>`

   `<field name="genre_s" type="text_general" indexed="true" stored="true"/>`

*   solrctl instancedir --create books  /tmp/books
*   solrctl collection --create books

**How to load data using solr:**

   Please check out the previous section on Films Dataset.

## Queries on Books Dataset

**Query 1:**

**Query 2:**

**Query 3:**

**Query 4:**

**Query 5:**



## References:
http://www.lucenetutorial.com/lucene-vs-solr.html

https://lucene.apache.org/solr/

