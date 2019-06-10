# NERVE
Named Entity Recognition Vatting Environment<br>

The NERVE web service provides http endpoints to identify and markup xml documents with named entity tags.  Each endpoint accepts an http post request with JSON data to describe the input document and specifications.  Typically, the endpoint will accept an xml document and a 'context' object.  The context object allows the submitter to specify which tags to insert.  
The end points deal with either tagging the document or manipulating the underlying database.

