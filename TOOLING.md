# Retrieve object from LDES via URL using object number. 
# init-ldes-actor-client

The init-ldes-actor-client can be used to harvest the published eventstreams via the command line interface (CLI) or can be setup within an application. 

context;

`{   "@context": [`
                `"https://apidg.gent.be/opendata/adlib2eventstream/v1/context/cultureel-erfgoed-object-ap.jsonld",`
		        `"https://apidg.gent.be/opendata/adlib2eventstream/v1/context/persoon-basis.jsonld",`
		        `"https://apidg.gent.be/opendata/adlib2eventstream/v1/context/cultureel-erfgoed-event-ap.jsonld",`
		        `"https://apidg.gent.be/opendata/adlib2eventstream/v1/context/organisatie-basis.jsonld",`
      `{`
          `"dcterms:isVersionOf": {`
              `"@type": "@id"`
          `},`
          `"prov": "http://www.w3.org/ns/prov#",`
          `"skos": "http://www.w3.org/2004/02/skos/core#",`
          `"label": "http://www.w3.org/2000/01/rdf-schema#label",`
          `"opmerking": "http://www.w3.org/2004/02/skos/core#note",`

          `"cest": "https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/"`
      `}`
  `]`
`}`


### Design Museum Gent (objects)

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten`

### Archief Gent (objects)

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten`

### STAM (objects)

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten`

### Huis van Alijn (objects). 

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/hva/objecten`

### Industriemuseum (objects) 

`actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context src/data/context.jsonld --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/im/objecten`


# find images using the IIIF manifest API. 