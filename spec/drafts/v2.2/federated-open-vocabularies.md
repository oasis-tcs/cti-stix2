# STIX 2.2 Proposal: Federated Open Vocabularies and Vocabulary Registries

STIX open vocabularies let producers use recommended terms or supply their own strings. This proposal adds machine-readable, independently versioned vocabulary definitions so that producers can publish new terms and consumers can look up their meaning. Existing values retain their spelling, and a consumer can process a STIX object offline even if it cannot resolve a term.

The registry model draws on the [MISP taxonomy format](https://www.misp-standard.org/rfc/misp-standard-taxonomy-format.html) and [MISP Galaxy format](https://www.misp-standard.org/rfc/misp-standard-galaxy-format.html). STIX, communities, and organizations can each maintain and distribute their own vocabularies.

## Goals

1. Preserve the existing STIX `open-vocab` datatype as a string.
2. Preserve all existing STIX 2.0 and STIX 2.1 open-vocabulary values without modification.
3. Move the definition and maintenance of open vocabularies from static lists embedded in the STIX specification toward machine-readable vocabulary registries.
4. Assign stable UUIDs to vocabularies and individual vocabulary entries.
5. Allow vocabularies to evolve independently of the STIX specification lifecycle.
6. Allow organizations and communities to define their own vocabulary extensions.
7. Provide namespaces to avoid collisions between independently maintained extensions.
8. Allow existing MISP taxonomy repositories to be used as STIX vocabulary sources.
9. Allow MISP galaxy repositories to provide richer UUID-based knowledge vocabularies where appropriate.
10. Allow private, community, sector-specific, national, and vendor-specific vocabulary repositories.
11. Ensure that a STIX consumer does not need network access to process a STIX object.
12. Ensure that unknown vocabulary entries remain valid open-vocabulary strings.
13. Keep STIX Enumerations separate from Open Vocabularies; enumerations remain closed and normative.

## Non-goals

* Replacing STIX Enumerations with externally maintained lists.
* Requiring producers or consumers to contact an online vocabulary service.
* Requiring every STIX implementation to support MISP.
* Converting all MISP galaxies into STIX open-vocabulary values.
* Making vocabulary repositories authoritative over STIX objects already exchanged.
* Replacing SDOs such as Malware, Threat Actor, Attack Pattern, Tool, or Vulnerability with vocabulary values.
* Requiring UUIDs to replace the human-readable strings currently used in STIX properties.

## Terminology

| Term | Meaning |
| ---- | ------- |
| Open vocabulary (`open-vocab`) | A STIX string datatype. A property can recommend values from a vocabulary and still accept other strings. |
| Vocabulary | A named collection of terms, such as the STIX Threat Actor Role Vocabulary. A registered vocabulary has a stable UUID and a version. |
| Vocabulary entry | The definition of one term in a vocabulary. It has a stable UUID, a canonical string value, and a description. It can also carry aliases and other metadata. |
| Namespace | A name that qualifies a vocabulary, such as `stix` in `stix:threat-actor-role-ov`. Namespaces let independent publishers use the same local vocabulary name. |
| Vocabulary registry | A collection of vocabulary definitions or links to their sources. A machine-readable manifest can list those sources and their formats. |
| Registry authority | The organization or community that governs the vocabulary definitions it publishes and allocates their identifiers. A registry can also distribute definitions from other authorities. Consumers decide which sources they trust for each namespace. |
| Allocation namespace UUID | The UUID an authority publishes as the input namespace for deterministic UUIDv5 allocation. The textual namespace qualifies vocabulary names. |
| Vocabulary source | A document or repository entry that supplies vocabulary definitions, such as a native STIX vocabulary document or a MISP taxonomy file. |
| Vocabulary binding | An informative association between a vocabulary and a STIX property that recommends its values, such as `threat-actor.roles`. |
| Resolution | Looking up a STIX string in a vocabulary to obtain its entry UUID and metadata. |

## How STIX uses open vocabularies

### Current STIX model

STIX 2.1 defines `open-vocab` as a string. A property such as `threat-actor.roles` points to a suggested vocabulary. Producers SHOULD use a suggested value where appropriate and MAY supply another string. This excerpt shows both:

```json
{
  "type": "threat-actor",
  "roles": [
    "director",
    "initial-access-broker"
  ]
}
```

The suggested vocabulary defines `director`. A consumer needs additional context to identify who coined the custom value `initial-access-broker`, look up its definition, or tell whether it matches a term another publisher uses.

### Proposed registry-backed model

The proposal keeps `open-vocab` a string. Existing STIX 2.0 and 2.1 vocabulary values MUST keep their serialized form when registered. For example, `"ransomware"` remains the value of an item in `malware_types`. Its UUID and definitions live in the registry, where consumers can look them up without changing the object.

Resolution is OPTIONAL. A consumer can parse the object and retain the original value regardless of whether a vocabulary source is available or the value is registered. Enumerations still take their permitted values from the specification.

## Vocabulary documents and property bindings

### One vocabulary per document

A native `stix-open-vocab` document MUST define exactly one vocabulary. Its `namespace`, `name`, `uuid`, and `version` identify that vocabulary. Every entry in the document belongs only to that vocabulary; an entry MUST NOT feed multiple vocabularies through a list of predicates or bindings. Relationships and explicit mappings can associate concepts across vocabularies without combining their membership.

A registry manifest MAY list multiple vocabulary documents. Each document defines a separate vocabulary with its own identity and entries. See [MISP taxonomy compatibility](#misp-taxonomy-compatibility) for sources that contain multiple predicates.

### UUID-keyed entries

The native document's `entries` property MUST be a dictionary keyed by entry UUID in canonical lowercase, hyphenated form. Each key supplies the entry identifier. An entry MUST NOT repeat that identifier in a `uuid` property. Producers and consumers MUST reject duplicate JSON member names before constructing the dictionary.

Each entry MUST contain a machine-readable `value` and a nonempty human-readable `description` defining its meaning. An optional `expanded` label provides display text. A canonical value or alias MUST identify at most one entry in its vocabulary. Relationships use the dictionary key when referring to an entry by UUID.

This example uses illustrative UUIDs for the Threat Actor Role Vocabulary and four of its entries. [Deterministic initial allocation](#deterministic-initial-allocation) explains how to reproduce them.

```json
{
  "namespace": "stix",
  "name": "threat-actor-role-ov",
  "expanded": "Threat Actor Role Vocabulary",
  "description": "Roles performed by a threat actor.",
  "version": 1,
  "uuid": "0bd60ffa-849e-54c0-963d-ea09bf98bd66",
  "entries": {
    "7eda839f-4b60-57c3-81a3-ed436682536f": {
      "value": "agent",
      "expanded": "Agent",
      "description": "An entity that carries out attacks on behalf of a threat actor."
    },
    "57ada799-4c87-5bd8-bff9-cd04a58d6558": {
      "value": "director",
      "expanded": "Director",
      "description": "An entity that directs and coordinates a threat actor's activities."
    },
    "b48c5d16-f836-5c76-91a4-838bdb5f6155": {
      "value": "infrastructure-operator",
      "expanded": "Infrastructure Operator",
      "description": "An entity that operates infrastructure used to conduct attacks."
    },
    "9981edcd-fa59-5c91-8101-2f2c08ee1aef": {
      "value": "malware-author",
      "expanded": "Malware Author",
      "description": "An entity that develops malware used in attacks."
    }
  }
}
```

### Core STIX vocabulary registry

The existing STIX open vocabularies SHOULD form the initial **STIX Core Vocabulary Registry**.

For example:

```text
stix
 |
 +-- account-type-ov
 +-- attack-motivation-ov
 +-- attack-resource-level-ov
 +-- grouping-context-ov
 +-- hashing-algorithm-ov
 +-- identity-class-ov
 +-- indicator-type-ov
 +-- industry-sector-ov
 +-- infrastructure-type-ov
 +-- malware-type-ov
 +-- report-type-ov
 +-- threat-actor-type-ov
 +-- threat-actor-role-ov
 +-- threat-actor-sophistication-ov
 +-- tool-type-ov
 +-- ...
```

Each existing vocabulary becomes a persistent vocabulary identified by UUID.

Each existing value receives a persistent UUID.

The canonical string representations defined by earlier STIX versions MUST remain unchanged.

For example:

```text
threat-actor-role-ov
    agent
    director
    independent
    infrastructure-architect
    infrastructure-operator
    malware-author
    sponsor
```

remain serialized exactly as they are today.

### Vocabulary bindings

A vocabulary registry SHOULD describe where a vocabulary is normally used.

For example:

```json
{
  "vocabulary": "threat-actor-role-ov",
  "vocabulary_uuid": "0bd60ffa-849e-54c0-963d-ea09bf98bd66",
  "bindings": [
    {
      "object_type": "threat-actor",
      "property": "roles"
    }
  ]
}
```

One vocabulary can apply to several properties or object types. Each entry still belongs to the vocabulary document that defines it.

Bindings are informative.

They MUST NOT prevent an open-vocabulary value from being used elsewhere when permitted by the STIX specification.

### Example: resolving a core STIX value

The `threat-actor.roles` binding points a registry-aware consumer to `stix:threat-actor-role-ov`. This object carries the same role string as before:

```json
{
  "type": "threat-actor",
  "spec_version": "2.2",
  "id": "threat-actor--8e2e2d2b-17d4-4cbf-938f-98ee46b3cd3f",
  "created": "2026-08-14T08:00:00.000Z",
  "modified": "2026-08-14T08:00:00.000Z",
  "name": "Example Actor",
  "roles": [
    "infrastructure-operator"
  ]
}
```

Using version 1 of the example vocabulary document, the consumer can resolve `infrastructure-operator` to entry `b48c5d16-f836-5c76-91a4-838bdb5f6155` and display its description. A consumer without that document can still process the object and retain the role string.

## Vocabulary identity and lifecycle

### Vocabulary identity

Every registered vocabulary MUST have a stable UUID.

Every registered vocabulary value MUST also have a stable UUID.

For example, conceptually:

```text
STIX Malware Type Vocabulary
UUID: <vocabulary-uuid>

    ransomware
        UUID: <ransomware-value-uuid>

    rootkit
        UUID: <rootkit-value-uuid>

    spyware
        UUID: <spyware-value-uuid>
```

The UUID provides semantic identity independently from:

* the human-readable value;
* the repository hosting the vocabulary;
* the repository URL;
* the vocabulary version;
* translations;
* aliases;
* display names.

Newly allocated vocabulary and entry identifiers MUST use UUID version 5.

Existing UUIDs from compatible vocabulary repositories MUST be preserved, including UUIDs of other versions. Importing an existing MISP taxonomy or Galaxy entry MUST NOT cause its UUID to be regenerated.

#### Deterministic initial allocation

A registry authority MUST publish a stable allocation namespace UUID.

1. To allocate a vocabulary UUID, compute UUIDv5 using the authority's allocation namespace UUID and the UTF-8 string `namespace:vocabulary-name`. Neither name component may contain a colon.
2. To allocate an entry UUID, compute UUIDv5 using the vocabulary UUID and the UTF-8 string containing the entry's initial canonical `value`.

Implementations MUST use both strings exactly as registered. Case folding, trimming, or other normalization changes the inputs and can produce a different UUID.

For the initial STIX Core Vocabulary Registry, the TC MUST publish the allocation namespace and use the existing vocabulary names and canonical values unchanged. Independent implementations using those inputs will then derive identical initial identifiers.

The example above derives `ec9c0370-639f-5029-b7e1-1e0b931c0345` by computing UUIDv5 with the standard URL namespace UUID and `https://docs.oasis-open.org/cti/stix/vocabularies/`. Using that UUID with `stix:threat-actor-role-ov` produces the example vocabulary UUID `0bd60ffa-849e-54c0-963d-ea09bf98bd66`. Each example entry UUID is then derived using its initial `value`. These UUIDs illustrate the calculation. The TC would publish the allocation namespace for the core registry.

UUIDv5 is used at initial allocation. A distinct concept MUST receive a distinct initial value within its vocabulary, or a distinct vocabulary identity, so that a previously allocated UUID is never reused for a different concept.

### UUID stability

A vocabulary UUID MUST remain unchanged across updates to the same vocabulary, including a rename that preserves its scope.

A vocabulary entry UUID MUST remain unchanged when:

* its canonical value is renamed without changing its meaning;
* its description is improved;
* references are added;
* aliases are added;
* translations are added;
* non-semantic metadata is modified.

A new UUID MUST be assigned when the semantic meaning of a vocabulary entry changes substantially.

A UUID MUST NOT be reused for a different concept.

When an entry is renamed, its previous canonical value SHOULD be retained as an alias. Consumers MUST continue to accept previously exchanged open-vocabulary strings and MUST NOT silently rewrite them to the new value.

### Vocabulary versioning

Vocabulary definitions SHOULD contain a monotonically increasing version.

For example:

```text
malware-type-ov
UUID: A
Version: 1

  ransomware
  rootkit
  spyware
```

may evolve into:

```text
malware-type-ov
UUID: A
Version: 2

  ransomware
  rootkit
  spyware
  bootkit
```

The vocabulary UUID remains:

```text
A
```

Existing value UUIDs remain unchanged.

The vocabulary definition advances to version 2.

This allows vocabulary updates without requiring:

```text
STIX 2.2
STIX 2.3
STIX 2.4
...
```

for every vocabulary addition.

### Deprecation

Removing vocabulary values creates interoperability problems and SHOULD generally be avoided.

Instead, entries SHOULD support deprecation metadata.

For example:

```json
{
  "entries": {
    "745772a3-5700-5252-9374-7592620c7126": {
      "value": "old-term",
      "description": "A deprecated classification superseded by a distinct replacement concept.",
      "deprecated": true,
      "replaced_by_uuid": "b64be300-1209-5530-bc5c-1f8a7139cc74"
    }
  }
}
```

These snippets illustrate selected entries or metadata, rather than complete vocabulary documents. Their UUIDs use the illustrative allocation namespace above and do not represent TC assignments.

The old entry remains resolvable.

A non-semantic rename instead retains the entry UUID and records the previous value as an alias; it does not allocate a replacement UUID.

Consumers can recommend the newer value without making previously exchanged STIX objects invalid.

### Aliases and synonyms

Vocabulary entries MAY define aliases.

For example:

```json
{
  "entries": {
    "18a30266-cfea-536e-9929-d5df2f95bc92": {
      "value": "initial-access-broker",
      "description": "An entity that sells initial access to compromised networks.",
      "aliases": [
        "access-broker",
        "iab"
      ]
    }
  }
}
```

Aliases are useful for:

* search;
* translation;
* import;
* normalization;
* correlation.

The canonical serialized value remains:

```text
initial-access-broker
```

Aliases SHOULD NOT silently modify STIX content during ingestion.

### Human-readable labels and translations

Vocabulary entries SHOULD distinguish the machine-readable value from display text.

For example:

```json
{
  "entries": {
    "b48c5d16-f836-5c76-91a4-838bdb5f6155": {
      "value": "infrastructure-operator",
      "expanded": "Infrastructure Operator",
      "description": "An entity that operates infrastructure used to conduct attacks."
    }
  }
}
```

A registry MAY additionally provide localized display strings:

```json
{
  "translations": {
    "fr": "Opérateur d'infrastructure",
    "de": "Infrastrukturbetreiber"
  }
}
```

The STIX wire value remains:

```text
infrastructure-operator
```

This avoids localization affecting interoperability.

### Numerical values

Vocabulary entries MAY expose a numerical value when this is semantically useful.

This is compatible with MISP taxonomies.

For example:

```json
{
  "entries": {
    "74bd5a67-0d28-577f-9ff8-d5faf52d928c": {
      "value": "very-high",
      "description": "The highest confidence category in the example organization scale.",
      "numerical_value": 90
    }
  }
}
```

The textual value remains the canonical STIX representation.

The numeric value is supplemental metadata.

## External vocabularies and extensions

Organizations MUST be able to publish additional vocabulary entries without changing the STIX specification. An external vocabulary has its own namespace, UUID, version, and entry UUIDs. It can also declare which core or external vocabulary it extends.

### Qualified values

Core STIX vocabulary values SHOULD continue to use their existing unqualified representation.

For example:

```json
{
  "malware_types": [
    "ransomware"
  ]
}
```

External vocabulary values SHOULD use a qualified representation when there is a risk of ambiguity or collision.

A MISP-compatible machine-tag representation MAY be used.

For example:

```json
{
  "malware_types": [
    "ransomware",
    "example-org:malware-type=\"loader-as-a-service\""
  ]
}
```

A STIX 2.0 or 2.1 consumer sees both entries as strings.

It understands:

```text
ransomware
```

and may treat:

```text
example-org:malware-type="loader-as-a-service"
```

as an unknown custom open-vocabulary value.

A STIX 2.2 consumer aware of vocabulary registries can additionally resolve the namespace and retrieve its semantic definition.

This provides graceful degradation.

### Example: distinguishing the same local value

Consider two organizations that independently define:

```text
broker
```

One may mean:

> a threat actor selling initial network access

while another may mean:

> an intermediary selling stolen data.

Without namespaces, both are represented as:

```json
"broker"
```

With qualified values:

```text
example-a:threat-actor-role="broker"
example-b:threat-actor-role="broker"
```

the concepts remain distinguishable.

The vocabulary entry UUID provides an additional persistent identity.

### Extending another vocabulary

A vocabulary MAY explicitly extend another vocabulary.

For example:

```json
{
  "namespace": "example-org",
  "name": "extended-malware-types",
  "expanded": "Example Extended Malware Types",
  "uuid": "c572a64b-f1ef-50ff-886b-7033c49225ec",
  "version": 3,
  "extends": [
    {
      "vocabulary": "malware-type-ov",
      "namespace": "stix",
      "uuid": "57112fbe-9939-555e-847f-47a418119ff1"
    }
  ]
}
```

The extension MAY:

* add values;
* add aliases;
* provide mappings;
* add descriptions;
* add translations.

An extension MUST NOT redefine the meaning of an existing value UUID.

### Multiple extensions

Several communities may independently extend the same STIX vocabulary.

For example:

```text
                    STIX malware-type-ov
                           |
          +----------------+----------------+
          |                |                |
       Vendor A          CSIRT A          ISAC B
          |                |                |
      extension        extension        extension
```

No central approval is necessary for private extensions.

Public registries MAY establish their own governance requirements before accepting an extension.

### Private vocabularies

Nothing in the registry model SHOULD require a vocabulary to be public.

For example:

```text
banking-isac:fraud-type="account-takeover"
```

could resolve only inside a banking information-sharing community.

Similarly:

```text
internal-soc:incident-origin="honeypot-cluster-3"
```

could be meaningful only within one organization.

The same namespace and UUID mechanisms apply.

### Example: external extension

An organization publishes:

```text
namespace:
    example-org

vocabulary:
    threat-actor-role

extends:
    STIX threat-actor-role-ov

entry:
    initial-access-broker

UUID:
    <stable UUID>
```

It can serialize:

```json
{
  "roles": [
    "infrastructure-operator",
    "example-org:threat-actor-role=\"initial-access-broker\""
  ]
}
```

A legacy implementation can still process the object.

A registry-aware implementation can resolve both terms.

### Vocabulary relationships and mappings

Vocabulary entries MAY contain relationships to other entries.

For example:

```json
{
  "entries": {
    "18a30266-cfea-536e-9929-d5df2f95bc92": {
      "value": "initial-access-broker",
      "description": "An entity that sells initial access to compromised networks.",
      "related": [
        {
          "type": "narrower-than",
          "dest_uuid": "8baf1b75-4ea2-53f7-8c89-b01b48f8fe1e"
        }
      ]
    }
  }
}
```

Useful relationship types MAY include:

```text
equivalent-to
similar-to
broader-than
narrower-than
derived-from
replaced-by
related-to
```

The relationship mechanism SHOULD follow the same UUID-based principle used by MISP Galaxy clusters.

### Cross-vocabulary equivalence

One important benefit of UUID-backed registries is explicit mappings between independently maintained vocabularies.

For example:

```text
STIX:
    malware-type-ov:ransomware
             |
             | equivalent-to
             v
Community taxonomy:
    incident-classification:ransomware
```

This mapping SHOULD be represented as metadata rather than silently replacing one vocabulary value with another.

## Registry publication and resolution

### Registry manifests

Vocabulary repositories SHOULD provide a machine-readable manifest.

This follows the deployment model successfully used by the MISP taxonomy repository.

In this example, the manifest uses the authority's published allocation namespace UUID as its `uuid`. It lists both a native vocabulary document and a MISP taxonomy file:

```json
{
  "version": 1,
  "description": "STIX Open Vocabulary Registry",
  "uuid": "ec9c0370-639f-5029-b7e1-1e0b931c0345",
  "vocabularies": [
    {
      "name": "threat-actor-role-ov",
      "expanded": "Threat Actor Role Vocabulary",
      "namespace": "stix",
      "vocabulary_uuid": "0bd60ffa-849e-54c0-963d-ea09bf98bd66",
      "version": 1,
      "format": "stix-open-vocab",
      "path": "stix/threat-actor-role-ov.json"
    },
    {
      "name": "Example Organization Vocabulary",
      "namespace": "example-org",
      "version": 4,
      "format": "misp-taxonomy",
      "path": "example-org/machinetag.json"
    }
  ]
}
```

A native manifest entry points to a single vocabulary document. A MISP source file may expose several logical vocabularies through its adapter, as described above.

A registry MAY reference another registry.

This permits federation.

### Registry source formats

A vocabulary registry SHOULD be capable of describing multiple source formats.

For example:

```text
stix-open-vocab
misp-taxonomy
misp-galaxy
```

A manifest entry might declare:

```json
{
  "name": "Example Threat Vocabulary",
  "namespace": "example",
  "format": "misp-taxonomy",
  "version": 8,
  "path": "machinetag.json"
}
```

or:

```json
{
  "name": "Example Threat Actor Knowledge Base",
  "namespace": "example-actors",
  "format": "misp-galaxy",
  "version": 12,
  "path": "threat-actors.json"
}
```

This allows the existing MISP repositories to participate directly instead of requiring duplicated STIX-specific copies.

### Federated vocabulary model

There SHOULD NOT be a requirement for a single global repository containing every possible vocabulary.

Instead:

```text
                  STIX Core Registry
                         |
          +--------------+--------------+
          |                             |
     FIRST registry                MISP registry
          |                             |
     sector vocab                +------+------+
                                 |             |
                             taxonomy       galaxy
                                 |
                      organization registry
```

Organizations can select which registries they trust or enable.

This supports:

* OASIS-managed vocabularies;
* FIRST vocabularies;
* MISP community vocabularies;
* national CSIRT vocabularies;
* ISAC/ISAO vocabularies;
* sector-specific vocabularies;
* vendor vocabularies;
* private organizational vocabularies.

### Optional discovery and offline use

A critical requirement is that consuming STIX MUST NOT depend on a live external service.

For example:

```json
{
  "malware_types": [
    "example-org:malware-type=\"special-loader\""
  ]
}
```

remains valid even when:

```text
example-org vocabulary registry
```

cannot be reached.

Registry resolution provides additional semantics but MUST NOT be required to parse the STIX object.

Implementations MAY:

* ship vocabulary snapshots;
* periodically synchronize repositories;
* cache vocabulary definitions;
* operate entirely offline;
* disable external registry resolution;
* trust only explicitly configured registries.

### Trust and integrity

Implementations MUST NOT automatically trust arbitrary vocabulary locations received from untrusted STIX content.

Vocabulary repositories SHOULD be configured or discovered through trusted manifests.

Registries SHOULD support integrity mechanisms such as:

* hashes;
* signed manifests;
* pinned repository revisions;
* trusted distribution channels.

A remote vocabulary update MUST NOT retrospectively alter the interpretation of an existing UUID.

The UUID identifies the semantic concept, while a URL merely identifies one possible location from which metadata can be retrieved.

### Source ordering and conflict handling

Implementations that combine vocabulary sources MUST use an explicit, ordered list of trusted sources. Trust policy MUST identify which sources are authorized to define each namespace, including the `stix` namespace. Only authorized sources participate in resolution for that namespace.

The default rule MUST be **first source wins**. For a given vocabulary and entry UUID, the first configured, authorized source that supplies the entry is authoritative. A later source MAY add previously unseen entries and MUST NOT silently overwrite a previously selected entry. Registry discovery order and network response timing MUST NOT determine precedence.

Within the selected source, a newer version MAY update metadata or rename a value while retaining its UUID under the UUID stability rules. Version counters from independently maintained sources MUST NOT be compared to select a winner. A local operator MAY explicitly reorder trusted sources, but doing so MUST NOT permit an existing UUID to acquire a different semantic meaning.

Consumers MUST detect and report conflicting definitions for the same UUID, canonical values assigned to different UUIDs within one vocabulary, and ambiguous aliases. Conflicting lower-priority entries MUST NOT be merged or silently substituted. Identical cached copies of an entry do not create a new identity. Values in different namespaces remain distinct and MAY be connected through explicit equivalence mappings.

An unavailable source MUST NOT automatically promote a lower-priority source to authoritative status. Implementations MAY use a trusted cached snapshot or an explicitly configured fallback policy, and otherwise leave the value unresolved. This affects optional vocabulary resolution only; the original STIX object and unknown open-vocabulary string remain valid.

## MISP interoperability

### MISP taxonomy compatibility

The STIX Vocabulary Registry model SHOULD intentionally align with the MISP taxonomy model.

A MISP taxonomy consists conceptually of:

```text
namespace
    |
    +-- predicate
            |
            +-- value
            +-- value
            +-- value
```

A STIX vocabulary can be represented in the same structure:

```text
namespace = stix

predicate = threat-actor-role-ov

values =
    agent
    director
    independent
    infrastructure-architect
    infrastructure-operator
    malware-author
    sponsor
```

This means that a machine-readable representation of the current STIX vocabulary can closely follow the MISP taxonomy format.

A MISP source file MAY supply multiple logical vocabularies. An adapter MUST expose each predicate as a separate logical vocabulary and preserve existing vocabulary and entry UUIDs. The source file can remain in its original format.

The native schema differs from the MISP taxonomy array representation. Adapters SHOULD support lossless conversion, retaining descriptions, identifiers, metadata, and membership for each logical vocabulary. The model SHOULD preserve the following important design characteristics:

* namespace;
* vocabulary/predicate;
* value;
* UUID;
* version;
* description;
* expanded/display value;
* optional numerical value;
* optional metadata.

MISP taxonomies are especially suitable for representing STIX open vocabularies.

A MISP taxonomy provides:

```text
namespace
predicate
value
UUID
version
description
```

A STIX implementation SHOULD therefore be able to register a MISP taxonomy as a vocabulary source without requiring the taxonomy to be converted into a new conceptual model.

For example:

```text
admiralty-scale:information-credibility="2"
```

can remain exactly the same machine tag in MISP and, when appropriate, be used as an external open-vocabulary value in STIX.

The UUID associated with the MISP taxonomy entry remains its semantic identifier.

### Example: MISP taxonomy reused directly

Suppose an existing taxonomy contains:

```text
admiralty-scale:information-credibility="2"
```

and its taxonomy entry already has a stable UUID.

A STIX implementation that uses this vocabulary SHOULD preserve the namespace, predicate, and value. It MUST preserve the imported entry UUID.

This enables:

```text
MISP
   |
   | same namespace/value/UUID
   v
STIX
   |
   | same namespace/value/UUID
   v
MISP
```

without creating duplicate vocabulary identities.

### MISP galaxy compatibility

MISP galaxies provide a related but richer model.

A Galaxy defines a collection, and Galaxy Clusters provide:

* persistent UUIDs;
* values;
* descriptions;
* metadata;
* synonyms;
* references;
* relationships to other UUID-backed clusters.

For example:

```text
Galaxy
   |
   +-- Cluster A
   |      UUID A
   |      aliases
   |      references
   |
   +-- Cluster B
          UUID B
          |
          +---- related-to ---> UUID A
```

This model is useful when a vocabulary entry represents more than a simple classification value.

### Classification vocabularies versus knowledge vocabularies

The registry model SHOULD distinguish between two broad categories.

#### Classification vocabulary

A classification vocabulary provides values used directly in an open-vocabulary property.

Examples include:

```text
threat-actor-role
malware-type
industry-sector
report-type
infrastructure-type
```

These map naturally to the MISP taxonomy model.

#### Knowledge vocabulary

A knowledge vocabulary represents named concepts with richer metadata and relationships.

Examples include:

```text
known threat actors
malware families
tools
attack techniques
ransomware groups
country-specific threat classifications
```

These map naturally to the MISP galaxy model.

Where STIX already has an appropriate SDO, the SDO SHOULD normally be used to represent the actual concept.

For example:

```text
MISP Galaxy Cluster
        |
        | maps to
        v
Threat Actor SDO
```

rather than placing:

```text
APT28
```

in a generic open-vocabulary property.

The Galaxy registry remains useful for:

* UUID identity;
* synonyms;
* mappings;
* import/export;
* enrichment;
* external references;
* relationships;
* cross-ecosystem interoperability.

### Example: Galaxy-backed knowledge entry

Suppose a MISP Galaxy contains:

```text
Threat Actor: Example Panda
UUID: A
Aliases:
    Example Group
    Panda Team
References:
    ...
```

A STIX converter can create:

```text
threat-actor--...
```

while retaining:

```text
Galaxy Cluster UUID A
```

as an external semantic identifier or mapping.

The vocabulary registry can retain the mapping:

```text
Galaxy Cluster UUID A
           |
           | maps-to
           v
STIX Threat Actor
```

This is preferable to replacing the Threat Actor SDO with a string vocabulary value.

## STIX compatibility and proposed specification changes

### Backwards compatibility

The proposed model is designed so that existing STIX objects remain unchanged.

#### Existing STIX value

STIX 2.1:

```json
{
  "roles": [
    "infrastructure-operator"
  ]
}
```

STIX 2.2:

```json
{
  "roles": [
    "infrastructure-operator"
  ]
}
```

No change.

#### New STIX core value

Suppose the STIX vocabulary registry later adds:

```text
initial-access-broker
```

A STIX 2.2 producer can use:

```json
{
  "roles": [
    "initial-access-broker"
  ]
}
```

A STIX 2.1 consumer already treats this as a syntactically valid unknown open-vocabulary value.

A STIX 2.2 consumer can additionally resolve its UUID and definition.

#### External value

```json
{
  "roles": [
    "example-org:threat-actor-role=\"access-broker\""
  ]
}
```

An older implementation still sees a valid string.

A registry-aware implementation understands the namespace and semantic identifier.

### Compatibility matrix

The registry-aware outcomes assume that a trusted source provides an unambiguous match. The table describes handling of the vocabulary value itself.

| Producer         | Value                      | STIX 2.0/2.1 Consumer    | Registry-aware STIX 2.2 Consumer  |
| ---------------- | -------------------------- | ------------------------ | --------------------------------- |
| STIX 2.0/2.1     | Existing core value        | Native                   | Native + registry metadata        |
| STIX 2.2         | Existing core value        | Native                   | Native + registry metadata        |
| STIX 2.2         | New core registry value    | Valid unknown open-vocab | Native                            |
| STIX 2.2         | External unqualified value | Valid unknown open-vocab | Resolvable if uniquely registered |
| STIX 2.2         | Qualified external value   | Valid unknown open-vocab | Namespace and UUID resolvable     |
| MISP/STIX bridge | MISP machine tag           | Valid unknown open-vocab | Taxonomy directly resolvable      |

### Updating STIX Section 2.14

The definition of `open-vocab` SHOULD be updated conceptually from:

> a string which SHOULD come from a suggested vocabulary defined by the STIX specification

to:

> a string whose value MAY be defined by a STIX core vocabulary or another vocabulary source. STIX core vocabularies provide recommended values. Additional values MAY be defined by registered or private vocabularies. Producers SHOULD use registered values where an appropriate value exists. Consumers MUST NOT reject an object solely because an open-vocabulary value is unknown.

The existing lowercase and hyphen recommendation SHOULD remain for unqualified custom values.

Qualified vocabulary values MAY additionally use a registered namespace syntax.

### Updating STIX Section 10

The existing Section 10 vocabulary definitions SHOULD remain in STIX 2.2 as the **baseline STIX vocabulary snapshot**.

This preserves:

* human-readable documentation;
* backwards compatibility;
* reproducible specification versions.

Each open vocabulary SHOULD additionally identify:

```text
Vocabulary Name
Vocabulary UUID
Registry Namespace
Registry Location
Registry Version
```

For example:

```text
Vocabulary Name: threat-actor-role-ov
Registry Namespace: stix
Vocabulary UUID: <TC-assigned UUID>
```

The values documented in STIX 2.2 become the initial registry values.

Subsequent compatible values MAY be added to the registry without requiring modification of the STIX core object model.

### Enumerations

This proposal applies only to:

```text
open-vocab
```

It does not apply to:

```text
enum
```

For example, where STIX defines an Enumeration:

```text
value MUST be one of:
    x
    y
    z
```

the permitted values remain controlled by the STIX specification.

A registry MUST NOT be used to extend an Enumeration.

This distinction remains explicit:

```text
Enumeration
    CLOSED
    specification-controlled

Open Vocabulary
    OPEN
    registry-assisted
```

## Proposed TAXII vocabulary discovery

TAXII servers SHOULD be able to advertise which vocabulary sources they use and the order in which they read them. This proposal recommends an optional `vocab_sources` endpoint relative to a TAXII API Root, for example `/taxii2/vocab_sources`. It is a proposed TAXII extension for TC discussion, not an endpoint defined by TAXII 2.1 or a change to the STIX wire datatype.

The endpoint SHOULD return an ordered list of source descriptors with:

* `vocabulary`: the qualified vocabulary name (`namespace:name`);
* `vocabulary_uuid`: its stable identity;
* `type`: `url` for a directly retrievable vocabulary document, or `taxii` for a TAXII Collection endpoint;
* `link`: the absolute HTTPS URL of that document or Collection.

For example:

```json
[
  {
    "vocabulary": "stix:threat-actor-role-ov",
    "vocabulary_uuid": "0bd60ffa-849e-54c0-963d-ea09bf98bd66",
    "type": "url",
    "link": "https://registry.example.org/stix/threat-actor-role-ov.json"
  },
  {
    "vocabulary": "stix:threat-actor-role-ov",
    "vocabulary_uuid": "0bd60ffa-849e-54c0-963d-ea09bf98bd66",
    "type": "taxii",
    "link": "https://taxii.example.org/taxii2/collections/role-vocabulary/"
  }
]
```

The array order MUST describe the server's configured precedence using the first-source-wins rule. In this example, the direct document is read first; the TAXII source may supplement it but cannot overwrite its selected entries. Multiple descriptors for the same vocabulary identify sources, not multiple vocabulary memberships for an entry.

For `url`, the consumer retrieves a vocabulary document and verifies its identity and format. For `taxii`, the consumer uses the advertised Collection's object retrieval mechanism. A TAXII extension MUST define the media type and representation used to transport vocabulary documents; this proposal does not treat a vocabulary document as an existing STIX SDO or imply that an unmodified TAXII 2.1 server can serve it.

An advertised source is discovery metadata, not automatic authorization to trust or contact it. Consumers MAY adopt the advertised order only after applying local trust policy, and MUST NOT be required to retrieve any source in order to process STIX objects. Cached and offline vocabulary use remains supported. Endpoint response format, pagination, authentication, and vocabulary transport media types remain TAXII TC design work.

## Open questions for TC discussion

1. Should STIX 2.2 formally separate **open vocabulary definitions** from the STIX specification lifecycle?
2. Should every existing STIX open vocabulary receive a stable UUID?
3. Should every existing STIX open-vocabulary value receive a stable UUID?
4. Which allocation namespace UUID should the TC publish for the proposed deterministic UUIDv5 allocation rules, while preserving imported UUIDs?
5. Should the STIX Core Vocabulary Registry use the proposed single-vocabulary documents with UUID-keyed entries and mandatory descriptions?
6. Should STIX define its own vocabulary format while requiring lossless conversion to and from the MISP taxonomy format?
7. Should MISP machine-tag syntax be RECOMMENDED for qualified external vocabulary values?
8. Which syntax should qualified external values use, `namespace:predicate="value"` or a simpler STIX-specific form such as `namespace:value`?
9. Should unqualified values be implicitly interpreted as belonging to the STIX core vocabulary associated with the property?
10. Should external vocabularies explicitly declare which STIX vocabulary UUID they extend?
11. Should registry manifests be standardized as part of STIX 2.2?
12. Should registry manifests support multiple formats such as `stix-open-vocab`, `misp-taxonomy`, and `misp-galaxy`?
13. Should registry entries support aliases and translations?
14. Should registry entries support numerical values?
15. Should vocabulary entries support UUID-based relationships such as `equivalent-to`, `broader-than`, and `replaced-by`?
16. Should deprecated vocabulary entries remain permanently resolvable?
17. Should the STIX TC maintain an official vocabulary registry repository independently from the STIX specification repository?
18. Should third-party registry discovery remain outside STIX validation, with ordered source lists and the proposed first-source-wins conflict handling?
19. Should vocabulary registry integrity or signing mechanisms be standardized or left to repository implementations?
20. Should a common crosswalk format be defined for mappings between STIX vocabularies, MISP taxonomies, MISP galaxies, and other CTI vocabularies?
21. Should TAXII define the proposed optional `vocab_sources` endpoint supporting both direct vocabulary URLs and TAXII Collections, and which media types should carry vocabulary documents?

## Proposed next steps

1. Confirm that the `open-vocab` wire datatype remains a string.
2. Identify all existing STIX open vocabularies and distinguish them from Enumerations.
3. Publish the TC allocation namespace and deterministically allocate UUIDv5 identifiers to each existing STIX open vocabulary.
4. Deterministically allocate UUIDv5 identifiers to all initial core vocabulary entries; preserve existing imported UUIDs and retain allocated UUIDs across non-semantic renames.
5. Define the STIX Core Vocabulary Registry.
6. Create one native document per Section 10 open vocabulary, with UUID-keyed entries and a description for each entry.
7. Define registry versioning and UUID stability rules.
8. Define namespace rules for third-party vocabulary extensions.
9. Define the behavior of qualified and unqualified values.
10. Define a vocabulary registry manifest and ordered, trusted source resolution using first-source-wins conflict handling.
11. Define compatibility rules for MISP taxonomy repositories.
12. Define compatibility and mapping rules for MISP galaxy repositories.
13. Define extension, deprecation, alias, and equivalence mechanisms.
14. Update Section 2.14 to describe registry-backed open vocabularies.
15. Update Section 10 so that its existing vocabulary values remain the STIX 2.2 baseline snapshot.
16. Add conformance tests demonstrating that:

    * all STIX 2.0/2.1 values remain valid;
    * unknown strings remain valid open-vocabulary values;
    * new core registry values are accepted;
    * qualified external values are accepted;
    * registry resolution is optional;
    * UUIDv5 allocation is reproducible and non-semantic renames preserve identifiers;
    * duplicate entry keys and ambiguous values or aliases are detected;
    * later sources cannot silently overwrite earlier authoritative entries;
    * enumerations cannot be extended through the registry.
17. Publish a reference STIX vocabulary repository.
18. Demonstrate interoperability by consuming existing `misp-taxonomies` and `misp-galaxy` repositories without changing their UUID identities.
19. Coordinate the optional TAXII `vocab_sources` discovery endpoint and the media types needed for direct URL and TAXII Collection vocabulary distribution.
