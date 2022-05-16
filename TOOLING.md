# Retrieve object from LDES via URL using object number. 
# init-ldes-actor-client


`// DESIGN MUSEUM GENT`

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten`

`// ARCHIEF GENT`

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten`

`// STAM `

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten`

`// HUIS VAN ALIJN `

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/hva/objecten`

`// INDUSTRIEMUSEUM`

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/im/objecten`


# find images using the IIIF manifest API. 