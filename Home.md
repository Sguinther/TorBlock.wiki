Tor Blocker:
prompt:

The exercise: Docker, IP's, and API's; Oh my!

Due to the wide variety of technologies that we use at SpaceX we believe that every member of the InfoSec Team should have basic knowledge of programming, networking, infrastructure development and databases.

Challenge Objective: SpaceX’s security team needs to have a system to obtain malicious IPs in order to block them. You need to develop an application that allows us to obtain a list of Tor network IPs (https://www.torproject.org/) from different external sources and present them in a way that allows us to programmatically parse/ingest them. Additionally, this application must have the functionality of EXCLUDING certain IPs from the list that gets returned.

Specifically, you should develop an API (preferably REST but we leave that up to you) that implements the following endpoints:

Endpoint 1: A GET endpoint that returns IPs obtained from the external sources EXCLUDING those found in the database added via Endpoint 2
https://udger.com/resources/ip-list/tor_exit_node
https://www.dan.me.uk/tornodes
Endpoint 2: A POST endpoint that receives an IP and adds it to a database which contains all the IPs that we DO NOT want to appear in the output Endpoint 1
The database to be used is left as a choice to the developer (you). The developed application must run in a Docker container.

Deliverables:

Zip file containing all of the code and Dockerfile/docker-compose.yml file
API Documentation and instructions on how to run the full application in production and in development.

DOCUMENTATION:

To start, we need a structure for creating this application. I used Flask to start development:


