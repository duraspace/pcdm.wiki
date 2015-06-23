# Introduction

The Portland Common Data Model (PCDM) is a flexible, extensible domain model that is intended to underlie a wide array of repository and DAMS applications. The primary objective of this model is to establish a framework that developers of tools [e.g., Hydra-based engines, such as Sufia, Curate, Worthwhile, Avalon; Islandora; custom Fedora sites) can use for working with models in a general way, allowing adopters to easily use custom models with any tool. Given this interoperability goal, the initial work has been focused on structural metadata and access control, since these are the key actionable metadata.

To encourage adoption, this model must support the most complex use cases, which include rich hierarchies of inter-related collections and works, but also elegantly support the simplest use cases, such as a single user-contributed file with a few fields of metadata. It must provide a compact interface that tool developers can easily implement, but also be extensible enough for adopters to customize to their local needs.

As the community migrates to Fedora 4, much of our metadata is migrating to RDF. This model encourages linked data best practices, such as using URIs to identify all resources, using widely-used vocabularies where possible, and subclassing existing classes and properties when creating new terms.

[Source Ontology](https://github.com/duraspace/pcdm)

# Scope

Work on this model extends across multiple communities, but there is no expectation that everyone in these communities will want to use this model. Initial discussions were focused on interoperability within the Hydra community (including some who use non-Fedora backends), and then expanded to include people who use Islandora and other tools. This diversity, and the diversity of use cases discussed, means that we don't expect every adopter to implement this model in same way or with the same tools. We expect implementers to extend this model to fit their local needs, and hope that the model will help provide a framework for implementers to share RDF vocabularies and implementations.

# Namespaces

| Prefix  | URI                                                  |
|---------|------------------------------------------------------|
| acl     | http://www.w3.org/ns/auth/acl#                       |
| dc      | http://purl.org/dc/elements/1.1/                     |
| dcterms | http://purl.org/dc/terms/                            |
| pcdm    | http://pcdm.org/models#                              |
| foaf	  | http://xmlns.com/foaf/0.1/                           |
| gen     | http://www.w3.org/2006/gen/ont#                      |
| iana    | http://www.iana.org/assignments/relation/ (see note) |
| ldp	  | http://www.w3.org/ns/ldp#                            |
| ore     | http://www.openarchives.org/ore/terms/               |
| rdfs    | http://www.w3.org/2000/01/rdf-schema#                |

**Note on IANA link relations namespace**

While the HTML page describing the IANA link relations is http://www.iana.org/assignments/link-relations/, the actual namespace URI is http://www.iana.org/assignments/relation/. The namespace URI and term URIs are not dereferenceable, and the documentation (RFC 5988) is very oblique (only referencing the full URI in the "self" example). So the confusion is understandable and the "/relation/" namespace URI is correct.

# Domain Model

![Domain model](https://raw.githubusercontent.com/wiki/duraspace/pcdm/images/coll-object-file.png)
![ORE ordering extension](https://raw.githubusercontent.com/wiki/duraspace/pcdm/images/ore-ordering-extension.png)

# Core Classes

## pcdm:Object

### Subclass of: ore:Aggregation

An Object is an intellectual entity, sometimes called a "work", "digital object", etc. Objects have descriptive metadata, access metadata, may contain files and other Objects as member “components”. Each level of a work is therefore represented by an Object instance, and is capable of standing on its own, being linked to from Collections and other Objects. Member Objects can be ordered using the ORE Proxy class (see Ordering extension below).

| Label | Property | Sub-property of | Range | Usage | Obligation |
|-------|----------|-----------------|-------|-------|------------|
| Has Member | pcdm:hasMember | ore:aggregates | pcdm:Object | Links to a related Object. Typically used to link to component parts, such as a book linking to a page. | min 0, max unbounded |
| Has File | pcdm:hasFile | ldp:contains | pcdm:File | Links to a File contained by this Object. | min 0, max unbounded Any resource may be contained by at most 1 other resource. Other entities linking to a file should generally link to the parent Object instead. |
| Has Related File | pcdm:hasRelatedFile | ldp:contains | pcdm:File | Links to a File which is related to this Object, but doesn’t directly describe or represent it, such as technical metadata about other files. | min 0, max unbounded |
| Aggregates | ore:aggregates | dcterms:hasPart | pcdm:Object | Links to an Object that is related to this Object, but not a component part of it. Typically used for documentation, thumbnails, etc. | min 0, max unbounded |