# NERVE
**Named Entity Recognition Vatting Environment**

The NERVE web service provides http endpoints to identify and markup xml documents with named entity tags.  Each endpoint accepts an http post request with JSON data to describe the input document and specifications.  Typically, the endpoint will accept an xml document and a 'context' object.  The context object allows the submitter to specify which tags to insert.  
The end points deal with either tagging the document or manipulating the underlying database.

## Prerequisites
1. The service requires a Java servlet server to run.
2. The server needs to have sqlite installed and available on the path to the servlet server.

## Installing the service
The web archive file (.war) and source code are stored in this repository.  The service should be deployed using the .war file which in turn contains all required libraries.  See [this page](https://github.com/cwrc/NERVE/wiki/Installing-.war-file-in-Tomcat-server) for more information.  It is not required to compile the .war before deploying it.