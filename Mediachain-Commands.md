###Convert JSON to newline-delimited format

`jq -c '' entry.json > entry.ndjson`

###Publish JSON

`mcclient publish --idSelector 'id' memex.entries entry.ndjson`

###Query for entry

`mcclient query 'SELECT * FROM memex.entries.* WHERE wki = http://memex.global/entries/1'`


###Count entries

`mcclient query 'SELECT MAX(counter) FROM memex.entries'`