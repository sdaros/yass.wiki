# NEXT:

- Go through the [Pandoc Hackers](http://johnmacfarlane.net/BayHac2014)
  excersises [here](http://johnmacfarlane.net/BayHac2014/exercises.pdf)
  to a get a feel for it. Use yesod with pandoc to define route names
  that match markdown documents that will be rendered with pandoc.
- write a pandoc extension to parse yaml into a recursive html table
- print sysmod vorgehensmodel

## Meta

### Mission

Our Mission is to help curve businesses' overreliance on spreadsheets
for simple data modelling/management tasks. We believe we can contain
"spreadsheet abuse" by allowing the user to easily transition 
their spreadsheet to a web-based app.

## State the Problem


```yaml
id: PRB01
text:
  It is difficult to insert structured data into plain text
  in a way that can be easily understood by, and shared with, others.
alt-text:
  It is difficult to keep track of information to manage and support
  processes that are ad-hoc, dynamic and complex. The difficulty of
  sharing this information, in a way that is easily accessible and
  understandable, increases exponentially with the number of
  participants involved.
example:
  You want to share your requirements document with the project
  stakeholders. You E-Mail the document to your client and the
  attachment is too big for their mail server. You E-Mail the document
  to your design agency and their version of Microsoft-Office for
  Mac OSX isn't compatible with your document.
```
## Identify Objectives

```yaml
id: OBJ01
text:
  The solution should incorporate easily in users' existing workflow.
alt-text:
example:
  If users just want to be able to make their spreadsheet files
  self-descriptive, than let them do just that.
---
id: OBJ02
text:
  The solution should encourage tight feedback loops to the domain expert.
alt-text:
example:
  Representations of data model should be easy to understand and manipulate by domain experts.
---
id: OBJ03
text:
  The solution should seek to fuse the different phases in the software development lifecycle together.
alt-text:
example:
---
id: OBJ04
text:
  The solution should be framework agnostic.
alt-text:
example:
  Eve provides a good foundation for making this hapen. By defining common actions we can abstract away from the underlying framework.
```
## Identify Stakeholders

```yaml
id: STK01
text:
  Power-User
concern:
  - efficiency
  - effectiveness
priority:
  High
---
id: STK02
text:
  Developers
concern:
  - API
  - Ease-of-Integration
priority:
  High
---
id: STK03
text:
  FLOSS Community
concern:
  - Interoperability
  - Ease-of-Contribution
  - Transparency
```

## Solution (System idea)

Help the user in transitioning from loosely coupled spreadsheet to a proper application.

** Open Questions **

- What do we mean here by "loosely coupled"?

- What do we mean by "proper"?

### Subsystem

Establish a *technique* and provide a *tool* to assist the user to
easily and intuitively *CRUD* structured data in plain text.

### Ideal solution

The User wants to track completion on a project they are working on. She opens a word document and types in her prose. The computer recognises her intention and imports the structured data she needs with the correct schema. The computer than visually presents the data to her in an optimal way, allowing her to seemlessly understand the data. 

The system notifies her team members of the relevant data for them and presents in to them so that they can also manipulate if they choose.

### Worst solution

The user must first create a document and exactly select the "document type", before they themselves know what they want to do with the document. If they get this far, the system then forbids them to insert any sort of data if the user has not specified the schema before hand. Any deviations from the schema are strictly vorbidden. Inserting new data can be done using a proprietary markup language that is over-engineered. Sharing the document is not possible because the proprietary binary format is not supported by any programs or libraries. 

**Assumption**

- fixed-width terminal restriction
- The team is geographically distributed, and operates within a
heterogenous software environment. If everyone is using Microsoft
Windows and Word then the problem is probably a non-starter.
- Best use case is to support ad-hoc processes whose data requirements
are uncertain and frequently changing.


## Base-architectures

### BA01-MVC

The  Model-View-Controller pattern provides a useful construct to use as our base architecture.
![Base architecture diagramm: Model-View-Controller](https://github.com/sdaros/yass/wiki/res/ba01.png)

#### Model

A *model* can be conveyed, in its simplest form, as a collection of *resources* in a self-descriptive yaml file. A resource can be formally defined in an external schema (such as http://schema.org/Map) or simply ad-hoc by the user. The mechanisms of how the model is stored (The "Persistence" component) can be safely abstracted from the user (similar to how ORMs in most popular Web-Frameworks function).

#### Controller

The job of the controller in our system is handeled by the *Mapper*. 

**Offene Frage**

- How do you break down the component into a class or interface?

```yaml
# Architectural Recommendations
"@context": {"@vocab": "http://schema.org"}
---
id: BA01S01
name: pandoc
description:
  pandoc serves as an excellent mapper for plain documents.
model:
  basic:
```
![pandoc (Basic)](https://github.com/sdaros/yass/wiki/res/pandoc-basic.png)
```yaml
  client-server:
```
![pandoc (Client-Server)](https://github.com/sdaros/yass/wiki/res/pandoc-clientServer.png)
```
---
id: BA01S02
name: browsix
description:
  browsix lets one run unix processes in the browser. This could help us when the client wants to use yass from a webbrowser in a client-server like fashion. See pandoc (intermediate). 
model:
```
![browsix](https://github.com/sdaros/yass/wikie/res/browsix.png)

#### View


### Technique

- The technique for CRUDing the structured data *should* not interfere with the user's editor's workflow. The editor can simply treat the data as unstructured plain text.

- The user *should* be able to CRUD the data in a fixed width terminal (restriction).

### Tool

- The tool's **only** job is to give the user a context-suitable
interface for CRUD operations. The tool **must** default to showing
\```yaml plaintext if it is operating in an environment that does not
have a well defined context-suitable interface.

- The tool we provide is **not** an editor.

- The tool *should* not perform operations on the structured data.
Filtering/Sorting is the job of client-side Javascript.

- The tool is **not** a spreadsheet.

### Structural

The  Model-View-Controller pattern is useful to help explain the
components of our system and how they interact with each other.

![MVC](https://github.com/sdaros/yass/wiki/res/MVC.png)

#### Model

A *model* can be conveyed, in its simplest form, as a collection of
*resources* in a self-descriptive yaml file. A resource can be
formally defined in an external schema (such as http://schema.org/Map)
or simply ad-hoc by the user. The mechanisms of how the model is
stored can be safely abstracted from the user (similar to how ORMs
in most popular Web-Frameworks function). The following example
illustrates how this would look:

![Model](https://github.com/sdaros/yass/wiki/res/Model.png)

### Behavioural

#### Technique

There are a few options available when determining which "technique"
of inserting structured data in plain text is optimal. At first we
have to decide which markup language to use. After that, we can decide
how we insert the structured data in the plain text.

| Markup Language | Pros | Cons |
|-----------------|------|------|
| XML       | all advantages of XML (namespacing, etc.) | One can't write XML by hand |
| toml      | very simple | not really structured; relatively new|
| yaml      | easy to read; easy to write; mature standard | can be confusing/complicated |
| json      | very simple | not as easy to read/write as yaml; |

| Insertion method | Pros | Cons |
|------------------|------|------|
| Syntax-highlighted code blocks (With Github-flavoured Markdown) | It's awesome | It's not really a standard |

**FAQ**

- What if the user just wants to insert simple tabular data, using the
  built in markdown table syntax?
  - I think it is more important to have a clear seperation between
    the "substance" of the data and its "representation". Supporting
    *only* one technique (the \```yaml``` syntax) reenforces this
    distinction.

#### Tool

The tool focuses on simplifying CRUD operations for the user.

The *C* stands for *Create/Insert* and it provides a context-suitable
interface (that is, a *Context View*) which the user can use when
creating new document-types or appending to an existing document set.

The *R* stands for *Read/View* and it allows us to see the data.

- possible autocompletion features (to help users insert RDF data)?

#### Possible syntax

COMMIT `requirements.yaml`


##### Context-suitable interface (Context View)

- HTML forms for the structured data when the user is viewing with a
web browser (with auto-completion features)

## Requirements

```yaml
id: REQ01
type: 09a-functional
description: |
  The user *can* easily query a resource-collection
use-case:
rationale:
  Our system would be of limited use without this functionality.
originator: [STK01]
solutions:
  - id: REQ01-SOL01
    description: |
      We should be able to query yaml documents on the command line
      using SPARQL syntax like this:
      <code>
      $ cat journal.yaml | yass -select $start_time, $end_time \
        | yass -select *, $work_duration AS ($end_time - $start_time)
      </code>
fit-criterion:
customer-satisfaction:
customer-disatisfaction:
priority:
conflicts:
---
id: REQ02
type: 11-usability
description: |
  The web UI should be seperated into distinct modes. This should
  provide a sort of "functional namespace" similar to vim modes.
use-case:
rationale:
  This will give the user a better "overview" of the functionality of
  the app.
originator: [STK01]
solutions:
  - id: REQ02-SOL01
    description: |
      have 3 different modes: Edit mode, Explorer mode, Evaluator mode
fit-criterion:
customer-satisfaction:
customer-disatisfaction:
priority:
conflicts:
---
id: REQ03
type: 10-look-and-feel
description: |
  The user should always be able to interact with a "context-suitable"
  interface.
use-case:
rationale:
  This will allow the user to be more efficient while using our tool.
originator: [STK01]
solutions:
fit-criterion:
customer-satisfaction:
customer-disatisfaction:
priority:
conflicts:
---
id: REQ04
type: 11-usability
description: |
  The user should be able to easily discover where a
  resource-collection is located.
use-case:
rationale:
  Resource-collection should be easy to find.
originator: [STK01]
solutions:
  - id: REQ04-SOL01
    description: |
      A clean URI structure will allow the user to navigate and browse
      through multiple resource-collections. An example could look
      like this: `http://cip.li/yass/Diary`
fit-criterion:
customer-satisfaction:
customer-disatisfaction:
priority:
conflicts:
---
id: REQ05
type: 11-usability
description: |
  A power user should be able to directly edit a resource-collection.
use-case:
rationale:
  We want to lower the barrier to entry as much as possible.
originator: [STK01, STK02, STK03]
solutions:
  - id: REQ05-SOL01
    description: |
      The user should be able sshfs mount the server directory so that
      he/she canedit the `.yaml` files directly. The server can then
      deal with the complexity of mounting the underlying persitence
      layer (be it a database or simply ipfs) via FUSE.
fit-criterion:
customer-satisfaction:
customer-disatisfaction:
priority:
conflicts:
---
id: REQ06
type: 09a-functional
description: |
  The user can easily manage multiple presentations for resources
use-case:
rationale:
  We want to allow the user to present their model in the most suitable way for their use-case.
originator: [STK01]
fit-criterion:
customer-satisfaction:
customer-disatisfaction:
priority:

```
# Terminology

```yaml
# using ADEPT methodology
term:
  structured data:
    analogy: # A
      excel spreadsheet
    diagram: # D
      screenshot
    example: # E
      simple spreadsheet about project management requirements
    alt-def: # P: Plain-english
      data that all have the same format/fields you save in
      spreadsheets or in a relational database.
    definition: # T: Technical definition
      structured data refers to data that conforms to a fixed schema.
---
term:
  semi-structured data:
    analogy:
      excel spreadsheet
    diagram:
    example:
      simple spreadsheet
    alt-def: # P: Plain-english
      data whose fields are not necessarily well defined
    definition: # T: Technical definition
      data that do not have a well defined schema
---
term:
  schema:
    definition:
      a formal descriptions of the structure (semantics) of a data
      model.
    analogy:
      table in a relational database.
    diagram:
    example:
      a unix timestamp is a uint64
    alt-def: >
      A schema defines what your data should look like. It tells you
      what columns to put into your spreadsheet.
---
term:
  data:
    definition:
      known facts that can be recorded and that have implicit meaning.
    analogy:
    diagram:
    example:
      Product name, product unit price
    alt-def: >
      Something that you want to record and keep track of.
---
term:
  dynamic document: #TODO
    definition:
      data that has a well defined schema
    analogy:
      excel spreadsheet
    diagram:
      screenshot
    example:
      simple spreadsheet about project management requirements
    alt-def:
      data that all have the same format/fields you save in spreadsheets
---
term:
  concept:
    definition:
      our mental representation of a category (class of objects).
    see-also:
      - resources (as used in a RDF domain)
    analogy:
    diagram:
    example:
      Is this chair safe to sit on?
    alt-def: >
      Our concepts embody our knowledge of the world. They tell us
      what things there are and what properties and relationships
      they have. A concept is usually not associated with a well
      defined schema, since it is subjective, goal oriented and,
      therefore, incomplete.
---
term:
  mental representation:
    definition:
      A mental model
    translation:
      "@de": >
        Denkmodell: gedanklich konzipiertes Modell der Funktion oder
        Struktur von etwas, hypothetischer Entwurf
---
term:
  category:
    see-also: class (as used in a object-oriented domain)
---
term:
  metadata:
    definition:
      structured information that describes, explains, locates or
      otherwise makes it easier to retrieve, use, or manage an
      information resource.
    example: |
      Metadata is usually included for the following purposes:
      - description
      - administration
      - legal requirements
      - technical functionality
      - use and usage
      - preservation
    alt-def:
      data about data, for instance, the owner of a github repository,
      the licence of the repository.
---
term:
  descriptive metadata:
    definition:
    example:
      title, description, tags, media-type
    alt-def:
      describes a resource for purposes such as discovery and
      identification. It can include elements such as title, abstract,
      author and keywords.
---
term:
  structural metadata:
    definition:
    example:
      The fact that an order "is associated with" 1..n Products. This
      relationship could be embedded directly into the yaml object.
    alt-def:
      indicates how compound objects are put together, for example,
      how pages are ordered to form chapters.
---
term:
  adminstrative metadata:
    definition:
    example:
      the creator of the resource, last modification time, licensing
      and access information.
    alt-def:
      Provides information to help manage a resource, such as when and
      how it was created, and who can access it and other technical
      information such as file type
```

# Notes

#### Structured data

- [TJSON](https://www.tjson.org/)
([blog post](https://tonyarcieri.com/introducing-tjson-a-stricter-typed-form-of-json)
can also be used if we just want to add strong types to our data.
Adding a simple `@context` header to the resource will then also make
it JSON-LD complaint, which is cool.

#### Filtering / Querying

- Do filtering/sorting from tables javascript side. This will reduce
the complexity in our codebase and allow us to keep things simple.

#### Including a component/app/concept

Possible syntax could look something like this (inspired by
pandoc filter syntax):

\```app:requirement.viewAs.uml

"@include": "http://github.com/sdaros/requirements-viewAs-plantuml"

\```

#### The Smallest-Liberal Core

```
          Model              Controller               View
     _______|_______    _________|_________   __________|__________
    |               |  |                   | |                     |
    v               v  v                   v v                     v
cat requirements.yaml | js-yaml | mustache - requirements.viewAs.uml

```

#### Building a View

We can use a, more or less, standard naming convention to specify
views for specific concepts. Here we are dealing with a .plantuml
file that is a mustache template.
```
  concept
     |   represented
     |         |    in
     |         |     |
     v         v     v
requirement.viewAs.uml
```
- it also seems to be the case that pandoc markdown supports fenced
code blocks, within which, one can define classes. You can then create
filters do something based on the class type. There is already a
filter for pandoc to convert plantuml code blocks into embessed .svg
images.

#### Explaining our idea

- I guess we are kind of like a rapid software prototyping tool for
developers and data analysts. The analyst can use our tool to define
what data needs to be captured and how it should roughly be displayed
before hard-coding the software.
 - words: [CMS, Wissensdatenbank, "Kollaboration-Tool", Spreadsheet,
 Intranet]

 ```{.yaml}
 # ADEPT Methodology
analogy: Think of marrying Excel with Wordpress.
diagram: |
  TODO: we need to find a really common usecase for using an Excel
  spreadsheet. Then a common use case for wanting to present that
  online.
example: |
  TODO: see diagram. Although it would be best to customise it based
  on the audience you are speaking with.
plain: |
  Help domain-experts that have been modelling their data ad-hoc in
  an excel spreadsheet to make the transition to a web-based app.
 ```

- I guess one could say we sit at the intersection of spreadsheets and
full blown software. We could to some extent make it easier to program
something "real" from our implementation.

- think of it as npm for ui-elements (using semantic web technology
to keep track of content, and its possible representations)

#### Leveraging Pandoc

We can use Pandoc's filters to our advantage. Using these filters we
can simply convert, for example, Yaml code blocks or plantuml code
blocks into a suitable representation inside the outputted HTML
document.

The user would see a vertically split screen with the plain text on
the left pane and the rendered text on the right pane. While the user
is typing text in the left pane, the right pane is **not** updating.
When the user stops typing (after a short delay) the right pane is
updated. This happens server-side with pandoc. The idea is that the
server somehow knows where the cursor of the client is within the
text document and selectively updates that part of the abstract-syntax
tree and sends the rendered version back to the client.


#### Leveraging Eve

Eve also really embraces the philosophy of literate programming. In my
opinion though, it doesn't go (yet) quite far enough. It does however
provide very useful abstractions (actions, databases, transactions) to
help one quickly develop useful applications. Eve's motto is: start
with your application by defining your intention first, using markdown.
Yass' motto is: start organically (with prose and/or data) and create
an app around your data, only when you *actually* need it. 

It would be interesting to have our ```yaml``` codeblocks as a macro
for the Eve `commit` action for "records"

#### Open Questions


- How will we handle internationalisation (when displaying numbers,
currency, dates, etc.)?
  - Well, we have data fields that have one single value but many different representations. An example of this would be a localised RFC-2289 Date. the Date field represents one (common) point in time. But, this point in time can be represented in many different ways, for instance as a unix epoc or as a RFC-2289 with different localization options for the day of the week and month. 

- Is it possible to use pandoc as our Controller (locally) and parse
the current Markdown we are working with to an AST that only
selectively updates the DOM when we change something?

```
  Model
(Resource)
(Concept)
(Filehandle)
Project.md
|
|           Model
|       (filehandle)
|----> Requirements.yaml
        |
        |                  View
        |            (Representation)
        |-- view-as --> PlantUML Diagramm
                      |
                      |-- @type ---> text/plantuml
                      |
                      |-- is_rendered_with
                      |      |
                      |      --- Template --------------> Controller
                      |                                     (Logic)
                      |                                        |
                      |                                        |
                      |<--------- @type: image/svg ------------

```
# Pitching

### LEAS

#### Liefern (Was habe ich?)

- eine Philosophie (Transparenz, Interoperabilität, Offenheit) von
Open-Source Community und UNIX stark geprägt. Eine Design-Auge für
einfache, minimalistische Lösungen.

- Eine stark geprägte interesse an Modellierung, Systemstheorie,
Softwareentwicklung.


#### Erzielen (Was bewirke ich?)

- damit der Nutzer nicht gezwungen ist ein neues Spreadsheet zu
öffnen, wenn er nur ein paar Daten in seinem Bericht einfügen
möchte.

- damit der nutzer schnell ein App bauen kann um ihn bei der Datenerhebung zu helfen.

- damit der nutzer bei neuen unbekannten Prozesse besser dokumentieren kann.

#### Agieren (Was mache ich?)

- Motto: Create your app around your data.

- reduce spreadsheet abuse.

#### S

- The domain experts are already the experts, avoid inefficiencies and misunderstandings by providing those with a DIY attitude the tools to build out their apps around their data. 
- abandon the idea of building apps that meet no ones needs.
- reduce frusteration.

### SALE

- I think a nice constraint would be to be able to show a screenshot
video in less than a minute as the user builds a new "application", by
first defining his data in .yaml and .xlsx (side by side) and then
uploading that to a website. The uploaded file then gets converted
into a web-app.
by importing a date from our version of "npm"

# Useful reads

##### Deployment options

- coreos documentation for possible implemenation
  - https://coreos.com/fleet/docs/latest/deployment-and-configuration.html
  - https://coreos.com/docs/launching-containers/launching/getting-started-with-systemd
  - https://coreos.com/fleet/docs/latest/launching-containers-fleet.html
  - https://coreos.com/fleet/docs/latest/unit-files-and-scheduling.html
  - https://coreos.com/blog/coreos-clustering-with-vagrant/
  - https://coreos.com/os/docs/latest/booting-on-vagrant.html

##### Research

- Keywords: [Hypermedia, "Hypermedia Engineering"]
- germán2000towards.pdf, ross1996design.pdf
- Ch. 7 von Handbuch der Software-Architektur (Entwurf
serviceorientierter Architekturen)

##### Miscellaneous

- [schema/vocabulary search engine](http://metadataregistry.org) works
quite well
  - links to further explore:
     - https://www.w3.org/TR/2015/REC-tabular-data-model-20151217

- YANG 1.1 data modelling language

- aosa-v1 Riak and Erlang/OTP chapter

- 500L web spreadsheet for good frameworks we could use

- Microsoft Concept Graph

- [JSON Schema Validator](https://github.com/epoberezkin/ajv)

- [Django SQL Explorer](http://github.com/groveco/django-sql-explorer)

- [Linked Open Vocabularies](http://lov.okfn.org/dataset/lov/) a
better schema/vocabulary search engine (for usage frequency analysis)

- [Categorisation of Metadata functionality](http://marciazeng.slis.kent.edu/metadatabasics/)

- [Data on the Web Best Practices](https://www.w3.org/TR/dwbp)

- [Useful Glossary](https://www.w3.org/TR/ld-glossary)

- [Graphql](http://graphql.org/) is an interesting alternative to
SPARQL as a potential query language.

- [Example](http://stackoverflow.com/questions/21584396/pandoc-include-files-filter-in-haskell#22313904)
  for using codeblock classes in pandoc filters and from

- [pandoc](http://pandoc.org/scripting.html)

- CMS Eklärung

##### Competitors

- [appsheet](https://www.appsheet.com)
- SAP (although, not directly)

