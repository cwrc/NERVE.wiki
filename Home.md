# NERVE
**Named Entity Recognition Vetting Environment**

The NERVE web service provides http endpoints to identify and markup xml documents with named entity tags.  Each endpoint accepts an http post request with JSON data to describe the input document and specifications.  Typically, the endpoint will accept an xml document and a 'context' object.  The context object allows the submitter to specify which tags to insert.  
The end points deal with either tagging the document or manipulating the underlying database.

## Prerequisites
1. The service requires a Java servlet server to run.
2. The server needs to have sqlite installed and available on the path to the servlet server.

## Installing the service
The web archive file (.war) and source code are stored in this repository.  The service should be deployed using the .war file which in turn contains all required libraries.  See [this page](https://github.com/cwrc/NERVE/wiki/Installing-.war-file-in-Tomcat-server) for more information.  It is not required to compile the .war before deploying it.

## Accessing the service
Browse to your server page "https://yourserver.com" with the suffix "/NerveService" and the name of the endpoint you wish to access.  For example "https://dh.sharcnet.ca/NerveService/ner".  This will return a json object containing a malformed json exception.  This indicates the service exists and is running.  All services should be accessed with the JS XMLHttpRequest function.  See [endpoint descriptions](https://github.com/cwrc/NERVE/wiki/Endpoint-descriptions) for more details.

## Project Details
### Constituent projects
There are 3 projects making up the NERVE service, they are:
1. DocumentNavigator: A specification agnostic parser for xml-like documents.
2. NERScriber:  A number of read-write classes that use DocumentNavigator for applying the various markups.  The main program logic is found here.
3. NerveService:  The servlet end points that get deployed on the server.  No transcribing logic is found here, only deployment.

### Local database
When the service first runs it will create a sqlite database.  The file can be found in the servlet directory under "NerveService/WEB-INF" and it called "nerve.db".