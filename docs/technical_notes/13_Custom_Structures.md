# Custom Structures

## Overview

The SDMx Information Model defines a fixed set of maintainable structures:
Codelists, Concept Schemes, Data Structure Definitions, Dataflows and so on.
Organisations regularly need to maintain and exchange structural metadata
which has no equivalent in that set, for example the layout of a pivot table,
a glossary of terms, or the configuration of a dashboard. Before SDMx 3.2 such
content could only be held outside of SDMx, or forced into a structure which
was designed for another purpose.

A **Custom Structure Definition** (CSD) allows an Agency to define a new type of
maintainable structure. A custom structure extends the 
Information Model by naming a new class, and declaring
the properties which a structure of that class has.

A **Custom Structure Instance** is a structure which conforms to a Custom
Structure Definition; in the same way that an SDMx Codelist instance contains values for the 
properties defined in the Information Model for a Codelist, a custom structure instance
 provides the values for the properties defined by the CSD.
A CSI is a maintainable artefact in its own right, with its
own Agency, identifier and version, and it is exchanged, stored, referenced and
queried in the same way as any other SDMx structure.

The relationship between the two is the relationship between a class and an
object. A `PivotTable` Custom Structure Definition states that a pivot table
has a dataflow, rows, columns and slices. "Population by Sex and Age" is a
Custom Structure Instance of that class: it names the population Dataflow,
puts sex on the rows and age on the columns.

The Agency which maintains a definition and the Agency which maintains an
instance of it need not be the same. In the examples of this section the IMF
maintains the `PivotTable` definition (CSD), and the OECD maintains a pivot table
instance (CSI), which conforms to the definition.

The classes of the model, their properties and the rules which apply to them
are specified in the SDMx Information Model, and the syntax in the SDMX-ML and
SDMX-JSON specifications. This section does not repeat them. It explains, by
example, how the parts fit together and why the model is designed as it is.

## Custom Structure Definition

The example below is the definition of a pivot table, shown in SDMX-ML with its
descriptions removed.

```xml
<str:CustomStructureDefinition agencyID="IMF" id="PIVOT_TABLE" version="1.0.0"
        sdmxClassName="PivotTable" base="Maintainable">
    <com:Name xml:lang="en">Pivot Table</com:Name>
    <str:Property id="dataflow" maxOccurs="1">
        <str:Reference>
            <str:Target class="Dataflow"/>
        </str:Reference>
    </str:Property>
    <str:Property id="rows" minOccurs="0">
        <str:CustomTypeReference type="RowColType"/>
    </str:Property>
    <str:Property id="cols" minOccurs="0">
        <str:CustomTypeReference type="RowColType"/>
    </str:Property>
    <str:Property id="slice" minOccurs="0">
        <str:CustomTypeReference type="SliceType"/>
    </str:Property>
    <str:CustomType id="RowColType" extends="Nameable" sdmxClassName="Row">
        <str:Property id="level" minOccurs="0" maxOccurs="1">
            <str:ValueFormat textType="Integer" minValue="0"/>
        </str:Property>
        <str:Property id="dimension" maxOccurs="1">
            <str:IndirectReference targetClass="Dimension" context="dataflow"/>
        </str:Property>
        <str:Property id="headingText" minOccurs="0" maxOccurs="1">
            <str:ValueFormat textType="String"/>
        </str:Property>
        <str:Property id="headingCode" minOccurs="0" maxOccurs="1">
            <str:Reference>
                <str:Target class="Code"/>
            </str:Reference>
        </str:Property>
        <str:MutuallyExclusive>
            <str:Member property="headingText"/>
            <str:Member property="headingCode"/>
        </str:MutuallyExclusive>
    </str:CustomType>
    <str:CustomType id="SliceType" extendsType="RowColType" sdmxClassName="Slice">
        <str:Property id="position" minOccurs="0" maxOccurs="1">
            <str:ValueFormat textType="Integer" minValue="0"/>
        </str:Property>
    </str:CustomType>
</str:CustomStructureDefinition>
```

The points below are those which are most often misread.

**The class name is not the identifier.** The definition is identified as
`IMF:PIVOT_TABLE(1.0.0)`, and its instances are of the class `PivotTable`. The
class is qualified by the Agency which maintains the definition, so two
Agencies may each define a `PivotTable` without conflict. Within one Agency it
is the Agency which must ensure that a class name is used only once.

**A property is unbounded unless it says otherwise.** `rows` states only that
it is optional, and so a pivot table may have any number of rows. A property
which takes a single value, such as `dataflow`, has to state a maximum of 1.
This is the reverse of the convention of XML Schema, and was chosen so that
leaving the maximum out means the same thing in every format.

**An indirect reference is an identifier, not a URN.** The `dimension` of a row
holds the identifier of a Dimension, `SEX` for example, and not its URN. The
identifier is resolved in the context of the `dataflow` property of the pivot
table: it is a Dimension of the Data Structure Definition that the Dataflow
uses. This is the mechanism by which a Constraint identifies the Components of
the structure it constrains. It keeps the instance short, and it means that a
pivot table can be pointed at a new version of a Dataflow without rewriting
every row.

**Custom types give the structure its depth.** A row is not a simple value; it
has a name, a dimension and a heading. `RowColType` declares those properties
once, and both `rows` and `cols` use it. `SliceType` extends `RowColType`, so a
slice has everything that a row has, and a position in addition. A custom type
may also use itself as the type of one of its properties, which is how a
hierarchy is modelled: a glossary term whose narrower terms are glossary
terms.

**A reference can target another custom structure.** A reference is not
limited to the classes of the SDMx Information Model. It may name the class of
the instances of a Custom Structure Definition, maintained by any Agency, as
its target. Custom structures can therefore be built from other custom
structures: a dashboard whose panels each reference a pivot table, for
example.

**An Item Scheme can be defined, as well as a plain Maintainable.** A
definition whose base is `ItemScheme`, such as a glossary, has instances which
behave as any other Item Scheme does: they may be partial, and individual Items
may be queried.

## Custom Structure Instance

The pivot table below conforms to the definition above. It has the properties
of any Maintainable Artefact, a reference to its definition, and the properties
which the definition declares.

```xml
<pt:PivotTable agencyID="OECD" id="POP_SEX_AGE" version="1.0.0"
        urn="urn:sdmx:org.sdmx.infomodel.custom.imf.PivotTable=OECD:POP_SEX_AGE(1.0.0)">
    <com:Name xml:lang="en">Population by Sex and Age</com:Name>
    <pt:CustomStructureDefinition>urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:PIVOT_TABLE(1.0.0)</pt:CustomStructureDefinition>
    <pt:dataflow>urn:sdmx:org.sdmx.infomodel.datastructure.Dataflow=OECD:POP(2.6.0)</pt:dataflow>
    <pt:rows id="SEX_ROW">
        <com:Name xml:lang="en">Sex</com:Name>
        <pt:dimension>SEX</pt:dimension>
    </pt:rows>
    <pt:cols id="AGE_COL">
        <com:Name xml:lang="en">Age</com:Name>
        <pt:dimension>AGE</pt:dimension>
        <pt:headingCode>urn:sdmx:org.sdmx.infomodel.codelist.Code=OECD:CL_AGE(1.0.0).TOTAL</pt:headingCode>
    </pt:cols>
    <pt:slice id="TIME_SLICE">
        <com:Name xml:lang="en">Time</com:Name>
        <pt:dimension>TIME_PERIOD</pt:dimension>
        <pt:headingText>Reference period</pt:headingText>
        <pt:position>0</pt:position>
    </pt:slice>
</pt:PivotTable>
```

### Reference to the definition

The reference from an instance to its definition is to one explicit version of
the definition. A system which receives an instance therefore always knows the
exact content model that the instance was written against, and instances which
conform to different versions of the same definition can be exchanged in the
same message and held in the same registry.

A change to a definition is a new version of the definition, and it does not
affect the instances which exist: they continue to conform to the version they
reference. An instance takes up a new version of its definition by being
changed to reference it, which is itself a new version of the instance.

### Versioning

A Custom Structure Definition is always semantically versioned: its version has
three parts, e.g. `1.0.0`, with an optional extension, e.g. `1.0.0-draft`. The
legacy two part version, e.g. `1.0`, is not permitted for a definition.

The reason is that everything else relies on the definition being stable. An
instance is written against one version of its definition, the schema which
validates the instance is generated from that version, and a definition which
extends another is built on one version of it. A structure with a legacy
version is fully mutable, so none of these could depend on it: the definition
could change under an instance without its version changing. A semantic version
makes the promise that is needed. A stable version does not change, and when a
new version is issued, its number states whether the change is backwards
compatible.

A Custom Structure Instance is not restricted in this way. It is ordinary
structural metadata, and its Agency may version it with either a two part or a
three part version, as for any other SDMx structure.

### Identification

The URN of the pivot table is:

```
urn:sdmx:org.sdmx.infomodel.custom.imf.PivotTable=OECD:POP_SEX_AGE(1.0.0)
```

It has the form of every other SDMx URN, and three aspects of it are
deliberate.

- **Two Agencies appear in it.** `imf` qualifies the class, as it is the IMF
    which maintains the definition; `OECD` identifies the instance. The class
    of an instance is therefore unambiguous without any central registration
    of class names.
- **The version of the definition does not appear in it.** The URN of an
    instance does not change when the instance moves to a new version of its
    definition, and a reference to "any `custom.imf.PivotTable`" does not
    depend on the version of the definition either. While the URN does not include 
    the version of the CSD, the instance does reference the CSD by absolute version.
- **An Item Scheme is recognisable.** The package of a custom structure whose
    base is `ItemScheme` starts with `customscheme` in place of `custom`, so
    that a system can tell from the URN alone that Items may be queried within
    it.

An identifiable object within the instance, such as a row, has a URN of its
own:

```
urn:sdmx:org.sdmx.infomodel.custom.imf.PivotTableRow=OECD:POP_SEX_AGE(1.0.0).SEX_ROW
```

The class `PivotTableRow` is derived from the class name of the definition 
(`PivotTable`) followed by the class name which the custom type declares
(`Row`). Prefixing the class of the custom type with the class of the definition 
ensures uniqueness between two custom structure defintiions. Without the prefixing 
rule two custom structure definitions could define a class with name `Row` and the 
resulting URNs would collide. With the prefixing rule, an Agency is
free to use short, natural class names for its custom types, as they only have
to be unique within the definition which declares them.

## Abstract definitions and extension

A Custom Structure Definition may be marked as abstract. An abstract definition
cannot have instances. It exists to be extended by other definitions, which
name it as their `base` and inherit its properties, its mutually exclusive sets
and its custom types.

This is the relationship which, in the SDMx Information Model, `ItemScheme` has
with `Codelist` and `ConceptScheme`: there is no structure which is only an
Item Scheme, but what is common to all Item Schemes is defined once. In the
example below, what is common to every visualisation of a Dataflow is defined
once, in an abstract definition, and a chart is one kind of visualisation.

```xml
<str:CustomStructureDefinition agencyID="IMF" id="VISUALISATION" version="1.0.0"
        sdmxClassName="Visualisation" base="Maintainable" isAbstract="true">
    <com:Name xml:lang="en">Visualisation</com:Name>
    <str:Property id="dataflow" maxOccurs="1">
        <str:Reference>
            <str:Target class="Dataflow"/>
        </str:Reference>
    </str:Property>
    <str:Property id="axes" minOccurs="0">
        <str:CustomTypeReference type="AxisType"/>
    </str:Property>
    <str:CustomType id="AxisType" extends="Identifiable" sdmxClassName="Axis">
        <str:Property id="dimension" maxOccurs="1">
            <str:IndirectReference targetClass="Dimension" context="dataflow"/>
        </str:Property>
    </str:CustomType>
</str:CustomStructureDefinition>

<str:CustomStructureDefinition agencyID="IMF" id="CHART" version="1.0.0" sdmxClassName="Chart"
        base="urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:VISUALISATION(1.0.0)">
    <com:Name xml:lang="en">Chart</com:Name>
    <str:Property id="chartType" maxOccurs="1">
        <str:ValueFormat textType="String" pattern="(bar|line|pie|scatter)"/>
    </str:Property>
    <str:Property id="measure" maxOccurs="1">
        <str:IndirectReference targetClass="Measure" context="dataflow"/>
    </str:Property>
    <str:Property id="series" minOccurs="0">
        <str:CustomTypeReference type="SeriesType"/>
    </str:Property>
    <str:CustomType id="SeriesType" extendsType="AxisType" sdmxClassName="Series">
        <str:Property id="palette" minOccurs="0" maxOccurs="1">
            <str:ValueFormat textType="String"/>
        </str:Property>
    </str:CustomType>
</str:CustomStructureDefinition>
```

An instance of `Chart` reports `dataflow` and `axes`, which it inherits,
together with `chartType`, `measure` and `series`. It references the `CHART`
definition, and its URN carries the class of that definition:

```
urn:sdmx:org.sdmx.infomodel.custom.imf.Chart=OECD:POP_BY_AGE(1.0.0)
```

The extending definition adds to what it inherits and can make use of it:
`SeriesType` extends the inherited `AxisType`, and `measure` is resolved in the
context of the inherited `dataflow` property. It cannot remove or redefine what
it inherits.

The reasons for the main design decisions are given below.

**Only an abstract definition can be extended.** A definition which has
instances is always at the end of a chain. The class in the URN of an instance
therefore identifies exactly one definition, and a reference to a concrete
class such as `custom.imf.Chart` can only ever be satisfied by a chart.

**An abstract definition has a class name.** No instance has the class
`custom.imf.Visualisation`, but the class identifies the abstract definition
together with every definition which extends it. A system can therefore work at
the abstract level: it can retrieve all visualisations maintained by an Agency,
whatever their concrete class, and a reference whose target is
`custom.imf.Visualisation` may be to an instance of any definition which
extends it.

**The extended definition is referenced by an explicit version.** Late binding,
e.g. `1.0+.0`, is not permitted. Late binding exists so that content can
evolve, such as a new Code in a Codelist, without a change to the structures
which reference it. An abstract definition is not content of that kind; it is a
part of the class which the extending definition describes. A class must not
change unless the version of its definition changes, so a definition takes up a
new version of the definition it extends by being given a new version itself.

## Validation

The SDMX-ML and SDMX-JSON schemas describe the Custom Structure Definition in
full. They cannot describe the content of a Custom Structure Instance, as that
content is defined by an Agency and not by the standard. Validation of a
message which contains custom structures is therefore in two levels.

1. The standard schemas validate the message, the definitions, and the parts
    of each instance which every Maintainable Artefact has. The custom content
    of an instance is permitted, but is not checked.
2. A schema can be **generated from a Custom Structure Definition**, which
    validates the custom content of the instances which conform to it. The
    rules for generating the schema are deterministic, and are given in the
    SDMX-ML and SDMX-JSON specifications. A system combines the standard
    schemas with the generated schema of each definition it holds.

An instance of a definition which a system does not hold is consequently not
rejected by schema validation; it is simply not checked in depth. No schema is
generated for an abstract definition, as it has no instances. The schema of a
definition which extends an abstract definition includes everything which it
inherits, and does not depend on any other generated schema.

As with the standard structures, there are rules which a schema cannot
express, and which are the responsibility of the system. They include:

- that a reference resolves to a structure which exists, and that an indirect
    reference resolves in its context;
- that the definition which an instance references exists and is not abstract;
- that the identifiers of sibling identifiable objects are unique;
- that the custom types which a definition refers to exist, in the definition
    or in a definition which it extends;
- that a definition which is extended is abstract, and that an extending
    definition does not declare again an identifier which it inherits.

## Summary of differences between the formats

The model described in this section is the same in SDMX-ML and SDMX-JSON. The
formats differ in the following respects, which follow from the nature of each
syntax.

| | SDMX-ML | SDMX-JSON |
| --- | --- | --- |
| How an instance is recognised | The instance is an element named by the class name, in a namespace which is the URN of the definition. | The instance is in an array which is named by the qualified class, e.g. `custom.imf.PivotTable`, in the `customStructures` object. |
| Order of properties | Properties are reported in the order in which the definition declares them, inherited properties first. | The order of properties has no meaning. |
| Values | Values are typed. | Every value is reported as a string, in its lexical form. |
| Multi-valued properties | The property is repeated. | Reported as an array. |
