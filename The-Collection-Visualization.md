# Welcome to the functional-programming wiki!
This wiki will be the main document of this project. Follow every step from concepting to developing.

## Table of Contents
- [Welcome to the functional-programming wiki!](#welcome-to-the-functional-programming-wiki-)
  * [Table of Contens](#table-of-contents)
  * [Objective](#objective)
  * [Research](#research)
    + [NMVW Collection](#nmvw-collection)
    + [D3 Package](#d3-package)
    + [The SparQL Query](#the-sparql-query)
  * [Concept](#concept)
    + [The Idea](#the-idea)
    + [Sketches](#sketches)
  * [Credits](#credits)

## Objective
The NMVW wants us to create a digitale (interactive) visualization about their complete collection which they can use for their exposition at the Tropenmuseum in Amsterdam.

Some core requirements:
* D3 Library
* Importing Data (SparQL)
* Modifying Data
* Show the data in a visualization

Note: Project will be developed within the Google Chrome environment. 

## Research
This section of the wiki describes all the research prior to and during the project.

### NMVW Collection
The collection contains 757968 (as of 4-11-2019) objects that are collected all over the world by the Dutch. This collection has been made public in a digital database in which we can navigate. We can also write specific SparQL queries.

The collection can be filters in different kinds of categories. Such as object type, heritage, but also date.
I will be focussing mainly on the heritage part was I want to display the data on a map.

We will retrieve, modify and publish the data in an appealing way.

### D3 Package
I never worked with D3 before. What I do know that it is a JavaScript package which we can use to make nice visualization to display in a browser. The package is to be used with raw data, html and css. 

The developers of the library describes it as such:
> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.

I will use D3 as a local package installed through NPM.
`NPM Install D3` does the trick 😉 

### The SparQL Query
The collection is built within a SparQL environment. It is an environment in which we can call data via queries and manipulate that data trough JSON manipulation.

## Concept
The objective is to create a concept with the broad collection of the NMVW and D3.

I want to show the visitors of the museum the amazing numbers/collection that can be found within the whole archive and exhibition.

### The Idea
I want to map all the numbers on a world map according to regions that the exhibitions consist of. By doing so I want to try to give as much fun information as possible to make the product interesting and fun at the the same time.

I want to make a visualization in which people discover more pictures that can be found at that very moment in one of the available exhibitions.

The visitor can see what 

The collection that can be found at [Collectie](https://collectie.wereldculturen.nl/) has a filter option that lets the visitor search for objects that are part of an exhibition. And can be seen at that very moment. I want to focus on portrait pictures within the complete collection. And display them as a big wall of pictures. These pictures are then grouped in sections. Just like a family wall.

### Moodboard
[Pinterest Moodboard](https://pin.it/ijrbqyvs5xtlhr)
![Moodboard](https://i.imgur.com/N1cedtZ.jpg)

### Sketches
![Control Options](https://i.imgur.com/7auIVpq.jpg)
![Data Flow](https://i.imgur.com/74NhMm9.jpg)
![Selectors](https://i.imgur.com/Dk0Qxex.jpg)
![Landing Page](https://i.imgur.com/Q29fwJs.jpg)
![Audience with exhibition](https://i.imgur.com/fFyZYsZ.jpg)
![Nested Values](https://i.imgur.com/PNCa8mD.jpg)
![Nested data in application](https://i.imgur.com/Rf17FNy.jpg)

## Credits
Ivo for SparQL

Laurens and Danny for lectures about coding and the product

Rick for concepting

TroopenMuseum for working space







