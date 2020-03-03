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

