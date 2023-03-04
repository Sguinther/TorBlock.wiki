Tor Blocker:
prompt:

The exercise: Docker, IP's, and API's; Oh my!

DOCUMENTATION:

The goal of this project is to provide a single dockerized Flask app that allows for easy viewing of TOR Node data grabbed from the web as well as providing a way to exclude certain IPs from that list. This provides elevated security for a company by providing a dataset of potentially malicious threat actors that could be used with a firewall to block connections to said addresses. 

I chose to do this project on a Ubuntu 22.04 vm, so the documentation will be for this OS.

To start, we need a structure for creating this application. I used Flask to start development:

- sudo apt-get install python3-pip
- sudo pip3 install flask

From here we have our framework and language downloaded on our machine. Now we need to create the flask app file:

Here is my final app - [torblock.py](https://github.com/Sguinther/TorBlock/blob/main/torblock.py)

In this file, I created a single page with a corresponding template that would host the data display and manipulation all in one place. 

These endpoint use the modules Flask, render_template, request, and redirect from flask as well as requests and sqlite3. 

To do this project, I chose to create the second endpoint first, which includes our database (sqlite3 for development purposes) and our data manipulation functions. This section of the project was built as follows:

1. install sqlite3 with pip3 install sqlite3
2. define database and tables to be used in conjunction with our flask app: in command line run `sqlite3 ip_addresses.db`. From here you can run this command to partition the database to handle our data: `CREATE TABLE IF NOT EXISTS ip_addr (id INTEGER PRIMARY KEY, ip_address TEXT)`
3. Write the functions to add and delete IPs from our defined exclusion list. The add function starts by connecting to our database file located in the same directory as our app (ip_addresses.db). The add function starts by connecting to our database, takes the posted data from our template (will cover later), checks to see if ip is already in the database, and if not it adds it using an executed query. The delete function simply connects to the database and deletes any entries where the posted data is found using almost the same exact syntax. 

Here is a snapshot of the second endpoint functions: 

![image](https://user-images.githubusercontent.com/65420134/222879902-43825f35-01ac-4975-a025-221c8658ca50.png)

The first endpoint had to be created second, which grabs the TOR node data from the web and parses it for use with the Flask app (running this data against our database of excluded ips to produce a list of ips to be handled by security teams).  

Here is a snapshot of the first endpoint function:

![image](https://user-images.githubusercontent.com/65420134/222879763-39c0e9a7-d2f7-4464-9fe8-6ec8749cc127.png)

1. define a connection to your database
2. Use requests to grab the Node data from the web - `response = requests.request("GET", *saved url variable*).text`. This function getTorIP then writes this data to a local file to save the data endpoint from infinite spam. This function then reads the data from our local file into a list of IPs as strings, reads the IPs from our database, and compares which ones are in both sources. If the IPs are found in both sources, then they are excluded from our final list of potentially malicious nodes that appears on the hosted app. The list of excluded IPs from our database and our list of potential threat actors are then returned from the function for later use. 

Our flask app then ties this all together by mapping our template "Home.html" to the data returned from these functions and then hosts this route on localhost port 5000: 

![image](https://user-images.githubusercontent.com/65420134/222880833-5c4aaf49-5f70-405b-968a-cc35cdaa71d8.png)

Our template is a basic html page that uses jinja2 syntax to map variables passed from flask into the page for dynamic presentation. 

Here is the template file:

- [Home.html](https://github.com/Sguinther/TorBlock/blob/main/templates/home.html)

From here we can run our app using `python3 torblock.py`. this hosts our local development app online for testing and viewing purposes. 

DOCKER:

To dynamically deploy this Flask app, we can use docker!

To do so, we must:
1. create a requirements.txt file with our dependencies in the directory of our project
2. create a dockerfile in order to build our container in the same directory
3. run the commands `sudo docker build -t torblock.py` and `sudo docker run -p 5000:5000 torblock` in order to create our container and start it.

This part takes some trial and error with making sure your requirements are satisfied correctly in the config files, once that is all sorted, your app will run!

PRODUCTION ENVIRONMENT:

In order to take this project over into a production environment, I would start by changing our database to a more robust and secure one such as postgresql. sqlite3 struggles to handle heavy loads, fails to scale at rates of other engines such as postgresql, and has low reliability due to lacking support of redundancy functionality, which makes it less than ideal for large operations.

I would also say that a production environment must also need a more secure hosting option, such as AWS hosting. 

Conclusion:

This project would provide a great proof of concept security tool for a company that could then get some extra love, care, and funding for further secure development and hosting. Thank you for reading!




