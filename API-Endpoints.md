# LDES (Linked Data Event Stream)

Linked Data Event streams published directly at the source containing information on objects from five cultural heritage organizations in the city of Ghent as well as links to the manifests where the images for the published objects can be fetched. 

There are five eventstreams, one for every participating cultural heritage organization. In addition three extra event streams are published: one documenting the agent lists from all five institutions and one documenting the thesaurus (concepts) from all five institutions, and one exposing exhibition data from Design Museum Gent.

## Design Museum Gent (Objects)

The mapping of the available metadata in this event stream can be found [here](https://app.gitbook.com/o/-MaDy7qNCF9HTgoNJPP6/s/-MaDyFunOfBA0nHUQZv_/datamappings/overzicht-velden-datamapping). This Event Stream currently contains **1.237 records** from the collection of **Design Museum Gent**. 
They are divided among the following **collections** (MensgemaaktObject.maaktDeelUitVan):
- Furniture ("meubels"): Middle Ages to Art Nouveau
- Model fragments ("modelfragmenten"): panels and ornaments of wooden furniture that were used to display and teach good craftsmanship
- Household electronics ("huishoudelijke apparaten"): mostly from the Belgian producer Nova
- Objects from the 1960s and 1970s ("jaren 1960" & "jaren 1970"): furniture, tableware, artworks, textiles, ... made in the 60s and 70s
- Italian postmodernism ("Italiaans postmodernisme"): many objects designed in the 1980s for Alessi, Memphis, ...
- Objects from particular designers ("Bořek Šípek", "Axel Enthoven", "Maarten Van Severen")

Art Nouveau and Art Deco objects are also published (with images) but these are not part of a named collection. They can be identified through the object number: objects starting with FH (Fonds Havermans) and most of the objects acquired in 1987 (object number starts with 1987-.
Design Museum Gent uses a different naming for partial and overarching records (for example a set of tableware containing multiple plates, forks, etc. or chairs and a table belonging to the same set). Overarching records have names that end in "-0_XX (amount of partial records)", while partial records end in "-1_XX", "-2_XX", ... depending on the amount of objects in a set. Only the overarching records have images that are publicly available and IIIF-manifests. 

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/objecten

❗not all objects published in this event stream have images that are publicly available. This due to copyright restrictions and specific licensing with contemporary designers and manufacturers. Nonetheless, the descriptive metadata of the object is made public. Object that don't have an image published will result in the following error when opening the manifest: 

```
message:	"You don't have permission to access this resource"
```

## Design Museum Gent (Exhibitions)

Event stream (proof of concept) containing data on exhibitions organised by Design Museum Gent (starting from 2020). Each exhibition record is well documented containing location, dates as well as object numbers of objects from the collection of Design Museum Gent that were on display for the duration of the exhibition. 

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/dmg/tentoonstellingen

## STAM - Ghent City Museum (Objects)

 The mapping of the available metadata in this event stream can be found [here](https://app.gitbook.com/o/-MaDy7qNCF9HTgoNJPP6/s/-MaDyFunOfBA0nHUQZv_/datamappings/overzicht-velden-datamapping).
The event stream currently contains **4.581 records** from the collection of **STAM**. STAM embodies Ghentian cultural heritage and focuses on the physical appearance of the city and city life in general. Therefore, the collection has a wide and diverse array of objects that are, each in their own way, related to Ghent. A selection of the event stream containing objects from the collection of STAM - Ghent City museum:
-	Cityscapes: painted and drawn scenes of Ghent, from the 16th century until today, that illustrate the transformation of the city
-	Collection Spruyt: Ghentian doctor Adolphe Spruyt gifted his Chinese collection of pottery, porcelain, furniture, textiles and paintings to the museum. The collection comprises objects from the seventh to the nineteenth centuries, as well as several items from the Han dynasty.
-	Coins and medals: a large and diverse collection of coins relating to Ghent
-	Stained glass: some 300 small stained-glass windows from which the majority date from the sixteenth century
-	City photography: STAM commissioned several photographers to portray Ghent in all its facets. Photographers include Karin Borghouts, Sanne De Wilde and Ives Maes.

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/stam/objecten


## Huis van Alijn (Objects)

The event stream currently contains **8.123 records** from the collection of **Huis van Alijn**. The mapping of the available metadata in this event stream can be found [here](https://app.gitbook.com/o/-MaDy7qNCF9HTgoNJPP6/s/-MaDyFunOfBA0nHUQZv_/datamappings/overzicht-velden-datamapping). 
The event stream of Huis van Alijn consists of the following **media**:

| MEDIA                                    |       |
|------------------------------------------|-------|
| Objects                                  | 1.673 |
| Digital collection (photo, video, audio) | 4.707 |
| Photo collection                         | 375   |
| Documents                                | 1.368 |

They are divided among the following **collections** (InformatieObject.gaatOver) (https://cidoc-crm.org/html/5.0.4/cidoc-crm.html#P129):

| **LEVENSFASEN**     |       |
|---------------------|-------|
| geboorte            | 244   |
| onderwijs           | 371   |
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

The event stream currently contains **8.792 records** from the collection of het **Industriemuseum**. The mapping of the available metadata in this event stream can be found [here](https://app.gitbook.com/o/-MaDy7qNCF9HTgoNJPP6/s/-MaDyFunOfBA0nHUQZv_/datamappings/overzicht-velden-datamapping).
Event stream containing objects from the collection of Industriemuseum.

The event stream of Industriemuseum consists of the following **media**:
| MEDIA                                 |                                  |
|---------------------------------------|----------------------------------|
| Objects                               | recordnumber starting with **V** |
| Photo Collection                      | recordnumber starting with **F** |
| Posters                               | recordnumber starting with **AF**|
| Documents                             | recordnumber starting with **D** |

The records in the eventstream are centered around the following **collections**: 
| COLLECTIONS AND THEMES   |                                  |
|--------------------------|----------------------------------|
| **Textile**              | interior textiles                |
|                          | fabric                           |
|                          | sample books                     |
|                          | textile machines                 |
|                          | passementerie                    |
|                          | photos of textile factories (mainly in Ghent)|   
| **Housing**              | photos mostly focused on worker's housing in Ghent such as **beluiken**|
|                          | household appliances             |
|                          | products for cleaning and personal hygiene|
| **Energy**               | light bulbs and fittings         |
|                          | switches and fuses               | 
|                          | gas burners, gas mantles         |
| **Printing**             | printing presses                 |
|                          | printing blocks                  |
|                          | letters                          |
|                          | fonts                            |
           
link: https://apidg.gent.be/opendata/adlib2eventstream/v1/industriemuseum/objecten

## Archief Gent (Objects)

The mapping of the available metadata in this event stream can be found [here](https://app.gitbook.com/o/-MaDy7qNCF9HTgoNJPP6/s/-MaDyFunOfBA0nHUQZv_/datamappings/overzicht-velden-datamapping).
Event stream containing objects from the collection of Archief Gent:

- Old building plans Ghent (OA_535), 1671-1795. The collection contains around 3.400 drawings. The drawings are recognized as 'masterpieces' by the government, due to their uniqueness and rarity in Flanders. Every drawings belongs to a file, which- in most cases - also contains an application form. So for example, we have the drawing 'OA_535_079_04_C_TE' that is part of the file 'OA_535_079_04'. The '_TE' refers to 'Tekening' (Dutch for 'drawing'). The application forms are not digitalized yet, but in the future, every file should consist a '_TE' and '_BR' (referring to 'brief', Dutch for 'letter'). On the website of CoGhent, it is only possible to search for pictures: every user should search on the object number of the drawing (for ex. OA_535_079_04_C_TE) AND NOT on the object number of the file. Some information, like the measurements, is unique for the drawing, other information, like the description, is relevant both for the drawing, as for the file in general. So, on the website, after looking for a drawing, people will be able to see both the specifics of the drawing, as the general file-information.
- Photo-archive of Geo Pieters, a press photographer (122 pictures);
- Photo-archive of Michel Burez, a photographer who worked for the Dienst Monumenten en Architectuur (service for monuments and architecture). The collection contains 3.400 pictures;
- Pictures of the 'Stedelijke Commmissie van Monumenten en Stadsgezichten' (SCMS);
- Collection of Wynantz, 1820-1823: 134 drawings of the city;
- Kriegsalbum Gent, 1915-1916: 606 pictures of (German) soldiers during the First World War, made by German soldiers in Ghent.
- Movieposters between 1938-1961: a collection of more than 9.000 movie posters. The posters are also recognized as 'masterpieces' because they are unique in their kind.

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/archiefgent/objecten

## Thesaurus (all 5 institutions)  

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/adlib/thesaurus  

## Agent list (all 5 institutions)  

link: https://apidg.gent.be/opendata/adlib2eventstream/v1/adlib/personen  


# storage API 
# image API  
Not all assets published in the event streams have images or images that are publicly available. You can check if there is a IIIF manifest by using the following code:  
```
try:
    # code that may cause errors
except:
    # code that handle exceptions
else:
    # code that executes when no exception occurs  
```  

E.g.:  
```
def image(request):
    x = random.randint(0, len(iiifmanifesten))
    manifest = iiifmanifesten[x]

    try:
        response = urlopen(manifest)
    except ValueError:
        return image(request)
    except HTTPError:
        return image(request)
    else:
        print(response)
        data_json = json.loads(response.read())
        print(data_json)
        iiif_manifest = data_json["sequences"][0]['canvases'][0]["images"][0]["resource"]["@id"]
        print(iiif_manifest) 
```  