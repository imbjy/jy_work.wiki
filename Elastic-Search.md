## 1. Elastic search 설치하기

## 2. Elastic search
### POST
* curl -XPOST localhost:9200/classes/class/1/ -d '
* curl -XPOST localhost:9200/classes/class/1?pretty -H 'Content-Type: application/json' -d '
### bulk
* curl -XPOST localhost:9200/_bulk?pretty --data-binary @classes.json -H 'Content-Type: application/x-ndjson'
### GET
* curl -XGET localhost:9200/classes/class/1?pretty
### mapping
* curl -XPUT localhost:9200/classes/class/_mapping?include_type_name=true -d @classesRating_mapping.json -H 'Content-Type: application/json'
### search
* curl -XGET 'localhost:9200/basketball/record/_search?q=points:30&pretty'
* curl -XGET localhost:9200/basketball/record/_search -d '{"query" : { "term" : {"points" : 30}}}' -H 'Content-Type:application/json'
* https://www.elastic.co/guide/en/elasticsearch/reference/current/run-a-search.html
