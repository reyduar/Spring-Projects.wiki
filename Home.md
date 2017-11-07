# Elasticsearch Queries

### Multiple terms

`{`
 `"size":10,`
 `"query": {`
	`"bool": {`
		`"should":[{`
			`"terms" : {`
				`"humanFiltered.routingOption": [ "HumanMonitoring" ]`
			`}`
		`},{`
			`"terms": {`
				`"humanFiltered.status": [ "published" ]`
			`}`
		`}]`
	`}`
 `}`
`}`
