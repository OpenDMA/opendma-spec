# Composite Documents

## FileNet Image Services

No compound-document functionality was identified during this research.

## FileNet P8

FileNet P8 supports **Compound Documents**.

A document can act as a compound document and reference multiple child documents. The relationship between a parent and a child is represented by a `ComponentRelationship` object.

A component relationship contains, among other information, the parent document, the child document and a sort order. Child documents can themselves be compound documents.

FileNet supports different binding modes for component versions, including static binding to a particular version and dynamic binding to a version selected from the child's version series.

Compound-document relationships are not guaranteed to be loop-free.

The Content Engine provides the structure needed to assemble a compound document, but it does not provide a general-purpose mechanism to merge arbitrary binary formats such as multiple Word documents into one Word file. Such physical assembly must be implemented by the application or another document-generation component.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager does not provide a dedicated compound-document type comparable to FileNet P8 or Documentum.

It supports persistent **Links** between items. A link can be used to represent a parent-child relationship between documents.

The generic link mechanism does not itself define compound-document semantics such as component ordering or version binding. Applications can build such a model on top of links.

## Content Manager OnDemand (CMOD)

CMOD does not provide a persistent compound-document hierarchy.

It supports **Related Documents**, but these relationships are resolved through configured searches and matching index values rather than through persistent parent-child relationship objects.

This is primarily a navigation/search feature and not a compound-document model.

## Documentum

Documentum supports **Virtual Documents**.

A virtual document consists of a hierarchy of independently managed repository objects. The relationship between a parent and a component is represented by a `dmr_containment` object.

Containment objects store information including the parent, the component, its ordering and version-binding information.

Virtual documents can be nested.

Documentum supports early and late binding of component versions. It also supports **assemblies**, which persist a resolved virtual-document structure containing the actual component versions selected at assembly time.

Assembly in this context means resolving and recording the virtual-document structure. It does not imply that several Word, PDF or other binary files are physically merged into one file.

## LiveLink

LiveLink supports **Compound Documents**.

A compound document is an ordered container that can contain documents and other compound documents.

The component order can be changed by the user. Releases and revisions can be used to preserve snapshots of the compound-document structure.

The relationship is primarily represented through the native container hierarchy rather than through a separate relationship object for each component.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management retains the **Compound Document** concept from LiveLink.

Compound Documents contain an ordered set of documents and can be nested.

The native representation is container-oriented. Releases and revisions can preserve snapshots of the structure.

Additional OpenText publishing components can generate physical output from such structures, but this is separate from the compound-document model itself.

## Sharepoint

SharePoint provides **Document Sets**.

A Document Set groups related documents and allows them to be managed as one entity. Shared metadata and allowed content types can be configured for the set.

Document Sets are primarily specialized containers. They do not provide a general ordered parent-child document structure with relationship-level version-binding semantics comparable to FileNet P8 or Documentum.

## Alfresco

Alfresco Content Services does not provide a dedicated compound-document object in the core repository.

Its content model supports persistent associations between nodes, including child associations and peer associations. These associations can be used by a custom content model to represent document-to-document relationships.

The generic association mechanism does not define compound-document semantics such as component ordering or version binding. These must be added by the application or custom content model.

## Nuxeo

Nuxeo provides a **Compound Documents** add-on.

A compound document is represented as a parent asset containing child documents and nested structures. The feature is intended for complex assets such as design or media packages whose parts must be managed together.

Compound documents can have multiple hierarchy levels and participate in Nuxeo versioning behavior.

The native model is primarily hierarchy/container based rather than based on a separate relationship object for every component.

## OnBase

OnBase provides several mechanisms for relating documents, including **Portfolio Relations** and **Staples**.

Portfolio Relations can define document-to-document relationships. Staples can attach secondary documents to a primary document while keeping all documents independently managed.

These mechanisms do not provide the same general ordered, recursively nested and version-bound compound-document model as FileNet P8 or Documentum.
