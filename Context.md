The **context** file tells the encoder, decoder, and user interface how to behave with a given xml source file.  The context file is formatted as a JSON file.  The remainder of this page will detail what attributes are looked for in the context file.  extraneous attributes are ignored.

First level attributes:
* name:string -- The name of the context, mostly arbitrary.
* readFromDictionary:array[string] -- A list of dictionary collections that will be referenced for lemma/link information.
* tags:array[tagInfo] -- A list of tag information objects used for encoding/decoding; see below.
* styles:array[string] -- A list of styles that will be loaded into the html document; used by user interface only.
* schemaName:string -- The url of the schema document to use with this context.  This overrides that one provided by the document.

TagInfo:
* name:string -- The name of the xml element node.  Must match with the schema if provided.
* dicitonary:string -- Matches with values in the dictionary "entry" field.
* lemmaAttribute:string -- The xml attribute name of the lemma value.
* linkAttribute:string -- The xml attribute name of the link value.
* nerMap:string -- The xml element node name as it's returned from Standford NER.
* dialog:string -- The display name in the UI tagname dropdown box.
* idAttribute:string -- The xml attribute name of the unique identifier.
* defaults:object -- An object consisting key value pairs {key:string, value:string} where the decoder will insert attributes of name 'key' and value 'value'.