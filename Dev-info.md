# Setting up for local dev work on ARAX

### 1. General set up

NOTE: Use **python 3.7**! (Other versions may result in errors.)

* Pull the repo
* Install all `requirements.txt`
* Generate ssh RSA key and give to another dev for authentication


### 2. Set up NodeSynonymizer (**Replaces KGNodeIndex**)

**How to build from scratch**:
```
git pull 
```

If your `NodeNameDescriptions` files are not already up to date (or you haven't created them yet), you should first do:
```
cd $RTX/data/KGmetadata
python3 dumpdata.py
```
(These pull down a lot of data over the network and take 10+ minutes depending on network speed)

Then build the NodeSynonymizer database:
(WARNING: The build process needs 25GB of free RAM to work! If that's not an option, or maybe it is faster anyway, see below about copying existing
database)
```
cd $RTX/code/ARAX/NodeSynonymizer
python3 sri_node_normalizer.py --build
python3 node_synonymizer.py --build --kg_name=both
python3 node_synonymizer.py --lookup=rickets --kg_name=KG2
```

**Alternatively, copy the database over**
```
scp ubuntu@arax.ncats.io:/data/orangeboard/databases/KG2.X.X/node_synonymizer.sqlite [your_root_path]/RTX/code/ARAX/NodeSynonymizer/
```
NOTE: If during a branch switch/merge/commit you get a complaint about `NodeNamesDescriptions_KGx.tsv` being an untracked files that would be overwritten, it is safe to delete `NodeNamesDescriptions.tsv`. After building the new NodeSynonymizer database, you will not need those files around any more.



### 3. Set up mySQL/RTXFeedback

First run this, if necessary:
```
sudo apt update
sudo apt install mysql-server
```

Then run the following:
```
sudo mysql
(or maybe something like `mysql -u root -p mysql` depending on your setup)
> CREATE USER 'rt'@'localhost' IDENTIFIED BY 'xxxxxxxxxxx';  # password in $RTX/code/config.json in your local working area
> CREATE DATABASE RTXFeedback;
> GRANT ALL PRIVILEGES ON * . * TO 'rt'@'localhost';
> exit;
cd ~\RTX\code\UI\Feedback
python3 reinitiatizeDatabase.py yes
```


# Setting up local UI (optional)

If you are running ARAX_query and friends on your local machine and are generating nice JSON, but you want to be able to visualize these JSON beasts through the UI, here's how you can do that (at least it worked for me on my Windows box):

Step 1) Install one more needed modules for CORS support
pip3 install flask_cors

Step 2) Pull the latest __main__.py from the demo branch
Need latest demo for code/UI/OpenAPI/python-flask-server/swagger_server/__main__.py

Step 3) Edit the rtx.js to point to your local machine (don't commit this to the repo!)
line 13 of code/UI/interactive/rtx.js should become:
var baseAPI = "http://localhost:5001/devED/";

Step 4) Start the Flask server (blocks this shell and runs until ^C)
cd code/UI/OpenAPI/python-flask-server
python3 -m swagger_server

Step 5) Point your web browser to the UI files on your local filesystem, something like:
file:///Repositories/GitHub/RTX/code/UI/interactive/index.html?m=2
(the m number is the message id that you want to view in the UI)

By changing the m number, you should be able to view the messages you are creating and storing via ARAQ_Query {make sure you don't have
return(store=false)
in your DSL otherwise there's no m number}

# For ARAX Developers: General software development guidelines

- Care should be taken that the code never just dies because then there is no feedback about the problem in the API/UI
- Use the response.error mechanism. Always set up a response object and always return it
    - `DEBUG`: Only something an ARAX team member would want to see
    - `INFO`: Something an API user might like to see to examine the steps behind the scenes. Good for innocuous assumptions.
    - `WARNING`: Something that an API user should sit up and notice. Good for assumptions with impact
    - `ERROR`: A failure that prevents fulfilling the request. Note that logging an error may not halt processing. Several can accumulate

General response paradigm:
- Major methods (not little helper ones that can't fail) and calls to different ARAX classes should always:
	- Instantiate a `Response()` object
	- Log with `response.debug`, `response.info`, `response.warning`, `response.error`
	- Place returned data objects in the `response.data` envelope (`dict`)
	- always return the `response` object
- Callers of major methods should call with `result = object.method()`
- Then immediately merge the new result into active response
- Then immediately check `result.status` to make sure it is `'OK'`, and if not, return response or take some other action for method call failure
- In your code, do not assume a particular location for the "current working directory". In general, try to use `os.path.abspath` to find
the location of `__FILE__` for your module and then construct a relative path to find other ARAX/RTX files/modules.

- The class may store the `Response` object as an object variable and sharing it among the methods that way (this may be convenient)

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

# Testing
Pytest tests are included at: `RTX/code/ARAX/test/`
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



