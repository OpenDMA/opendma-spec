# Search Templates

## FileNet Image Services

Stored searches and parameterized search templates are provided by the IDM client layer, not as native IS repository objects.

## FileNet P8

FileNet P8 supports **Stored Searches** and **Search Templates**.

Both are stored as `StoredSearch` repository objects containing an XML search definition.

A stored search represents a reusable search with predefined criteria.

A search template can additionally define criteria whose values are supplied by the user when the search is executed.

The XML definition also contains information used by client applications to present the corresponding search form.

## IBM Content Manager (ICM) aka DB2 Content Manager

IBM Content Manager supports native **Search Templates**.

A search template defines searchable fields, operators, default values and display information.

Some criteria can be predefined while others are entered by the user when the search is executed.

## Content Manager OnDemand (CMOD)

CMOD uses **Folders** as configurable search forms.

A folder defines which application groups are searched and which index fields are presented to the user.

Users enter values into these fields and execute the search.

CMOD also supports named/saved queries, which preserve previously entered search criteria.

## Documentum

Documentum distinguishes between **Saved Searches** and **Search Templates**.

Saved searches store a reusable search definition that can be executed again.

Search templates define a reusable search structure in which some criteria are fixed and others are supplied by the user at execution time.

Saved searches are represented through `dm_smart_list` objects in the classic Search Service model.

Current Documentum D2 REST APIs expose saved searches and search templates as separate resources.

## LiveLink

LiveLink provides saved queries and configurable search forms.

The exact representation depends on the product generation.

Current OpenText Content Server / Content Management search forms are covered below.

## OpenText Content Services (OTCS)

OpenText Content Server / Content Management supports reusable **Search Forms**.

Personal and system search forms can define which search fields and options are presented to the user.

The user supplies values and executes the resulting search.

Saved queries and recent search forms are also supported.

## Sharepoint

SharePoint Search supports **query templates** and query transforms.

A query template can contain variables such as `{searchTerms}`, user information or site information that are substituted when the query is executed.

This is parameterized search functionality, but it is generally oriented toward configured search experiences rather than arbitrary user-defined metadata search forms.

## Alfresco

Alfresco supports saved searches and configurable search forms.

Saved searches preserve a user's search criteria for later reuse.

Applications can also define metadata search forms, but the repository does not expose one universal first-class search-template object comparable to FileNet P8.

## Nuxeo

Nuxeo supports parameterized searches through **Page Providers**.

A Page Provider can define a query containing positional or named parameters that are supplied when the query is executed.

Nuxeo also supports Saved Searches that store a query or Page Provider together with search parameters.

## OnBase

Hyland OnBase provides **Custom Queries**.

Administrators define which document types, folders and keyword fields participate in the query.

The Custom Query presents the configured search fields to the user, who supplies values before execution.

Custom Queries can also expose operators and additional query controls.
