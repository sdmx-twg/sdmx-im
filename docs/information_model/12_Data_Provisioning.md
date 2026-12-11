# Data Provisioning

## Class Diagram

![](media/sdmx_registry-dataprovisioning.svg){ width="550" }
/// figure-caption | 44
Relationship and inheritance class diagram of data/metadata
provisioning
///

## Explanation of the Diagram

### Narrative

This sub model links many artefacts in the SDMx-IM and is pivotal to an
SDMx metadata registry, as all of the artefacts in this sub model must
be accessible to an application that is responsible for data and
metadata registration or for an application that requires access to the
data or metadata.

Whilst a registry contains all of the metadata depicted on the diagram
above, the classes in the grey shaded area are specific to a
registry-based scenario where data sources (either physical data and
metadata sets or databases and metadata repositories) are registered.
More details on how these classes are used in a registry scenario can be
found in the SDMx Registry Interface document. (Section [Registry Specification](../../registry_specification/1_Introduction.md)).

A `ProvisionAgreement` / `MetadataProvisionAgreement` links the 
`StructureUsage`, i.e., `Dataflow` / `Metadataflow`, to the `DataProvider` 
/ `MetadataProvider` (see `OrganisationScheme`).  

A `DataRegistration` / `MetadataRegistration` allows registering 
the existence of a `Datasource` / `MetadataSource`, 
whether this be an SDMx conformant file accessible on the
web (`File`) or an SDMx-REST APIs capable of supporting
an SDMx query and responding with an SDMx conformant document
(`SdmxApi`), for either a `ProvisionAgreement` / `MetadataProvisionAgreement`, 
a `Dataflow` / `Metadataflow` or a `DataStructureDefinition` /
`MetadataStructureDefinition`. 
If possible, the `ProvisionAgreement` / `MetadataProvisionAgreement` should be specified. 
Only in cases where this is not possible should the `Dataflow` / `Metadataflow` or `DataStructureDefinition` / `MetadataStructureDefinition` be used.

The `StructureUsage`, which has concrete classes of `Dataflow` and
`Metadataflow` identifies the corresponding `DataStructureDefinition` or
`MetadataStructureDefinition`, and, via Categorisation, can link to one or
more `Category`(s) in a `CategoryScheme` such as a subject matter domain
scheme, by which the `StructureUsage` can be classified. This can assist
in drilling down from subject matter domains to find the data or
metadata that may be relevant.

Additional information about the
content of the `SimpleDatasource` is stored in the registry in terms of a
`Constraint` (see the Section [Constraints](./11_Constraints.md)) for the Registration.

The `SdmxApi` is a class that represents a data
source, which can understand an SDMx RESTful query and
respond appropriately. It contains the URL of the SDMx-REST API `entryPoint`.
All other supported protocols are assumed to use the
`File` URL.

The diagram below shows in schematic way the essential navigation
through the SDMx structural artefacts that eventually link to a data or
metadata registration[^1].

[^1]: Provider Scheme, Provider, Provision Agreement and Registered source 
    refer both to data and reference metadata.

![](media/image71.png)
///  figure-caption
Schematic of the linking of structural metadata to data and
metadata registration
///

### Definitions

| Class | Feature | Description |
| :--- | :--- | :--- |
| `ProvisionAgreement` |  | Links the `DataProvider` to the relevant `StructureUsage` (i.e., the `Dataflow`) for which the provider supplies data. The scope of the data that can be provided through this agreement can be constrained by means of a `DataConstraint`. |
|  | `dataflow` | Association to a dataflow, which provides the structure of the provisioned data. |
|  | `dataProvider` | Association to a data provider, the organisation provising the data. |
| `MetadataProvisionAgreement` |  | Links the `MetadataProvider` to the relevant `StructureUsage` (i.e., the `Metadataflow`) for which the provider supplies metadata. The scope of the metadata that can be provided through this agreement can be constrained by means of a `MetadataConstraint`. |
|  | `metadataflow` | Association to a metadataflow, which provides the structure of the provisioned data. |
|  | `metadataProvider` | Association to a metadata provider, the organisation provising the metadata. |
| `Registrations` |  | A container for data and reference metadata registrations. |
|  | `+dataRegistration` | Association to a collection of data registrations. |
|  | `+metadataRegistration` | Association to a collection of reference metadata registrations. |
| `DataRegistration` |  | For either data provision agreements, dataflows or data structure definitions, provides the details of a data registration. If possible, the provision agreement should be specified. Only in cases where this is not possible should the dataflow or data structure definition be used. |
|  |  `id` | The id attribute holds a registry assigned identification for the registration. This must be provided in a response message (unless an error occurred while submitting a new registration), and should be included when updating or deleting a registration. |
|  |  `lastUpdated` | The optional lastUpdated attribute provides a timestamp for the last time the registered content was updated. For a registration of files, this is the time the content of the files was last updated. For a registration of SDMx-REST APIs, where the content may change behind the API, this is the time the registration itself was last changed. |
|  |  `provisionAgreement` | Provides a reference to the provision agreement that the data is being registered against. |
|  |  `dataflow` | Provides a reference to the dataflow that the data is being registered against. |
|  |  `dataStructure` | Provides a reference to the data structure definition that the data is being registered against. |
|  |  `dataSource` | Identifies where the registered data can be retrieved, either as one or more files or from one or more SDMx-REST APIs. Each file in the registration must have a distinct url and a distinct format. Where more than one file is provided, each must have a format. Each SDMx-REST API in a registration must have a distinct combination of entry point and SDMx-REST API version. |
| `MetadataRegistration` |  | For either metadata provision agreements, metadataflows or metadata structure definitions, provides the details of a reference metadata registration. If possible, the metadata provision agreement should be specified. Only in cases where this is not possible should the metadataflow or metadata structure definition be used. |
|  |  `id` | The id attribute holds a registry assigned identification for the registration. This must be provided in a response message (unless an error occurred while submitting a new registration), and should be included when updating or deleting a registration. |
|  |  `lastUpdated` | The optional lastUpdated attribute provides a timestamp for the last time the registered content was updated. For a registration of files, this is the time the content of the files was last updated. For a registration of SDMx-REST APIs, where the content may change behind the API, this is the time the registration itself was last changed. This property is useful during the discovery process to make sure the client knows which data is freshest. |
|  |  `metadataProvisionAgreement` | Provides a reference to the metadata provision agreement that the metadata is being registered against. |
|  |  `metadataflow` | Provides a reference to the metadataflow that the metadata is being registered against. |
|  |  `metadataStructure` | Provides a reference to the metadata structure definition that the metadata is being registered against. |
|  |  `metadataSource` | Identifies where the registered reference metadata can be retrieved, either as one or more files or from one or more SDMX-REST APIs. Each file in a registration must have a distinct url and have a distinct format. Where more than one file is provided, each must have a format. Each SDMx-REST API in a registration must have a distinct combination of entry point and SDMx-REST API version. |
| `DataSource` |  | Specifies where data can be retrieved. Either one or more files, or one or more SDMx-REST APIs, must be specified; files and APIs cannot be mixed in the same registration. |
|  |  `+file` | Association to file containing a static SDMx dataset. Multiple files provide the same content in different formats, which must be provided for each file. |
|  | `+sdmxApi` | Association to an SDMx API for which SDMx datasets can be obtained. Where more than one API is provided, each provides access to the same content. Multiple APIs provide access to the same content using different versions of the SDMx-REST specification, typically at different entry points. |
| `MetadataSource` |  | Specifies where reference metadata can be retrieved. Either one or more files, or one or more SDMx-REST APIs, must be specified; files and APIs cannot be mixed in the same registration. |
|  |  `+file` | Association to file containing a static SDMx reference metadataset, providing its URL and format. Multiple files provide the same content in different formats, which must be provided for each file. |
|  | `+sdmxApi` | Association to an SDMx API for which SDMx metadatasets can be obtained. Where more than one API is provided, each provides access to the same content. Multiple APIs provide access to the same content using different versions of the SDMx-REST specification, typically at different entry points. |
| `File` |  | A static SDMx dataset, respectively static SDMx reference metadataset, accessible as a file. |
|  | `url` | Contains the URL of the file. |
|  | `format` | The SDMX media type of the file, using the same syntax as the SDMx-REST HTTP Accept header (e.g. `application/vnd.sdmx.data+json;version=2.1.0` or `application/vnd.sdmx.metadata+json;version=2.1.0`). The format is optional for compatibility with SDMX 3.0, where only the URL of a file data source was provided. The format must be provided for each file when more than one file is registered. |
| `SdmxApi` |  | Describes an SDMx-REST API, in terms of its entry point and the version of the SDMx-REST specification that the API complies with. Where more than one API is provided, each provides access to the same content. |
|  | `entryPoint` | Contains the URL of the SDMx-REST API entry point. |
|  | `sdmxApiVersion` | The version of the SDMx-REST API specification to which the server's implemented functionality conforms. The version is expressed as major.minor, i.e. the code of a release of the SDMX REST API without the leading "v" and the patch number (e.g. `1.5`, `2.1` or `2.2`, from the releases v1.5.0, v2.1.0 and v2.2.2). |
