## Things that need updating when rolling out a new KG2 version

Rebuild/edit and put copies in `/data/orangeboard/databases/KG2.X.X` on the server:

1. `config.json`
2. NodeSynonymizer (`node_synonymizer.sqlite`)
3. NGD database (`curie_to_pmids.sqlite`)
4. COHD database (`COHDdatabase_vX.X.db`)
5. Predict drug treats disease database (`GRAPH.sqlite`)

Push to the branch being used for integration (currently `kg2-arax-integration`):

1. Newly generated KG2 allowed node labels/predicate triples/relationship types CSVs [(here)](https://github.com/RTXteam/RTX/tree/master/code/ARAX/KnowledgeSources)
    * `cd RTX/code/ARAX/KnowledgeSources`
    * `python3 create_csv_of_kp_predicate_triples.py`
2. Any other code changes needed due to schema changes or the like in the new KG2 version

Rebuild and deploy to a test neo4j instance:

1. kg2canonicalized