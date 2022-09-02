# actor-init-ldes-client

The actor-init-ldes-client can be used to harvest the published eventstreams via the command line interface (CLI) or can be setup within an application. Full documentation on the actor-init-ldes-client can be found [here](https://github.com/TREEcg/event-stream-client/tree/main/packages/actor-init-ldes-client). 

## setup

1. to use the actor-init-ldes-client first install the npm package on the location where you want to run the script. To do this copy the commmand line below in the CLI; 

```
npm install -g @treecg/actor-init-ldes-client
```
2. save the context (from the code below) locally. 

```
{   "@context": [
                "https://apidg.gent.be/opendata/adlib2eventstream/v1/context/cultureel-erfgoed-object-ap.jsonld",
		        "https://apidg.gent.be/opendata/adlib2eventstream/v1/context/persoon-basis.jsonld",
		        "https://apidg.gent.be/opendata/adlib2eventstream/v1/context/cultureel-erfgoed-event-ap.jsonld",
		        "https://apidg.gent.be/opendata/adlib2eventstream/v1/context/organisatie-basis.jsonld",
      {
          "dcterms:isVersionOf": {
              "@type": "@id"
          },
          "prov": "http://www.w3.org/ns/prov#",
          "skos": "http://www.w3.org/2004/02/skos/core#",
          "label": "http://www.w3.org/2000/01/rdf-schema#label",
          "opmerking": "http://www.w3.org/2004/02/skos/core#note",

          "cest": "https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/"
      }
  ]
}
```
## usage 

after installing the npm package the following commands can be used to fetch the event streams. Make sure to exchange the FILEPATH_TO_CONTEXT to the path containing the context file as shown above. 

```
// Design Museum Gent (objects)

actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context FILEPATH_TO_CONTEXT --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten

// Archief Gent (objects)

actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context FILEPATH_TO_CONTEXT --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten

// STAM (objects)

actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context FILEPATH_TO_CONTEXT --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten

// Huis van Alijn (objects). 

actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context FILEPATH_TO_CONTEXT --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/hva/objecten

Industriemuseum (objects) 

actor-init-ldes-client --pollinInterval 5000 --mimeType application/ld+json --context FILEPATH_TO_CONTEXT --fromTime "2022-05-00T00:00:00.309Z" --emitMemberOnce false --disablePolling true https://apidg.gent.be/opendata/adlib2eventstream/v1/im/objecten
```

***

# find images using the IIIF manifest API. 

Technical metadata (licences, dimensions, authors, ...) are published in a IIIF manifest (via the [IIIF presentation API 2.0](https://iiif.io/api/presentation/2.0/)). The manifests are made publicly available. Images of published objects can be directly retrieved from the IIIF manifests. To find the right manifest we can reconstruct it via the following syntax; 

```
https://api.collectie.gent/iiif/presentation/v2/manifest/{PUBLISHING_INSTITUTION}:{OBJECT_NUMBER}
```
the abbreviations for the institutions are: 

|abbreviation|publishing organisation|example|
|---------|----------|-----------|
|dmg|Design Museum Gent|https://api.collectie.gent/iiif/presentation/v2/manifest/dmg:2677|
|hva|Huis van Alijn|https://api.collectie.gent/iiif/presentation/v2/manifest/hva:FO-40-00924|
|industriemuseum|Industriemuseum|https://api.collectie.gent/iiif/presentation/v2/manifest/industriemuseum:V09718|
|stam|STAM|https://api.collectie.gent/iiif/presentation/v2/manifest/stam:S.1150|
|archiefgent|Archief Gent|https://api.collectie.gent/iiif/presentation/v2/manifest/|archiefgent:OA_535_232_14_B_TE|

***

# Retrieve object from LDES via URL using object number.

There is a workaround to retrieve the page of the event stream on which the latest state of an object is published. Precondition for this method to be used is that the object number is known. 

**Step 1**: open the IIIF manifest of the object from which you want to retrieve the event stream. This can be done via the corresponding object number (https://api.collectie.gent/iiif/presentation/v2/manifest/{PUBLISHING_INSTITUTION}:{OBJECT_NUMBER}) - see method above. 


**Step 2**: from within the manifest copy the timestamp under "rendering", "@id"
https://stad.gent/id/mensgemaaktobject/{PUBLISHING_INSTITUTION}/{PRIREF}/{TIMESTAMP}


<img width="1416" alt="Schermafbeelding 2022-05-16 om 16 21 43" src="https://user-images.githubusercontent.com/43210443/168614557-e9ad6a79-6cba-46ae-8162-53f642f22053.png">


**Step 3**: paste the timestamp in the correct LDES: https://apidg.gent.be/opendata/adlib2eventstream/v1/{PUBLISHING_INSTITUTION}/{LDES}?generatedAtTime= 
 {PASTE HERE}

***
# How to SPARQL (Virtuoso and Comunica)

## **1. Linked Data Event Streams**  
|Abbreviation|Publishing organisation|LDES|
|---------|----------|-----------|
|dmg|Design Museum Gent|https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten|
|hva|Huis van Alijn|https://apidg.gent.be/opendata/adlib2eventstream/v1/hva/objecten|
|industriemuseum|Industriemuseum|https://apidg.gent.be/opendata/adlib2eventstream/v1/industriemuseum/objecten|
|stam|STAM|https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten|
|archiefgent|Archief Gent|https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten|  
|thesaurus||https://apidg.gent.be/opendata/adlib2eventstream/v1/adlib/thesaurus|  
|personen en instellingen||https://apidg.gent.be/opendata/adlib2eventstream/v1/adlib/personen|  


## **2. Endpoints**  
|Abbreviation|Publishing organisation|Endpoints|
|---------|----------|-----------|
|dmg|Design Museum Gent|https://stad.gent/ldes/dmg|
|hva|Huis van Alijn|https://stad.gent/ldes/hva|
|industriemuseum|Industriemuseum|https://stad.gent/ldes/industriemuseum|
|stam|STAM|https://stad.gent/ldes/stam|
|archiefgent|Archief Gent|https://stad.gent/ldes/archief|  
 
## **3. Fields, prefixes and properties**  

### **Prefixes**  
- CIDOC: <http://www.cidoc-crm.org/cidoc-crm/>  
- adms: <[http://www.w3.org/ns/adms#](http://www.w3.org/ns/adms)>  
- la: <https://linked.art/ns/terms/>  
- skos: <[http://www.w3.org/2004/02/skos/core#](http://www.w3.org/2004/02/skos/core)>  
- rdfs: <[http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema)>  
- purl: <http://purl.org/dc/terms/>  
- owl: <http://www.w3.org/2002/07/owl#>

### **Fields and properties objects**  
|Structure|Field *(in Dutch)*|Meaning *(in Dutch)*|Occurences [^1]|OSLO *(in Dutch)* [^2]|SPARQL properties|  
|---------|----------|-----------|------|-------|-------------|     
||Instellingsnaam|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_bewaarinstelling||MaterieelDing.beheerder|cidoc:P50_has_current_keeper|
||Objectnummer|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Waarde_objectnummer||1.Object.identificator<br>2.Identificator.identificator|1.adms:identifier<br>2.skos:notation<br>-> FILTER(datatype(?objectnaam) = <https://stad.gent/id/identificatiesysteem/priref>)<br>-> FILTER(datatype(?objectnaam) = <https://stad.gent/id/identificatiesysteem/objectnummer>)|
||Titel|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Titel||MensgemaaktObject.titel|cidoc:P102_has_title|
||Beschrijving|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Korte_beschrijving||Entiteit.beschrijving|cidoc:P3_has_note|
||Beeld|nvt||Entiteit.isHetOnderwerpVan|cidoc:P129i_is_subject_of|
|**Identificatie**||||**Entiteit.classificatie**|**cidoc:P41i_was_classified_by**|
||Objectcategorie|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Term_objectcategorie|[x]|Classificatie.toegekendType|1.cidoc:P42_assigned<br>2.skos:prefLabel<br>+<br>*1.cidoc:P2_has_type*<br>*2.rdfs:label: objectnaam*|
||Objectnaam|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Term_objectnaam|[x]|Classificatie.toegekendType|1.cidoc:P42_assigned<br>2.skos:prefLabel<br>+<br>*1.cidoc:P2_has_type*<br>*2.rdfs:label: objectnaam*|
|**Productie**||||**MaterieelDing.productie**|**cidoc:P108i_was_produced_by**|
||Vervaardiger|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_vervaardiger|[x]|Activiteit.uitgevoerdDoor|1.cidoc:P14_carried_out_by<br>2.la:equivalent<br>3.rdfs:label|
||Rol vervaardiger|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Rol_vervaardiger|[x]|Rol.activiteit<br>Rol.rol|1.?<br>2.?<br>3.skos:prefLabel|
||Datering|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Begindatum||Gebeurtenis.tijd|cidoc:P4_has_time-span|
||Plaats vervaardiging|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_plaats_vervaardiging|[x]|Gebeurtenis.plaats|1.1.	cidoc:P7_took_place_at<br>2.la:equivalent<br>3.skos:prefLabel|
|**Thema's**||||**MensgemaaktObject.draagt**|**cidoc:P128_carries**|
||Geassocieerd onderwerp|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_geassocieerd_concept|[x]|1.InformatieObject.gaatOver<br>2.Entiteit.type|1.cidoc:P129_is_about<br>2.cidoc:P2_has_type<br>3.skos:prefLabel|
||Geassocieerde persoon/instelling|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_geassocieerde_persoon_of_instelling|[x]|1.InformatieObject.verwijstNaar<br>2.Entiteit.type|1.cidoc:P67_refers_to<br>2.cidoc:P2_has_type<br>3.rdfs:label|
||Geassocieerde periode|nvt|[x]|1.InformatieObject.verwijstNaar<br>2.Entiteit.type|1.cidoc:P67_refers_to<br>2.cidoc:P2_has_type<br>3.skos:prefLabel|
|**Iconografie**||||**Entiteit.beeldtUit**|**cidoc:P62_depicts?**|
||Afgebeeld onderwerp|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_afgebeelde_gebeurtenis|[x]|Entiteit.type||
||Afgebeelde persoon/instelling|https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_afgebeelde_persoon_of_instelling|[x]|Entiteit.type||

[^1]: Custom query needed to get all different occurrences per record  
[^2]: Linked Data Event Streams use the OSLO standard; translation to CIDOC properties can be done via context  

### **Fields and properties thesaurus**  

### **Fields and properties personen**  

### **Retrieve properties**  

1. CIDOC  
Search in the LDES (Linked Data Event Stream) for the field you want to query, e.g. 'Titel', and its OSLO mapping (Mensgemaakt.Object.titel):  

![titel](https://user-images.githubusercontent.com/78746096/177202780-b7d5ebff-8f57-449b-8a75-8a7aa1cc3f5e.png)
 
Once you know the OSLO mapping, you can find the CIDOC property in the applied OSLO context: https://apidg.gent.be/opendata/adlib2eventstream/v1/context/cultureel-erfgoed-object-ap.jsonld  

![titel2](https://user-images.githubusercontent.com/78746096/177202981-92a29769-111b-4737-9c15-5a6277f81e47.png)  

prefix = [http://www.cidoc-crm.org/cidoc-crm/](http://www.cidoc-crm.org/cidoc-crm/P102_has_title)  
property = P102_has_title  

## Getting started  

### Examples  

*run examples in https://stad.gent/sparql*  

1. Titel  
```
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
 
SELECT ?title FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P102_has_title ?title.
} 
```  
*Properties and prefixes are fixed values, names of the prefixes are not, e.g.*    
```  
PREFIX random: <http://www.cidoc-crm.org/cidoc-crm/>
 
SELECT ?title FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record random:P102_has_title ?title.
} 
``` 

2. Objectnaam  
```  
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
 
SELECT ?objectnaam FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P41i_was_classified_by ?identifier.
  ?identifier cidoc:P42_assigned ?objectnaam.
} 
```  
Above query gives URIs, not labels:  

![query](https://user-images.githubusercontent.com/78746096/177205283-b748f467-bffa-43f7-b8f3-905f8f284a15.png)

Enter skos:

```  
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
 
SELECT ?label FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P41i_was_classified_by ?identifier.
  ?identifier cidoc:P42_assigned ?objectnaam.
  ?objectnaam skos:prefLabel ?label
}  
```  
Exit skos when field 'objectnaam' is replaced by URI:  

```  
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
 
SELECT ?record ?title FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P102_has_title ?title.
  ?record cidoc:P41i_was_classified_by ?identifier.
  ?identifier cidoc:P42_assigned <http://vocab.getty.edu/aat/300192646>.
}  
```  

3. Multiple fields  

```  
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <[http://www.w3.org/2004/02/skos/core#](http://www.w3.org/2004/02/skos/core)>
PREFIX rdfs: <[http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema)>
 
SELECT ?title ?d ?objectnaam FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?start cidoc:P102_has_title ?title.
  ?start cidoc:P41i_was_classified_by ?object.
  ?object cidoc:P42_assigned ?is.
  ?is skos:prefLabel ?objectnaam.
  ?object cidoc:P2_has_type ?c.
  ?c rdfs:label ?d
}
```  

4. Multiple endpoints  

```  
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
 
SELECT ?title 
FROM <http://stad.gent/ldes/hva> 
FROM <http://stad.gent/ldes/dmg> 
WHERE { 
  ?start cidoc:P102_has_title ?title.
} 
```  

5. Filter - example 1: filter by 'Gent' in title   

```  
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
 
SELECT ?title 
FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?start cidoc:P102_has_title ?title.
  FILTER (regex(?title, "Gent", "i"))
} 
```  
6. Filter - example 2: eliminate 'onbekende vervaardiger'  

```  
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX la: <https://linked.art/ns/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?instelling ?title ?label 
FROM <http://stad.gent/ldes/industriemuseum> 
FROM <http://stad.gent/ldes/dmg> 
FROM <http://stad.gent/ldes/archief> 
FROM <http://stad.gent/ldes/hva> 
FROM <http://stad.gent/ldes/stam>
WHERE {
  ?object cidoc:P50_has_current_keeper ?instelling .
  ?object cidoc:P102_has_title ?title .
  ?object cidoc:P41i_was_classified_by ?identifier .
  ?identifier cidoc:P42_assigned ?objectnaam .
  ?objectnaam skos:prefLabel ?ojn .
  ?object cidoc:P108i_was_produced_by ?vervaardiging .
  ?vervaardiging cidoc:P14_carried_out_by ?maker .
  ?maker la:equivalent ?vervaardiger .
  filter (?vervaardiger != <https://stad.gent/id/agent/550020738>)
  ?vervaardiger rdfs:label ?label .
} LIMIT 100
```  

### LDES specifications *linken naar LDES doc*

1. Versioning  
Query results include all versions of an object. If you only want the latest version included in the results, you'll have to specify this:  
 
```  
PREFIX purl: <http://purl.org/dc/terms/>
 
SELECT ?versie ?priref FROM <http://stad.gent/ldes/hva>
WHERE { 
?versie purl:isVersionOf ?priref.
} 
```  

```  
PREFIX purl: <http://purl.org/dc/terms/>
 
SELECT ?versie ?priref FROM <http://stad.gent/ldes/hva>
WHERE { 
?versie purl:isVersionOf ?priref.
} ORDER BY DESC(?versie)
```  

```  
PREFIX purl: <http://purl.org/dc/terms/>
 
SELECT DISTINCT ?priref
WHERE {
SELECT ?versie ?priref FROM <http://stad.gent/ldes/hva>
WHERE { 
?versie purl:isVersionOf ?priref.
} ORDER BY DESC(?versie)
}
```  

```  
PREFIX purl: <http://purl.org/dc/terms/>
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <[http://www.w3.org/2004/02/skos/core#](http://www.w3.org/2004/02/skos/core)>
 
SELECT DISTINCT ?priref ?label
WHERE {
   SELECT ?versie ?priref ?label FROM <http://stad.gent/ldes/hva>
   WHERE { 
     
     ?versie purl:isVersionOf ?priref.
 
     ?versie cidoc:P128_carries ?draagt.
     ?draagt cidoc:P129_is_about ?over.
     ?over cidoc:P2_has_type ?type.
     ?type skos:prefLabel ?label.
 
     FILTER (regex(?label, "koffie", "i"))
 
   } ORDER BY DESC(?versie)
}  
```  

### Virtuoso limitations  

Results are limited to a 1.000 rows. To get more rows, use OFFSET and LIMIT:  

```  
PREFIX purl: <http://purl.org/dc/terms/>
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <[http://www.w3.org/2004/02/skos/core#](http://www.w3.org/2004/02/skos/core)>
 
   SELECT DISTINCT ?priref ?label
   WHERE {
     SELECT ?versie ?priref ?label FROM <http://stad.gent/ldes/hva>
     WHERE { 
     
       ?versie purl:isVersionOf ?priref.
       ?versie cidoc:P128_carries ?draagt.
       ?draagt cidoc:P129_is_about ?over.
       ?over cidoc:P2_has_type ?type.
       ?type skos:prefLabel ?label.
 
       FILTER (regex(?label, "^circus$", "i"))
 
     } ORDER BY DESC(?versie)
  }
LIMIT 1000
OFFSET 1000  
```  
