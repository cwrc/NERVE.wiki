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
The current endpoints are.  Note that the last three services are to manipulate the underlying database and are not strictly required.  The database it's self can be found in the web application under /WEB-INF/nerve.db.

* ner
* dict-link
* dict-all
* to-html
* to-xml
* add-entities
* lookup-entities
* delete-entities

