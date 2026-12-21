# Implementation Notes

## Structural Definition Metadata

### Introduction

The SDMX Registry must have the ability to support agencies in their
role of defining and disseminating structural metadata artefacts. These
artefacts include data structure definitions, code lists, concepts etc.
and are fully defined in the SDMX-IM. An authenticated agency may submit
valid structural metadata definitions which must be stored in the
registry. Note that the term “structural metadata” refers as a general
term to all structural components (Data Structure Definitions, Metadata
Structure Definitions, Code Lists, Concept Schemes, etc.)

At a minimum, structural metadata definitions may be submitted to and
queried from the registry via an HTTP/HTTPS POST in the form of one of
the SDMX-ML messages for structural metadata and the SDMX RESTful API
for structure queries. The message may contain all structural metadata
items for the whole registry, structural metadata items for one
maintenance agency, or individual structural metadata items.

Structural metadata items

- may only be modified by the maintenance agency which created them;
- may only be deleted by the agency which created them;
- may not be deleted if they are referenced from other constructs in
    the Registry.

The level of granularity for the maintenance of SDMX Structural Metadata
objects in the registry is the Maintainable Artefact. Especially for
Item Schemes, though, partial maintenance may be performed, i.e., at the
level of the Item, by submitting an Item Scheme with the `isPartial`
flag set and a reduced set of Items.

The following table lists the Maintainable Artefacts.

| Abstract Class | Concrete Class | Content |
| :--- | :--- | :--- |
| Item Scheme | Codelist | Code |
|  | Concept Scheme | Concept |
|  | Category Scheme | Category |
|  | Organisation Unit Scheme | Organisation Unit |
|  | Agency Scheme | Agency |
|  | Data Provider Scheme | Data Provider |
|  | Metadata Provider Scheme | Metadata Provider |
|  | Data Consumer Scheme | Data Consumer |
|  | Reporting Taxonomy | Reporting Category |
|  | Transformation Scheme | Transformation |
|  | Ruleset Scheme | Ruleset |
|  | User Defined Operator Scheme | User Defined Operator |
|  | Vtl Mapping Scheme | Vtl Dataset Mapping, Vtl Codelist Mapping, Vtl Dataflow Mapping (deprecated), Vtl Concept Mapping (deprecated) |
|  | Name Personalisation Scheme (deprecated) | Name Personalisation (deprecated) |
|  | Custom Type Scheme (deprecated) | Custom Type (deprecated) |
| Enumerated List | Value List | Value Item |
| Structure | Data Structure Definition | Dimension Descriptor, Group Dimension Descriptor, Dimension, Time Dimension, Attribute Descriptor, Data Attribute, Measure Descriptor, Measure |
|  | Metadata Structure Definition | Metadata Attribute Descriptor, Metadata Attribute |
| Structure Usage | Dataflow |  |
|  | Metadataflow |  |
| None | Process | Process Step |
| None | Structure Map | Component Map, Epoch Map, Date Pattern Map |
| None | Representation Map | Representation Mapping |
| Item Scheme Map | Organisation Scheme Map | Item Map |
|  | Concept Scheme Map | Item Map |
|  | Category Scheme Map | Item Map |
|  | Reporting Taxonomy Map | Item Map |
| None | Provision Agreement |  |
| None | Metadata Provision Agreement |  |
| None | Hierarchy | Hierarchical Code |
| None | Hierarchy Association |  |
| None | Categorisation |  |
| None | Vtl Execution | Query Extraction, Url Extraction, Query Parameter |
| Constraint | Data Constraint | DataKeySet |
|  |  | CubeRegion |
| Constraint | Metadata Constraint | MetadataTargetRegion |
/// table-caption | 4
Table of Maintainable Artefacts for Structural Definition
Metadata
///

### Item Scheme, Structure

The artefacts included in the structural definitions are:

- All types of Item Scheme (Codelist, Concept Scheme, Category Scheme,
    Organisation Scheme, Agency Scheme, Data Provider Scheme, Metadata
    Provider Scheme, Data Consumer Scheme, Organisation Unit Scheme,
    Transformation Scheme, Ruleset Scheme, User Defined Operator Scheme,
    Vtl Mapping Scheme, Name Personalisation Scheme (deprecated), Custom
    Type Scheme (deprecated))
- All types of Enumerated List (`ValueList`)[^1]
- All types of Structure (Data Structure Definition, Metadata
    Structure Definition)
- All types of Structure Usage (Dataflow, Metadataflow)

[^1]: Note that Codelist is also an `EnumeratedList`.

### Structure Usage

#### Structure Usage: Basic Concepts

The Structure Usage defines, in its concrete classes of Dataflow and
Metadataflow, which flows of data and metadata use which specific
Structure, and importantly for the support of data and metadata
discovery, the Structure Usage can be linked to one or more Category in
one or more Category Scheme using the Categorisation mechanism. This
gives the ability for an application to discover data and metadata by
“drilling down” the Category Schemes.

#### Structure Usage Schematic

![](media/image13.png)
/// figure-caption | 9
Schematic of Linking the Data and Metadata Flows to Categories
and Structure Definitions
///

#### Structure Usage Model 

![](media/sdmx_base-structure_usage.svg)
/// figure-caption
SDMX-IM of links from Structure Usage to Category
///

In addition to the maintenance of the Dataflow and the Metadataflow, the
following links must be maintained in the registry:

- Dataflow to Data Structure Definition
- Metadataflow to Metadata Structure Definition

The following links may be created by means of a Categorisation

- Categorisation to Dataflow and Category
- Categorisation to Metadataflow and Category

## Data and Metadata Provisioning

### Provisioning Agreement: Basic concepts

Data/Metadata provisioning defines a framework in which the provision of
different types of statistical data and metadata by various
data/metadata providers can be specified and controlled. This framework
is the basis on which the existence of data can be made known to the
SDMX-enabled community and hence the basis on which data can
subsequently be discovered. Such a framework can be used to regulate the
data content to facilitate the building of intelligent applications. It
can also be used to facilitate the processing implied by service level
agreements, or other provisioning agreements in those scenarios that are
based on legal directives. Additionally, quality and timeliness metadata
can be supported by this framework which makes it practical to implement
information supply chain monitoring.

Note that the term “data provisioning” here includes both the
provisioning of data and metadata.

Although the Provision Agreement directly supports the data-sharing
“pull” model, it is also useful in “push” exchanges (bilateral and
gateway scenarios), or in a dissemination environment. It should be
noted, too, that in any exchange scenario, the registry functions as a
repository of structural metadata.

### Provisioning Agreement Model – pull use case

An organisation which publishes statistical data or reference metadata
and wishes to make it available to an SDMX enabled community is called a
Data Provider. In terms of the SDMX Information Model, the Data Provider
is maintained in a Data Provider Scheme.

![](media/sdmx_registry-data_provider.svg)XXXXXX
/// figure-caption
SDMX-IM of the Data Provider
///

Note that the Data Provider does not inherit the hierarchy association.
The diagram below shows a logical schematic of the data model classes
required to maintain provision agreements.

/// figure-caption
Schematic of the Provision Agreement
///

The diagram below is a logical representation of the data required in
order to maintain Provision Agreements.

![](media/sdmx_registry-provision_agreement.svg)
/// figure-caption
Logical class diagram of the information contained in the
Provision Agreement
///

A Provision Agreement is structural metadata. Each Provision Agreement
must reference a Data Provider or Metadata Provider and a Dataflow or
Metadataflow Definition. The Data/Metadata Provider and the
Dataflow/Metadataflow must exist already in order to set up a Metadata
Provision or Provision Agreement.

## Data and Metadata Constraints

### Data and Metadata Constraints: Basic Concepts

Constraints are, effectively, lists of the valid or actual content of
data and metadata. Constraints can be used to specify a subset of the
theoretical content of data set or metadata set which can be derived
from the specification of the DSD or MSD. A Constraint can comprise a
list of keys or a list of content (usually code values) of a specific
component such as a dimension or attribute.

Constraints comprise the specification of subsets of key or attribute
values that are to be provided for a
Dataflow or Metadataflow, or directly attached to a Data Structure
Definition or Metadata Structure Definition. This is important metadata
because, for example, the full range of possibilities which is implied
by the Data Structure Definition (e.g., the complete set of valid keys
is the Cartesian product of all the values in the code lists for each of
the Dimensions) is often more than is intended to be supplied according to a
specific Dataflow.

Often a Data Provider will not be able to provide data for all key
combinations, either because the combination itself is not meaningful,
or simply because the provider does not have the data for that
combination. In this case the Data Provider could constrain the data
source (at the level of the Provision Agreement or the Data Provider) by
supplying metadata that defines the key combinations or cube regions
that are available. This is done by means of a Constraint. The
Constraint is also used to define a code list subset which is used to
populate a partial code list, and in generating a schema for data reporters
to validate their datasets against.

Furthermore, it is often useful to define subsets or views of the Data
Structure Definition which restrict values in some code lists,
especially where many such subsets restrict the same Data Structure
Definition. Such a view is called a Dataflow, and there can be one or
more defined for any Data Structure Definition.

Whenever data is published or made available by a Data Provider, it must
conform to a Dataflow (and hence to a Data Structure Definition). The
Dataflow is thus a means of enabling content based processing.

In addition, DataAvailabilityConstraints can be extremely useful in a data visualisation
system, such as dissemination of statistics on a website. In such a
system a Cube Region can be used to specify the Dimension codes that
actually exist in a data source (these can be used to build relevant
selection tables).

### Data and Metadata Constraints: Schematic

![](media/image18.png)
/// figure-caption
Schematic of the Constraint and the Artefacts that can be
constrained
///

### Data and Metadata Constraints: Model

![](media/sdmx_registry-constrainable_relationship.svg)
/// figure-caption
Logical class diagram showing inheritance between and
reference to constrainable artefacts
///

Logical class diagram showing inheritance between and reference to
constrainable artefacts

The class diagram above shows that Data Provider, Metadata Provider,
Dataflow, Metadataflow, Provision Agreement, Metadata Provision
Agreement, Data Structure Definition, Metadata Structure Definition
are all concrete sub-classes of Constrainable Artefact and
can therefore have Data Constraints specified. Note that the actual
Constraint as submitted is associated to the reference classes defines
in the Constraint Attachment. These are used to refer to the classes to
which the Constraint applies.

The content of the Constraint can be found in the SDMX Information Model
document.

## Data Registration

### Basic Concepts

A Data Provider has published new data conforming to existing 
Dataflows (and hence Data Structure Definitions). This is implemented as 
either a web-accessible SDMX data message file, or in a database which 
has a web-services interface capable of responding to an SDMX RESTful 
query.

The Data Provider wishes to make this new data available to one or more
data collectors in a “pull” scenario, or to make the data available to
data consumers. To do this, the Data Provider registers the new data
with one or more SDMX conformant registries that have been configured
with structural and provisioning metadata. In other words, the registry
“knows” the Data Provider and it “knows” what data the data provider
has agreed to make available.

The same mechanism can be used to report or make available reference metadata.

An SDMX registry supports dataset registrations via the
registration request, which can be created by the Data Provider
(giving the Data Provider maximum control). The registry responds to the
registration request with a registration response which indicates if the
registration was successful. In the event of an error, the error
messages are returned as a registry exception within the response.

### The Registration Request 

#### Registration Request Schematic 

![](media/image20.png)
/// figure-caption
Schematic of the Objects Concerned with registration
///

#### Registration Request Model 

The following UML diagram shows the composition of the `SubmitRegistrationRequest`. It is made up of one or more 
`RegistrationRequest`s, one per `DataSource` or `MetadataSource` 
to be registered, thus each of which is either for a 
`DataRegistration` or a `MetadataRegistration`, both being 
identified by their `id`. 

For details on registrations, see the [Information Model Section](../../information_model/information_model/12_Data_Provisioning/)).

The `RegistrationRequest` has an `action` property, which defines whether
this is a new (append) or updated (replace) registration, or that the
registration is to be deleted (delete). The `id` property of the 
registration is only provided for the replace and delete actions, 
as the Registry will allocate the unique id of the (new) registration. 
The `action` property can take one of the following values:

| `action` property value | behaviour |
| :--- | :--- |
| Append | Add this registration to the registry |
| Replace | Replace the existing registration (identified by the `id`) by the registration contained in the `RegistrationRequest` |
| Delete | Delete the existing registration (identified by the `id`) by the registration contained in the `RegistrationRequest` |


![](media/sdmx_registry-registration_request.svg)
/// figure-caption
Logical Class Diagram of Data and Metadata Registration
///

### Registration Response 

After a registration request has been submitted, the registry returns a 
`RegistrationResponse` with a set of distinct `RegistrationStatus`es 
(one per registration request submitted), each of which comprise a 
`StatusMessage` (this is common to all Registry responses) that indicates 
success or failure in its `status` property. This property is thus either 
set to “Success”, “Warning” or “Failure”. It is entirely possible when 
registering a batch of data or metadata sources, that the response will 
contain some successful and some failed statuses.

If the registration has succeeded, a `DataRegistration` or 
`MetadataRegistration` will be returned – this holds the 
Registry-allocated `id` of the newly registered `Datasource` or 
`MetadataSource` with the  `Datasource` or `MetadataSource`, that 
contains the access information to the data (file URL or SDMx Rest API 
URL).

In the event of registration failure, the `StatusMessage` contains a set 
of `MessageText`s, giving the error code and the multilingual error 
messages that occurred during registration. 

The logical model for the `RegistrationResponse` is shown below:

![](media/sdmx_registry-registration_response.svg)
/// figure-caption
Logical class diagram showing the registration response
///

## Subscription and Notification Service 

The contents of the SDMX Registry/Repository will change regularly: new
code lists and key families will be published and new datasets and
metadata-sets will be registered. To obviate the need for users to
repeatedly query the registry to see when new information is available,
a mechanism is provided to allow users to be notified when these events
happen.

A user can submit a subscription in the registry that defines which
events are of interest, and either an email and/or an HTTP address to
which a notification of qualifying events will be delivered. The
subscription will be identified in the registry by a URN, which is
returned to the user when the subscription is created. If the user wants
to delete the subscription at a later point, the subscription URN is
used as identification. Subscriptions have a validity period expressed
as a date range (`startDate`, `endDate`) and the registry may delete any
expired subscriptions, and will notify the subscriber on expiry.

When a registry/repository artefact is modified, any subscriptions which
are observing the object are activated, and either an email or HTTP POST
is instigated to report details of the changes to the user specified in
the subscription. This is called a “notification”.

### Subscription Logical Class Diagram 

![](media/sdmx_registry-subscription.svg)
/// figure-caption
Logical Class Diagram of the Subscription
///

### Subscription Information

Regardless of the type of registry/repository events being observed, a
subscription always contains:

1. A set of URIs describing the end-points to which notifications must
    be sent if the subscription is activated. The URIs can be either
    mailto: or http: protocol. In the former case an email notification
    is sent; in the latter an HTTP POST notification is sent.
2. A user-defined identifier, which is returned in the response to the
    subscription request. This helps with asynchronous processing and is
    NOT stored in the Registry.
3. A validity period which defines both when the subscription becomes
    active and expires. The subscriber may be sent a notification on
    expiration of the subscription.
4. A selector which specifies which type of events are of interest. The
    set of event types is:

| Event Type | Comment |
| :--- | :--- |
| `STRUCTURAL_REPOSITORY_EVENTS` | Life-cycle changes to Maintainable Artefacts in the structural, metadata repository. |
| `DATA_REGISTRATION_EVENTS` | Whenever a published dataset is registered. This can be either a, SDMXML data file or an SDMX conformant database. |
| `METADATA_REGISTRATION_EVENTS` | Whenever a published metadataset is registered. This can be either a, SDMXML reference metadata file or an SDMX conformant database. |
| `ALL_EVENTS` | All events of the specified `EventType` |


### Wildcard Facility 

Subscription notification supports wildcarded identifier components
URNs, which are identifiers which have some or all of their component
parts replaced by the wildcard character \`\*\`. Identifier components
comprise:

- `agencyID`
- `id`
- `version`

Examples of wildcarded identifier components for an identified object
type of `Codelist` are shown below:

``` text
AgencyID = *
Id = *
Version = *
```

This subscribes to all `Codelist`s of all versions for all agencies.

``` text
AgencyID = AGENCY1
Id = CODELIST1
Version = *
```

This subscribes to all versions of `Codelist` `CODELIST1` maintained by the
agency `AGENCY1`.

``` text
AgencyID = AGENCY1
Id = *
Version = *
```

This subscribes to all versions of all `Codelist` objects maintained by
the agency `AGENCY1`.

``` text
AgencyID = *
Id = CODELIST1
Version = *
```

This subscribes to all versions of `Codelist` `CODELIST1` maintained by any
agency.

Note that if the subscription is to the latest stable version then this
can be achieved by the `+` character, i.e.:

``` text
Version = +
```

A subscription to the latest version (whether stable, draft or
non-versioned) can be achieved by the `~` character, i.e.:

``` text
Version = ~
```

A subscription to the latest stable version within major version 2
starting with version 2.3.1 can be achieved by adding the + character
after the minor version number, i.e.:

``` text
Version = 2.3+.1
```

The complete SDMX versioning syntax can be found in the SDMX Standards
[Section “Technical Notes”, paragraph “Versioning”](../../technical_notes/technical_notes/3_General_Notes_for_Implementers.md#versioning).

### Structural Repository Events 

Whenever a maintainable artefact (data structure definition, concept
scheme, codelist, metadata structure definition, category scheme, etc.)
is added to, deleted from, or modified in the structural metadata
repository, a structural metadata event is triggered. Subscriptions may
be set up to monitor all such events, or focus on specific artefacts
such as a Data Structure Definition.

### Registration Events 

Whenever a dataset or metadata-set is registered a registration event is
created. A subscription may be observing all data or metadata
registrations, or it may focus on specific registrations as shown in the
table below:

| Selector | Comment |
| :--- | :--- |
| `DataProvider` | Any datasets registered by the specified dataprovider will activate the notification. |
| `ProvisionAgreement` | Any datasets for the agreement will activate the notification. |
| `Dataflow` | Any datasets for the specified dataflow will activate the notification. |
| `DataStructureDefinition` | Any datasets for those dataflows that are based on the specified Data Structure Definition will activate the notification. |
| `Category` | Any datasets registered for those dataflows, provision agreements that are categorised by the category. |

The event will also capture the semantic of the registration: deletion
or replacement of an existing registration or a new registration.

## Notification

### Logical Class Diagram

![](media/sdmx_registry-notification.svg)
/// figure-caption
Logical Class Diagram of the Notification
///

A notification is an XML document that is sent to a user via email or
http POST whenever a subscription is activated. It is an asynchronous
one-way message.

Regardless of the registry component that caused the event to be
triggered, the following common information is in the message:

- Date and time that the event occurred
- The URN of the artefact that caused the event
- The URN of the Subscription that produced the notification
- Event Action: Add, Replace, or Delete.

Additionally, supplementary information may be contained in the
notification as detailed below.

### Structural Event Component

The notification will contain the `MaintainableArtefact` that triggered
the event in a form similar to the SDMX-ML structural message (using
elements from that namespace).

### Registration Event Component

The notification will contain the Registration.

