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

The event stream currently contains **8.123 records** from the collection of het **Huis van Alijn**. The mapping of the available metadata in this event stream can be found [here](https://app.gitbook.com/o/-MaDy7qNCF9HTgoNJPP6/s/-MaDyFunOfBA0nHUQZv_/datamappings/overzicht-velden-datamapping). 
The event stream of Huis van Alijn consists of the following **media**:

| MEDIA                                    |       |
|------------------------------------------|-------|
| Objects                                  | 1.673 |
| Digital collection (photo, video, audio) | 4.707 |
| Photo collection                         | 375   |
| Documents                                | 1.368 |

They are devided among the following **collections** (InformatieObject.gaatOver) (https://cidoc-crm.org/html/5.0.4/cidoc-crm.html#P129):

| **LEVENSFASEN**     |       |
|---------------------|-------|
| Geboorte            | 244   |
| Onderwijs           | 371   |
| communie            | 203   |
| huwelijk            | 406   |
| dood/rouw           | 81    |
| **JAARKALENDER**    |       |
| nieuwjaarsdag       | 236   |
| Pasen               | 104   |
| carnaval            | 30    |
| valentijn           | 141   |
| 1 april             | 28    |
| moederdag           | 11    |
| vaderdag            | 17    |
| Kerstmis            | 114   |
| Drie Koningen       | 6     |
| Sinterklaas         | 277   |
| verjaardag          | 64    |
| **VRIJE TIJD**      |       |
| circus              | 2.152 |
| poppenspel          | 85    |
| optocht             | 194   |
| kermis              | 299   |
| zesdaagse           | 62    |
| vakantie            | 607   |
| **DAGELIJKS LEVEN** |       |
| lichaamsverzorging  | 82    |
| huishouden          | 323   |
| rook                | 86    |
| speelgoed           | 1036  |
| huisdier            | 123   |
| voeding             | 1.264 |
| vervoer             | 305   |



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
