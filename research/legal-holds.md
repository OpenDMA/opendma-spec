# Legal Holds

## FileNet Image Services

No legal-hold functionality was identified during this research.

## FileNet P8

FileNet P8 provides native **Hold** functionality.

A hold is represented by a `CmHold` object. Objects that can be held implement the `CmHoldable` model.

The relationship between a hold and a held object is represented by a `CmHoldRelationship` object. One hold can reference multiple objects and one object can be associated with multiple holds.

An object that is subject to a hold cannot be deleted until the applicable hold relationships have been removed.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager provides native hold support.

A hold is represented by a **hold container item**. The relationship between a hold container and a held item is represented by the system-defined `DKHold` link.

One hold container can reference many items and one item can be linked to multiple hold containers.

Items under hold cannot be deleted. Content Manager also restricts other operations, such as update and movement, while a hold applies.

## Content Manager OnDemand (CMOD)

CMOD supports legal holds through **Enhanced Retention Management**.

Administrators can define named holds with descriptive information and associate documents with them.

One hold can contain many documents and one document can be associated with multiple holds.

A document remains protected from expiration or deletion until all applicable holds have been released.

CMOD also supports implied holds, which are applied automatically according to configuration.

## Documentum

Documentum supports litigation holds through **Retention Policy Services**.

Holds can be organized by legal case or matter and can contain descriptive information and dates.

A document can be subject to multiple holds. Content under hold cannot be dispositioned until the applicable holds are released.

The underlying implementation is part of the retention-policy infrastructure rather than the normal document ACL model.

## LiveLink

The legacy LiveLink product was not separately researched for legal holds.

Current OpenText Content Server / Content Management Records Management functionality is covered below.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management Records Management provides native **Hold** functionality.

Administrators can define holds and apply them to managed content.

A hold can apply to multiple objects and an object can be subject to multiple holds.

Held content cannot be dispositioned or permanently deleted while the hold remains active.

## Sharepoint

SharePoint legal holds are primarily provided through **Microsoft Purview eDiscovery**.

An eDiscovery case can contain hold policies that target SharePoint and OneDrive locations. Holds can also use query conditions to determine which content must be preserved.

The native model is policy- and location-based rather than a direct hold-to-document relationship object.

A held document can still appear to be modified or deleted by the user. SharePoint preserves the required content in the hidden **Preservation Hold Library**, preventing permanent destruction while the hold applies.

## Alfresco

Alfresco Governance Services provides native **Hold** functionality.

Administrators can create named holds and add content, records, or record folders to them.

An item can be associated with multiple holds.

Records under hold are frozen and normal retention/disposition processing is suspended until the item has been removed from all applicable holds.

## Nuxeo

Nuxeo Retention Management supports legal holds on documents.

A legal hold can be applied to one or multiple documents and can include descriptive information.

The held state is primarily represented on the document itself rather than through a reusable hold object with a separate relationship object for every association.

Documents under legal hold cannot be deleted and their retained content cannot be modified or replaced.

## OnBase

Hyland OnBase Records Management supports holds on **managed folders**.

Administrators configure hold reasons. A hold can then be applied to a managed folder using one of these reasons.

Multiple hold types can apply to the same managed folder.

While a folder is on hold, its retention plan cannot progress to disposition and the folder is treated as frozen. Documents normally cannot be added to or removed from it until the hold is released.
