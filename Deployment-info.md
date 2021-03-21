# Moving ARAX to a new KG2 version

#### Rebuild or edit and put copies in `/translator/data/orangeboard/databases/KG2.X.Y` on the server:

1. `configv2.json` (should point to the new KG2)
1. NodeSynonymizer
1. NGD database
1. COHD database
1. DTD model
1. DTD database

_Note: As databases are rebuilt, the new copy of `configv2.json` will need to be updated to point to their new paths._

#### Build a new KG2c from the new KG2:
* This must be done after items 1 and 2 above are done, but before items 3+ can be done
* Update the new copy of `configv2.json` to point to this new KG2c

#### Push to a branch (e.g., the `kg2-arax-integration` branch):

1. Newly generated KG2/KG2c allowed node labels, predicate triples, and relationship types CSVs [(here)](https://github.com/RTXteam/RTX/tree/master/code/ARAX/KnowledgeSources)
    * `cd RTX/code/ARAX/KnowledgeSources`
    * `python3 create_csv_of_kp_predicate_triples.py`
2. Any other code changes needed due to schema changes or the like in the new KG2 version
    * In particular, `expand` may need to be adjusted
    * Whatever is needed to get the pytest suite passing :)

#### Test and roll out

Once everything is rebuilt/edited, test everything together in a single dev environment. Once all is well:
1. Merge whatever branch was used into `master`
2. Roll `master` (and the new `configv2.json`) out to the KG2 API endpoint
3. Roll `master` (and the new `configv2.json`) out to ARAX production

# ARAX Deployment Recipe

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
