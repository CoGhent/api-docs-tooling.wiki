<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=nl-BE style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr;border-width:100%'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:15.3013in'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:15.3013in'>

<p style='margin:0in;font-family:Calibri;font-size:16.0pt'><span
style='font-weight:bold'>DOCUMENTATION</span></p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'><span
style='font-weight:bold'>LINKED DATA EVENT STREAMS</span></p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<div style='direction:ltr'>



Huis van Alijn | https://apidg.gent.be/opendata/adlib2eventstream/v1/hva/objecten
-- | --
Industriemuseum | https://apidg.gent.be/opendata/adlib2eventstream/v1/industriemuseum/objecten
Design Museum Gent | https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten
STAM Gent | https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten
Archief Gent | https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten



</div>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'><span
style='font-weight:bold;text-decoration:underline'>2. Use cURL requests</span></p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>Wanneer we een query
schrijven in<span style='mso-spacerun:yes'>  </span>de Virtuoso SPARQL query
editor van stad Gent of de webbrowser van Comunica, kunnen we de SPARQL query
kopiëren als cURL (control-shift-i &gt; netwerk &gt; query laten lopen &gt; rechtermuisknop
op sparql &gt; copy &gt; copy as cURL), deze cURL kunnen we hierna lokaal laten
lopen. </p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in'><img
src="file:///C:/Users/Verkesfl/AppData/Local/Temp/msohtmlclip1/02/clip_image006.png"
width=687 height=773
alt="Door computer gegenereerde alternatieve tekst:&#10;No throttling &#10;Filter &#10;Elements Console &#10;Sources Network &#10;Preserve log Disable cache &#10;C) Invert C) Hide data URLs &#10;All Fetch/XHR JS CSS 'mg Media Font Doc WS Wasm Manifest Other &#10;C) Has blocked cookies C) Blocked Requests C) 3rd-party requests &#10;200 ms &#10;Name &#10;400 ms &#10;600 ms &#10;Type &#10;dcc... &#10;p ng &#10;800 ms &#10;Initiator &#10;Other &#10;1000 ms &#10;1200 ms &#10;1400 ms &#10;sparql?default-gr... &#10;data:image/png;... &#10;Stat.. &#10;200 &#10;200 &#10;Size Time Waterfall &#10;8168 61 &#10;(me... &#10;C ms &#10;2 requests 816 B transferred &#10;Console Whats New x &#10;9.0 kB resources &#10;Finish: 1.45 s &#10;DOMContentLoaded: 672 ms &#10;x &#10;Highlights from the Chrome 103 update "></p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:16.0pt'><span
style='font-weight:bold'>Use SPARQL with javascript</span></p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>Create Comunica
Query Engine: <a
href="https://comunica.dev/docs/query/getting_started/query_app/">https://comunica.dev/docs/query/getting_started/query_app/</a></p>

</div>

</div>

</div>

<!--EndFragment-->
</body>

</html>
DOCUMENTATION

LINKED DATA EVENT STREAMS

Huis van Alijn	https://apidg.gent.be/opendata/adlib2eventstream/v1/hva/objecten
Industriemuseum	https://apidg.gent.be/opendata/adlib2eventstream/v1/industriemuseum/objecten
Design Museum Gent	https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten
STAM Gent	https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten
Archief Gent	https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten

ENDPOINTS

Huis van Alijn	https://stad.gent/ldes/hva
Industriemuseum	https://stad.gent/ldes/industriemuseum
Design Museum Gent	https://stad.gent/ldes/dmg
STAM Gent	https://stad.gent/ldes/stam
Archief Gent	https://stad.gent/ldes/archief

FIELDS, PREFIXES & PROPERTIES

PREFIXES:

cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
adms: <[http://www.w3.org/ns/adms#](http://www.w3.org/ns/adms)>
la: <https://linked.art/ns/terms/>
skos: <[http://www.w3.org/2004/02/skos/core#](http://www.w3.org/2004/02/skos/core)>
rdfs: <[http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema)>
purl: <http://purl.org/dc/terms/>

STRUCTURE	NAAM	BETEKENIS	MEERDERE OCCURENCES MOGELIJK?*	OSLO**	SPARQL PROPERTIES
	Instellingsnaam	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_bewaarinstelling		MaterieelDing.beheerder	cidoc:P50_has_current_keeper
	Objectnummer	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Waarde_objectnummer		1. Object.identificator	1. adms:identifier
				2. Identificator.identificator	2. skos:notation
					
					
					
					-> FILTER(datatype(?objectnaam) = <https://stad.gent/id/identificatiesysteem/priref>)
					-> FILTER(datatype(?objectnaam) = <https://stad.gent/id/identificatiesysteem/objectnummer>)
	Titel	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Titel		MensgemaaktObject.titel	cidoc:P102_has_title
	Beschrijving	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Korte_beschrijving		Entiteit.beschrijving	cidoc:P3_has_note
	Beeld	/	****	Entiteit.isHetOnderwerpVan	cidoc:P129i_is_subject_of
IDENTIFICATIE				Entiteit.classificatie	cidoc:P41i_was_classified_by
	Objectcategorie	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Term_objectcategorie		Classificatie.toegekendType	1. cidoc:P42_assigned
					2. skos:prefLabel
					+
					1. cidoc:P2_has_type
					2. rdfs:label: objectcategorie
	Objectnaam	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Term_objectnaam		Classificatie.toegekendType	1. cidoc:P42_assigned
					2. skos:prefLabel
					+
					1. cidoc:P2_has_type
					2. rdfs:label: objectnaam
PRODUCTIE				MaterieelDing.productie	cidoc:P108i_was_produced_by
	Vervaardiger	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_vervaardiger		Activiteit.uitgevoerdDoor	1. cidoc:P14_carried_out_by
					2. la:equivalent
					3. rdfs:label
	Rol Vervaardiger	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Rol_vervaardiger		Rol.activiteit	1. ?
				Rol.rol	2. ?
					3. skos:prefLabel
	Datering	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Begindatum		Gebeurtenis.tijd	cidoc:P4_has_time-span
	Plaats Vervaardiging	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_plaats_vervaardiging		Gebeurtenis.plaats	1. cidoc:P7_took_place_at
					2. la:equivalent
					3. skos:prefLabel
THEMA'S				MensgemaaktObject.draagt	cidoc:P128_carries
	Geassocieerd onderwerp	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_geassocieerd_concept		1. InformatieObject.gaatOver	1. cidoc:P129_is_about
				2. Entiteit.type	2. cidoc:P2_has_type
					3. skos:prefLabel
	Geassocieerd persoon/instelling	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_geassocieerde_persoon_of_instelling		1. InformatieObject.verwijstNaar	1. cidoc:P67_refers_to
				2. Entiteit.type	2. cidoc:P2_has_type
					3. rdfs:label
	Geassocieerd periode	-		1. InformatieObject.verwijstNaar	1. cidoc:P67_refers_to
				2. Entiteit.type	2. cidoc:P2_has_type
					3. skos:prefLabel
ICONOGRAFIE				Entiteit.beeldUit	cidoc:P62_depicts?
	Afgebeeld onderwerp	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_afgebeelde_gebeurtenis		Entiteit.type	?
	Afgebeeld persoon/instelling	https://www.projectcest.be/wiki/Publicatie:Invulboek_objecten/Veld/Naam_afgebeelde_persoon_of_instelling		Entiteit.type	?

*Aangepast query nodig om alle verschillende occurences per record op te halen
** De Linked Data Event Streams maken gebruik van de OSLO standaard, vertaling naar cidoc-properties kan via context

GETTING STARTED

EXAMPLES

Run examples in: https://stad.gent/sparql

Example 1:

PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?title FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P102_has_title ?title.
} 

Om de CIDOC property terug te vinden voor het veld die je wil bevragen kan je gaan kijken in de LDES:

	1. Titel in Linked Data Event Stream:


	

	2. OSLO-CIDOC mapping in context: https://apidg.gent.be/opendata/adlib2eventstream/v1/context/cultureel-erfgoed-object-ap.jsonld



	3. @id: "http://www.cidoc-crm.org/cidoc-crm/P102_has_title": Prefix = http://www.cidoc-crm.org/cidoc-crm/ en property = 102_has_title

Een tweede manier is om de client te laten lopen zonder context bestand, de json heeft de cidoc-linken.

Benamingen van prefixes en variabelen kunnen zelf gekozen worden, enkel adres naar de prefix, en properties zijn vaste waarden:

PREFIX:

PREFIX standaard: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?title FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record standaard:P102_has_title ?title.
} 

Example 2:

Objectnaam Query:
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?ojectnaam FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P41i_was_classified_by ?identifier.
  ?identifier cidoc:P42_assigned ?ojectnaam.
} 

De query naar objectnaam geeft als resultaat de linken naar externe thesauri:


Om het label te verkrijgen wordt gebruik gemaakt van SKOS of RDFS. SKOS wordt gebruikt om thesauri te organiseren. Voor alle thesaurus gelinkte termen is dus een extra stap nodig in de query?

PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?label FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P41i_was_classified_by ?identifier.
  ?identifier cidoc:P42_assigned ?objectnaam.
  ?objectnaam skos:prefLabel ?label
} 

Query alle titels van verzamelkaarten

PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?record ?title FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?record cidoc:P102_has_title ?title.
  ?record cidoc:P41i_was_classified_by ?identifier.
  ?identifier cidoc:P42_assigned <http://vocab.getty.edu/aat/300192646>.
} 

Opvragen via externe thesauruslink 'verzamelkaart', niet langer nodig om skos:label op te vragen.

Example 3:

Query voor het verkrijgen van meerdere velden in kolommen:
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?title ?d ?objectnaam FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?start cidoc:P102_has_title ?title.
  ?start cidoc:P41i_was_classified_by ?object.
  ?object cidoc:P42_assigned ?is.
  ?is skos:prefLabel ?objectnaam.
  ?object cidoc:P2_has_type ?c.
  ?c rdfs:label ?d
} 

Example 4:

Query om meerdere endpoints tegelijk bevragen:
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?title 
FROM <http://stad.gent/ldes/hva> 
FROM <http://stad.gent/ldes/dmg> 
WHERE { 
  ?start cidoc:P102_has_title ?title.
} 

Example 5:

Filteren op alles met het woord 'gent' in de titel:
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?title 
FROM <http://stad.gent/ldes/hva> 
WHERE { 
  ?start cidoc:P102_has_title ?title.
  FILTER (regex(?title, "Gent", "i"))
} 

FILTER()

VERSIONS

Example 6:

LDES eigenheid: bij elke wijziging wordt een nieuwe versie van een object ontsloten. Bij queries krijg je alle versies te zien van een object. Om enkel de laatste versie te verkrijgen kan je volgende stappen volgen:
1. Query naar de versies + de unieke priref identifier.
PREFIX purl: <http://purl.org/dc/terms/>

SELECT ?versie ?priref FROM <http://stad.gent/ldes/hva>
WHERE { 
?versie purl:isVersionOf ?priref.
} 

2. Sorteren op de recentste versies
PREFIX purl: <http://purl.org/dc/terms/>

SELECT ?versie ?priref FROM <http://stad.gent/ldes/hva>
WHERE { 
?versie purl:isVersionOf ?priref.
} ORDER BY DESC(?versie)

3. Gebruik DISTINCT om enkel de eerste versie te verkrijgen
PREFIX purl: <http://purl.org/dc/terms/>

SELECT DISTINCT ?priref
WHERE {
SELECT ?versie ?priref FROM <http://stad.gent/ldes/hva>
WHERE { 
?versie purl:isVersionOf ?priref.
} ORDER BY DESC(?versie)
}

4. voorbeeld: alle laatste versies van de records met associatie koffie:
PREFIX purl: <http://purl.org/dc/terms/>
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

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

Example 7:

Query om aantal associatie koffie te tellen:
PREFIX purl: <http://purl.org/dc/terms/>
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT COUNT(?label)
   WHERE{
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
}
Enkel koffie : ^ voor koffie, $ na koffie! (anders soms teveel resultaten indien koffiemolen bvb ook voorkomt).

COUNT()

PAGINATION

Stad Gent SPARQL endpoint limiteert resultaten tot 1000 rijen. Om de volgende rijen op te halen wordt gebruik gemaakt van OFFSET & LIMIT

PREFIX purl: <http://purl.org/dc/terms/>
PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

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

OFFSET: skip eerste x-aantal resultaten (per 1000 ophalen)

DATERING

EDTF & precisie

IIIF MANIFEST

****

Use SPARQL with python

1. Run SPARQL query with SPARQLWrapper

Documentatie SPARQLWrapper: https://sparqlwrapper.readthedocs.io/en/latest/main.html

Example:

from SPARQLWrapper import SPARQLWrapper, JSON
sparql = SPARQLWrapper(
    "https://stad.gent/sparql")
sparql.setReturnFormat(JSON)
sparql.setQuery("""
    PREFIX cidoc: <http://www.cidoc-crm.org/cidoc-crm/>    SELECT ?title FROM <http://stad.gent/ldes/dmg>     WHERE { 
      ?object cidoc:P102_has_title ?title
    } LIMIT 100
    """)
try:
    ret = sparql.queryAndConvert()
for r in ret["results"]["bindings"]:
        print(r)
except Exception as e:
    print(e)
   

2. Use cURL requests

Wanneer we een query schrijven in  de Virtuoso SPARQL query editor van stad Gent of de webbrowser van Comunica, kunnen we de SPARQL query kopiëren als cURL (control-shift-i > netwerk > query laten lopen > rechtermuisknop op sparql > copy > copy as cURL), deze cURL kunnen we hierna lokaal laten lopen. 



Use SPARQL with javascript

Create Comunica Query Engine: https://comunica.dev/docs/query/getting_started/query_app/