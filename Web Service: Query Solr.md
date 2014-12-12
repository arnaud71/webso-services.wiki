## Goal:

 Query Solr undirectly to improve security

## Service:

 webso-services/db/query.pl

## Input:

* qt: solr service ex: select, browse
* q: ex: \*/\*
* fq: ex: \*/\*
* start: result start
* rows: nb rows to return
* fl: ?
* df: ?
* wt: return format ex: json, xml
* indent: identation
* key/value pairs as needed

* callback/json.wrf: string to identify the callback for jsonp support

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
});```

Be carefull on fq query use AND not +