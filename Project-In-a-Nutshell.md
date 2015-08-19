Data Source: Pubmed (@Silvan is it OK to get them from here? http://www.ncbi.nlm.nih.gov/pmc/tools/ftp/).

Components:
- Named Entity Recognizer and maybe a Relationship Extractor (if we're hardcore)
- Ontologies for a few genes, proteins and relationships between them.
- Indexer and Search (which may or may not include a relationship searcher using some graph database)
- Internal API (to make the front end talk to the search engine, this could be just the Solr API or we could write our own and build it on top of Lucene?).
- Front End: USING OF COURSE LOTS OF JAVASCRIPT AND NODE JS (just trying to scare Silvan).

Libraries / Platforms:
- Indexing and Text Search: Solr (with Lucene) - Or just Lucene? TBD
- Ontologies: Scratch the UMLS, its too complex and they need people to register an account. I'd say let's try to find a bunch of owl and obo ontologies and use them for the POC.
- Graph Database: Neo4j
- Named Entity Recognition: We have to do some homework on this one.
- Relationship Extraction: We have to do more homework on this one.
- Internal API: We could just use solr (if the whole thing is simple enough) or use something like pysolr or build a whole new API directly on top of Lucene without Solr.
- Front End: Laravel (PHP) and Bootstrap (or something without javascript that looks good?).