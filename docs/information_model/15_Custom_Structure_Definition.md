# Custom Structure Definition

## Introduction

In addition to the fixed set of maintainable structures, the SDMx Information Model 
now provides organisations the ability to define and use custom structural metadata, 
for example the layout of a pivot table, a glossary of terms, or the configuration of a dashboard. Before SDMx 3.2, such content was often held in annotations, forced into a 
structure that was designed for another purpose, or even outside of SDMx.

The standard provides the flexibility to share the metadata via existing REST web 
services should other organizations want to make use of similar design solutions.

A **Custom Structure Definition** (CSD) allows an Agency to define a new type of
maintainable structure. A custom structure extends the SDMx 
Information Model by naming a new class, and declaring
the properties that a structure of that class has.

A **Custom Structure Instance** (CSI) is a structure which conforms to a Custom
Structure Definition; in the same way that an SDMx `Codelist` instance contains values for the 
properties defined in the Information Model for a `Codelist`, a custom structure instance
provides the values for the properties defined by the CSD.
A CSI is a maintainable artefact in its own right, with its
own agency, identifier and version, and it is exchanged, stored, referenced and
queried in the same way as any other SDMx structure.

The relationship between the two is the relationship between a class and an
object. 

## Custom Structure Definition

### Class Diagram – Relationship

![](media/sdmx_custom-structure_definition_relationship.svg)
/// figure-caption
Relationship Class diagram of the Custom Structure Definition
///

### Explanation of the Diagram

#### Narrative

The `CustomStructureDefinition` (CSD) is a `MaintainableArtefact`. 
In its `sdmxClassName` property, it defines the class used to generate the URN of the `CustomStructureInstance`s (CSI) that conform to this CSD as well as to define the REST structure 
resource. It fixes the base class from which the custom structure inherits, either `Maintainable`, `ItemScheme` or a custom class (through a reference, by URN, to an abstract CSD). Instances are always maintainable artefacts (`agency`, `id`, `version`, and `name` as a minimum). Where the base is a reference, only an abstract definition (`isAbstract="true"`) may be referenced; the extending definition may itself be abstract, so that chains of any depth may be built, but the chain must be acyclic and ends at a definition whose base is `Maintainable` or `ItemScheme`. That SDMx base type is the base type of every definition in the chain, and determines the URN package of their instances (custom or customscheme). The extending definition inherits every property, mutually exclusive set and custom type of the definition it extends, and of those which that definition in turn extends. Extension is additive only: the extending definition must not declare a property or a custom type with an identifier which it inherits, and must not name an inherited property as a member of a mutually exclusive set. Its own properties and custom types may use inherited custom types (`CustomTypeReference`, `extendsType`), and its indirect reference properties may name an inherited property as their context. The reference is to an explicit version; late binding (e.g. `1.0+.0`) is not permitted. The content of the extended definition is part of the content model of this one, so the class that this definition describes, and the instance schema generated from it, must not change without a change to the version of this definition. To take up a new version of the definition it extends, a definition is itself given a new version. If the SDMx base type is `ItemScheme`, the definition must have an `items` property whose representation is a `CustomTypeReference` to a `Nameable` custom type; the property may be inherited from an extended definition, and an abstract definition may leave it to be declared by the definitions which extend it.  
The CSD defines one or more custom `Property`s, which include an identifier, a description, 
limits for occurrances, and a custom type, which is either a value format or a reference type.

#### Definitions

| Class                | Feature                | Description                                                                                                                                          |
|----------------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CustomStructureDefinition` | Inherits from `MaintainableArtefact`. | Links a source and target structure where there is a semantic equivalence between the source and the target structures. |
|            | `sdmxClassName` | Used to generate the URN of the `CustomStructureInstance`s that conform to this `CustomStructureDefinition` as well as to define the REST structure resource |
|            | `base` | Class from which the custom structure inherits. It is either an SDMx base type (`Maintainable`, the default, or `ItemScheme`), or a reference, by URN, to an abstract CSD. |
|            | `isAbstract` | If `true`, indicates that the CSD is abstract. An abstract definition can not have instances: no instance may reference it as its `CustomStructureDefinition`, and no instance schema is generated for it. It exists to be extended by other definitions, which reference it as their base and inherit its content. An abstract definition is in every other respect a normal CSD; in particular it has an `sdmxClassName` and a `base` . |
|            | `+property` | A collection of custom `Property`s. |
|            | `+mutuallyExclusive` | Indicates that a set of two or more of the declared `Property`s are mutually exclusive. The dynamically generated instance schema should enforce the exclusivity. |
|            | `+customType` | Defines a reusable `LocalCustomType` that is local to this CSD, and that may be used as the representation of properties via a `CustomTypeReference`. It is also available to every CSD which extends this one. |
| `Property` |             | A specific property of instances of a CSD or of a custom type. Only one the properties `ValueFormat`, `Reference`, `IndirectReference` and `CustomTypeReference` can be used. |
|            | `id` | Holds the property's identifier, which must be unique within the containing CSD or custom type, including the properties which a CSD inherits from a definition it extends. The identifiers `id`, `name` and `description` (the base attributes supplied implicitly by the extension base), `items` (the `items` property of item scheme based custom structures) and `CustomStructureDefinition` (the mandatory reference of every instance to its defining CSD) are reserved. |
|            | `description` | Provides a single human-readable description documenting the property. A property has no name; its identifier serves that role. |
|            | `minOccurs` | Indicates the minimum number of values that must be reported for the property. Default: 1. Any value above 0 makes the property mandatory. A property which is a member of a `MutuallyExclusive` set is, in effect, optional regardless of this value, because at most one member of the set may be present. |
|            | `maxOccurs` | Indicates the maximum number of values that can be reported for the property. Default: unbounded. A single valued property must therefore state `maxOccurs` explicitly. |
|            | `valueFormat` | Describes the type of the property as `TextFormatType`, a primitive or higher level text type (e.g. `String`, `Boolean`, `Integer`, `ObservationalTimePeriod`), optionally restricted with the standard SDMX facets (`minValue`, `maxValue`, `minLength`, `maxLength`, `pattern`, `decimals`, etc.). A localisable text property is a `ValueFormat` of text type `String` with `isMultiLingual` set to `true`; in instances the property is reported once per language.  |
|            | `reference` | String. Describes the representation of a reference property through a set permitted targets. Each target restricts the property to a class of the SDMX Information Model (e.g. `Dataflow`), or the class of instances of a CSD qualified by the URN package of the instances (e.g., `custom.imf.PivotTable`, or `customscheme.oecd.Glossary` for a CSD which extends `ItemScheme`). The qualified class identifies the CSD by its maintenance agency and class name, independently of its version, and may be this definition or one maintained by any agency. If the class is that of an abstract CSD, the property may reference an instance of any definition which extends it, directly or transitively. When several target elements are provided the permitted set is their union. When no target is provided the property is fully open and may reference any SDMX identifiable (equivalent to a single target with class `Any`). In instances the property holds the URN of the referenced artefact. |
|            | `indirectReference` | Describes the representation of an indirect reference property using `IndirectReference`. |
|            | `customTypeReference` | String. Describes a property whose representation is a custom type defined in this CSD. A custom type may reference itself or its containing type, allowing recursive structures (e.g. an explicit hierarchy of items). References, by its identifier, a custom type defined in this CSD or inherited from a definition which it extends. |
| `IndirectReference` |             | Describes a string property which holds the identifier of an object that is resolved against the context established by another reference property of the instance (e.g. a dimension identifier resolved against the dataflow referenced by a sibling property). This allows a system to validate that the referenced object exists and to support reference resolution and referential integrity. |
|            | `targetClass` | String. Indicates the class of the object identified by the property value. The class is either a class of the SDMX Information Model (e.g. `Dimension`, `Code`), or the class of an object within instances of a CSD qualified by the URN package of the instances (e.g. `custom.imf.PivotTableRow`, `customscheme.oecd.GlossaryTerm`). A qualified class may be that of the instances themselves or of an identifiable custom type within them; which of the two is determined by the CSD which declares the class. |
|            | `context` | String. Holds the identifier of the reference property which establishes the resolution context. This may be a sibling property, or, from within a custom type, a property defined at the root level of the CSD, in either case including a property inherited from an extended definition. |
| `MutuallyExclusive` |             | Declares a set of two or more mutually exclusive `Property`s by referencing, by identifier, properties declared in the same containing CSD or custom type. `Property`s that a CSD inherits from a definition it extends can not be members, as that would restrict the inherited content model. Each `Property` may be listed at most once in a set. At most one member of the set may appear in an instance. The dynamically generated instance schema should enforce the exclusivity. |
|            | `+member` | References one property of the set declared in the same container by its identifier. A minimum of two `Member`s is required. |
| `LocalCustomType` |             | Describes a complex type defined locally within a CSD. A custom type extends one of the abstract SDMX bases (`Annotatable`, `Identifiable`, `Nameable`) or another custom type defined in the same CSD. The `extends` and `extendsType` properties are mutually exclusive; if neither is provided the type extends `Annotatable`, unless an `sdmxClassName` is supplied, in which case it extends at least `Identifiable`. Extension is additive only: a subtype adds properties and must not redefine or restrict inherited ones, and extension chains must be acyclic. |
|            | `+name` | Provides a human-readable multilingual name documenting the custom type via `LocalisedString`s. |
|            | `+description` | Provides a longer human-readable multilingual description of the custom type via `LocalisedString`s. |
|            | `id` | Holds the required identifier of the custom type, which must be unique within the CSD, including the custom types which the definition inherits from a definition it extends. |
|            | `extends` | Indicates the abstract SDMX base type which this custom type extends, which is one of `Annotable`, `Identifiable` and `Nameable`. It must not be used together with  the `extendsType` attribute. `ItemScheme` is not a valid base for a custom type; it is only available at the level of the CSD itself. |
|            | `extendsType` | References, by identifier, another custom type which this custom type extends, defined in the same CSD or inherited from a definition which it extends. It must not be used together with the `extends` attribute. |
|            | `sdmxClassName` | Holds the class name from which the URNs of objects of this type within an instance are generated. It is required when the custom type extends, directly or transitively, `Identifiable` or `Nameable`, and must not be used for purely annotatable types. The class name need only be unique within the CSD, including the custom types which the definition inherits, and each type in an extension chain must declare its own. It is not used in a URN as it stands: the class of the objects is the class name of the CSD to which the instance conforms followed by the class name of the custom type, in the URN package of that definition. Two definitions may therefore each declare a custom type with the same class name, and a custom type which is inherited from an abstract definition by several definitions has a different class in the instances of each, so that generated URNs are always unique. The maintenance agency of the definition is responsible for ensuring that a class derived in this way is not the same as the class of another definition which it maintains. |
|            | `+property` | A collection of custom `Property`s. |
|            | `+mutuallyExclusive` | Indicates that a set of two or more of the declared `Property`s are mutually exclusive. The dynamically generated instance schema should enforce the exclusivity. |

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

## Abstract definitions and extension

A Custom Structure Definition may be marked as abstract. An abstract definition
cannot have instances, as is the case with other abstract artefacts in the SDMx 
Information Model, liker `ItemScheme`. It exists to be extended by other definitions, 
which name it as their `base` and inherit its properties, its mutually exclusive sets
and its custom types.

The extending definition adds to what it inherits and can make use of it. 
It cannot remove or redefine whatit inherits.

The reasons are given below.

**Only an abstract definition can be extended.** A definition which has
instances is always at the end of a chain. The class in the URN of an instance
therefore identifies exactly one definition, and references to concrete
classes are unambigous.

**An abstract definition has a class name.** No instance can directly use an 
abstract class, but the class identifies the abstract definition
together with every definition which extends it. A system can therefore work at
the abstract level: it can retrieve all instances maintained by an Agency,
whatever their concrete class.

**The extended definition is referenced by an explicit version.** Late binding,
e.g. `1.0+.0`, is not permitted. Late binding exists so that content can
evolve, such as a new Code in a Codelist, without a change to the structures
which reference it. An abstract definition is not content of that kind; it is a
part of the class which the extending definition describes. A class must not
change unless the version of its definition changes, so a definition takes up a
new version of the definition it extends by being given a new version itself.

## Custom Structure Instance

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

A Custom Structure Instance is not restricted to semantic versioning. It is ordinary
structural metadata, and its `Agency` may version it with either a two part or a
three part version, as for any other SDMx structure.

### Identification

The `CustomStructureInstance` (CSI) takes its package and class from its CSD: 
`urn:sdmx:org.sdmx.infomodel.<custom|customscheme>.<csd agency>.<Class>=<AGENCY>:<ID>(<VERSION>)`
Thew package `customscheme` is used if the CSD extends `ItemScheme`, otherwise `custom`.

It has the form of every other SDMx URN, and three aspects of it are
deliberate.

- **Two Agencies appear in it.** `<csd agency>` qualifies the class, as that agency
    maintains the definition; `<AGENCY>` identifies the instance. The class
    of an instance is therefore unambiguous without any central registration
    of class names.
- **The version of the definition does not appear in it.** The URN of an
    instance does not change when the instance moves to a new version of its
    definition, and a reference to "any `<custom|customscheme>.<csd agency>.<Class>`" does not
    depend on the version of the definition either. While the URN does not include 
    the version of the CSD, the instance does reference the CSD by absolute version.
- **An Item Scheme is recognisable.** The package of a custom structure whose
    base is `ItemScheme` starts with `customscheme` in place of `custom`, so
    that a system can tell from the URN alone that Items may be queried within
    it.

An identifiable object within the instance has a URN of its own:

```
urn:sdmx:org.sdmx.infomodel.<custom|customscheme>.<csd agency>.<Class>=<AGENCY>:<ID>(<VERSION>).PROPERTY
```
