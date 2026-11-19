# Annotations

## FileNet Image Services

FileNet Image Services supports graphical annotations rendered on top of document images.

These include annotation types such as text and sticky notes.

Annotations are positional elements associated with document pages rather than document-wide comments.

## FileNet P8

FileNet P8 provides a native `Annotation` object.

Annotations can contain one or more content elements and a MIME type. They can be associated with a document and with a particular content element.

The Content Engine does not interpret the annotation payload itself. The annotation data is generally created and interpreted by the viewing application.

This allows FileNet to support different graphical annotation formats without defining one repository-level model for coordinates, shapes or colors.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager provides the predefined `ICMANNOTATION` document part type.

Annotation parts can contain graphical markup such as sticky notes, highlights, stamps and other viewer annotations.

The annotation data is stored separately from the original document content and rendered as an overlay by the viewer.

One annotation part can contain multiple graphical annotation elements.

## Content Manager OnDemand (CMOD)

CMOD uses the term **annotation** primarily for textual notes.

These notes can have page and position information, especially for line-data documents.

They are not a general graphical annotation model comparable to FileNet P8, IBM Content Manager or OnBase.

## Documentum

Documentum does not provide a general graphical annotation model in the core repository comparable to FileNet P8.

Graphical annotations are typically provided by viewing components such as Brava or OpenText Intelligent Viewing.

The annotation data is viewer-specific and can be stored separately from the original document content.

The core `dm_note` type represents attached notes and is not itself a general graphical annotation format.

## LiveLink

LiveLink graphical annotations are primarily provided through viewing components rather than through a single native repository annotation model.

The exact annotation format depends on the viewer and product generation.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management provides graphical annotations through viewing components such as OpenText Intelligent Viewing.

The markup data is managed by the viewing/markup subsystem and can be stored separately from the Content Server repository object.

The original document content is not modified when annotations are created.

## Sharepoint

SharePoint and Microsoft 365 provide graphical annotations for supported document types through the document viewer.

Annotations such as pen and highlighter markings are rendered as overlays and do not modify the original file.

The public SharePoint repository model does not expose a general annotation object comparable to FileNet P8.

## Alfresco

Alfresco Content Services does not define a general graphical annotation model in the core repository.

Alfresco Enterprise Viewer provides annotation support.

Annotations are stored as related repository objects and use Adobe XFDF as the annotation representation.

The original document content remains unchanged.

## Nuxeo

Nuxeo provides an `Annotation` document type.

Annotations can be associated with a particular document blob.

Nuxeo Enhanced Viewer can store viewer-specific annotation data using the `ExternalEntity` mechanism.

The graphical details are therefore stored as external/viewer-specific data rather than as a fixed set of repository properties.

## OnBase

Hyland OnBase provides native graphical annotations.

Supported annotation types include elements such as highlights, arrows, lines, ellipses, text overlays and stamps.

Annotations are associated with positions on document pages and are rendered by the OnBase viewer without modifying the original document content.

OnBase distinguishes these graphical annotations from document Notes.
