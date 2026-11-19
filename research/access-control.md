# Access Control

## FileNet Image Services

FileNet Image Services uses users/groups plus three access levels: Read, Write, Append/Execute.

Security is typically defined on the document class and copied to documents when they are created. Existing documents keep their assigned security if the class security later changes. Individual objects can also have their security updated.

Annotations have their own security attributes, independent of the document, although defaults/inheritance can be used.

## FileNet P8

FileNet P8 uses per-object security.

Each securable object has an ACL containing permissions for users and groups.

Security is initialized from class defaults. ACEs can be inherited from a security parent or a security folder, but the resulting permissions are evaluated for the individual object.

The class property `DefaultInstanceSecurity` is used when new objects are created. It is not a runtime permission definition that automatically controls all existing instances of the class.

A **Security Template** contains predefined ACEs. A **Security Policy** contains multiple security templates per versioning state. A Security Policy can be applied to any securable object.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager supports configurable ACL binding.

Depending on configuration, access can be determined at:

- item level;
- item type level;
- mixed item and item-type level;
- library level.

This means Content Manager can use either per-item or per-type security as part of its native access-control model.

## Content Manager OnDemand (CMOD)

CMOD basic document access is primarily defined at the **Application Group** level.

Users and groups receive permissions for an Application Group rather than individual documents.

Additional mechanisms such as Query Restrictions can further limit which documents are visible to a particular user.

## Documentum

Documentum uses per-object ACL security.

Repository objects reference an ACL, and the ACL can be changed independently for individual objects.

Types and folders can influence which ACL is initially assigned, but existing objects do not dynamically inherit their runtime permissions from the type definition.

## LiveLink

LiveLink uses per-item permissions with inheritance through the repository hierarchy.

Individual nodes can have permissions that differ from other nodes of the same type.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management uses per-item permissions.

Repository nodes can define permissions for owners, groups, public access and additional users or groups.

Permissions can be inherited from the repository hierarchy.

## Sharepoint

SharePoint uses permission scopes for sites, libraries, folders and individual items.

Files and folders normally inherit permissions from their parent.

Inheritance can be broken, allowing an individual item to have its own permissions.

## Alfresco

Alfresco Content Services uses per-node permissions.

Files and folders can inherit permissions from their parent and can also have explicitly assigned local permissions.

The content type itself does not define the runtime ACL for all instances.

## Nuxeo

Nuxeo uses per-document access-control policies and ACLs.

Permissions can be inherited through the document hierarchy and inheritance can be blocked for individual documents.

The effective security of a document is therefore item based.

## OnBase

Hyland OnBase basic document security is primarily defined by **Document Type**.

User Groups are granted access to Document Types and associated document operations.

Individual documents do not normally have independent ACLs in the basic OnBase security model.
