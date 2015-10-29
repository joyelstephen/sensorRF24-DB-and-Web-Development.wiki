Welcome to the sensorRF24-DB-and-Web-Development wiki!
# Abstract - What is the Project?



#Introduction

Based on SensorRF24 project (https://github.com/rickii/SensorRF24/wiki/What-is-this-project) our aim is to develop the server-side back-end for the sensor network. Some of the main tasks that are to be addressed are: 
+ Diverting traffic to the UNE based servers(turing) to receive the data and store in the database
+ Development of Database Management System (DBMS) (Postgres)to store data.
+ Front-end web applications for users to log in and retrieve data and add sensor nodes. 



#Database and Front End Application Development Overview

<<image of the overall architecture>>


+ The Rasperry Pi that runs a lightweight HTTP server to collect data from the sensor nodes, needs to divert its traffic to UNE based server (turing). 
+ To manage these temperature sensor data, database management system will be developed using Postgres. 
+ Front-end web applications will manage the retrieval and manipulation of data along with the option to manage sensor nodes. 









