# FDA graphs v0.0.2: what changed for v0.0.1 users

Release of six graphs: fda-substance-kg, fda-compliance-kg, fda-drug-biologic-kg, fda-food-cosmetic-kg, fda-animal-health-kg and fda-tobacco-kg (November 2026). fda-drug-event-kg is released for the first time as v0.0.2 and follows the same rules.

**Same data, new standard.** v0.0.2 holds the same source records as v0.0.1 (openFDA and FDA snapshots of October 16 to November 5, 2026). The new FDA data comes with the quarterly refresh on February 5, 2027. Every change below comes from the shared bmedesign-kg standardization step (`kgctl conform`) and the bmedesign-kg mappings, so the FDA graphs now use the same structure as medical-device-kg, clinical-trials-kg and research-award-kg. v0.0.1 stays queryable on its own tag.

## Breaking changes (update your queries)

1. **Provenance uses the shared core vocabulary.** The graph's own provenance properties are replaced, not duplicated:

   | v0.0.1 (each graph's `ex:` namespace) | v0.0.2 |
   |---|---|
   | `ex:sourceDataset` | `core:sourceDataset` |
   | `ex:retrievedAt` | `core:retrievedAt` (`xsd:date`) |
   | `ex:sourceRecordId` | `core:sourceRecordId` |
   | `ex:sourceUrl` | `core:sourceUrl` (`xsd:anyURI`) |

   `core:` is `https://bmedesign.org/core/ns/`. The old properties are declared in each graph's `ontology.ttl` as `owl:deprecated true` with `dcterms:isReplacedBy` the core property.

2. **FEI firm IRIs are padded to 10 digits.** fda-compliance-kg mints one `Firm` node per FDA Establishment Identifier at `https://bmedesign.org/fda-compliance-kg/id/firm/<FEI, 10 digits>`. Links from fda-drug-biologic-kg (`hasFirm`) now use the padded form, so they reach the Firm node (22,096 links, all resolved). FEI literals are padded the same way (167,673 values in fda-compliance-kg, 4,471 in fda-drug-biologic-kg).

3. **MedDRA-named field renamed** (fda-food-cosmetic-kg, cosmetic events): `ex:meddraVersion` → `ex:ptVersion` (deprecated in the ontology). The text of the preferred term stays; MedDRA codes and hierarchy are not published.

## Additions

- **`ontology.ttl` in every graph.** Every local class and property used in the data is declared (verified on the full data: 0 undeclared terms).
- **`void.ttl` in every graph:** title, CC0 licence, `owl:versionInfo "v0.0.2"`, `dcterms:issued` (the source snapshot date) and the triple count.
- **Core identifiers on owner nodes** (file `_core_alignment.ttl.gz`), normalized by the bmedesign-kg identifier rules:
  - fda-substance-kg: `core:unii` on every substance keyed by UNII (338,290), `core:meshId` with `skos:exactMatch` to the MeSH IRI (10,949);
  - fda-compliance-kg: `core:feiNumber` and `rdf:type core:Organization` on every Firm node (317,537 firms), `core:postalCode` on addresses (997,930);
  - fda-drug-biologic-kg: `core:postalCode` on blood and HCT/P establishments (12,785);
  - fda-animal-health-kg: `core:postalCode` (1,380,831).

  Referencing nodes (for example an inspection that names its firm's FEI, or a GSRS relationship that names a related substance's UNII) keep their link to the owner's IRI and do not get the core identifier, so `core:unii` and `core:feiNumber` each mean "this node is that substance or firm".
- **Provenance on every record and hub.** Records and shared hub nodes that had no provenance now carry `core:sourceDataset` and `core:retrievedAt` (771 in fda-substance-kg, 31,524 in fda-compliance-kg, 13,918 in fda-drug-biologic-kg).
- **One label per node.** Extra labels moved to `skos:altLabel`; 732 labels added in fda-drug-biologic-kg where a node had none.

## Removed

- **E-mail addresses in text:** replaced by `[EMAIL REMOVED]` (531 in fda-compliance-kg, 11,349 in fda-drug-biologic-kg, 56 in fda-substance-kg). Contact persons were never ingested.
- **Placeholder identifiers** such as `N/A` or `NA` (1,535 in fda-compliance-kg, 1,597 in fda-drug-biologic-kg).

## Size

Triple counts are distinct triples as FRINK publishes them (data, `ontology.ttl` and `void.ttl`; a triple repeated in two files counts once), the same number as `void:triples`. Same data as v0.0.1: the small differences are the additions above, the removals below, and one retrieval date per hub node (fda-drug-biologic-kg drops 404,780 extra `retrievedAt` values that v0.0.1 kept on shared nodes).

| Graph | v0.0.1 triples | v0.0.2 triples |
|---|---|---|
| fda-substance-kg | 53,082,763 | 53,279,978 |
| fda-compliance-kg | 79,548,836 | 81,246,248 |
| fda-drug-biologic-kg | 55,352,200 | 54,988,474 |
| fda-food-cosmetic-kg | 7,921,509 | 7,922,817 |
| fda-animal-health-kg | 148,241,988 | 149,624,277 |
| fda-tobacco-kg | 424,964 | 425,493 |

## Queries and registry pages

- `queries/common_provenance.rq` and `fda-drug-biologic-kg/q1` use `core:sourceDataset` / `core:retrievedAt`; new `queries/common_core_identifiers.rq` counts the core identifiers. Every per-graph query was re-run on v0.0.2 record samples and uses only declared terms.
- The six OKN registry pages (`registry/*.md`) give the v0.0.2 triple counts, the shared vocabulary, the `core:` prefix and three example queries each; the compliance page now describes the Data Dashboard, import-alert and product-code content and the FEI firm hub.

## Checks before release

Full data (not a sample), November 28, 2026: 0 e-mail addresses, 0 unpadded FEI IRIs, 0 MedDRA-named properties, 0 graph-specific provenance properties, every cross-graph and within-graph link resolves, every local term declared. Record sample (1%, whole records): level L2 in every graph (bmedesign-kg `kgctl check`).
