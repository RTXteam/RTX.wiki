## Things that need updating when rolling out a new KG2 version

Rebuild/edit and put copies in `/data/orangeboard/databases/KG2.X.X` on the server:

1. `config.json`
2. NodeSynonymizer (`node_synonymizer.sqlite`)
3. NGD database (`curie_to_pmids.sqlite`)
4. COHD database (`COHDdatabase_vX.X.db`)
5. Predict drug treats disease database (`GRAPH.sqlite`, `LogModel.pkl`)

Push to a branch (e.g., the `kg2-arax-integration` branch):

1. Newly generated KG2 allowed node_labels/predicate_triples/relationship_types CSVs [(here)](https://github.com/RTXteam/RTX/tree/master/code/ARAX/KnowledgeSources)
    * `cd RTX/code/ARAX/KnowledgeSources`
    * `python3 create_csv_of_kp_predicate_triples.py`
2. Any other code changes needed due to schema changes or the like in the new KG2 version
    * In particular, `expand` may need to be adjusted

Rebuild and deploy to a test neo4j instance:

1. kg2canonicalized

# Deployment Recipe

## All but final step at user *rt* on arax.ncats.io

## Database cache area
Outside container is /data/orangeboard/databases/KG2.3.4

Inside container is /mnt/data/orangeboard/databases/KG2.3.4

## Setup
INST=test

SRC=/mnt/data/orangeboard/databases/KG2.3.4

DST=/mnt/data/orangeboard/$INST/RTX

## Roll out code
cd $DST/code

git pull

## Copy config.json
cd $DST/code

cp -p $SRC/config.json .

## Link NodeSynonymizer
cd $DST/code/ARAX/NodeSynonymizer

rm node_synonymizer.sqlite

ln -s $SRC/node_synonymizer.sqlite

## Link NGD
cd $DST/code/ARAX/ARAXQuery/Overlay/ngd

rm curie_to_pmids.sqlite

ln -s $SRC/curie_to_pmids.sqlite

## Copy COHD
cd $DST/code/ARAX/KnowledgeSources/COHD_local/data

rm COHDdatabase_v*.db

ln -s $SRC/COHDdatabase_v*.db

## Copy Drug-Treats-Disease
cd $DST/code/ARAX/ARAXQuery/Overlay/predictor/retrain_data

rm GRAPH.sqlite LogModel.pkl

ln -s $SRC/GRAPH.sqlite

ln -s $SRC/LogModel.pkl

## Run tests
cd $DST/code/ARAX/test

pytest -v --durations=10

## Restart the service as user *root* inside container
INST=test

service RTX_OpenAPI_$INST restart

sleep 1

tail -f /tmp/RTX_OpenAPI_$INST.elog
