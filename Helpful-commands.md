## Connect to Mongo
`docker exec -ti tipi-mongo mongo mongodb://tipi:tipi@localhost/tipidb`

## Create column on schema
`db.scanned.updateMany({}, {$set: {"verified": false}})`

## Deleting column on schema
`db.topics.updateMany({}, {$unset: {icon: 1}})`