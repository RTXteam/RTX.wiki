# Setting up mySQL and initializing for local dev work on ARAX
pull repo, install all `requirements.txt`, generate ssh RSA key, give to another dev for authentication.
```
sudo apt update
sudo apt install mysql-server
sudo mysql
> CREATE USER 'rt'@'localhost' IDENTIFIED BY 'xxxxxxxxxxx';  # password in the config.json file 
>  create database RTXFeedback;
> GRANT ALL PRIVILEGES ON * . * TO 'rt'@'localhost';
> exit;
cd ~\RTX\code\UI\Feedback
python3 reinitiatizeDatabase.py yes
cd ~\RTX\code\reasoningtool\kg-construction
python3 KGNodeIndex.py -b
```
# Setting up local UI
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