<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Config files](#config-files)
   * [`flask_config.json`](#flask_configjson)
   * [`config_secrets.json`](#config_secretsjson)
   * [`config_dbs.json`](#config_dbsjson)
   * [Overriding maturity and Plover/KG2 URL](#overriding-maturity-and-ploverkg2-url)
- [Steps when updating a database](#steps-when-updating-a-database)
- [Uploading databases to ITRB's SFTP server](#uploading-databases-to-itrbs-sftp-server)
      + [Steps for a single database](#steps-for-a-single-database)
      + [Steps for all databases at once](#steps-for-all-databases-at-once)
- [AIDE](#aide)
- [RTX-KG2 artifacts](#rtx-kg2-artifacts)

<!-- TOC end -->

<!-- TOC --><a name="config-files"></a>
# Config files

There are two ARAX config files: `config_secrets.json` and `config_dbs.json`.

<!-- TOC --><a name="flask_configjson"></a>
## `flask_config.json`
ARAX's Flask server at start-up loads a JSON config file
`RTX/code/UI/OpenAPI/python-flask-server/openapi_server/flask_config.json`.
If the file doesn't exist, then an empty JSON object `{}` is used in the place
of the object (i.e., python dictionary) that would have been loaded from the config 
file. So the file does not have to be present, and ARAX gracefully handles the
absence of the file as explained above 
(but if the file has malformed JSON, or is present but 
unreadable, then ARAX will raise and exception and not continue with startup
of the Flask server). There are no required entries in the config file; it
can in principle be a pair of curly braces with nothing in between them (which
should be equivalent to the case where there is no `flask_config.json` file present).
On ARAX running on ITRB CI, there is no `flask_config.json` file present, and thus, the 
default configuration settings are used. 

In the `flask_config.json` file's JSON object, the allowed entries are:
- `port`: data type is a number (specifically, an integer). If not specified in the config 
file, ARAX `__main__.py` uses a default value of 5000. This controls the TCP port number
on which the Flask server listens. Must correspond to a valid and available TCP port number.
On a Linux development machine, you can use the default probably; on a macOS development
machine, use 5001. Various `arax.ncats.io` devareas use different ports, such as 
5003 for `/beta`.
- `check_databases`: data type is boolean. If not specified in the config file, ARAX
`__main__.py` uses a default value of `true`. Controls whether or not ARAX will, at startup,
instantiate the `ARAXDatabaseManager` object and use that object to check for whether any
databases are missing (and if any are missing, download them from `arax-databases.rtx.ai`).
All of these things are done together, or not at all, and controlled by this Boolean flag.
On a development machine, you would specifically set `check_databases: false`.
- `run_background_tasker`: data type is boolean. If not specified in the config file, ARAX
`__main__.py` uses a default value of `true`. Controls whether or not ARAX will, at startup,
fork, and in the child process, exec the ARAX "background tasker" (which will be a python
process that has an instance of `ARAXBackgroundTasker` running the instance method 
`run_tasks`). On a development machine, you would normally set `run_background_tasker: false`.
- `query_fork_mode`: data type is boolean. If not specified in the config file, ARAX
`__main__.py` uses a default value of `true`. Controls whether or not ARAX will, when the
`/query` API command is run, (i.e., in `query_controller.py`), 
fork and in the child process exec a python process running
`run_query_dict_in_child_process`. The `/query` parent process and child process communicate
over a Unix pipe, by which the child process streams updates (HTTP events) to the parent process.
- `child_process_rlimit`: data type is number (specifically, an integer number of bytes). 
If not specified in the config file, ARAX `__main__.py` uses a default value of 34359738368 
(corresponding to 32 GiB). This option is silently ignored by `query_controller.py` if
`query_fork_mode` is `false` (though it is kind of nonsensical to
specify `child_process_rlimit` and `query_fork_mode = true`, so don't assume
that combination will always be allowed in the `flask_config.json` file). 
If `query_fork_mode` is `true`, in `query_controller.py`, in the parent process,
the child process's `RLIMIT_AS` limit will be set to the value specified by
the `child_process_rlimit` config variable (or its default value). This
config option is ignored (with a warning printed to `stderr`) if specified
on a macOS platform, since we have empirically determined that specifying
a child process's `RLIMIT_AS` limit in python3.12 on macOS does not work, and in fact,
always raises a python `ValueError`.  

<!-- TOC --><a name="config_secretsjson"></a>
## `config_secrets.json`

This config file is auto-downloaded to machines running ARAX code (appx. every 24 hours, using the same auto-download system as the old `configv2.json`) from the 'master' copy on `araxconfig.rtx.ai` at `/home/araxconfig/config_secrets.json`.

This config file is meant to contain things that should never be checked into the repo or shared publicly (usernames/passwords, etc.).

In the event you want to override the 'master' `config_secrets.json`, simply create a local copy of `config_secrets.json`, rename it `config_secrets_local.json`, and edit its contents how you'd like. If a `config_secrets_local.json` is present it will always be used preferentially over `config_secrets.json`.

<!-- TOC --><a name="config_dbsjson"></a>
## `config_dbs.json`

This file lives in the RTX repo (at `RTX/code/config_dbs.json`). It essentially contains the paths for the 'master' copies of the various databases on `arax-databases.rtx.ai` (user name: `rtxconfig`) that are auto-downloaded to machines running ARAX code (by `ARAX_database_manager.py`), as well as the paths of the current KG2pre/KG2c Neo4j endpoints.

**NOTE**: The root of the paths in `config_dbs.json` (i.e., `/translator/data/orangeboard/databases/`) is not the current root path for databases on `arax-databases.rtx.ai` (which is actually `/home/rtxconfig/`); they are legacy paths from our old database storage location. ITRB could not adjust their scripts to work with the new root paths when we moved to `arax-databases.rtx.ai`, so we left those root paths as they were in `config_dbs.json`, and instead `RTXConfiguration` maps from the old root paths to the current root paths as appropriate. It's silly, but it works. When you upload a database to `arax-databases.rtx.ai`, just put it under the proper KG2 directory (e.g., `/home/rtxconfig/KG2.8.0`).

**Note: Before pushing a change to `config_dbs.json` in `master`, ensure that any new databases pointed to have already been uploaded to `arax-databases.rtx.ai` in the proper KG2 directory as well as to the ITRB SFTP server!** If you point `config_dbs.json` (in the `master` branch) to a database that does not exist in **both** of those two places, things will break. 

**When updating a database, follow the steps in the section [Steps when updating a database](#steps-when-updating-a-database) to ensure nothing breaks!**

<!-- TOC --><a name="overriding-maturity-and-ploverkg2-url"></a>
## Overriding maturity and Plover/KG2 URL

`RTXConfiguration` dynamically determines a machine's 'maturity' (based on current branch and/or instance/domain name), which is used to select which Plover KG2 URLs to use. But it also provides a mechanism for **overriding** that maturity. If, for example, you wanted your own machine to run as 'production' maturity, simply create a local one-line file called `maturity_override.txt` that contains that maturity:
```
echo "production" > RTX/code/maturity_override.txt
```
Remember to delete your local override file after you're done!

By default, ARAX will determine the correct URL to use for querying KG2 (hosted in Plover2.0) by looking at KG2's SmartAPI registration. If, however, you want ARAX to use a _different_ KG2 URL (e.g., you're working on rolling out a new KG2 version), you can force ARAX to use a certain KG2 URL by putting it in the `plover_url_override` slot in `RTX/code/config_dbs.json`. So, for instance, that line in `config_dbs.json` might look like this:
```
   "plover_url_override": "https://kg2cplover.rtx.ai:9990",
```
When you're done, be sure to set the `plover_url_override` slot back to `null`.


<!-- TOC --><a name="steps-when-updating-a-database"></a>
# Steps when updating a database

When you need to update one of the auto-downloaded databases listed in `config_dbs.json`, whether for a new KG2 version or for any other reason, follow these steps (order is important!):

1. Make sure to give the new/updated database a new (unique) name (e.g., bump v1.0 --> v1.1, or KG2.X.1 --> KG2.X.2, as appropriate)
1. Locally or in the branch you're working in (if applicable), update `config_dbs.json` to refer to the new database name
1. Test the new database locally
   1. This includes running the ARAX pytest suite! Make sure you didn't break any tests.
1. If all tests pass, upload the database to `arax-databases.rtx.ai` under the proper KG2 directory (e.g., `/home/rtxconfig/KG2.8.0`)
   1. Before uploading, ensure there is enough free disk space on `arax-databases.rtx.ai` (e.g., using `df -h`)
1. Copy the database from `arax-databases.rtx.ai` to `arax.ncats.io`:
   1. First ensure there is enough free disk space on `arax.ncats.io`
   1. Then run these commands:
      1. `scp youruser@arax.ncats.io`
      1. `cd ../../data/orangeboard/databases/KG2.X.Y`
      1. `scp rtxconfig@arax-databases.rtx.ai:/home/rtxconfig/KG2.X.Y/my_database_v1.1_KG2.X.Y.sqlite .`
1. Follow the steps in the section [Uploading databases to ITRB's SFTP server](#uploading-databases-to-itrbs-sftp-server) to upload the new database and its md5sum to the ITRB SFTP server
1. Update `config_dbs.json` in `master` to point to the new database.
   1. If you're working in a branch, merge your branch into `master` at this point; this should carry your previous change to `config_dbs.json` into `master`.
   1. This should trigger an auto-deployment to ITRB's Staging instances, which should already have access to the new database thanks to Step 6.
1. At this point it's safe for `master` to be rolled out to `arax.ncats.io`.
   1. It's generally a good idea to run the DatabaseManger when doing so, but it shouldn't be required.
1. Download the new database to `cicd.rtx.ai` (automatic downloads to that instance don't currently work quite right), via these steps:
   1. `ssh ubuntu@cicd.rtx.ai`
   1. `cd RTX/`
   1. `git pull origin master`
   1. `python3 code/ARAX/ARAXQuery/ARAX_database_manager.py --mnt --skip-if-exists --remove_unused`
   1. Note: You can do this step either before or after Step 8. Prior to completing this step, commits may show as 'Failing' in GitHub.



<!-- TOC --><a name="uploading-databases-to-itrbs-sftp-server"></a>
# Uploading databases to ITRB's SFTP server

In addition to `arax-databases.rtx.ai`, all databases must be uploaded to ITRB's SFTP server, which is the instance ITRB's system downloads databases from.

ITRB manages users for the SFTP server (contact them if you need to gain access).

When uploading databases to the SFTP server, you need to upload not only the database file itself, but **also its md5 checksum**.

<!-- TOC --><a name="steps-for-a-single-database"></a>
### Steps for a single database
Below is a complete example showing how to upload a single database (in this case, `curie_to_pmids_v1.0_KG2.7.6.sqlite`) and its md5 checksum to ITRB's SFTP server:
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

<!-- TOC --><a name="steps-for-all-databases-at-once"></a>
### Steps for all databases at once
Generally it's easier to upload all the new databases for a new KG2 version to the SFTP server in one batch. Below is an example of doing so for the KG2.8.0 databases:
```
# First upload all database files to the SFTP server
ssh arax.ncats.io
cd /data/orangeboard/databases/KG2.8.0
sftp team-expander-[myuser]@sftp.transltr.io
cd databases
mkdir KG2.8.0
cd KG2.8.0
put *2.8.0*
exit

# Then create their md5 checksums and upload those as well
sudo bash
mkdir md5_sums
chmod 777 md5_sums
exit
for file in *2.8.0*; do md5sum ${file} > md5_sums/${file}.md5; done
cd md5_sums
sftp team-expander-[myuser]@sftp.transltr.io
cd md5_sums
mkdir KG2.8.0
cd KG2.8.0        <------ IMPORTANT. Missed last time for 2.9.0
put *2.8.0*
exit
```
You do not need to warn ITRB when deploying a new database; simply ensure that you have uploaded it and its md5 checksum to the SFTP server in the way shown above, and then push your code change to `config_dbs.json` that points to that new database. If your commit was to `master` it will trigger a rebuild of the ITRB ARAX CI instance (`arax.ci.transltr.io`); it would be wise to test this instance to ensure it seems to be working properly. Note that if your commit involved pointing to a new database in `config_dbs.json`, **you may need to wait up to around an hour** to test the instance since it will take the system a while to download the new database(s) while it's rebuilding. If the system isn't working after said timeframe, post a message in the `devops-teamexpanderagent` channel in the Translator slack workspace and 'at' `@Pouyan Ahmadi`.

<!-- TOC --><a name="aide"></a>
# AIDE
We recommend exempting the main filesystem for ARAX files from AIDE, the Advanced Intrusion Detection System. On `arax.ncats.io`, this means the `/translator` filesystem (on the host OS). This can be done by adding the following line to `/etc/aide/aide.conf` in the host OS:
```
!/translator
```

<!-- TOC --><a name="rtx-kg2-artifacts"></a>
# RTX-KG2 artifacts
You can find build artifacts (nodes, edges, etc.) at: [https://rtx-kg2-public.s3.us-west-2.amazonaws.com/index.html](https://rtx-kg2-public.s3.us-west-2.amazonaws.com/index.html)