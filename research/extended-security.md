# Extended Security

## FileNet Image Services

No native metadata-driven or policy-based advanced security.

## FileNet P8

FileNet P8 supports **Security Markings**.

A property can be associated with a Marking Set, and the property's value can impose additional access restrictions.

Security Markings are evaluated in addition to normal ACL permissions.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager primarily relies on ACLs and user privilege sets.

No general first-class metadata marking mechanism comparable to FileNet Security Markings or OnBase Security Keywords.

Applications can implement additional restrictions through custom logic and exits.

## Content Manager OnDemand (CMOD)

CMOD supports **Query Restrictions**.

A Query Restriction is a SQL predicate associated with a user or group that limits which documents can be retrieved from an Application Group.

Restrictions can depend on document index values and runtime values such as the current user.

Query Restrictions restrict existing Application Group access; they do not grant access themselves.

## Documentum

Documentum Trusted Content Services provides additional security mechanisms beyond normal ACLs.

These include concepts such as required groups, access restrictions and dynamic groups.

Access can therefore depend on additional policy and runtime context rather than only on the object's normal ACL.

## LiveLink

Extended security mechanisms in legacy LiveLink were not researched separately.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management Records Management supports additional security controls such as:

- Security Clearance Levels;
- Supplemental Markings;
- Dynamic Security Clearance.

These restrictions are evaluated in addition to normal Content Server permissions.

## Sharepoint

SharePoint and Microsoft 365 can apply additional policy layers through Microsoft Purview and related services.

Examples include:

- sensitivity labels;
- Data Loss Prevention policies;
- Information Barriers;
- Restricted Access Control.

These mechanisms can further restrict access or usage even when normal SharePoint permissions allow access.

## Alfresco

Alfresco provides **Security Controls** and **Security Marks**.

Security Controls can require users to have matching marks or clearance levels before they can access content.

The checks are evaluated in addition to normal Alfresco permissions.

## Nuxeo

Nuxeo provides a **Security Policy Service**.

Custom policies can make access decisions based on document metadata, user information and application-specific logic.

Policies can also alter search queries so unauthorized documents are excluded from result sets.

## OnBase

Hyland OnBase provides **Security Keywords**.

Security Keywords restrict document retrieval based on configured Keyword Types and values.

They are evaluated in addition to the user's normal Document Type permissions.
