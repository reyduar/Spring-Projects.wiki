# Elasticsearch Queries


"should":[{
			"terms" : {
				"humanFiltered.routingOption": [ "HumanMonitoring" ]
			}
		},{
			"terms": {
				"humanFiltered.status": [ "published" ]
			}
		}],
		"should":[{
			"terms" : {
				"humanFiltered.routingOption": [ "HumanMonitoring" ]
			}
		},{
			"terms": {
				"humanFiltered.status": [ "published" ]
			}
		}]
	}

### Not null 
`{
 "size":10,
 "query": {
	"exists":{
 		"field": "mediaMonitoringId"
 	}
 }
}`

### Multiple terms

`{
 "size":10,
 "query": {
	"bool": {
		"should":[{
			"terms" : {
				"humanFiltered.routingOption": [ "HumanMonitoring" ]
			}
		},{
			"terms": {
				"humanFiltered.status": [ "published" ]
			}
		}]
	}
 }
}`

`{
 "size":10,
 "query": {
	"bool": {
		"must":[{
			"match": {
				"humanFiltered.routingOption" : "HumanMonitoring" 
				}
			},
			{
				"terms": {
					"humanFiltered.status":  ["published"]
				}
			}],
			"must_not": [{
				"match": {
					"humanFiltered.routingOption" : "CisionPointMonitoring" 
				}
			},
			{
				"terms": {
					"humanFiltered.status":  ["unread", "held", "readyToPublish", "rejected"] 
				}
			}]
		}
	}
}`
