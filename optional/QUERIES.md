# Optional R3: queries

Index: bytown-events. Elasticsearch listens on localhost:9200.

##Count the events with status 500 or more

curl -X GET "http://localhost:9200/bytown-events/_count" \
H "Content-Type: application/json" \
d '{"query":{"range":{"status":{"gte":500}}}}'

Golden signal: This command measures the Errors golden signal by counting events with HTTP status codes of 500 or higher.

##Count the events for each status code

curl -X GET "http://localhost:9200/bytown-events/_search" \
-H "Content-Type: application/json" \
-d '{"size":0,"aggs":{"status_counts":{"terms":{"field":"status","size":1000}}}}'

