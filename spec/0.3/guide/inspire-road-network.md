# Checking INSPIRE conformity of a road network

**An end-to-end OFF example · Informative guide to [OFF 0.3 draft](../open-fitness-framework-spec.md)**

> [!NOTE]
> This guide is informative. It explains the specification by example and does not add requirements. The setting is inspired by real practice: a German state mapping agency transforms its authoritative road model into the INSPIRE Road Transport Network schema (TN-Ro 4.0), using the codelists of the INSPIRE registry. The checks are a simplified selection of what INSPIRE requires. All organisations, URLs, identifiers and numbers are invented for illustration, and no real report is claimed. An OFF decision is never a statement of legal compliance ([Section 1](../open-fitness-framework-spec.md#1-scope-and-draft-status)).

A first guide, [Selecting orthoimagery for tree-vitality training data](tree-vitality-orthoimagery.md), follows the same outline for a raster use case.

**The complete documents** of this example are in [`examples/inspire-road-network`](../examples/inspire-road-network/): the four definitions, the profile, the trust policy, the three reports, both requests and both expected decisions, with an artifact index. Digests that pin these documents are real, and the signing keys are published there for testing only, so an evaluator can reproduce both decisions ([how](../examples/README.md)). The JSON in this guide shows the parts relevant to each step and links to the complete file. Digests of artifacts that are not included, such as schema bundles, codelist releases, methods, logs and snapshot manifests, remain illustrative.

## Contents

- [The story in one minute](#the-story-in-one-minute)
- [1 The setting and the cast](#1-the-setting-and-the-cast)
- [2 Step 1: The community publishes assertion definitions](#2-step-1-the-community-publishes-assertion-definitions)
- [3 Step 2: The community publishes a fitness profile](#3-step-2-the-community-publishes-a-fitness-profile)
- [4 Step 3: The coordination office sets its trust policy](#4-step-3-the-coordination-office-sets-its-trust-policy)
- [5 Step 4: The mapping agency publishes snapshot 1](#5-step-4-the-mapping-agency-publishes-snapshot-1)
- [6 Step 5: Two validators issue reports](#6-step-5-two-validators-issue-reports)
- [7 Step 6: The first evaluation](#7-step-6-the-first-evaluation)
- [8 Step 7: The agency fixes its transformation](#8-step-7-the-agency-fixes-its-transformation)
- [9 Step 8: Re-evaluation of snapshot 2](#9-step-8-re-evaluation-of-snapshot-2)
- [10 Step 9: Listing the dataset, and what happens next](#10-step-9-listing-the-dataset-and-what-happens-next)
- [11 What this example shows](#11-what-this-example-shows)

## The story in one minute

A state mapping agency publishes its road network in the INSPIRE Road Transport Network schema. Before the national INSPIRE coordination office lists the dataset as conformant in the national geoportal, its agent checks the dataset against a community fitness profile. The profile requires:

- GML that is valid against the INSPIRE schemas;
- correct topology between road links and road nodes;
- continuous road link sequences;
- a functional road class and a form of way for every road link, with codes from the INSPIRE codelists.

Two validators assess snapshot 1. An accredited validation service finds that 8.8 % of the road links carry a local road-class code that is not in the INSPIRE codelist, and that two link sequences are broken. A university QA bot independently finds the same broken sequences; its link–node check uses a stricter tolerance than the profile, so that particular result does not count. Snapshot 1 is **NOT_FIT**.

The agency fixes its transformation and publishes snapshot 2. The validation service assesses it, and snapshot 2 is **FIT**.

```mermaid
sequenceDiagram
    autonumber
    participant IC as INSPIRE implementers<br/>community
    participant SMA as State mapping agency
    participant QA as Validation service<br/>(GeoQA)
    participant BOT as University QA bot<br/>(NetQA)
    participant NCO as Coordination office agent<br/>(evaluator)

    IC->>IC: Publish four definitions and the fitness profile
    NCO->>NCO: Set trust policy
    SMA->>SMA: Publish snapshot 1 (2026-03)
    BOT->>BOT: Assess snapshot 1, sign report RB
    SMA->>QA: Order assessment of snapshot 1
    QA->>QA: Sign report R1
    NCO->>NCO: Evaluate snapshot 1 with R1 + RB → NOT_FIT
    NCO-->>SMA: Decision with failed requirements
    SMA->>SMA: Fix transformation, publish snapshot 2 (2026-05)
    SMA->>QA: Order assessment of snapshot 2
    QA->>QA: Sign report R2
    NCO->>NCO: Evaluate snapshot 2 with R1 + RB + R2 → FIT
    NCO->>NCO: List snapshot 2 in the geoportal
```

## 1 The setting and the cast

The dataset is the regional road network of one German state: about 48,200 road links, 39,900 road nodes and 2,100 road link sequences. The agency maintains the network in its own national data model and transforms it to INSPIRE GML for publication. Errors in such a transformation are common, and they are exactly what the profile is meant to catch: unmapped codes, missing properties, and direction flags turned the wrong way.

| Actor | Fictional organisation | OFF role(s) | What it produces |
| --- | --- | --- | --- |
| Profile and definition publisher | INSPIRE implementers community (`inspire-community.example`) | Profile publisher, definition publisher | Four assertion definitions, one fitness profile |
| Data provider | State mapping agency (`geobasis.example`) | Asset publisher | Snapshots 1 and 2 of the INSPIRE road network |
| Validation service | GeoQA (`geoqa.example`) | Assessor, report issuer | Reports R1 and R2 |
| QA bot | NetQA, run by a university group (`netqa.example`) | Assessor, report issuer | Report RB |
| Consumer | National INSPIRE coordination office (`inspire-coordination.example`) | Trust policy owner; runs the agent, which acts as evaluator | Trust policy, evaluation requests, decisions |

```mermaid
flowchart LR
    IC[INSPIRE implementers<br/>community] -- definitions + profile --> AG
    SMA[State mapping agency] -- snapshots 1 and 2 --> QA[GeoQA<br/>validation service]
    SMA -- snapshot 1 --> BOT[NetQA bot]
    QA -- reports R1, R2 --> AG
    BOT -- report RB --> AG
    NCO[Coordination office] -- trust policy --> AG
    AG{{Coordination office agent<br/>evaluator}} --> D[Fitness decisions]
    D -- listing --> GP[National geoportal]
```

## 2 Step 1: The community publishes assertion definitions

INSPIRE defines what a conformant road network looks like, but not how a machine should report the result of checking one. The implementers community fills this gap with four `AssertionDefinition` documents ([Section 7.1](../open-fitness-framework-spec.md#71-definition-contract)). In all of them, the prefix `tn-ro` denotes the TN-Ro 4.0 namespace `http://inspire.ec.europa.eu/schemas/tn-ro/4.0`.

| Short name | Kind | Value | What it means |
| --- | --- | --- | --- |
| `xsd-validity/1.0` | test | passed or failed | Every GML file of the snapshot is valid against a pinned bundle of XML schemas. |
| `link-node-connectivity-errors/1.0` | measurement | integer, count | Number of link–node topology errors at a given tolerance. |
| `link-sequence-continuity-errors/1.0` | measurement | integer, count | Number of broken junctions between consecutive members of link sequences. |
| `network-property-population/1.0` | measurement | decimal, unitless, 0–1 | Share of links that carry exactly one whole-link network property of a given type, with a code from a pinned codelist. |

The four documents are in [`definitions/`](../examples/inspire-road-network/definitions/).

### Schema validity

The test passes if every GML file validates against the schemas in the `schemaBundle` parameter: a pinned archive containing the TN-Ro 4.0 schema and everything it imports, including GML 3.2.1 and the INSPIRE base schemas. The validator must resolve imports only from the bundle, never from the web. Otherwise a change on a schema server could change the result without anybody noticing, which is exactly what pinning prevents ([Section 4.3](../open-fitness-framework-spec.md#43-references-and-digests)).

The definition settles the cases that adapters tend to get wrong ([Section 7.2](../open-fitness-framework-spec.md#72-schema-conformity-pattern)):

- Validator warnings do not fail the test.
- A file that is not well-formed XML fails the test.
- A validator crash or time-out is `earl:cantTell` with reason EXECUTION_ERROR, never `earl:failed`.

### Topology as error counts

Both topology definitions count errors rather than returning pass or fail. A profile that needs a perfect network requires a count of 0. A more lenient profile, for example for rough routing studies, could accept up to 10 errors using the same reports. The counts also show how bad a failure is.

`link-node-connectivity-errors/1.0` counts three kinds of errors among the features of the given link and node types:

- a link whose `startNode` or `endNode` is missing or cannot be resolved;
- a link end that is farther than `toleranceMetres` from the position of the node it references;
- a node that no link references (an isolated node).

`link-sequence-continuity-errors/1.0` walks through every link sequence. A sequence consists of directed links: `+` means the link is traversed from its start node to its end node, and `−` the other way round. A *broken junction* is a pair of consecutive members where the first one's exit node is not the second one's entry node, or where a member references a link that cannot be resolved.

![Left: a link end 0.4 m away from its node and an isolated node, two link–node errors. Right: a sequence whose middle link has the wrong direction flag, two broken junctions.](figures/road-network-topology-errors.svg)

### Network properties in full

In INSPIRE, functional road class and form of way are not attributes of a road link. They are separate *network property* features, `tn-ro:FunctionalRoadClass` and `tn-ro:FormOfWay`, that point to links through `networkRef`. A property can apply to a whole link or, through linear referencing, to a part of it. A definition that just counted "links with a value" would therefore be ambiguous. This one states its denominator and numerator precisely, and the same definition serves both properties through its parameters ([`network-property-population-1.0.json`](../examples/inspire-road-network/definitions/network-property-population-1.0.json)):

```json
{
  "specVersion": "0.3-draft",
  "type": "AssertionDefinition",
  "id": "https://defs.inspire-community.example/network-property-population/1.0",
  "version": "1.0.0",
  "kind": "measurement",
  "name": "Population of a codelist-valued network property on links",
  "assessedProperty": "Whether every link of a network carries exactly one whole-link network property of a given type whose value is a code of a pinned codelist.",
  "parameterSchema": {
    "type": "object",
    "required": ["linkType", "propertyType", "valueProperty", "codelist"],
    "additionalProperties": false,
    "properties": {
      "linkType": { "type": "string" },
      "propertyType": { "type": "string" },
      "valueProperty": { "type": "string" },
      "codelist": { "type": "object", "required": ["id", "digest"], "properties": { "id": { "type": "string" }, "digest": { "type": "object" } } }
    }
  },
  "interpretation": "The denominator is the number of features of linkType. The numerator is the number of those links that are referenced, through networkRef without linear referencing or with a linear reference covering the whole link, by exactly one feature of propertyType, and whose valueProperty is a code URI contained in the pinned codelist release. The value is numerator divided by denominator, truncated downward to six decimal places. In type names, the prefix tn-ro denotes http://inspire.ec.europa.eu/schemas/tn-ro/4.0.",
  "indeterminateCases": [
    "The snapshot contains no feature of linkType: inconclusive, no value.",
    "The codelist release cannot be read: error, no value.",
    "Property features cannot be associated with links because networkRef targets cannot be resolved for more than 1 % of property features: inconclusive, no value."
  ],
  "valueType": "decimal",
  "unit": "http://qudt.org/vocab/unit/UNITLESS",
  "range": { "minimum": "0", "maximum": "1" },
  "requiredDetails": {
    "links": "Number of links (denominator), as an integer string.",
    "populated": "Number of links counted in the numerator, as an integer string.",
    "missing": "Number of links referenced by no property feature of propertyType, as an integer string.",
    "invalidCode": "Number of links whose single whole-link property has a value outside the codelist, as an integer string.",
    "multipleOrPartial": "Number of links with more than one property feature of propertyType, or only partial coverage, as an integer string."
  },
  "dimension": "https://defs.inspire-community.example/dimensions/domain-consistency"
}
```

The `codelist` parameter pins one release of an INSPIRE registry codelist. Its `id` is the codelist URI, for example `http://inspire.ec.europa.eu/codelist/FunctionalRoadClassValue`. Registry codelists evolve; the digest identifies the exact release the profile means, and a resolver can serve those bytes from a local copy ([Section 4.3](../open-fitness-framework-spec.md#43-references-and-digests)).

## 3 Step 2: The community publishes a fitness profile

The community's profile bundles the checks into one purpose: technical conformity of road networks published under INSPIRE, in a simplified form.

| Requirement | Definition | Parameters | Condition |
| --- | --- | --- | --- |
| `schema` | xsd-validity | TN-Ro 4.0 schema bundle | passed |
| `link-node` | link-node-connectivity-errors | RoadLink, RoadNode, tolerance 0.01 m | = 0 |
| `sequences` | link-sequence-continuity-errors | RoadLinkSequence, RoadLink | = 0 |
| `road-class` | network-property-population | FunctionalRoadClass, FunctionalRoadClassValue codelist | ≥ 1 |
| `form-of-way` | network-property-population | FormOfWay, FormOfWayValue codelist | ≥ 1 |

The last two requirements use the same definition with different parameters. For the evaluator, they are as distinct as two different definitions, because matching uses definition *and* parameters ([Section 5.2](../open-fitness-framework-spec.md#52-requirements)). Three of the five requirements, as they appear in the complete [`profile.json`](../examples/inspire-road-network/profile.json):

```json
"requirements": [
  {
    "id": "link-node",
    "description": "No link–node topology errors at a tolerance of 1 cm.",
    "statement": {
      "definition": {
        "id": "https://defs.inspire-community.example/link-node-connectivity-errors/1.0",
        "digest": { "algorithm": "sha-256", "value": "e264670d9a78f55776445ee55ce5a38c5833c605798c4b9e705feb68d6163b18" }
      },
      "parameters": { "linkType": "tn-ro:RoadLink", "nodeType": "tn-ro:RoadNode", "toleranceMetres": "0.01" }
    },
    "condition": { "operator": "eq", "expected": { "type": "integer", "value": "0", "unit": "http://qudt.org/vocab/unit/NUM" } }
  },
  {
    "id": "road-class",
    "description": "Every road link has exactly one functional road class from the INSPIRE codelist.",
    "statement": {
      "definition": {
        "id": "https://defs.inspire-community.example/network-property-population/1.0",
        "digest": { "algorithm": "sha-256", "value": "6a9186f177ad09ee15d1e79938c70c9bd7a5160c82e9b46419885d144c15b9b2" }
      },
      "parameters": {
        "linkType": "tn-ro:RoadLink",
        "propertyType": "tn-ro:FunctionalRoadClass",
        "valueProperty": "functionalRoadClass",
        "codelist": {
          "id": "http://inspire.ec.europa.eu/codelist/FunctionalRoadClassValue",
          "digest": { "algorithm": "sha-256", "value": "7965e401989285f07c5a357dd5cf12ea4c598ff9da83efc3d4343f38cbdd90e9" }
        }
      }
    },
    "condition": { "operator": "gte", "expected": { "type": "decimal", "value": "1", "unit": "http://qudt.org/vocab/unit/UNITLESS" } }
  },
  {
    "id": "form-of-way",
    "description": "Every road link has exactly one form of way from the INSPIRE codelist.",
    "statement": {
      "definition": {
        "id": "https://defs.inspire-community.example/network-property-population/1.0",
        "digest": { "algorithm": "sha-256", "value": "6a9186f177ad09ee15d1e79938c70c9bd7a5160c82e9b46419885d144c15b9b2" }
      },
      "parameters": {
        "linkType": "tn-ro:RoadLink",
        "propertyType": "tn-ro:FormOfWay",
        "valueProperty": "formOfWay",
        "codelist": {
          "id": "http://inspire.ec.europa.eu/codelist/FormOfWayValue",
          "digest": { "algorithm": "sha-256", "value": "c030d7539510aa38da1cf6f7e4a19fc9168651a8e8a9c107a99f07b8298b1f30" }
        }
      }
    },
    "condition": { "operator": "gte", "expected": { "type": "decimal", "value": "1", "unit": "http://qudt.org/vocab/unit/UNITLESS" } }
  }
]
```

Two choices in this profile are worth noting:

- **The tolerance is a parameter, so it is part of what is asserted.** A link–node error count at 1 cm and one at 1 mm are different measurements. Neither is "the" topology of the network.
- **"Fully populated" is written as ≥ 1.** The value cannot exceed 1, so `gte` and `eq` behave the same here. `gte` keeps the profile valid if the definition's range were ever widened, and it reads as a minimum, like the thresholds in other profiles.

## 4 Step 3: The coordination office sets its trust policy

The coordination office decides whose evidence it accepts ([Section 8.2](../open-fitness-framework-spec.md#82-local-trust-policy)):

| Issuer | Trusted for | Reasoning |
| --- | --- | --- |
| GeoQA validation service | all four definitions | Accredited, independent of the data provider, publishes its methods. |
| NetQA university bot | the two topology definitions | Open-source checks with a good track record on network topology. |

The data provider itself is not a trusted issuer. The agency runs its own checks during the transformation, but the coordination office wants independent evidence before it calls a dataset conformant. Assessments may be at most one year old (`"maxAssessmentAgeSeconds": 31536000`).

The entry for the NetQA bot shows how a policy limits an issuer to some definitions. The GeoQA entry, which lists all four, is in the complete [`trust-policy.json`](../examples/inspire-road-network/trust-policy.json).

```json
{
  "issuer": "https://netqa.example/issuer",
  "keys": [
    {
      "id": "https://netqa.example/issuer#bot-1",
      "algorithm": "ES256",
      "key": { "kty": "EC", "crv": "P-256", "x": "uCS40q9OCA4KBYhy2cpKGLaOLm0595lgd8zp0isnleA", "y": "kkB4omD1NNLcaCIeidwQrqTF6BpO-3c1n28ZehgkxGA" }
    }
  ],
  "allowedDefinitions": [
    {
      "id": "https://defs.inspire-community.example/link-node-connectivity-errors/1.0",
      "digest": { "algorithm": "sha-256", "value": "e264670d9a78f55776445ee55ce5a38c5833c605798c4b9e705feb68d6163b18" }
    },
    {
      "id": "https://defs.inspire-community.example/link-sequence-continuity-errors/1.0",
      "digest": { "algorithm": "sha-256", "value": "ea7bad45275f39979ed6a23cb5d1c2581da839a15f0e0683f1708b24b6b1b4f7" }
    }
  ]
}
```

## 5 Step 4: The mapping agency publishes snapshot 1

The agency publishes the INSPIRE dataset as a set of GML files, one per district. A manifest lists every file with its digest, and the snapshot is bound to the manifest's digest ([Section 4.4](../open-fitness-framework-spec.md#44-data-asset-binding)).

| Field | Snapshot 1 |
| --- | --- |
| `assetId` | `https://geobasis.example/inspire/tn-ro` |
| `representationId` | `https://geobasis.example/inspire/tn-ro/gml` |
| `snapshotId` | `https://geobasis.example/inspire/tn-ro/snapshots/2026-03` |
| `digestKind` | `manifest` (36 GML files) |
| Content | 48,215 RoadLink, 39,870 RoadNode, 2,114 RoadLinkSequence, 48,215 FunctionalRoadClass and 48,215 FormOfWay features |

Snapshot 1 has two transformation bugs that nobody has noticed yet:

- **Unmapped road classes.** The national model classifies district roads with a local class that the transformation passes through as a URI outside the INSPIRE codelist. This affects 4,243 road links.
- **Direction flags.** For links digitised against the direction of a route, the transformation writes `+` instead of `−` into the sequence. This breaks two road link sequences at three junctions.

## 6 Step 5: Two validators issue reports

### Report RB: the university bot

NetQA's bot crawls the geoportal's candidate datasets and checks the topology of every new snapshot. It ran on snapshot 1 two days after publication. Its link–node check uses a tolerance of 1 mm, the bot's default; at that tolerance it counts 41 errors, mostly link ends a few millimetres off their nodes. Its sequence check uses the same parameters as the profile and finds the three broken junctions. The two records of its report, signed with key `bot-1`:

```json
"assertions": [
  {
    "id": "linkNode",
    "kind": "measurement",
    "definition": {
      "id": "https://defs.inspire-community.example/link-node-connectivity-errors/1.0",
      "digest": { "algorithm": "sha-256", "value": "e264670d9a78f55776445ee55ce5a38c5833c605798c4b9e705feb68d6163b18" }
    },
    "parameters": { "linkType": "tn-ro:RoadLink", "nodeType": "tn-ro:RoadNode", "toleranceMetres": "0.001" },
    "executionStatus": "completed",
    "value": { "type": "integer", "value": "41", "unit": "http://qudt.org/vocab/unit/NUM" },
    "details": { "unresolvedReference": "0", "geometryMismatch": "41", "isolatedNode": "0" },
    "evidence": ["errors"],
    "limitations": []
  },
  {
    "id": "sequences",
    "kind": "measurement",
    "definition": {
      "id": "https://defs.inspire-community.example/link-sequence-continuity-errors/1.0",
      "digest": { "algorithm": "sha-256", "value": "ea7bad45275f39979ed6a23cb5d1c2581da839a15f0e0683f1708b24b6b1b4f7" }
    },
    "parameters": { "sequenceType": "tn-ro:RoadLinkSequence", "linkType": "tn-ro:RoadLink" },
    "executionStatus": "completed",
    "value": { "type": "integer", "value": "3", "unit": "http://qudt.org/vocab/unit/NUM" },
    "details": { "sequences": "2114", "affectedSequences": "2" },
    "evidence": ["errors"],
    "limitations": []
  }
]
```

The complete credential is [`netqa-geobasis-tn-ro-2026-03.credential.json`](../examples/inspire-road-network/reports/netqa-geobasis-tn-ro-2026-03.credential.json): report id `https://netqa.example/reports/geobasis-tn-ro-2026-03`, issuer `https://netqa.example/issuer`, subject snapshot 1, assessment `earl:automatic` ended 2026-03-18T02:10:00Z, and one evidence item with the error locations as GeoJSON.

### Report R1: the validation service

The agency orders an assessment from GeoQA, which runs all five checks of the profile on snapshot 1 and signs report R1. The complete credential is [`geoqa-2026-0311.credential.json`](../examples/inspire-road-network/reports/geoqa-2026-0311.credential.json): report id `https://geoqa.example/reports/2026-0311`, issuer `https://geoqa.example/issuer`, `validFrom` 2026-03-21T09:00:00Z and `validUntil` 2027-03-21T09:00:00Z, assessment `earl:automatic` ended 2026-03-20T22:47:00Z, five records and two evidence items (a log and the error locations), signed with GeoQA's key `#2026` ([Section 6.1](../open-fitness-framework-spec.md#61-credential-structure)). Its `schema` and `linkNode` records find no problem, and `formOfWay` is 1.000000. The two records that do:

```json
"assertions": [
  {
    "id": "sequences",
    "kind": "measurement",
    "definition": {
      "id": "https://defs.inspire-community.example/link-sequence-continuity-errors/1.0",
      "digest": { "algorithm": "sha-256", "value": "ea7bad45275f39979ed6a23cb5d1c2581da839a15f0e0683f1708b24b6b1b4f7" }
    },
    "parameters": { "sequenceType": "tn-ro:RoadLinkSequence", "linkType": "tn-ro:RoadLink" },
    "executionStatus": "completed",
    "value": { "type": "integer", "value": "3", "unit": "http://qudt.org/vocab/unit/NUM" },
    "details": { "sequences": "2114", "affectedSequences": "2" },
    "evidence": ["log", "errors"],
    "limitations": []
  },
  {
    "id": "roadClass",
    "kind": "measurement",
    "definition": {
      "id": "https://defs.inspire-community.example/network-property-population/1.0",
      "digest": { "algorithm": "sha-256", "value": "6a9186f177ad09ee15d1e79938c70c9bd7a5160c82e9b46419885d144c15b9b2" }
    },
    "parameters": {
      "linkType": "tn-ro:RoadLink",
      "propertyType": "tn-ro:FunctionalRoadClass",
      "valueProperty": "functionalRoadClass",
      "codelist": {
        "id": "http://inspire.ec.europa.eu/codelist/FunctionalRoadClassValue",
        "digest": { "algorithm": "sha-256", "value": "7965e401989285f07c5a357dd5cf12ea4c598ff9da83efc3d4343f38cbdd90e9" }
      }
    },
    "executionStatus": "completed",
    "value": { "type": "decimal", "value": "0.911998", "unit": "http://qudt.org/vocab/unit/UNITLESS" },
    "details": { "links": "48215", "populated": "43972", "missing": "0", "invalidCode": "4243", "multipleOrPartial": "0" },
    "evidence": ["log", "errors"],
    "limitations": []
  }
]
```

The value 0.911998 is 43,972 ÷ 48,215 truncated to six decimal places, as the definition prescribes. The road-class codes break down like this:

```mermaid
pie showData
    title Functional road class of road links, snapshot 1
    "Code from the INSPIRE codelist" : 43972
    "Local code outside the codelist" : 4243
```

## 7 Step 6: The first evaluation

The coordination office's agent picks up snapshot 1 from the list of datasets waiting to be listed. It knows two reports for it, R1 and RB, and pins both in an evaluation request ([Section 9](../open-fitness-framework-spec.md#9-evaluation-requests)), together with the profile and the policy. The complete request, [`2026-03-23-geobasis-tn-ro.json`](../examples/inspire-road-network/requests/2026-03-23-geobasis-tn-ro.json), also carries the snapshot 1 binding as `subject`, `scope` and `purpose`:

```json
"profile": {
  "id": "https://inspire-community.example/profiles/tn-ro-technical-conformity/1.0.0.json",
  "digest": { "algorithm": "sha-256", "value": "fc32a6bbb178df8edf915c45fcfd55fdf0435f50acfe2acf5701b05a5da2cf32" }
},
"trustPolicy": {
  "id": "https://inspire-coordination.example/policies/geoportal-listing/2.json",
  "digest": { "algorithm": "sha-256", "value": "48d759b8042727f01c8b1d0b7e96d9ce6e2f67f0726accf7a9426ce4cec32d7a" }
},
"evaluatedAt": "2026-03-23T07:00:00Z",
"reportResources": [
  { "id": "https://geoqa.example/reports/2026-0311.jwt", "digest": { "algorithm": "sha-256", "value": "0b5f456a5199fdf627479780cb6b428feb24b1c82bce9db5ac827222a3a49dd1" } },
  {
    "id": "https://netqa.example/reports/geobasis-tn-ro-2026-03.jwt",
    "digest": { "algorithm": "sha-256", "value": "a2cc2da96d3bacd19f4a78f4cc376a84c4cf2934185f2b8d2fe1c6ebf145638c" }
  }
]
```

### What the evaluator does

Both reports authenticate: both issuers are trusted, the subject bindings equal the request's, and both assessments are a few days old. Then the evaluator matches records to requirements ([Section 10.3](../open-fitness-framework-spec.md#103-select-and-admit-records)):

```mermaid
flowchart TD
    S["schema<br/>R1 schema: earl:passed"] --> SP[PASS]
    LN["link-node<br/>R1 linkNode @ 0.01 m: 0 errors<br/>RB linkNode @ 0.001 m: parameters differ"] --> LNP["PASS<br/>RB record excluded:<br/>PARAMETERS_MISMATCH"]
    SQ["sequences<br/>R1: 3 errors · RB: 3 errors"] --> SQF[FAIL]
    RC["road-class<br/>R1: 0.911998, below 1"] --> RCF[FAIL]
    FW["form-of-way<br/>R1: 1.000000, at least 1"] --> FWP[PASS]
    SP & LNP & SQF & RCF & FWP --> AGG["Aggregate: at least one FAIL"]
    AGG --> NF([NOT_FIT])
```

Three points deserve a closer look:

- **The bot's 41 errors are not a conflict.** They count errors at 1 mm, while the profile asks about 1 cm. Both numbers can be true at once. The evaluator lists the bot's record in the `link-node` trace with PARAMETERS_MISMATCH ([Section 10.3](../open-fitness-framework-spec.md#103-select-and-admit-records)), so a reader of the decision sees that this evidence existed and why it did not count. R1's `formOfWay` record, by contrast, is not listed under `road-class`, even though it uses the same definition with other parameters: it matches the `form-of-way` requirement exactly, so it is not evidence about different parameters but evidence for another requirement.
- **Two independent issuers agree on the sequences.** Both records are admitted and both violate `= 0`. Agreement does not make the FAIL stronger, since OFF does not count votes, but both appear in the trace.
- **`1.000000 ≥ 1` holds.** Trailing zeros have no numerical effect ([Section 4.2](../open-fitness-framework-spec.md#42-values-and-timestamps)).

### Decision for snapshot 1: NOT_FIT

The result, and the requirement results of `link-node` and `sequences` discussed above. The complete decision, with all five requirement results, is [`2026-03-23-geobasis-tn-ro.json`](../examples/inspire-road-network/expected-decisions/2026-03-23-geobasis-tn-ro.json).

```json
"evaluationStatus": "completed",
"result": "NOT_FIT",
"requirementResults": [
  {
    "id": "link-node",
    "outcome": "PASS",
    "reasons": ["PREDICATE_SATISFIED"],
    "acceptedTrace": [{ "report": "https://geoqa.example/reports/2026-0311", "assertion": "linkNode", "predicate": "PASS" }],
    "excludedTrace": [{ "report": "https://netqa.example/reports/geobasis-tn-ro-2026-03", "assertion": "linkNode", "reasons": ["PARAMETERS_MISMATCH"] }]
  },
  {
    "id": "sequences",
    "outcome": "FAIL",
    "reasons": ["PREDICATE_VIOLATED"],
    "acceptedTrace": [
      { "report": "https://geoqa.example/reports/2026-0311", "assertion": "sequences", "predicate": "FAIL" },
      { "report": "https://netqa.example/reports/geobasis-tn-ro-2026-03", "assertion": "sequences", "predicate": "FAIL" }
    ],
    "excludedTrace": []
  }
]
```

The coordination office sends this decision to the agency. It is a precise to-do list: two requirements failed, and the traces point to the records whose details and evidence explain why. GeoQA's `errors.geojson` gives the exact locations.

## 8 Step 7: The agency fixes its transformation

The agency's transformation team corrects both bugs:

- The local district-road class is now mapped to the INSPIRE code `http://inspire.ec.europa.eu/codelist/FunctionalRoadClassValue/fourthClass`, as agreed with the coordination office.
- Direction flags are now derived from the digitisation direction of each link relative to its route.

The fixed data is a new state of the asset, so the agency publishes it as a new snapshot, `https://geobasis.example/inspire/tn-ro/snapshots/2026-05`, with manifest digest `e46cf2f1…e92e`. Snapshot 1 stays available unchanged; its decision remains a valid record of why it was not listed.

```mermaid
stateDiagram-v2
    direction LR
    S1: Snapshot 2026-03
    S2: Snapshot 2026-05
    [*] --> S1: transform and publish
    S1 --> S1NF: evaluate with R1 + RB
    S1NF: NOT_FIT
    S1NF --> S2: fix mapping and direction flags, publish new snapshot
    S2 --> S2F: evaluate with R1 + RB + R2
    S2F: FIT
    S2F --> [*]: list in geoportal
```

GeoQA assesses snapshot 2 with the same method and signs report R2 (`https://geoqa.example/reports/2026-0514`, assessment ended 2026-05-13T21:30:00Z, issued 2026-05-14T09:00:00Z). It has the same five records as R1, with these values:

| Record | Snapshot 1 (R1) | Snapshot 2 (R2) |
| --- | --- | --- |
| `schema` | `earl:passed` | `earl:passed` |
| `linkNode` (0.01 m) | 0 | 0 |
| `sequences` | 3 | 0 |
| `roadClass` | 0.911998 | 1.000000 |
| `formOfWay` | 1.000000 | 1.000000 |

The bot has not yet run on snapshot 2.

## 9 Step 8: Re-evaluation of snapshot 2

The agent evaluates snapshot 2. It passes every report it knows for the asset, including the two about snapshot 1, and leaves it to the evaluation procedure to sort out which apply. The request is `https://inspire-coordination.example/evaluations/2026-05-15-geobasis-tn-ro` ([`2026-05-15-geobasis-tn-ro.json`](../examples/inspire-road-network/requests/2026-05-15-geobasis-tn-ro.json)), with `evaluatedAt` 2026-05-15T07:00:00Z, the snapshot 2 binding as `subject`, and these `reportResources`:

```json
"reportResources": [
  { "id": "https://geoqa.example/reports/2026-0311.jwt", "digest": { "algorithm": "sha-256", "value": "0b5f456a5199fdf627479780cb6b428feb24b1c82bce9db5ac827222a3a49dd1" } },
  {
    "id": "https://netqa.example/reports/geobasis-tn-ro-2026-03.jwt",
    "digest": { "algorithm": "sha-256", "value": "a2cc2da96d3bacd19f4a78f4cc376a84c4cf2934185f2b8d2fe1c6ebf145638c" }
  },
  { "id": "https://geoqa.example/reports/2026-0514.jwt", "digest": { "algorithm": "sha-256", "value": "07baa116d2618bea30d0b85d73da432858d9cbd01a7d52e662869663282db955" } }
]
```

R1 and RB are about snapshot 1. Their subject binding does not equal the request's, so both are excluded with SUBJECT_MISMATCH before any record is matched ([Section 10.2](../open-fitness-framework-spec.md#102-authenticate-reports-and-check-identity)). In particular, R1's old FAIL records cannot contradict R2: evidence about a different snapshot is no evidence at all. Only R2 remains, and all five requirements pass. Two of the five requirement results, from the complete [`2026-05-15-geobasis-tn-ro.json`](../examples/inspire-road-network/expected-decisions/2026-05-15-geobasis-tn-ro.json):

```json
"result": "FIT",
"requirementResults": [
  {
    "id": "link-node",
    "outcome": "PASS",
    "reasons": ["PREDICATE_SATISFIED"],
    "acceptedTrace": [{ "report": "https://geoqa.example/reports/2026-0514", "assertion": "linkNode", "predicate": "PASS" }],
    "excludedTrace": [
      { "report": "https://geoqa.example/reports/2026-0311", "reasons": ["SUBJECT_MISMATCH"] },
      { "report": "https://netqa.example/reports/geobasis-tn-ro-2026-03", "reasons": ["SUBJECT_MISMATCH"] }
    ]
  },
  {
    "id": "road-class",
    "outcome": "PASS",
    "reasons": ["PREDICATE_SATISFIED"],
    "acceptedTrace": [{ "report": "https://geoqa.example/reports/2026-0514", "assertion": "roadClass", "predicate": "PASS" }],
    "excludedTrace": [{ "report": "https://geoqa.example/reports/2026-0311", "reasons": ["SUBJECT_MISMATCH"] }]
  }
]
```

The evaluator records each excluded report against the requirements it could have supported ([Section 11](../open-fitness-framework-spec.md#11-fitness-decisions)). RB appears only under the two topology requirements, because the policy trusts NetQA for nothing else.

## 10 Step 9: Listing the dataset, and what happens next

**The listing names the snapshot.** The geoportal lists snapshot `2026-05` as conformant to the community profile, linking to the decision. It does not list "the road network" in general. Users who download the dataset can check the files against the manifest digest in the decision ([Section 4.4](../open-fitness-framework-spec.md#44-data-asset-binding)).

**Every update needs new evidence.** The agency updates the network quarterly. Each update is a new snapshot and needs a new assessment and decision before it is listed. The coordination office could automate this, but monitoring and scheduling are outside OFF ([Section 12](../open-fitness-framework-spec.md#12-discovery-and-lifecycle)).

**A new profile version means re-evaluation.** If the community tightens the profile, for example by adding a requirement on `tn-ro:RoadServiceType` or reducing the tolerance to 1 mm, it publishes version 1.1.0 with a new digest ([Section 5.1](../open-fitness-framework-spec.md#51-profile-object)). Existing reports remain valid evidence, but only records whose parameters match the new requirements count. A 1 mm requirement could use NetQA's records as they are, which the 1 cm profile cannot.

**Codelist releases are pinned.** When the INSPIRE registry publishes a new release of `FunctionalRoadClassValue`, the profile keeps pointing to the old one until the community decides to update it. A report produced against the new release does not match the current profile, and the decision would show that as PARAMETERS_MISMATCH rather than as missing evidence.

## 11 What this example shows

| OFF feature | Where it appears |
| --- | --- |
| Schema validation with pinned, offline-resolved schemas | `xsd-validity` definition |
| Error counts as measurements, so thresholds stay in the profile | Topology definitions |
| Precise denominators for network properties that live in separate features | `network-property-population` definition |
| One definition reused with different parameters as distinct requirements | `road-class`, `form-of-way` |
| Issuer authorisation per definition; the data provider not trusted for its own data | Step 3 |
| Multi-file datasets bound through a manifest | Step 4 |
| Same definition, different parameters: excluded with PARAMETERS_MISMATCH, not a conflict | Step 6 |
| Independent issuers agreeing; no vote counting | Step 6 |
| Exact decimal comparison with trailing zeros | `form-of-way` |
| NOT_FIT with a traceable to-do list for the provider | Step 6 |
| Fixed data as a new snapshot; old reports excluded with SUBJECT_MISMATCH | Steps 7 and 8 |
| Evaluator records report-level exclusions against affected requirements | Step 8 |

### Deliberately left out

- **Full INSPIRE conformity.** INSPIRE also requires metadata, network services, identifiers, temporal attributes, many more feature types and properties, and the conformance classes of the INSPIRE validator. This profile covers a deliberately small subset.
- **Legal compliance.** Whether a dataset meets the legal obligations of the INSPIRE Directive is not something an OFF decision establishes.
- **How validators are ordered and how the agent learns about reports.** Both are outside the OFF core.
- **Revocation.** If GeoQA discovered a bug in its network checker, the optional credential-status extension [E4](../open-fitness-framework-spec.md#83-extension-e4-credential-status) would let it revoke affected reports. The coordination office's core policy does not check revocation, and its decisions say so.
