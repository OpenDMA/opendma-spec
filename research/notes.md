# Notes and Comments

## FileNet Image Services

No dedicated note/comment functionality was identified during this research.

## FileNet P8

FileNet P8 from 5.2 onwards supports document comments through the Social Collaboration Base Extensions, using `ClbDocumentComment` with properties such as `ClbCommentText` and `ClbCommentedDocument`. Comments are represented as repository objects and can be associated with documents.

FileNet also has a generic `Annotation` object that can contain text, but this is primarily a general annotation container and can also be used for graphical viewer data.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager supports textual notes through the predefined `ICMNOTELOG` document part type.

A note log stores text together with information such as the user ID and timestamp.

Multiple note-log parts can be associated with a document.

## Content Manager OnDemand (CMOD)

CMOD provides textual notes, although the product commonly calls them **annotations**.

A note contains text and can additionally carry attributes such as creator, creation time, visibility and display information.

For line-data documents, a note can be associated with a particular page, line and column.

Despite this positional information, the stored content is still a text note rather than a general graphical annotation.

## Documentum

Documentum provides native notes through the `dm_note` type.

A `dm_note` is a repository object that can be attached to another repository object.

Notes can be added and removed independently of the target object.

Documentum can also preserve the note association across document versions depending on how the note is attached.

## LiveLink

LiveLink provides collaboration and discussion features around repository items.

The exact implementation varies by product generation and was not researched in detail enough to identify one canonical low-level note object.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management provides comments and discussion functionality for repository content.

The exact persistence model depends on the Content Server generation and installed collaboration components.

Viewer-specific graphical markups are separate from these textual comments.

## Sharepoint

SharePoint supports comments in several ways.

Microsoft Lists and list items can have comments, while Microsoft Office documents also support file-native comments.

There is no single generic SharePoint repository note object that applies uniformly to every file and folder type.

Comments embedded inside Office documents are part of the application document model rather than a separate generic SharePoint note object.

## Alfresco

Alfresco Content Services provides native comments on files and folders.

Comments can be created, listed, updated and deleted through the repository API.

A comment stores text and metadata such as creator, creation date, modifier and modification date.

Multiple comments can be associated with one node.

## Nuxeo

Nuxeo provides a native `Comment` document type.

Comments are stored as repository documents and contain information such as author, text, creation date and modification date.

Comments can be attached to documents and can themselves have replies, allowing threaded discussions.

## OnBase

Hyland OnBase explicitly supports **Notes** as a feature separate from graphical annotations.

A Note contains user-authored text associated with a document.

Multiple notes can be associated with one document.

OnBase can additionally store viewer-related placement information for a note, but the primary content remains textual.
