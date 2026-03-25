# Table of contents
- [Coding guidelines](#coding-guidelines)
- [Setting up for local dev work on ARAX](#setting-up-for-local-dev-work-on-arax)
- [Setting up local UI](#setting-up-local-ui)
- [For ARAX Developers: General software development guidelines](#for-arax-developers--general-software-development-guidelines)
    + [Logging and response objects](#logging-and-response-objects)
      - [General response paradigm](#general-response-paradigm)
    + [Best practice dev workflow](#best-practice-dev-workflow)
    + [Other dev guidelines/rules](#other-dev-guidelines-rules)
- [Testing](#testing)
  * [ARAX Pytest suite](#arax-pytest-suite)
  * [Testing /asyncquery with a callback receiver](#testing--asyncquery-with-a-callback-receiver)
- [Different instances](#different-instances)
- [Config files](#config-files)
- [Branches and merging](#branches-and-merging)
  * [Which branches to commit to/merge into](#which-branches-to-commit-to-merge-into)
  * [How to merge branches](#how-to-merge-branches)
  * [Merging a specific commit (and its history) into another branch](#merging-a-specific-commit--and-its-history--into-another-branch)
- [Dealing with Pull Requests](#dealing-with-pull-requests)
- [Changing passwords](#changing-passwords)
  * [Neo4j pw in browser](#neo4j-pw-in-browser)
  * [Neo4j pw on command line](#neo4j-pw-on-command-line)
  * [mySQL Feedback database](#mysql-feedback-database)
- [Update Generic Terms Blocklist](#update-generic-terms-blocklist)
- [Old or infrequently used info](#old-or-infrequently-used-info)
  * [How to build the NodeSynonymizer](#how-to-build-the-nodesynonymizer)

# Coding guidelines
Please see the [coding guidelines](https://github.com/RTXteam/RTX/blob/master/code/coding-guidelines.md) for SOP's and general practices.

# Setting up for local dev work on ARAX

**WARNING: This section is likely obsolete. See instead: https://github.com/RTXteam/RTX/blob/master/notes/arax-maintenance-sop.md#preparing-your-local-dev-computer-to-maintain-arax**

NOTE: Use **python 3.9**! (Other versions may result in errors.) Some sort of python environment management tool may be your friend (e.g., [pyenv](https://pypi.org/project/pyenv/), [virtualenv](https://pypi.org/project/virtualenv/)).

1. Clone the RTX repo and navigate into it (`cd RTX`)
1. Run `pip install -r requirements.txt`
1. Run `pip install -r dev-requirements.txt` (to get code analysis tools like ruff, mypy, and pylint)
1. Give your public RSA key to another ARAX dev for authentication
    * If you don't have an RSA key already, you'll need to [generate one](https://www.ssh.com/academy/ssh/keygen)
    * The dev will need to put your public key on `araxconfig.rtx.ai` (under the `araxconfig` user) and `arax-databases.rtx.ai` (under the `rtxconfig` user).
    * A simple test to see if it has worked is to run `ssh rtxconfig@arax-databases.rtx.ai`
1. Navigate to `RTX/code/ARAX/test` and run `pytest -v`
    * Note that this triggers downloading of the necessary sqlite databases to your machine and can take over an hour depending on your internet connection. The databases take up about 200GB combined, so make sure you have that much space free on your machine! And also make sure your computer doesn't go to sleep while this step is running (otherwise some of the downloads may fail).
* On an MBP, you will have to comment out a bunch of code in `openai_server/__main__.py` that does the forking; use this code for `__main__.py` instead:
```
import sys
import os
import traceback
import json

sys.path.append(os.path.dirname(os.path.abspath(__file__)) +
                "/../../../../ARAX/ARAXQuery")
sys.path.append(os.path.dirname(os.path.abspath(__file__)) +
                "/../../../..")

from RTXConfiguration import RTXConfiguration
from ARAX_database_manager import ARAXDatabaseManager

def eprint(*args, **kwargs): print(*args, file=sys.stderr, **kwargs)

FLASK_DEFAULT_TCP_PORT = 8080

CONFIG_FILE = 'openapi_server/flask_config.json'

def main():
    rtx_config = RTXConfiguration()  # noqa: F841
    dbmanager = ARAXDatabaseManager(allow_downloads=True)
    try:
        eprint("Checking for complete databases")
        if dbmanager.check_versions():
            eprint("Databases incomplete; running update_databases")
            dbmanager.update_databases()
        else:
            eprint("Databases seem to be complete")
    except Exception as e:
        eprint(traceback.format_exc())
        raise e
    del dbmanager

    # Read any load configuration details for this instance
    try:
        with open(CONFIG_FILE, 'r') as infile:
            local_config = json.load(infile)
    except Exception:
        eprint(f"Error loading config file: {CONFIG_FILE}")
        local_config = {"port": FLASK_DEFAULT_TCP_PORT}

    import connexion
    import flask_cors
    import openapi_server.encoder
    app = connexion.App(__name__, specification_dir='./openapi/')

    app.app.json_encoder = openapi_server.encoder.JSONEncoder
    app.add_api('openapi.yaml',
                arguments={'title': 'ARAX Translator Reasoner'},
                pythonic_params=True)
    flask_cors.CORS(app.app)
    app.run(port=local_config['port'], threaded=True)
```

# Setting up databases
To set up your local development machine to run the ARAX pytest suite, you'll need to download
the database files from `arax-databases.rtx.ai` (logged in via `ssh` as remote user `rtxconfig`).
Put the database files in some directory on your local machine that you choose, which I will
call `DB_DIR`, with subdirectories like this: `DB_DIR/KG2.10.2`, `DB_DIR/KG2.10.0`, etc., since
in general not all database files are in the same remote "KG2" directory on `arax-databases.rtx.ai`.
Then, on your local development machine, `cd` to the directory immediately above the `RTX` root directory
for the project code, and run:
```
code/generate-db-symlinks.sh
```

# Setting up local UI

**NOTE: This section is slightly outdated, doesn't seem to work as is.. needs updating**

**WARNING: This section is likely obsolete. See instead: https://github.com/RTXteam/RTX/blob/master/notes/arax-maintenance-sop.md#preparing-your-local-dev-computer-to-maintain-arax**

If you are running ARAX_query and friends on your local machine and are generating nice JSON, but you want to be able to visualize these JSON beasts through the UI, here's how you can do that (at least it worked for me on my Windows box):

Step 1) Install one more needed modules for CORS support and make sure connexion[swagger-ui] are installed
```
pip3 install flask_cors
pip3 install connexion[swagger-ui]
```

Step 2) Add a custom endpoint destination:
```
cd code/UI/interactive
cp config.js.example config.js
edit config.js to contain:
   config.base    = 'http://localhost:5001/';
   config.baseAPI = config.base + "api/arax/v1.2";
```

Step 3) Start the Flask server (blocks this shell and runs until ^C)
```
cd code/UI/OpenAPI/python-flask-server
python3 -m openapi_server
```

Step 4) Point your web browser to the UI files on your local filesystem, something like:
```
file://G:/Repositories/GitHub/RTX/code/UI/interactive/index.html
```
or
```
file://G:/Repositories/GitHub/RTX/code/UI/interactive/index.html?r=1
```
(the r number is the response id that you want to view in the UI)

By changing the r number, you should be able to view the messages you are creating and storing via ARAQ_Query {make sure you don't have
return(store=false)
in your DSL otherwise there's no r number}
In theory launching queries from the GUI should work, too, but I haven't properly tested it.


# For ARAX Developers: General software development guidelines

### Logging and response objects

Care should be taken that the code never just dies because then there is no feedback about the problem in the API/UI. Use the `ARAXResponse.error` mechanism to log informative messages throughout your code (see below section for more details):
- `DEBUG`: Only something an ARAX team member would want to see
- `INFO`: Something an API user might like to see to examine the steps behind the scenes. Good for innocuous assumptions.
- `WARNING`: Something that an API user should sit up and notice. Good for assumptions with impact
- `ERROR`: A failure that prevents fulfilling the request. Note that logging an error may not halt processing. Several can accumulate. If you need processing to terminate, either `return` or `raise` an `Exception` depending on where this error occurs.

#### General response paradigm

An `ARAXResponse` object is passed into each ARAX module's `apply()` method; among many things, this object serves as ARAX's log. You may either use this same response object throughout your module by passing it to different methods/classes as needed OR you may instantiate new response objects and then merge them with the response object that is ultimately returned from the module's `apply()` method.
- Major methods (not little helper ones that can't fail) and calls to different ARAX classes should always:
        - Either instantiate a new `ARAXResponse` object or take one as an input parameter
	- Log with `response.debug`, `response.info`, `response.warning`, and `response.error`
	- Place returned data objects in the `response.data` envelope (`dict`)
        - Return that response object
- Callers of major methods should call with `result = object.method()`
- Then immediately merge the new result into the active response (if they are separate response objects)
- Then immediately check `result.status` to make sure it is `'OK'`, and if not, return response or take some other action for method call failure
- The class may store the `Response` object as an object variable and sharing it among the methods that way (this may be convenient)

### Best practice dev workflow

We generally manage all work (bug fixes, features, and enhancements) via **GitHub issues**. The general workflow for working on a GitHub issue is as follows:
1. Create a branch for your issue (typically off of the `master` branch, but possibly another branch depending on your particular issue)
1. Implement the necessary code changes for your issue in your branch
    - Ensure your commit messages are under 70 characters and **always reference the issue in your commit** (e.g., with '#1000', if your issue number was 1000)
    - It is generally ok to push commits to your branch that leave the system in a broken state, unless the branch is shared with other devs who do not expect the system to be broken (but you should never push breaking changes to `master`!)
1. If you are working on this issue for an extended period of time you will likely want to periodically merge `master` (or whatever your parent branch was) into your branch (see section on Branches and Merging)
1. It can be a good idea to add one or more pytests (see the Testing section) that test out your fix/changes, but please ensure the test completes speedily (within ~10 seconds) or mark it with `@pytest.mark.slow`!
1. Once you believe you are done implementing changes, merge `master` into your branch and run the ARAX Pytest suite
1. If any tests are failing, you need to figure out why and address those
1. Once all tests are passing, you can make a Pull Request to merge your branch into `master` (or whatever your parent branch was)
    - Be sure to reference the issue from your PR (same way as in commit messages)
    - Once you become more experienced you may omit creating a PR and instead directly merge your branch into `master`
1. Once your PR is merged, please delete your branch (assuming you aren't using it for any other issues)
1. Within about 10 minutes after your code is merged to `master`, it should be live on `arax.ci.transltr.io` (thanks to ITRB's auto-deployment)
1. **Verify that your changes are working as expected on arax.ci.transltr.io!**
1. After that, post a message in the GitHub issue letting whoever submitted the issue know that the changes are complete (and ideally provide a link to an example response demonstrating the changes, like https://arax.ci.transltr.io/?r=317043)
1. If the person who submitted the issue is satisfied, the issue can be closed

### Other dev guidelines/rules

- In your code, do not assume a particular location for the "current working directory". In general, try to use `os.path.abspath` to find
the location of `__FILE__` for your module and then construct a relative path to find other ARAX/RTX files/modules.
- Always run the ARAX Pytest suite before pushing to `master`; do not push your changes to `master` if any pytests are failing!
- Strive to adhere to [PEP8](https://peps.python.org/pep-0008/) style in your Python code.


# Testing

## ARAX Pytest suite

The ARAX Pytest suite lives at: `RTX/code/ARAX/test/`. The [README in that directory](https://github.com/RTXteam/RTX/tree/master/code/ARAX/test) provides details on how to use the test suite, but some examples are provided below as well.

Note that running pytests automatically triggers updating of your databases and KP info cache (as needed), so you do not need to run those update processes manually.

To run all tests, `cd` to that folder and run
```
pytest -v .
```
To run the tests in a specific file
```
pytest -v <file.py>
```
To run a specific test:
```
pytest -v <file.py> -k <a test like test_example_3>
```
To run the slow tests:
```
pytest -v --runslow
```
To run the 'external' tests:
```
pytest -v --runexternal
```
To run **all** tests:
```
pytest -v --runslow --runexternal
```

## Testing /asyncquery with a callback receiver

The /asyncquery endpoint is a bit hard to test because you need to have a callback receiver that is
Internet accessible or accessible to ARAX. There is a crude callback receiver available on ARAX itself.

How to use such a system is documented here: https://github.com/RTXteam/RTX/issues/1756


# Different instances

1. "our" prod: [arax.ncats.io](https://arax.ncats.io/)
1. "our" test: [arax.ncats.io/test](https://arax.ncats.io/test)
1. "our" beta: [arax.ncats.io/beta](https://arax.ncats.io/beta)
1. ITRB production: [arax.transltr.io](https://arax.transltr.io/)
1. ITRB test: [arax.test.transltr.io](https://arax.test.transltr.io/)
1. ITRB CI/staging: [arax.ci.transltr.io](https://arax.ci.transltr.io/)

See also [this google doc](https://docs.google.com/spreadsheets/d/1eC3GrRW6gw5zn7XKjvaHD9KCulO-GqEaTJ3mG6PgOOY/edit?usp=sharing) with all endpoints and the branches they run.

The Jenkins dashboard for ITRB builds is here: https://deploy.transltr.io/.


# Config files

ARAX has one config file that does not live in the RTX repo; it is called `config_secrets.json`. The 'master copy' of this file lives on `araxconfig@araxconfig.rtx.ai` at `/home/araxconfig/config_secrets.json`. ARAX developers' public RSA keys need to be listed in `authorized_keys` on this instance; this allows `config_secrets.json` to be automatically downloaded to their machine when queries are run (it auto-refreshes every 24 hours).

If desired, you may override `config_secrets.json` by creating a (local) copy of it at `RTX/code/config_secrets_local.json`, which you can tweak to contain whatever usernames/passwords you need. If a `config_secrets_local.json` file is present, it will always be used instead of the regular `config_secrets.json`.

**NOTE: You should never push `config_secrets.json` or share its contents in a public space! (i.e., beyond our team)**

The ARAX database config file lives in the RTX repo at `RTX/code/config_dbs.json`. This file specifies which versions of our various databases should be used. The `ARAXDatabaseManager` automatically takes care of downloading/removing databases from developers' machines as needed, according to what is specified in `config_dbs.json`.


# Branches and merging

## Which branches to commit to/merge into
1. `production` and `itrb-test` should not be committed to, save for ITRB-specific changes
2. `master` is to be merged into `production` and/or `itrb-test`, _not_ the other way around

## How to merge branches
To merge `master` into `mybranch` (replace with your own branch name), do the following:
```
git checkout master
git pull origin master
git checkout mybranch
git pull origin mybranch
git merge --no-ff origin/master
[if any merge conflicts: fix them and commit]
git push origin mybranch
```
To merge `mybranch` into `master`, do the following:

WARNING: **Be very careful when merging anything into `master`!** Be sure your changes are fully tested and **always first merge `master` into your branch** and test before doing this.
```
git checkout mybranch
git pull origin mybranch
git checkout master
git pull origin master
git merge --no-ff origin/mybranch
[if any merge conflicts: fix them and commit]
git push origin master
```

## Merging a specific commit (and its history) into another branch
See [this gist](https://gist.github.com/dkoslicki/8830942a85d8ccf4f99da356fd5462c7)


# Dealing with Pull Requests

1. Install `gh` via [these directions](https://github.com/cli/cli#installation).
2. Check out the PR locally `gh pr checkout <PR number>`
3. Edit, check, commit, etc.
4. If everything looks good:
    1. `git branch` to see what `<branch name>` you are on
    1. `git checkout master` switch to master branch
    1. `git pull origin master` to make sure master is up to date
    1. `git checkout <branch name>` switch back to PR branch
    2. `git merge --no-ff origin/master` merge master into PR
    3. Fix any merge conflicts
    4. `git checkout master` switch to master
    5. `git merge --no-ff origin/<branch name>` to merge PR to master

To switch back to master: `git checkout master`


# Changing passwords

## Neo4j pw in browser
```
:server change-password
```

## Neo4j pw on command line
1. `sudo service neo4j stop`
2. `sudo rm -rf /var/lib/neo4j/data/dbms`
3. `sudo -u neo4j neo4j-admin set-initial-password PASSWORD`
4. `sudo service neo4j start`

## mySQL Feedback database
```bash
$sudo mysql
>GRANT ALL ON RTXFeedback.* TO "rt"@"localhost" IDENTIFIED BY 'PASSWORD';
```
If rejected use:
```bash
$sudo mysql
>set password for 'rt'@'localhost'='PASSWORD';
```
# Update Generic Terms Blocklist
To blocklist is stored in the [general_concepts.json](https://github.com/RTXteam/RTX/blob/master/code/ARAX/KnowledgeSources/general_concepts.json). 
Here, there are two ways of filtering out generic concepts
* **Specifying Curies:**
 In the `curie` section, add the curies you want to filter out in **lower case** to the list. It is not necessary to specify equivalent curies as they get filtered out too.
* **Specifying terms:**
 In the `synonyms` section, add the terms to the list you want to filter out to the list. This can be specified either as a string; for example `congenital` . These terms provided can be case insensitive. A node gets filtered out if its name or any of its synonyms(specified in the Node attributes) match with an item in this list.
In the `patterns` section,  a valid python regular expression such as  `pharmacolog.*` can be added and a node gets filtered out if its name or any of its synonyms(specified in the Node attributes) match with an item in this list.
# Old or infrequently used info

## How to build the NodeSynonymizer

*Note: The synonymizer should be automatically downloaded into your dev environment upon running the pytest suite (or `ARAX_database_manager.py`). But if you need to build one yourself for some reason, this explains how to do so.*

See the "Build the synonymizer" instructions [here](https://github.com/RTXteam/RTX/tree/master/code/kg2c#recommended-steps).

# How to generate the OpenAPI model classes

Once you have installed the `requirements.txt` into your python virtualenv and activated your virtualenv, you should have the `openapi-generator-cli` command in your path already. Then `cd` into `RTX/code/UI/OpenAPI` and run:
```
openapi-generator-cli generate -i python-flask-server/openapi_server/openapi/openapi.yaml \
                               -g python-flask \
                               -o python-flask-server \
                               --global-property models,apis
```
