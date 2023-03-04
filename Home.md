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

To do this, I chose to create the first endpoint first, which grabs the TOR node data from the web and parses it for use with the Flask app (running this data against our database of excluded ips to produce a list of ips to be handled by security teams).  

This endpoint is 




