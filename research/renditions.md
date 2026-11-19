# Renditions

## FileNet Image Services

No general rendition model was identified during this research.

## FileNet P8

FileNet P8 supports several kinds of alternate document representations, but not through one single generic rendition object.

Published representations such as PDF or HTML can be created through publishing or transformation services and are typically represented as separate related documents.

FileNet also has dedicated `CmThumbnail` objects for thumbnail images.

Renditions can therefore be persistent, but the native representation depends on the kind of derived content.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager supports document conversion through `CMBDocumentServices` and related conversion engines.

A document can also contain multiple document parts.

However, the generic document-part model does not inherently distinguish an original part from a rendition of that part.

Applications can establish such a convention, but there is no single generic native rendition relationship comparable to Documentum.

## Content Manager OnDemand (CMOD)

CMOD primarily supports **transform-on-retrieval**.

A stored document can be converted into another format, for example line data into PDF, when it is retrieved.

The converted representation is normally generated on demand rather than stored as a persistent rendition associated with the document.

## Documentum

Documentum provides a native rendition model.

A document can have multiple alternate content representations associated with the same document version.

DFC provides operations such as `addRendition`, `getRenditions` and `removeRendition`.

Externally generated files can be added as renditions.

Documentum transformation services can also create renditions automatically or on request.

## LiveLink

Legacy LiveLink supports alternate document representations through viewing and transformation components.

The exact representation depends on the product generation.

Current OpenText Content Server / Content Management rendition functionality is covered below.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management supports persistent renditions associated with document versions.

The REST API provides operations to list, add, replace, delete and download renditions.

Thumbnails are handled separately.

OpenText transformation services can generate alternate document formats automatically or on request.

## Sharepoint

SharePoint and OneDrive provide on-demand file conversion and thumbnails.

Microsoft Graph can return alternate representations such as PDF or JPEG for supported source files.

These converted files are normally returned as transient download representations rather than stored as generic persistent renditions of the SharePoint item.

## Alfresco

Alfresco Content Services provides a native **Rendition Service**.

A rendition is a derived representation of a source node and can include converted documents, resized images or thumbnails.

Renditions can be generated synchronously or asynchronously and are normally stored as repository nodes related to the source.

Rendition definitions determine which alternate representations can be generated.

## Nuxeo

Nuxeo provides a native **Rendition Service**.

Renditions are defined by named `RenditionDefinition` configurations.

A rendition can be generated dynamically when requested or stored persistently.

Examples include PDF representations, resized images and other transformed document formats.

## OnBase

Hyland OnBase provides native document renditions.

A document can have multiple renditions in different file formats.

Users can import an externally generated file as a rendition of an existing document.

OnBase Workflow can also generate PDF or TIFF files and save the generated result as a rendition of the document.
