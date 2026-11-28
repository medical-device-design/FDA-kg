---
template: overrides/kg.html
shortname: fda-animal-health-kg
title: FDA Animal Health Knowledge Graph
description: "FDA Center for Veterinary Medicine adverse event reports for animal drugs and devices as RDF, with the animal, the drugs and active ingredients, doses, routes and outcomes for 1.38 million reports."
stats: https://registry.okn.us/kg-stats/fda-animal-health-kg
homepage: https://github.com/medical-device-design/FDA-kg
funding: https://www.nsf.gov/awardsearch/showAward?AWD_ID=2535091
license: "https://creativecommons.org/publicdomain/zero/1.0/"
frink-options:
  lakefs-repo: fda-animal-health-kg
  documentation-path: fda-animal-health-kg
  kgf:
    semantics:
      prefixes:
        fdavet: "https://bmedesign.org/fda-animal-health-kg/ns/"
        fdavet-id: "https://bmedesign.org/fda-animal-health-kg/id/"
        core: "https://bmedesign.org/core/ns/"
      roles:
        label:
          - "http://www.w3.org/2000/01/rdf-schema#label"
      authoritative_namespaces:
        - fdavet
        - fdavet-id
contacts:
  - email: roche0619@outlook.com
    github: Roche619
    label: "Roche de Guzman"
---
The FDA Animal Health Knowledge Graph publishes the Center for Veterinary Medicine's adverse event reports as linked data: 1,378,854 reports from 1987 to 2026, 149,627,972 triples in release v0.0.2. Every source field is kept, and every report carries its source dataset, report ID, source URL and download date (`core:sourceDataset`, `core:sourceRecordId`, `core:sourceUrl`, `core:retrievedAt`).

**Main class.** `fdavet:AnimalEvent`, IRI `https://bmedesign.org/fda-animal-health-kg/id/animal-event/<unique AER id>` (for example `.../animal-event/usa_usfdacvm_2015_us_048928`). Properties include `fdavet:originalReceiveDate` and `fdavet:onsetDate` (xsd:date), `fdavet:numberOfAnimalsAffected`, `fdavet:numberOfAnimalsTreated`, `fdavet:primaryReporter`, `fdavet:typeOfInformation`, `fdavet:healthAssessmentPriorToExposure` and `fdavet:foreignOrDomestic`.

**Child nodes** under each report: `fdavet:AnimalEventAnimal` (species, breed, gender, age with unit, weight with unit, reproductive status), one `fdavet:AnimalEventDrug` per drug (brand name, dosage form, route, ATC vet code, manufacturer name and CVM registration number, lot numbers, dose and frequency, use according to label, previous exposure) with `fdavet:AnimalEventActiveIngredients` children (ingredient name and dose), `fdavet:AnimalEventOutcome` (medical status and number of animals), `fdavet:AnimalEventReceiver` (the receiving FDA office) and `fdavet:AnimalEventReaction` (VeDDRA version, term code and term name).

**Responsible use.** These are passive surveillance reports: counts are not incidence rates, and a report does not establish that a drug caused the event.

**Planned additions.** Animal Drugs @ FDA (NADA and ANADA applications, the Green Book), the VFD drug list and CVM recalls, which will give each drug node an application to link to.

**Shared vocabulary (v0.0.2).** Provenance uses the shared bmedesign core vocabulary (`core:` = `https://bmedesign.org/core/ns/`), the same properties as the other graphs in the family (medical-device-kg, clinical-trials-kg, research-award-kg). Postal codes are also given as `core:postalCode`. Every class and property is declared in the release's `ontology.ttl`; the v0.0.1 provenance properties are marked `owl:deprecated` with `dcterms:isReplacedBy`. `void.ttl` gives the version, issue date, licence and triple count. Changes from v0.0.1: https://github.com/medical-device-design/FDA-kg/blob/main/docs/CHANGES_v0.0.2.md

**Example queries.**

Adverse events by species:

```sparql
PREFIX fdavet: <https://bmedesign.org/fda-animal-health-kg/ns/>
SELECT ?species (COUNT(DISTINCT ?e) AS ?events) WHERE {
  ?e a fdavet:AnimalEvent ; fdavet:animal ?an . ?an fdavet:species ?species }
GROUP BY ?species ORDER BY DESC(?events) LIMIT 10
```

Most frequent reactions by VeDDRA term code:

```sparql
PREFIX fdavet: <https://bmedesign.org/fda-animal-health-kg/ns/>
SELECT ?code (SAMPLE(?name) AS ?term) (COUNT(?x) AS ?reactions) WHERE {
  ?x a fdavet:AnimalEventReaction ; fdavet:veddraTermCode ?code . OPTIONAL { ?x fdavet:veddraTermName ?name } }
GROUP BY ?code ORDER BY DESC(?reactions) LIMIT 15
```

Records per source dataset and retrieval date:

```sparql
PREFIX core: <https://bmedesign.org/core/ns/>
SELECT ?dataset ?retrieved (COUNT(?s) AS ?records) WHERE { ?s core:sourceDataset ?dataset ; core:retrievedAt ?retrieved }
GROUP BY ?dataset ?retrieved ORDER BY ?dataset
```

**Source and license.** openFDA animalandveterinary/event: public domain U.S. government works. Reactions are coded in VeDDRA, maintained by the European Medicines Agency (EMA). VeDDRA term names are kept in the published graph with EMA acknowledged as their source, as EMA's legal notice permits; they are not covered by the CC0 dedication. Funded under NSF award 2535091 (Proto-OKN Theme 2: OKN-Fabric) through subaward 5136002. The graph is released under CC0 1.0.


```
provenance:
  - derivedFrom:
      label: openFDA animalandveterinary/event
      uri: https://open.fda.gov/apis/animalandveterinary/event/
      kind: Database
      license:
        data:
          label: Public Domain
          spdx: CC0-1.0
          uri: https://open.fda.gov/license/
  - derivedFrom:
      label: VeDDRA (Veterinary Dictionary for Drug Regulatory Activities), European Medicines Agency
      uri: https://www.ema.europa.eu/en/veterinary-regulatory-overview/post-authorisation-veterinary-medicines
      kind: Terminology
      license:
        data:
          label: EMA legal notice (reuse with acknowledgement of EMA as the source)
          uri: https://www.ema.europa.eu/en/about-us/about-website/legal-notice
```
