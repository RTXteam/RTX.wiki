## Things that need updating when rolling out a new KG2 version

Rebuild/edit and put copies in `/data/orangeboard/databases/KG2.X.X` on the server:

1. `config.json`
2. `NodeNamesDescriptions_KG2.tsv` (generate with `python3 dumpdata.py`)
3. NodeSynonymizer (`node_synonymizer.sqlite`)
4. NGD database (`curie_to_pmids.sqlite`)
5. COHD database (`COHDdatabase_vX.X.db`)
6. predict drug treats disease database (`GRAPH.sqlite`)

Rebuild and push to the branch being used for integration (currently `kg2-arax-integration`):

1. KG2 allowed node labels/predicate triples/relationship types CSVs [(here)](https://github.com/RTXteam/RTX/tree/master/code/ARAX/KnowledgeSources)
    * `cd RTX/code/ARAX/KnowledgeSources`
    * `python3 create_csv_of_kp_predicate_triples.py`
2. any other code changes needed due to schema changes or the like in the new KG2 version

Rebuild and deploy to a test neo4j instance:

1. kg2canonicalized