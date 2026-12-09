# Constraints

## Scope

The scope of this section is to describe the support in the metamodel
for specifying both the access to and the content of a data source. Most of the
information may be stored in a resource such as a registry for use by
applications wishing to locate data and metadata which are available via
the Internet. The `Constraint` is also used to specify a subset of a
`Codelist` which may be used as a partial `Codelist`, relevant in the
context of the artefact to which the `Constraint` is attached e.g.,
`DataStructureDefinition`, `Dataflow`, `ProvisionAgreement`,
`MetadataStructureDefinition`, `Metadataflow`, `MetadataProvisionAgreement`.

Note that in this metamodel the term data provider refers to both data and metadata
providers.

The `Dataflow` and `Metadataflow`, themselves may be specified as containing
only a subset of all the possible keys that could be derived from a
`DataStructureDefinition` or `MetadataStructureDefinition`. Respectively,
further subsets may be defined within a `ProvisionAgreement` and
`MetadataProvisionAgreement`.

These specifications are called `Constraint` in this model.

## Inheritance

### Class Diagram of Constrainable Artefacts - Inheritance

![](media/image67.png)
![](media/sdmx_registry-constrainable_inheritance.svg)
/// figure-caption | 41
Inheritance class diagram of constrainable and provisioning
artefacts
///

### Explanation of the Diagram

#### Narrative

Any artefact that inherits from the `ConstrainableArtefact` interface
can have constraints defined. The artefacts that can have constraint
metadata attached are:

- `Dataflow`
- `ProvisionAgreement`
- `DataProvider`
- `DataStructureDefinition`
- `Metadataflow`
- `MetaDataProvider`
- `MetadataProvisionAgreement`
- `MetadataStructureDefinition`

Note that, because the `Constraint` can specify a subset of the
component values implied by a specific `Structure` (such as a specific
`DataStructureDefinition` or specific `MetadataStructureDefinition`), the
`ConstrainableArtefact`s must be associated with a specific `Structure`.
Therefore, whilst the `Constraint` itself may not be linked directly to
a `DataStructureDefinition` or `MetadataStructureDefinition`, the artefact
that it is constraining will be linked to a `DataStructureDefinition` or
`MetadataStructureDefinition`. A `DataProvider` and `MetadataProvider` indirectly
reference DSDs and MSDs through their associated Data and Metadata Provision
Agreements as such these Constraints are restricted to Cube Regions and are
applicable only to the DSDs / MSDs which contain the Components being restricted.

## Constraints

### Relationship Class Diagram – high level view

![](media/image68.png)
![](media/sdmx_registry-constraint_relationship_high_level.svg)
///  figure-caption
Relationship class diagram showing constraint metadata
///

### Explanation of the Diagram

#### Narrative

The constraint mechanism allows specific constraints to be attached to a
`ConstrainableArtefact`. These
constraints specify a subset of the total set of values or keys that may
be present in any of the `ConstrainableArtefacts`.

For instance, a `DataStructureDefinition` specifies, for each Dimension,
the list of allowable code values. However, a specific `Dataflow` that
uses the `DataStructureDefinition` may contain only a subset of the
possible range of keys that is theoretically possible from the
`DataStructureDefinition` definition (the total range of possibilities is
sometimes called the Cartesian product of the dimension values). In
addition to this, a `DataProvider` that is capable of supplying data
according to the `Dataflow` has a `ProvisionAgreement`, and the `DataProvider`
may also wish to supply constraint information which may further
constrain the range of possibilities in order to describe the data that
the provider can supply. 

A `ConstrainableArtefact` can be constrained by two types of `Constraint`s, 
which are `MaintainableArtefact`s:

1. `DataConstraint` – is used as a mechanism to specify the set of data keys
    (`DataKeySet` of `DataKey`s) or the component values (`CubeRegion`) that are allowed
    for the target `ConstrainableArtefact`. Multiple such `DataConstraint`s may
    be present for a `ConstrainableArtefact`.
    A `DataConstraint` is restricted to a maximum of 2 `CubeRegion`s, one to define 
   the allowed content, and the other to define disallowed content.
2. `MetadataConstraint` – is used as a mechanism to specify the metadata attribute
    values (`MetadataTargetRegion`) that are allowed for the target
    `ConstrainableArtefact`. Multiple such `MetadataConstraint`s may be present
    for a `ConstrainableArtefact`.
    A `MetadataConstraint` is restricted to a maximum of 2 `MetadataTargetRegion`s, 
    one to define the allowed content, and the other to define disallowed content.

In addition, another different type of constraint is available; that is a
`AvailabilityConstraint`, this is used to indicate the data that exists in a data
source. An `AvailabilityConstraint` is an `AnnotableArtefact`. It is not a 
Maintainable Artefact as it is 
generated dynamically based on the query.  An `AvailabilityConstraint` contains
only 1 `CubeRegion`, which is used to specify the available values per component.

### Relationship Class Diagram – Detail

![](media/image69.png){ width="550" }
![](media/sdmx_registry-constraint_relationship.svg){ width="550" }
///  figure-caption
Constraints – Key Set, Cube Region and Metadata Target Region
///

#### Explanation of the Diagram

`DataKey`, `CubeRegion` and `MetadataTargetRegion` inherit their characteristics 
from the abstract class `Region`, which allows to add annotations, and to define 
whether the set is included (`include`, default: `true`) or excluded (`false`) 
from the Constraint definition, as well as a validity time span (`validFrom`, `validTo`). 
This property is useful if, for example, only a small sub-set of the possible values 
are not included in the set, then this smaller sub-set can be defined and excluded 
from the constraint. 

`Region` allows for two alternative ways of specifying value subsets:

1. Through a number of `KeyValue`s, each of which define 
    allowed/disallowed values for a Dimension when contained in a
    `DataSet`.
2. Through a number of `ComponentValue`s, each of which define allowed/disallowed values 
    for a DataAttribute, MetadataAttribute or Measure, when contained in a
    `DataSet`/`MetadataSet`. 

However, there are a few restrictions:

- A `DataKey` only permits defining allowed values for dimensions. Therefore, its 
   property `include` is always `true`, and its properties `validFrom` and `validTo` are not allowed.
- The `DataKey` and `CubeRegion` may both include `ComponentValue`s for Data Attributes, 
   Metadata Attributes (those defined though the extension of the data structure) or Measures.
- A `MetadataTargetRegion` can only define `ComponentValue`s, which are the values for 
   Metadata Attributes when contained in a `MetadataSet`. 

The main difference between `DataKeySet` and `CubeRegion` is that:

1. Defines a combination of `Dimension` values, which are assessed in combination
    to reference one or more `Series` in a `Dataset`.  This combination of values
    can be used to explicitly include or exclude the Series from being reported
    (via the `isIncluded` property).  In addition, once a set of Series are
    targeted by a `DataKey`, restrictions can be applied to Data Attribute, Metadata Attribute and Measure 
    values by defining subsets of allowed values.
    The `DataKeySet` targets its rules to specific Series.
2. Defines a subset of values that are allowed for a `Component`. Each `CubeRegion`
    can apply restrictions to Data Attribute, Metadata Attribute and Measure 
    values by defining subsets of allowed or
    disallowed values, which are processed independently of
    each other. The Cube Region supplies global rules, not series specific rules.

`KeyValue` and `ComponentValue` inherit their characteristics from the 
abstract class `MemberSelection`, which has the properties `id` with the identifier 
of the component, `include` (default: `true`) indicating whether the set is included 
or excluded, `removePrefix` (default: `false`) to remove the code prefix that has
been used in a Codelist with extensions, in order to refer to the original Codes, 
as well as a validity time span (`validFrom`, `validTo`). Note that if the child 
construct is `included` and the parent construct is `excluded` then the child 
construct is included in the list of constructs that are `excluded`.

`MemberSelection` allows for two alternative ways of specifying value subsets:

1. Through one or more `(Member)Value`s with their value being of type string, which must be 
    consistent with the `Representation` declared for the `Component` in the
    `DataStructureDefinition` (Dimension, Data Attribute or Measure) or
    `MetadataStructureDefinition` (`MetadataAttribute`). Note that in all cases
    the "operator" on the value is deemed to be "equals", unless the
    wildcard character is used `'%'`. In the latter case the "operation" is a
    partial matching, where the percentage character (`'%'`) may match zero or
    more characters. It is possible in a `Value` to specify
    that child values (e.g., child codes) are included in the Constraint by
    means of the `cascadeValues` attribute. The latter may take the following
    values:  
    - `"true"`: all children are included,
    - `"false"` (default), or
    - `"excludeRoot"`, where all children are included, and the root Code is
       excluded (i.e. the referenced Code). 
    Furthermore, through the `local` property that the values of Data Attributes, 
    Metadata Attributes and Measures must adhere to in the dataset, thus not 
    allowed within `KeyValue`s. To be used for components with non-time-period 
    representations.
2. Through a `TimeRange`, which indicates a range of time by using a `BeforePeriod`, 
    a `AfterPeriod`, or a `StartPeriod` and an `EndPeriod`, within which the 
    component values must be comprised. The `isInclusive` property indicates 
    whether the given period is included in the range. To be used for components 
    with time-period-based representations.

In addition, in `(Member)Value` and `TimeRange` it is possible, via the `validFrom` and
`validTo` properties, to set a validity period for which the value(s) is/are constrained.

For further restrictions on the usage of the above mentioned properties, see the table below.

#### Definitions

| Class | Feature | Description |
| :--- | :--- | :--- |
| `ConstrainableArtefact` | Abstract Class. Sub classes are: `Dataflow`, `DataProvider`, `DataStructureDefinition`, `ProvisionAgreement`, `Metadataflow`, `MetadataSet`, `MetadataStructureDefinition`, `MetadataProvisionAgreement` | An artefact that can have Constraints specified. |
| `Constraint` | Inherits from `MaintainableArtefact`. Abstract class. Sub classes are: `DataConstraint`, `MetadataConstraint` | Specifies a subset of the definition of the allowable or available content of a data or metadata source that can be derived from the Structure that defines code lists and other valid content. |
|  | `+attachment` | Association to the constrained artefacts, which are all of one class: a single `DataProvider`, or one or more other `ConstrainableArtefact` (see the list above). Where the artefacts are based on more than one data structure, the Constraint may only refer to Components whose identifiers are common to all of them. |
|  | `+dataKeySet` | Association to a subset of Data Key Sets (i.e., value combinations) that can be derived from the definition of the structure to which the Constrainable Artefact is linked. |
|  | `+cubeRegion` | Association to a subset of component values that can be derived from the Data Structure Definition to which the Constrainable Artefact is linked. |
|  | `+metadataTargetRegion` | Association to a subset of component values that can be derived from the Metadata Structure Definition to which the Constrainable Artefact is linked. |
| `DataConstraint` | Inherits from `Constraint` | Defines a Constraint that contains a specification of the valid subset of the Component values or keys in data sources linked to the Constrainable Artefact to which this constraint is associated. It does not allow for a `MetadataTargetRegion`. Can only be associated with one single `DataProvider`, or one or more `Dataflow` or `DataStructureDefinition` or `ProvisionAgreement`. |
| `MetadataConstraint` | Inherits from `Constraint` | Defines a Constraint in terms of the content that can be found in metadata sources linked to the Constrainable Artefact to which this constraint is associated.  It only allows for a `MetadataTargetRegion`.  Can only be associated with one or more `Metadataflow`, `MetadataSet`, `MetadataStructureDefinition`, or `MetadataProvisionAgreement`. |
| `AvailabilityConstraint` | Inherits from `AnnotableArtefact` | Defines a Constraint that contains a specification of the available content of a data or metadata source in terms of the Component values or keys in the source. Can only be associated with one single `DataProvider`, or one or more `Dataflow` or `DataStructureDefinition` or `ProvisionAgreement`. |
|  | `+attachment` | Association to the constrained artefacts, which are all of one class: a single `DataProvider`, or one or more `Dataflow`, `DataStructureDefinition` or `ProvisionAgreement`. Where the artefacts are based on more than one data structure, the Constraint may only refer to Components whose identifiers are common to all of them. |
|  | `cubeRegion` | Association to a subset of component values that can be derived from the Data Structure Definition to which the Constrainable Artefact is linked. |
|  | `seriesCount` | Number of available time series for the given cube region. |
|  | `obsCount` | Number of available observations for the given cube region. |
| `DataKeySet` |  | A set of data keys. |
|  | `isIncluded` | Indicates whether the Data Key Set is included in the constraint definition or excluded from the constraint definition. |
|  | `+key` | Association to the `DataKey`s in the set. |
| `Region` | Abstract class. Sub classes are: `DataKey`, `CubeRegion`, `MetadataTargetRegion` | Defines a generic constraint region. This type can be refined to define regions for data or metadata sets. A region is defined by a collection of key values - each of which a collection of values for a component which disambiguates data (i.e. dimensions of a dataset). For each region, a collection of attribute and measure values can be provided. Taken together, the key values, attributes and measures serve to identify or describe a subset of a data or metadata set. Finally, the region can be flagged as being included or excluded, although this flag only makes sense when the region is used in a particular context. |
|  | `+annotations` | Associates annotations. |
|  | `include` | The include property indicates that the region is to be included or excluded. Optional. Default: `true`. E.g., `false` would mean that the data identified by the region is not allowed or available. |
|  | `+keyValue` | Associates the Dimension Values (`KeyValue`s), which disambiguates the data. Note that any given Dimension component must only be referenced once in the region. |
|  | `+component` | Association to the `ComponentValue`s, the selection of a value subset for Data Attributes, Metadata Attributes and Measures. This serves to state that for the key which defines the region, the components that are specified here have or do not have (depending on the include attribute of the value set) the values provided. It is possible to provide a component reference without specifying values, for the purpose of stating the component is absent (include = false) or present with an unbounded set of values. As opposed to key components, which are assumed to be wild carded if absent, no assumptions are made about the absence of a component. Only components which are explicitly stated to be present or absent from the region will be known. All unstated components for the set cannot be assumed to be absent or present. |
|  | `validFrom` | A `StandardTimePeriodType`. Point in time from which the Region Key is valid. |
|  | `validTo` | A `StandardTimePeriodType`. Point in time from which the Region Key is superseded. |
| `DataKey` | Inherits from `Region`. | The values of a key in a data set. The Data Key is always considered included in the constraint definition (`include`=`true`). |
| `CubeRegion` | Inherits from `Region`. | A set of Components and their values that defines a subset or "slice" of the total range of possible content of a data structure to which the Constrainable Artefact is linked. |
| `MetadataTargetRegion` | Inherits from `Region`. | A set of Components and their values that defines a subset or "slice" of the total range of possible content of a metadata structure to which the Constrainable Artefact is linked. It does not allow for `KeyValue`s. |
| `MemberSelection` | Abstract class. Sub classes are: `KeyValue`, `ComponentValue` | A set of permissible values for one component. |
|  | `id` | The identifier of the Component (required). |
|  | `include` | Indicates whether the member selection is included in the constraint definition or excluded from the constraint definition. Optional. Default: `true`. In `KeyValue`s of `DataKey`s, `include` is always `true`. |
|  | `removePrefix` | The optional removePrefix property indicates whether codes should keep or not the prefix, as defined in the extension of the codelist. |
|  | `+value` | The `(Member)Value`s of the Component. Mutually exclusive with Time Range Values. |
|  | `timeRange` | The `TimeRange` values for the Component (only for Attribute or Measure Components). Mutually exclusive with values. |
|  | `validFrom` | A `StandardTimePeriodType`. Point in time from which the member selection is valid. In `KeyValue`s of `DataKey`s, `validFrom` is not allowed. |
|  | `validTo` | A `StandardTimePeriodType`. Point in time from which the member selection is superseded. In `KeyValue`s of `DataKey`s, `validTo` is not allowed.  |
| `KeyValue` | Inherits from `MemberSelection`. | The identification and values of a Dimension Component of the key. Within `DataKey`s, these values are always considered included (`include`=`true`) and `timeRange`, `validFrom` and `validTo` are not allowed. |
| `ComponentValue` | Inherits from `MemberSelection`. | The value subset for Data Attribute, Metadata Attribute and Measure Components. Within `DataKey`s, the properties `validFrom` and `validTo` are not allowed. |
| `(Member)Value` |  | A collection of values for the `MemberSelection`s that, combined with other `MemberSelection`s, comprise the value content of the region. |
|  | `value` | A value of the member. It may be wildcarded by the character '%'. |
|  | `cascadeValues` | Indicates that the child nodes of the member are included in the `MemberSelection` (e.g., child codes). Not allowed within `KeyValue`s of `DataKey`s. |
|  | `locale` | The locale that the values must adhere to in the dataset or metadataset. Not allowed within `KeyValue`s. |
|  | `validFrom` | A `StandardTimePeriodType`. Point in time from which the `(Member)Value` is valid. Not allowed within `DataKey`s. |
|  | `validTo` | A `StandardTimePeriodType`. Point in time from which the `(Member)Value` is superseded. Not allowed within `DataKey`s. |
| `TimeRange` | | A time value or values that specifies the date or dates for which the constrained selection is valid. |
|  | `BeforePeriod` | Inherits from `TimeRangeValue` | The period before which the constrained selection is valid. Mutually exclusive with `AfterPeriod`, `StartPeriod` and `EndPeriod`. |
|  | `AfterPeriod` | Inherits from `TimeRangeValue` | The period after which the constrained selection is valid. Mutually exclusive with `BeforePeriod`, `StartPeriod` and `EndPeriod`.|
|  | `StartPeriod` | Inherits from `TimeRangeValue` | The period from which the constrained selection is valid. Mutually exclusive with `BeforePeriod` and `AfterPeriod`. |
|  | `EndPeriod` | Inherits from `TimeRangeValue` | The period to which the constrained selection is valid. Mutually exclusive with `BeforePeriod` and `AfterPeriod`. |
|  | `validFrom` | A `StandardTimePeriodType`. Point in time from which the `TimeRange` is valid. |
|  | `validTo` | A `StandardTimePeriodType`. Point in time from which the `TimeRange` is superseded. |
| `TimeRangeValue` | Abstract class. Sub classes are: `BeforePeriod`, `AfterPeriod`, `StartPeriod` and `EndPeriod` | Defines a time period, and indicates whether it is inclusive in a time range. |
|  | `period` | An `ObservationalTimePeriod`. |
|  | `isInclusive` | Boolean: Indication of whether the date is inclusive in the period. |

