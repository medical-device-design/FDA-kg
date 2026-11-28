---
template: overrides/kg.html
shortname: fda-drug-biologic-kg
title: FDA Drug and Biologic Knowledge Graph
description: "FDA drug and biologic regulatory data as RDF, keyed on the application number (NDA, ANDA, BLA): Drugs@FDA, the NDC Directory, the Orange Book, the Purple Book, NSDE, drug shortages and complete response letters, linked to FDA substances."
stats: https://registry.okn.us/kg-stats/fda-drug-biologic-kg
homepage: https://github.com/medical-device-design/FDA-kg
funding: https://www.nsf.gov/awardsearch/showAward?AWD_ID=2535091
license: "https://creativecommons.org/publicdomain/zero/1.0/"
frink-options:
  lakefs-repo: fda-drug-biologic-kg
  documentation-path: fda-drug-biologic-kg
  kgf:
    semantics:
      prefixes:
        fdadrug: "https://bmedesign.org/fda-drug-biologic-kg/ns/"
        fdadrug-id: "https://bmedesign.org/fda-drug-biologic-kg/id/"
        core: "https://bmedesign.org/core/ns/"
      roles:
        label:
          - "http://www.w3.org/2000/01/rdf-schema#label"
      authoritative_namespaces:
        - fdadrug
        - fdadrug-id
contacts:
  - email: roche0619@outlook.com
    github: Roche619
    label: "Roche de Guzman"
---
The FDA Drug and Biologic Knowledge Graph publishes the U.S. Food and Drug Administration's drug and biologic approval, listing and marketing data as linked data, 58,977,711 triples in release v0.0.2. Every source field is kept, and every record carries its source dataset, record ID, source URL and download date (`core:sourceDataset`, `core:sourceRecordId`, `core:sourceUrl`, `core:retrievedAt`).

**The hub is the application.** `fdadrug:DrugApplication`, IRI `https://bmedesign.org/fda-drug-biologic-kg/id/application/<nda|anda|bla><6 digits>` (for example `.../application/nda021234`). Every source that names an application number is normalized to this one IRI, so a query can start from any of them: Drugs@FDA (29,383 applications from openFDA and the Drugs@FDA data files), the NDC Directory (`fdadrug:hasApplication`), the Orange Book, the Purple Book (BLAs), NSDE and drug shortages. About 30,000 distinct application IRIs are referenced in v0.0.1.

**Products, submissions and documents.** Under each application: `.../product/<product number>` (`fdadrug:DrugProduct` from the Drugs@FDA files, also typed `fdadrug:OrangeBookProduct` when the Orange Book lists it) with marketing status and therapeutic-equivalence codes; `.../submission/<type>-<number>` (`fdadrug:Submission`, with status, status date, class and review priority) and its documents (`fdadrug:ApplicationDocument`, with the accessdata URL of each letter, label or review); Orange Book patents (`fdadrug:OrangeBookPatent`, with expiry date and use code) and exclusivities under their product (`fdadrug:OrangeBookExclusivityRecord` for the Orange Book data-file rows; `fdadrug:OrangeBookExclusivity` is the matching openFDA child node). From the Purple Book, both the monthly change rows (`fdadrug:PurpleBookChange`, 5,505) and the current licensed-product list (`fdadrug:PurpleBookProduct`, 2,251) sit under their BLA.

**NDC listings.** `fdadrug:NdcProduct` (138,419 products, IRI `.../ndc-product/<product_id>`) with labeler, dosage form, route, marketing category, active ingredients and openFDA's harmonized fields (RxCUI, SPL set ID, pharmacologic class). Package NDCs are shared nodes, `.../ndc-package/<package ndc>` (`fdadrug:NdcPackage`): the NDC Directory packaging list, the NSDE listing (670,521 packages, with marketing start and end dates) and drug shortages all point at the same node.

**Shortages and letters.** `fdadrug:DrugShortage` (1,580 rows: status, reason, availability, update dates) linked to package NDCs and applications; `fdadrug:CompleteResponseLetter` (458 letters from FDA's transparency release, with the letter text).

**Every link resolves.** Stub nodes (`fdadrug:isStub true`) stand in for 2,373 applications and 1,201 package NDCs that other sources reference but Drugs@FDA and the NDC Directory do not list, so no link points to an untyped IRI.

**Links to other graphs.** `fdadrug:hasSubstance` links products, applications and shortages to `fda-substance-kg` by UNII (about 200,000 links in v0.0.1). Drug recalls live in `fda-compliance-kg` and link back here through the same UNII and application IRIs.

**Adverse events.** FAERS and VAERS reports are published as their own graph, `fda-drug-event-kg`, which links to the application and package NDC nodes here.

**Shared vocabulary (v0.0.2).** Provenance uses the shared bmedesign core vocabulary (`core:` = `https://bmedesign.org/core/ns/`), the same properties as the other graphs in the family (medical-device-kg, clinical-trials-kg, research-award-kg). Establishment postal codes are also given as `core:postalCode`. UNII and FEI values stay on the owner nodes in `fda-substance-kg` and `fda-compliance-kg`; this graph links to them. Every class and property is declared in the release's `ontology.ttl`; the v0.0.1 provenance properties are marked `owl:deprecated` with `dcterms:isReplacedBy`. `void.ttl` gives the version, issue date, licence and triple count. Changes from v0.0.1: https://github.com/medical-device-design/FDA-kg/blob/main/docs/CHANGES_v0.0.2.md

**Example queries.**

Applications seen from each source that names them:

```sparql
PREFIX fdadrug: <https://bmedesign.org/fda-drug-biologic-kg/ns/>
SELECT ?source (COUNT(DISTINCT ?app) AS ?applications) WHERE {
  { ?x a fdadrug:NdcProduct ; fdadrug:hasApplication ?app . BIND("NDC product" AS ?source) }
  UNION { ?x a fdadrug:OrangeBookProduct ; fdadrug:hasApplication ?app . BIND("Orange Book product" AS ?source) }
  UNION { ?x a fdadrug:DrugLabel ; fdadrug:hasApplication ?app . BIND("SPL label" AS ?source) }
  UNION { ?x a fdadrug:Submission ; fdadrug:hasApplication ?app . BIND("Drugs@FDA submission" AS ?source) }
} GROUP BY ?source ORDER BY DESC(?applications)
```

Orange Book therapeutic-equivalence codes:

```sparql
PREFIX fdadrug: <https://bmedesign.org/fda-drug-biologic-kg/ns/>
SELECT ?teCode (COUNT(?p) AS ?products) WHERE { ?p a fdadrug:OrangeBookProduct ; fdadrug:teCode ?teCode }
GROUP BY ?teCode ORDER BY DESC(?products) LIMIT 15
```

Records linked to fda-substance-kg, by class:

```sparql
PREFIX fdadrug: <https://bmedesign.org/fda-drug-biologic-kg/ns/>
SELECT ?class (COUNT(DISTINCT ?s) AS ?records) (COUNT(DISTINCT ?sub) AS ?substances) WHERE {
  ?s a ?class ; fdadrug:hasSubstance ?sub } GROUP BY ?class ORDER BY DESC(?records)
```

**Source and license.** openFDA (drug/drugsfda, drug/ndc, drug/orangebook, drug/shortages, other/nsde, transparency/crl), the Drugs@FDA data files, the Orange Book data files and the Purple Book monthly downloads: public domain U.S. government works. Funded under NSF award 2535091 (Proto-OKN Theme 2: OKN-Fabric) through subaward 5136002. The graph is released under CC0 1.0.


```
provenance:
  - derivedFrom:
      label: openFDA drug endpoints (drugsfda, ndc, orangebook, shortages) and other/nsde, transparency/crl
      uri: https://open.fda.gov/apis/
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
          uri: https://open.fda.gov/license/
  - derivedFrom:
      label: Drugs@FDA data files
      uri: https://www.fda.gov/drugs/drug-approvals-and-databases/drugsfda-data-files
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
  - derivedFrom:
      label: Orange Book data files
      uri: https://www.fda.gov/drugs/drug-approvals-and-databases/orange-book-data-files
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
  - derivedFrom:
      label: Purple Book monthly downloads
      uri: https://purplebooksearch.fda.gov/downloads
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
```
