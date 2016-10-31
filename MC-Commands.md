###Convert JSON to newline-delimited format

`jq -c '' trail.json > trail.ndjson`

###Publish JSON

`mcclient publish --idSelector 'id' memex.trails trail.ndjson`