# The Data
This part of the wiki describes in a more advanced way how I imported, cleaned and modified my data.

## Retrieving the Data
We start by using a SparQL query.
The query looks like:
```sparql
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX foaf: <http://xmlns.com/foaf/0.1/>
    SELECT * 
    WHERE {
        <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
        ?type skos:prefLabel ?typeLabel.
        ?cho edm:object ?type.
        # ?cho dc:title ?title.
        # FILTER langMatches(lang(?title), "ned")

        # kijk of het woord portret voorkomt in de title of de description
                ?cho (dc:title | dc:description) ?beschrijving.   
                FILTER(REGEX(?beschrijving, "portret"))  
            

                # Geef evt. een verwijzing naar het plaatje als het er is
                OPTIONAL {
                    ?cho dc:title ?titel.
                    ?cho dct:created ?date.
                    ?cho foaf:depiction ?imgLink.

                }

            }LIMIT 10000

```
The data that's retrieved and parsed trough the json function of d3 is formatted as objects within one array.
```javascript
{head: {…}, results: {…}}
head: {link: Array(0), vars: Array(7)}
results:
bindings: Array(7203)
[0 … 99]
[100 … 199]
100:
beschrijving: {type: "literal", xml:lang: "ned", value: "Groepsportret van jongens en meisjes poserend bij een hut"}
cho: {type: "uri", value: "https://hdl.handle.net/20.500.11840/888799"}
date: {type: "literal", value: 1897}
imgLink: {type: "literal", value: "http://collectie.wereldculturen.nl/cc/imageproxy.a…&port=17581&filename=images/Images/RV//a15-11.jpg"}
titel: {type: "literal", xml:lang: "ned", value: "Groepsportret van jongens en meisjes poserend bij een hut"}
type: {type: "uri", value: "https://hdl.handle.net/20.500.11840/termmaster1397"}
typeLabel: {type: "literal", value: "foto's"}
__proto__: Object
```


Whereas the variabel gallerij is declared through: 

```javascript
            let gallerij = data.filter(obj => Object.keys(obj)
            .includes("imgLink")
            
            );

```
We filter all the data and check if the data contains the imgLink property.

As you can see we get a lot of properties. Some properties were needed to get the right query results. However they are not needed in our application. So we start deleting those properties with the following code:

```javascript
            gallerij.forEach(element =>  {
                delete element.cho
                delete element.type
                delete element.typeLabel
            });

```

So now we have data that looks like this:
```javascript
100:
beschrijving: {type: "literal", xml:lang: "ned", value: "Groepsportret van jongens en meisjes poserend bij een hut"}
date: {type: "literal", value: 1897}
imgLink: {type: "literal", value: "http://collectie.wereldculturen.nl/cc/imageproxy.a…&port=17581&filename=images/Images/RV//a15-11.jpg"}
titel: {type: "literal", xml:lang: "ned", value: "Groepsportret van jongens en meisjes poserend bij een hut"}
__proto__: Object

```

However there is one value that differs too much in all the objects. And that is the date value. So let's start cleaning up!

## Cleaning Data
So in order to clean the data we need to determine what kind of data we eventually want.
I choose for the year format. I want to have a 4-digit year as a number value and not a string.

```javascript
gallerij.forEach(element => {
                 
                 element.date.value = element.date.value
                 .toLowerCase()
                 .replace("ca. ", "")
                 .replace("ca.", "")
                 .replace("voor", "")
                 .replace("/", " ")
```

Let's take a look step by step.
Why do we use the `toLowerCase()` method? Because we want to remove all occurrences of non digit values. So we better start to unify it all to lowercase. That saves us writing code.

then we use the replace method to replace some values that are found in the strings which we don't want. So we replace the bit with an empty string.

So now we are left with data that contains some strings that have multiple years and an hyphen symbol.
```javascript
                 //vervang alle streepjes in de data
                 .replace(/-/g, " ")
```
Now those are gone aswel! We use this format to find all the hyphens in a string instead of just the first one.

So now we need to remove all the excess data. Let's remove all the months that were written in letters:
```javascript
                 //Vervang alle maanden
                 .replace("januari", "")
                 .replace("februari", "")
                 .replace("maart", "")
                 .replace("april", "")
                 .replace("mei", "")
                 .replace("juni", "")
                 .replace("juli", "")
                 .replace("augustus", "")
                 .replace("september", "")
                 .replace("oktober", "")
                 .replace("november", "")
                 .replace("december", "")
                 //Vervang alle numerieke maanden
```

The structure of the data is so random and faul that I choose to only keep the last digits of the string.

```javascript
                //Verwijder alle witruimte voor en aan het end van de string
                .trim(" ")

                //only keep last year from entry
                .substr(-4, 4)
```

So first we trim the string so we can use the .substr method. We start at the last 4 chars and only want the remaining 4 chars.

And now we make a number from it so that we can use it in D3!

```javascript
                // String naar nummer
                element.date.value = parseInt(element.date.value)

```



