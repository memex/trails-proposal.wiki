###Convert JSON to newline-delimited format

`jq -c '' entry.json > entry.ndjson`

###Publish JSON

`mcclient publish --idSelector 'id' memex.entries entry.ndjson`