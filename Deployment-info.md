# ARAX ARA Capacity and technology stack

The production ARAX server (API endpoint) `arax.ncats.io` is hosted in AWS EC2 on an instance of type `m5a.4xlarge` with 16 processors, 64 GiB of memory, a 32 GiB root filesystem, and a 1 TiB filesystem mounted as `/translator`. The host OS is Ubuntu 18.04 and it has the following software stack:
* Docker version 19.03.12 for containerization
* Nginx version 1.14.0 (OpenSSL 1.1.1) for TLS termination (proxying 443 to 8080). 
* sudo 1.8.21p2

ARAX runs within a Docker container `rtx1` (which maps host TCP port 8080 to within-container TCP port 80) that has Ubuntu 16.04 as the base image within the container, and that uses the following stack within the container (installed using `apt-get` unless otherwise indicated):
* Apache version 2.4.18 as the webserver
* Flask version 1.1.2 as WSGI web application framework
* OpenSSH version 7.2p2 (with OpenSSL 1.0.2g)
* python version 3.7.3 (we are using the system python, `/usr/bin/python`; see the [ARAX requirements file](https://github.com/RTXteam/RTX/blob/master/requirements.txt) for packages)
* mysql version 14.14 (Distrib 5.7.19)
* git version 2.7.4
* Neo4j version 3.2.6, Community Version (within the `rtx1` ARAX server container, Neo4j is a legacy dependency ; most Neo4j usage is via a Neo4j server `kg2canonicalized.rtx.ai` that is hosted separately from `arax.ncats.io`)
* For Neo4j, OpenJDK version 1.8.0_131
* OpenAPI version 3.0.1 for code generation of interface python classes for the API

# Moving ARAX to a new KG2 version

This process essentially consists of building a new KG2c and other downstream databases off of this new KG2 version and putting necessary files on arax.ncats.io at `/translator/data/orangeboard/databases/KG2.X.Y`.

#### Build a new KG2c from this KG2 version:

1. Build the new KG2c (will also build a node synonymizer) ([directions](https://github.com/RTXteam/RTX/tree/master/code/kg2/canonicalized#build-kg2canonicalized))
1. Host the new KG2c in Neo4j ([directions](https://github.com/RTXteam/RTX/tree/master/code/kg2/canonicalized#host-kg2canonicalized-in-neo4j))
1. Load it into plover as well ([directions](https://github.com/RTXteam/PloverDB#how-to-run))
1. Put copies of these files (output by the KG2c build) into the KG2.X.Y directory on arax.ncats.io:
    * `kg2c_meta_kg.json`
    * `kg2c.sqlite` (rename appropriately to something like `kg2c_v1.0_KG2.X.Y.sqlite`)
    * `node_synonymizer.sqlite` (rename appropriately to something like `node_synonymizer_v1.0_KG2.X.Y.sqlite`)
1. Start a new `configv2.json` that points to this new KG2c, plover, KG2c sqlite, and node synonymizer and put it in the KG2.X.Y directory

#### Rebuild other downstream databases and put copies in the `/translator/data/orangeboard/databases/KG2.X.Y` directory (host OS) on `arax.ncats.io`:

1. NGD database
1. COHD database
1. DTD model
1. DTD database

_Note: As databases are rebuilt, the new copy of `configv2.json` will need to be updated to point to their new paths._

#### Push any necessary code changes to a branch (e.g., `kg2-integration`):

1. Newly generated KG2/KG2c allowed node labels, predicate triples, and relationship types CSVs [(here)](https://github.com/RTXteam/RTX/tree/master/code/ARAX/KnowledgeSources)
    * `cd RTX/code/ARAX/KnowledgeSources`
    * `python3 create_csv_of_kp_predicate_triples.py`
2. Any other code changes needed due to schema changes or the like in the new KG2 version
    * In particular, `expand` may need to be adjusted
    * Whatever is needed to get the pytest suite passing :)

#### Test and roll out

Once everything is rebuilt/edited, test everything together in a single dev environment:
* Save the new `configv2.json` as `config_local.json` in your local `RTX/code` directory
    * This ensures that the new KG2c, plover, synonymizer, etc. will be used
* Run the pytest suite, including slow tests (`pytest -v --runslow`)

Once all is well and everyone is ready for this new KG2 version to be used by production:
1. Merge whatever branch was used into `master`
1. Roll `master` (and the new `configv2.json`) out to the KG2 API endpoint
1. Roll `master` (and the new `configv2.json`) out to ARAX production
1. Make the new `configv2.json` the 'master' config file by putting it on araxconfig.rtx.ai

# ARAX Deployment Recipe

All but the final step are to be executed within the `rtx1` docker container as user `rt`.
From the host OS, logging into the `rtx1` container and becoming user `rt` would entail:
```
sudo docker exec -it rtx1 bash -c "su - rt"
```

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

## Where are error log files?

- Apache2 logfile: inside the container, `/var/log/apache2/error.log`
- Python flask server logfile: inside the container, `/tmp/RTX_OpenAPI_XXXXXXXX.elog`, where instead of `XXXXXXXX`, substitute the deployment label like `production`, `test`, `legacy`, etc.

# KG2 KP 

## Capacity and technology stack

The KG2 KP runs in an AWS EC2 instance of type `r5a.4xlarge` with 100 GiB of storage, with an Ubuntu 18.04 AMI.
