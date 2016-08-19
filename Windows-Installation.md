To run the server in a windows environment

## Prerequisites

* Nodejs installed 
* MongoDB installed


## Setup

* Clone the repository
* Run "npm install" in project root directory
* Run "npm install -g bower"
* Navigate to public, run "bower install"
* Initialize MongoDB with a batch file similar to
* `"C:\Program Files (x86)\MongoDB\Server\3.2\bin\mongod.exe" --storageEngine=mmapv1 --dbpath C:\data\db`
    * C:\data\db must be created manually

## Run Server
* run "sudo npm start" in project root directory
* Navigate to `http://localhost:3000`