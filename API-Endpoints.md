# LDES (Linked Data Event Stream)

Linked Data Event streams published directly at the source containing information on objects from five cultural heritage organizations in the city of Ghent as well as links to the manifests where the images for the published objects can be fetched. 

There are five eventstreams, one for every participating cultural heritage organization. In addition three extra event streams are published: one documenting the agent lists from all five institutions and one documenting the thesaurus (concepts) from all five institutions, and one exposing exhibition data from Design Museum Gent.

## Design Museum Gent (Objects)

Event stream containing objects from the collection of Design Museum Gent. [more info here (todo:THIJS)]

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten

❗not all objects published in this event stream have images that are public available. This due to copyright restrictions and specific licensing with contemporary designers and manufacturers. Nonetheless, the descriptive metadata of the object is made public. Object that don't have an image published will result in the following error when opening the manifest: 

```
message:	"You don't have permission to access this resource"
```

## Design Museum Gent (Exhibitions)

Event stream (proof of concept) containing data on exhibitions organised by Design Museum Gent (starting from 2020). Each exhibition record is well documented containing location, dates as well as object numbers of objects from the collection of Design Museum Gent that were on display for the duration of the exhibition. 

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/tentoonstellingen

## STAM (Objects)

Event stream containing objects from the collection of STAM (city museum of Ghent). [more info here (todo:CHLOE)]

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten

## Huis van Alijn (Objects)

Event stream containing objects from the collection of Huis van Alijn. [more info here (todo:FLORE)]

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/hva/objecten

## Industriemuseum (Objects)

Event stream containing objects from the collection of Industriemuseum. [more info here (todo:SAAR)]

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/industriemuseum/objecten

## Archief Gent (Objects)

Event stream containing objects from the collection of Archief Gent:
- Old building plans Ghent (OA_535), 1671-1795. The collection contains around 3.500 drawings;
- Photo-archive of Geo Pieters, a press photographer (122 pictures);
- Pictures of the 'Stedelijke Commmissie van Monumenten en Stadsgezichten' (SCMS). At the moment 2.000 photos;
- Collection of Wynantz, 1820-1823: 134 drawings of the city;
- Kriegsalbum Gent, 1915-1916: 606 pictures of (German) soldiers during the First World War, made by German soldiers in Ghent.

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten

## Theseaurus (all 5 institutions)
## Agent list (all 5 institutions)


# storage API 
# image API 
