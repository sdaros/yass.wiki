## 1st Paragraph: Intro

## 2nd Paragraph

- Here we will introduce you to Hydra and help you get started with
building your APIs using its power {type: describe, define}.

## Organising

- Motivation

Put yourself in Alice's position. You stumbled upon an old chest in 
the attic and find what appears to be an old collection of maps from
the late 19th century. You recognize the author of these maps, a 
Hermann Berghaus as one of your great grandafthers. You ask your
grandfather about this collection and you find out that Hermann was
a cartographer who worked for the Justus Perthes Publishing house.
This publishing house was, during its peak years, world renowned for
its high quality maps and expeditions.
As you go through the collection, you see an old map from 1875 of
Africa, and attached to this map you find a picture and some notes.
You quickly notice that the picture is of Hermann Berghaus and
attached are his field notes he took during his hot-baloon expedition
to map out the African Sahara.

Unfortunately, you start to notice that the map and notes are starting
to degrade in quality and wonder, if you could perhaps digitalise
them. You do some research and find that this Justus Perthes
Collection is being archived by a Library in Gotha, Germany. After
talking to the librarians at Library you realise that they have been
looking for someone to write an application to digitalise all the
objects in the collection.

Luckily, you have some experience with app development, but the
librarians don't. You think to yourself, there has to be some way to,
in a way, declaritively define the data we want to model. I am use
to keeping track of my notes with Markdown, so let's start with that.

First we open a new markdown file and note some of the questions we
still have, and lets define our objectives and assumptions:

```markdown

# Justus Perthes Collection

Lets keep track of our notes here.

## Open Questions

- What *properties* of a *Map* do we need to model?
- How does the user create new *Maps*?

## Assumptions

- We only want to keep track of maps.

## Objectives

- Be able to create new maps and upload scanned copies time

```

## Step 1: So, Where Do We Start?

We know that at this point, our goal is to build an application to help us with 
organising and digitizing the maps of the Justus Perthes collection.

A good first step is to start modelling our data requirements.

There are many different modelling paradigmas we could consider, but
for the sake of brevity, I will only talk about three of them.
We could model our Map as a *Graph* (RDF), an *Object* (JSON) or 
a *Table* (Relational). It's important to make this distinction
because each of these three "Modelling Philosophies" use slightly
different words to express very similar (but not identical) concepts.
I will start by modelling our Map as a JSON Object (also known as a
data structure, complex type, python dictionary, etc.), and we can compare
and contrast this model to the other examples that follow. 

```json
# A Map belonging to the Justus Perthes Collection
{
  "Map": {
    "Title": "Flora Map of Africa and Australia",
    "Author": "Hermann Berghaus",
    "Scale": "1 : 30 000 000"
  }
}
```

In the object oriented world, our Map "Flora Map of Africa and 
Australia" would be an *Object* of the *Class* Map which defines three
properties, Title, Author and Scale. Here is what our diagram would
look like in UML.

```plantuml
class Map {
  Title: String
  Author: String
  Scale: String
}
```
Now, you may be asking, how would the savants of the RDF world refer
to our Map? Our "Flora Map of Africa and Australia" is called a
*Resource*, and its properties are modelled as a set of 
`Map --> Property --> Value` sequences (a so called *Graph*)
Each one of these "sequences" is referred to as a *Triple* in RDF 
parlance. RDF refers to each component in a *Triple* as 
`Subject --> Predicate --> Object`. The following example should explain
this a bit better:

```json
# An RDF Graph (a set of Subject-->Predicate-->Object Triples)
# Subject --> Predicate ---> Object/Value
#   |             |                |
#   v             v                v
[
{ "Map":     {"Title":    "Flora Map of Africa and Australia"} },
{ "Map":     {"Author":   "Hermann Berghaus"} },
{ "Map":     {"Scale":    "1 : 30 000 000"} }
]
```

TODO: Include picture of graph

Modelling RDF using a JSON like syntax, in this way, is of course a 
travesty. Thankfully, [JSON-LD](http://json-ld.org) was invented to
make modelling RDF with JSON possible:

```json
{
  "@context": {
    "@id": "example.app/ns/map",
    "@type": "@id",
    "Title": "http://schema.org/Title",
    "Author": "http://schame.org/Author"
  },
  "Title": "Flora Map of Africa and Australia",
  "Author": "Hermann Berghaus",
  "Scale": "1 : 30 000 000"
}

```

Now from a relational context. Our Map would be a "Table" with 3
columns.

**Map**

| Title | Author | Scale |
|-------|--------|-------|
| Flora Map of Africa and Australia | Hermann Berghaus | 1 : 30 000 000 |


Of course we don't want to *just* model our data. We also want to
build an application that can help us manage and organise our maps.
It would be good to use a tool and technique that can help us model
our data and define a REST API around it. Luckily, there are no 
shortage of such tools:

 - [RAML](http://raml.org)
 - [Swagger](http://swagger.io)
 - [JSON Schema](http://json-schema.org)
 - [Hydra](http://hydra-cg.com)

I'm a big YAML fan-boy, so I'll arbitrarily choose RAML to start off
with, then we can compare it with Swagger and Hydra.

The RAML documentation is very good and their 
[200 Tutorial](http://raml.org/developers/raml-200-tutorial) provides
and excellent overview of the language. We will use the 
[Schema feature](http://raml.org/developers/raml-200-tutorial#extract-schemas)
of RAML to define our Map resource.

```raml
#%RAML 1.0
title: Justus Perthes Collection API
baseUri: http://perthes-api.com/{version}
version: v1

schema:
  
/maps:
  get:
    responses:
      200:
        body:
          application/json:
  post:
```

### Building

- Intro sentence
- more

For our use case of being able to create new maps.

`
```
# Justus Perthes Collection

Lets keep track of our notes here.

## Open Questions

- What *properties* of a *Map* do we need to model?
- How does the user create new *Maps*?

## Assumptions

- We only want to keep track of maps.

## Objectives

- Be able to create new maps and upload scanned copies at the same
time

## Data Modelling

\```json
# A Map belonging to the Justus Perthes Collection
{
  "Map": {
    "Title": "Flora Map of Africa and Australia"
    "Author": "Berghaus, Hermann"
    "Scale": "1 : 30 000 000"
  }
}
\```
```


- Start with Classes
- Model Properties with "literal" values
- Support for basic CRUD Operations (fetch a Resource)
- Model Relationships
- Views?

- TODO: go over hydra docs and write down where we have questions and
what these questions are.

- On Structure:
  - provide all *A*nalogies (using a very Object-oriented thinking)
   and show them as *D*iagrams (using RDF graph connections) while
   showing the *E*xample structure in JSON (use JSON-LD extensions
   later on). Explain in plain english then perhaps give a technical
   definition.


