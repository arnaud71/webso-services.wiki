## Goal:

Update/change a document field (atomic update) 

## Service

http://localhost/cgi-bin/webso-services/db/change.pl?callback=angular.callbacks._d&id=d_d68dac2023ce52f2474f28c5e1431735&validated_b=true

## Input:

* id*: id of solr document (could be any type_s of document)
* any existing field with a value:
   * here is validated_b 

* callback: string to identify the callback for jsonp support

## Output:

type of solr update answer 

```json
angular.callbacks._d({
   "success" : {
      "responseHeader" : {
         "status" : 0,
         "QTime" : 60
      }
   }
}
);
```
