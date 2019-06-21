## Description
The **context** file is used to dictate the behavior of the various services.  It is used primarily to translate tag names between Stanford NER, the SQLite db, and the various schemas.<br>
## Location
Context files are located in the WEB-INF directory of the servlet.
## Format
The context file is in JSON format and contains three first level attributes: name, tags, and tagSourceAttribute.  The name attribute is to identify the schema.  The 'tags' attribute is a list of tags that are emitted by the Stanford NER and/or found in the SQLite db.  The 'tagSourceAttribute' is currently not used, but is a placeholder to indicate what service tagged the element.<br>
The 'tags' attribute contains a JSON object with each attribute keyname corresponding to a Stanford NER tag.  The values of this object are used to format the elements that are created by the various services; enumerated below.  The services typically create new elements or add attributes to existing elements.  In order to get the element and attribute names correct, this file is referred to.
* name: the schema tag name used for the xml element.
* lemmaAttribute: the standard text attribute of the xml element.
* linkAttribute: the link attribute of the xml element.
* idAttribute: (currently not used) the attribute for unique identifiers.
* defaults: default attribute values to be added upon element creation.
```
{
    "name"               : "CONTEXT_IDENTIFICATION",
    "tags" : {
        "ORGANIZATION": {
            "name"           : "ORGNAME",
            "lemmaAttribute" : "STANDARD",
            "linkAttribute"  : "REF",
            "idAttribute"    : "annotationID",
            "defaults"       : {}
        },
        "LOCATION": {
            "name"           : "PLACE",
            "lemmaAttribute" : "REG",
            "linkAttribute"  : "REF",
            "idAttribute"    : "annotationID",
            "defaults"       : {}
        },
        "PERSON": {
            "name"           : "NAME",
            "lemmaAttribute" : "STANDARD",
            "linkAttribute"  : "REF",
            "idAttribute"    : "annotationID",
            "defaults"       : {}
        },
        "TITLE": {
            "name"           : "TITLE",
            "lemmaAttribute" : "REG",
            "linkAttribute"  : "REF",
            "idAttribute"    : "annotationID",
            "defaults"       : {"LEVEL": "MONOGRAPHIC"}
        }
    },
    "tagSourceAttribute" : "whoTagged"
}
```