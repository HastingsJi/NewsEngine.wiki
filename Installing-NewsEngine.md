### Git clone this repo
`git clone https://github.com/HastingsJi/NewsEngine.git`
### Install dependencies
`cd ~/NewsEngine/web_server/client`

`npm install`

`cd ~/NewsEngine/web_server/server`

`npm install`

`cd ~/NewsEngine`

`pip3 install -r requirements.txt`

### Run the service 
Download and start the correct version mongodb depending on your OS 

then run `./news_pipeline_launcher.sh` to collect news and store them into database

Build the client side by running 
* `cd ~/NewsEngine/web_server/client`
* `npm run build`

Start the RPC_api service 
* `cd ~/NewsEngine/backend`
*  `python3 service.py`

Start the server by running 
* `cd ~/NewsEngine/web_server/server`
* `npm start`

By default, the server should be running at `localhost:3000`