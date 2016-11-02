# NEXT:

- 

## State the Problem

```yaml
id: PROB01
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
```
## Solution (System idea)

Establish a *technique* and provide a *tool* to assist the user to 
easily and intuitively *CRUD* structured data in plain text.

**Assumption**

- fixed-width terminal restriction
- The team is geographically distributed, and operates within a 
heterogenous software environment. If everyone is using Microsoft
Windows and Word then the problem is probably a non-starter.
- Best use case is to support ad-hoc processes whose data requirements
are uncertain and frequently changing.

### LEAS

#### L

- eine Philosophie (Transparenz, Interoperabilität, Offenheit) von
Open-Source Community und UNIX stark geprägt. Eine Design-Auge für
einfache, minimalistische Lösungen.

- Eine stark geprägte interesse an Modellierung, Systemstheorie,
Softwareentwicklung. 


#### E

- damit der Nutzer nicht gezwungen ist ein neues Spreadsheet zu 
öffnen, wenn er nur ein paar Daten in seinem Bericht einfügen
möchte.

#### A


### SALE

### Ideal solution

The User wants to track completion on a project they are working on.
She opens a word document and types in her prose. The computer
recognises her intention and imports the structured data she needs
with the correct schema. The computer than visually presents the data
to her in an optimal way, allowing her to seemlessly understand the
data.

## Stakeholders

```yaml
id: STKH01
text: 
  Power-User
concern:
  - efficiency
  - effectiveness
priority:
  High
---
id: STKH02
text:
  Developers
concern:
  - API
  - Ease-of-Integration
priority:
  High
---
id: STKH03
text:
  FLOSS Community
concern:
  - Interoperability
  - Ease-of-Contribution
  - Transparency
```

## Objectives

### Technique

- The technique for CRUDing the structured data *should* not interfere
with the user's editor's workflow. The editor can simply treat the 
data as unstructured plain text.

- The user *should* be able to CRUD the data in a fixed width terminal
(restriction).

### Tool

- The tool's **only** job is to give the user a context-suitable
interface for CRUD operations. The tool **must** default to showing
\```yaml plaintext if it is operating in an environment that does not
have a well defined context-suitable interface.

- The tool we provide is **not** an editor. 

- The tool *should* not perform operations on the structured data.
Filtering/Sorting is the job of client-side Javascript.

- The tool is **not** a spreadsheet.

## Base-architectures

### Structural

The  Model-View-Controller pattern is useful to help explain the
components of our system and how they interact with each other.

![MVC](https://github.com/sdaros/yass/wiki/res/MVC.png)

#### Model

A *model* can be conveyed, in its simpliest form, as a collection of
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

##### Context-suitable interface (Context View)

- HTML forms for the structured data when the user is viewing with a 
web browser (with auto-completion features)

# IDEAS

- we should be able to query yaml documents on the commandline using
SPARQL syntax like this:
  - cat journal.yaml | yass select $start_time, $end_time \
    | yass select *, work_duration AS ($end_time - $start_time)

- bachelor thesis to answer the question: What is the best way of 
representing 'tags' (linked-data) in yaml.

- 3 different modes: Edit mode, Explorer mode, Evaluator mode

- the importance of AOSS book to reuse common patterns since our tool
will be really similar to a MVC-based framework.
  - I guess if we look at the tool as an MVC than we can say that a
  "context-suitable interface" is simply the "View" and the "Model",
  which is based on the inputted structured data, is stored on some
  persistance layer (we don't really have to care, how or where).

- I guess we are kind of like a rapid software prototyping tool for
developers and data analysts. The analyst can use our tool to define
what data needs to be captured and how it should roughly be displayed
before hard-coding the software.

- I guess one could say we sit at the intersection of spreadsheets and
full blown software. We could to some extent make it easier to program
something "real" from our implementation.

- think of it as npm for ui-elements (using semantic web technology
to keep track of content, and its possible representations)

- Let me just sshfs mount the directory from my server so that I can
edit the `.yaml` files myself. The server can then deal with the 
complexity of mounting the underlying persitence layer (be it a
database or simply ipfs) via FUSE as a directory.

- I think a nice constraint would be to be able to show a screenshot
video in less than a minute as the user builds a new "application"
by importing a date from our version of "npm"

- filtering yaml data in the following way would be very nice

- YANG 1.1 data modelling language

- [schema/vocabulary search engine](http://metadataregistry.org) works
quite well
  - links to further explore: 
     - https://www.w3.org/TR/dwbp/#basicExample
     - https://www.w3.org/TR/2015/REC-tabular-data-model-20151217

- ui client side maybe in electron implementieren?

- coreos documentation for possible implemenation
  - https://coreos.com/fleet/docs/latest/deployment-and-configuration.html
  - https://coreos.com/docs/launching-containers/launching/getting-started-with-systemd
  - https://coreos.com/fleet/docs/latest/launching-containers-fleet.html
  - https://coreos.com/fleet/docs/latest/unit-files-and-scheduling.html
  - https://coreos.com/blog/coreos-clustering-with-vagrant/
  - https://coreos.com/os/docs/latest/booting-on-vagrant.html

- jupyterlab and phosphorjs seem promising
  - yass as an extension for jupyterlab would be the best I think

- Microsoft Concept Graph

- Endless scroll for paging would be cool

#### Useful reads

- aosa-v1 Riak and Erlang/OTP chapter

- 500L web spreadsheet for good frameworks we could use

- Localisation of numbers?

- [Django SQL Explorer](http://github.com/groveco/django-sql-explorer)

- Do filtering/sorting from tables javascript side. This will reduce
the complexity in our codebase and allow us to keep things simple.

- it would be cool to have following URI structure for multiple graphs
  (in evaluate mode)

```
cip.li/yas/evaluate/prod/todo/

```

- Erik recommended using AngularJS. It's probably a good choice.
I don't know, maybe too heavyweight.

- Yaml Invoice Example (from the specification):

```yaml
--- !<tag:clarkevans.com,2002:invoice>
invoice: 34843
date   : 2001-01-23
bill-to: &id001
    given  : Chris
    family : Dumars
    address:
        lines: |
            458 Walkman Dr.
            Suite #292
        city    : Royal Oak
        state   : MI
        postal  : 48046
ship-to: *id001
product:
    - sku         : BL394D
      quantity    : 4
      description : Basketball
      price       : 450.00
    - sku         : BL4438H
      quantity    : 1
      description : Super Hoop
      price       : 2392.00
tax  : 251.42
total: 4443.52
comments:
    Late afternoon is best.
    Backup contact is Nancy
    Billsmer @ 338-4338.
```

# Terminology

```yaml
structured data:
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

schema: #TODO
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
```
