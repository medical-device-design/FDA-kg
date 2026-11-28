---
template: overrides/kg.html
shortname: fda-compliance-kg
title: FDA Compliance Knowledge Graph
description: "FDA recalls and enforcement reports for drugs and foods, the FDA warning-letter index and FDA historical documents as RDF, with recall events, firms and links to FDA substances. The shared compliance hub for the FDA regulated-products graphs."
stats: https://registry.okn.us/kg-stats/fda-compliance-kg
homepage: https://github.com/medical-device-design/FDA-kg
funding: https://www.nsf.gov/awardsearch/showAward?AWD_ID=2535091
license: "https://creativecommons.org/publicdomain/zero/1.0/"
frink-options:
  lakefs-repo: fda-compliance-kg
  documentation-path: fda-compliance-kg
  kgf:
    semantics:
      prefixes:
        fdacomp: "https://bmedesign.org/fda-compliance-kg/ns/"
        fdacomp-id: "https://bmedesign.org/fda-compliance-kg/id/"
        core: "https://bmedesign.org/core/ns/"
      roles:
        label:
          - "http://www.w3.org/2000/01/rdf-schema#label"
      authoritative_namespaces:
        - fdacomp
        - fdacomp-id
contacts:
  - email: roche0619@outlook.com
    github: Roche619
    label: "Roche de Guzman"
---
The FDA Compliance Knowledge Graph publishes U.S. Food and Drug Administration enforcement and compliance data as linked data, 82,616,018 triples in release v0.0.2. It holds the openFDA drug and food enforcement reports (47,473 recalls), the FDA warning-letter index (2,658 letters), FDA historical documents (8,858), and, from the FDA Data Dashboard, firms, inspections (277,629), inspection classifications and citations, compliance actions (178,208) and import refusals (211,920), plus import alerts and the FDA product code tables. Firms from the Data Dashboard are keyed on the FDA Establishment Identifier (FEI): one `fdacomp:Firm` node per FEI (317,537), IRI `https://bmedesign.org/fda-compliance-kg/id/firm/<FEI, 10 digits>`, which is the firm hub for the whole FDA graph family. Every source field is kept, and every record carries its source dataset, record ID, source URL and download date (`core:sourceDataset`, `core:sourceRecordId`, `core:sourceUrl`, `core:retrievedAt`).

**Main classes.**
- `fdacomp:Recall`: one product recall, IRI `https://bmedesign.org/fda-compliance-kg/id/recall/<recall number, lowercase, punctuation as _>` (for example `.../recall/d_0862_2026`). A recall that FDA has published before assigning its number is keyed by its event instead, `.../recall/event_<event id>_<n>`, and takes the numbered IRI at the first rebuild after FDA assigns one. Properties include `fdacomp:recallNumber`, `fdacomp:classification` (Class I, II, III), `fdacomp:status`, `fdacomp:productType`, `fdacomp:productDescription`, `fdacomp:reasonForRecall`, `fdacomp:codeInfo`, `fdacomp:distributionPattern`, `fdacomp:voluntaryMandated`, the firm's address fields, and the dates `fdacomp:recallInitiationDate`, `fdacomp:centerClassificationDate`, `fdacomp:reportDate` and `fdacomp:terminationDate` as `xsd:date`.
- `fdacomp:RecallEvent`: the FDA recall event that groups several product recalls (`fdacomp:hasRecallEvent`, key `fdacomp:eventId`).
- `fdacomp:RecallingFirm`: the firm as named in the enforcement report (`fdacomp:hasRecallingFirm`). Enforcement data carries no FEI, so firms are keyed by name in this release. Spelling variants are separate nodes until FEI-based resolution is added.
- Warning letters (2,658, from FDA's warning-letter index). Each letter points to the same name-keyed firm node as the recalls, so a firm's recalls and warning letters join on one node.
- Historical documents (8,858 records from FDA's historical document collection).
- `fdacomp:Firm`: one node per FEI (see above), with name, address and the FEI; inspections, citations, compliance actions and import refusals point to it with `fdacomp:hasFirm`, and drug and biologic establishments in `fda-drug-biologic-kg` point to the same node.

**Harmonized drug fields.** For drug recalls, openFDA's harmonized fields are kept as `fdacomp:openfda*` properties (for example `fdacomp:openfdaApplicationNumber`, `fdacomp:openfdaBrandName`, `fdacomp:openfdaGenericName`, `fdacomp:openfdaProductNdc`, `fdacomp:openfdaRxcui`, `fdacomp:openfdaSplSetId`, `fdacomp:openfdaUnii`).

**Links to other graphs.** `fdacomp:hasSubstance` links a drug recall to each ingredient's substance in `fda-substance-kg` (`https://bmedesign.org/fda-substance-kg/id/unii/<unii>`). Device recalls stay in `medical-device-kg`. Recall numbers follow the same pattern in both graphs, so a query can match them on `recallNumber`.

**Shared vocabulary (v0.0.2).** Provenance uses the shared bmedesign core vocabulary (`core:` = `https://bmedesign.org/core/ns/`), the same properties as the other graphs in the family (medical-device-kg, clinical-trials-kg, research-award-kg). Each FEI firm node is also typed `core:Organization` and carries `core:feiNumber` (10 digits). Inspections, citations, compliance actions and import refusals keep `fdacomp:hasFirm` to the firm and do not carry `core:feiNumber`, so `core:feiNumber` always means "this node is that firm". Postal codes are also given as `core:postalCode`. Every class and property is declared in the release's `ontology.ttl`; the v0.0.1 provenance properties are marked `owl:deprecated` with `dcterms:isReplacedBy`. `void.ttl` gives the version, issue date, licence and triple count. Changes from v0.0.1: https://github.com/medical-device-design/FDA-kg/blob/main/docs/CHANGES_v0.0.2.md

**Example queries.**

Recalls by product type and classification:

```sparql
PREFIX fdacomp: <https://bmedesign.org/fda-compliance-kg/ns/>
SELECT ?productType ?classification (COUNT(?r) AS ?recalls) WHERE {
  ?r a fdacomp:Recall ; fdacomp:productType ?productType ; fdacomp:classification ?classification }
GROUP BY ?productType ?classification ORDER BY ?productType ?classification
```

Firms (by FEI) with the most inspections:

```sparql
PREFIX core: <https://bmedesign.org/core/ns/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fdacomp: <https://bmedesign.org/fda-compliance-kg/ns/>
SELECT ?fei ?name (COUNT(DISTINCT ?i) AS ?inspections) WHERE {
  ?firm a core:Organization ; core:feiNumber ?fei ; rdfs:label ?name .
  ?i a fdacomp:Inspection ; fdacomp:hasFirm ?firm }
GROUP BY ?fei ?name ORDER BY DESC(?inspections) LIMIT 10
```

Records per source dataset and retrieval date:

```sparql
PREFIX core: <https://bmedesign.org/core/ns/>
SELECT ?dataset ?retrieved (COUNT(?s) AS ?records) WHERE { ?s core:sourceDataset ?dataset ; core:retrievedAt ?retrieved }
GROUP BY ?dataset ?retrieved ORDER BY ?dataset
```

**Source and license.** openFDA enforcement data, the FDA warning-letter index, FDA historical documents, the FDA Data Dashboard, FDA import alerts and the FDA product code tables are public domain U.S. government works (https://open.fda.gov/license/). Contact persons are not ingested. Funded under NSF award 2535091 (Proto-OKN Theme 2: OKN-Fabric) through subaward 5136002. The graph is released under CC0 1.0.


```
provenance:
  - derivedFrom:
      label: openFDA drug/enforcement
      uri: https://open.fda.gov/apis/drug/enforcement/
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
          uri: https://open.fda.gov/license/
  - derivedFrom:
      label: openFDA food/enforcement
      uri: https://open.fda.gov/apis/food/enforcement/
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
          uri: https://open.fda.gov/license/
  - derivedFrom:
      label: FDA warning letters
      uri: https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/compliance-actions-and-activities/warning-letters
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
  - derivedFrom:
      label: openFDA other/historicaldocument
      uri: https://open.fda.gov/apis/other/historicaldocument/
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
          uri: https://open.fda.gov/license/
  - derivedFrom:
      label: FDA Data Dashboard (inspections, citations, compliance actions, import refusals)
      uri: https://datadashboard.fda.gov/
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
  - derivedFrom:
      label: FDA Import Alerts
      uri: https://www.accessdata.fda.gov/cms_ia/default.html
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
  - derivedFrom:
      label: FDA Product Code Builder tables
      uri: https://www.accessdata.fda.gov/scripts/ora/pcb/
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
```
