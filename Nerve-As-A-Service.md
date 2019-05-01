# Prequel
The NERVE server consists of a number of java servlet endpoints.  Each endpoint accepts json as input and returns json as a result.  To access the endpoint use an xmlhttprequest, an example of which is provided below.  This function will accept a url:string and json:jsonObject as parameters.  The 'json' will be sent to the endpoint specified by 'url'.  Note this function returns a 'Promise' which can be called asynchronously with ```result = await postJSON(...)```.  The url for each service is formatted as ```https://your.server/NerveService/endpoint-name```.

```
function postJSON(url, json) {
    let callback = function (resolve, reject) {
        var xhttp = new XMLHttpRequest();

        xhttp.onreadystatechange = function () {
            if (xhttp.readyState === 4) {
                console.log(xhttp.responseText);
                if (xhttp.status === 200) {
                    resolve(JSON.parse(xhttp.responseText));
                } else {
                    reject(JSON.parse(xhttp.responseText));
                }
            }
        };

        xhttp.open("POST", url, true);
        xhttp.setRequestHeader("Content-Type", "application/json;charset=UTF-8");        
        xhttp.send(json);
    };

    return new Promise(callback);
}
```

# Endpoints
The current endpoints are.  Note that the last three services are to manipulate the underlying database and are not strictly required.  The database it's self can be found in the web application under /WEB-INF/nerve.db.  The xmlhttprequest will return status code 200 if the operation was a success.  If the operation wasn't a success a json object with the parameter "message" will be returned.

* ner
* dict-link
* dict-all
* to-html
* to-xml
* add-entities
* lookup-entities
* delete-entities

## ner 
**address**: your.server/NerveService/ner<br><br>
**function**: Add entity tags to a document using NLP entity recognition.  Entities will not be added inside of already tagged entities, nor will they be added where they will violate the document schema.<br><br>
**input-json parameters**:<br>
* document: An xml document as the source for markup. 

result-json parameters:<br>
* document: The document with any found tags.
* context: An object file listing tag translations.

## dict-link
**address**: your.server/NerveService/dict-link<br><br>
**function**: Match entities with do not have a link attribute with entities in the database.  The link attribute will be added if one is found.
**input-json parameters**:<br>
* document: An xml document as the source for markup. 

result-json parameters:<br>
* document: The document with any found tags.
* context: An object file listing tag translations.

## dict-all
**address**: your.server/NerveService/dict-all<br><br>
**function**: Perform a brute force search of all text in the document that is not currently with a tagged entity.  Add tag, lemma, link values from the database to the document if it doesn't violate the schema.
**input-json parameters**:<br>
* document: An xml document as the source for markup. 

result-json parameters:<br>
* document: The document with any found tags.
* context: An object file listing tag translations.

## to-html
**address**: your.server/NerveService/to-html<br><br>
**function**: Convert the xml document to a valid html document.
**input-json parameters**:<br>
* document: An xml document.

result-json parameters:<br>
* document: An html document.
* context: An object file listing tag translations.

## to-xml
**address**: your.server/NerveService/to-xml<br><br>
**function**: Convert an html document, that was previously converted using the 'to-html' service, back into valid xml.
**input-json parameters**:<br>
* document: An htmldocument.

result-json parameters:<br>
* document: An xmldocument.
* context: An object file listing tag translations.