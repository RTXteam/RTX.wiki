This page describes the ARAX config and database download systems.

# Config files

There are two ARAX config files: `config_secrets.json` and `config_dbs.json`.

## `config_secrets.json`

This config file is auto-downloaded to machines running ARAX code (appx. every 24 hours, using the same auto-download system as the old `configv2.json`) from the 'master' copy on `araxconfig.rtx.ai` at `/home/araxconfig/config_secrets.json`.

This config file is meant to contain things that should never be checked into the repo or shared publicly (usernames/passwords, etc.).

In the event you want to override the 'master' `config_secrets.json`, simply create a local copy of `config_secrets.json`, rename it `config_secrets_local.json`, and edit its contents how you'd like. If a `config_secrets_local.json` is present it will always be used preferentially over `config_secrets.json`.

## `config_dbs.json`

This file lives in the RTX repo (at `RTX/code/config_dbs.json`). It essentially contains the paths for the 'master' copies of the various databases on `arax.ncats.io` that are auto-downloaded to machines running ARAX code (by `ARAX_database_manager.py`) as well as the current Plover and KG2pre/KG2c Neo4j endpoints.

**Note: Before pushing a change to `config_dbs.json`, ensure that any new databases pointed to have already been uploaded to `arax.ncats.io` in the proper KG2 directory as well as to the ITRB SFTP server!** If you point `config_dbs.json` to a database that does not exist in one of those two places, things will break.

# Uploading databases to ITRB's SFTP server

In addition to `arax.ncats.io`, all databases must be uploaded to ITRB's SFTP server, which is the instance ITRB's system downloads databases from.

ITRB controls users/access to the SFTP server (contact them if you need to gain access).

When uploading databases to the SFTP server, you need to upload not only the database file itself, but **also its md5 checksum**.

Below is a complete example showing how to upload a single database (in this case, 'curie_to_pmids_v1.0_KG2.7.6.sqlite') and its md5 checksum to ITRB's SFTP server.
```
ssh myuser@arax.ncats.io
cd /data/orangeboard/databases/KG2.7.6
sudo bash
md5sum curie_to_pmids_v1.0_KG2.7.6.sqlite > curie_to_pmids_v1.0_KG2.7.6.sqlite.md5
exit
sftp team-expander-myuser@sftp.transltr.io
cd databases/KG2.7.6
put curie_to_pmids_v1.0_KG2.7.6.sqlite
cd ../../md5_sums/KG2.7.6
put curie_to_pmids_v1.0_KG2.7.6.sqlite.md5
exit
```
You do not need to warn ITRB when deploying a new database; simply ensure that you have uploaded it and its md5 checksum to the SFTP server in the way shown above, and then push your code change to `config_dbs.json` that points to that new database. If your commit was to `master` it will trigger a rebuild of the ITRB ARAX CI instance (`arax.ci.transltr.io`); it would be wise to test this instance approximately 10 minutes after your commit to ensure it seems to be working properly. If it's not, post a message in the `devops-teamexpanderagent` channel in the Translator slack workspace and do `@Pouyan Ahmadi` and/or `@Ke Wang`.
