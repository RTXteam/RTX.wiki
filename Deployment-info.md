## Steps for rolling out a new KG2 version to 'production'

1. Merge the `kg2-arax-integration` branch into `master`
2. Roll out `master` to the server
3. Edit the `KG2` slot in the master `config.json` on the server to point to the new KG2 endpoint
4. Rebuild the `NodeSynonymizer` on the server
5. Rebuild kg2canonicalized (using the new `NodeSynonymizer`)
6. Recreate the KG2 allowed node labels/predicate triples/relationship types CSVs [(here)](https://github.com/RTXteam/RTX/tree/master/code/ARAX/KnowledgeSources)
    * `cd RTX/code/ARAX/KnowledgeSources`
    * `python3 create_csv_of_kp_predicate_triples.py`
6. Try running the pytest suite (note that some tests using a local database like COHD/ngd may fail until step 7 is complete)
7. Rebuild and deploy any local databases that depend on KG2:
    * NGD database
    * COHD database?
    * Predict drug treats disease database?