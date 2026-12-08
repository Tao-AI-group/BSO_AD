# Changelog

All notable changes to BSO-AD are documented in this file.

## [v1.1] - 2026-11-23

Release described in the revised manuscript submitted to Scientific Data.
This version is maintained in this repository, which replaces the repository
cited in the original submission.

### Added
- License declaration in the ontology header (dcterms:license, CC BY 4.0) and a LICENSE file.
- Version metadata in the ontology header (owl:versionIRI and owl:versionInfo).
- Disjointness axioms between the BSF branch (Element_Relevant_to_Behavior_Social_Factor)
  and each top-level ADRD-related class.
- skos:exactMatch mappings of top-level classes to OBO ontologies: Disease (MONDO:0000001),
  Gene (SO:0000704), Protein (PR:000000001), Pathway (PW:0000001),
  Anatomical_Part (UBERON:0001062), Symptom (SYMP:0000462),
  Biological_Process (GO:0008150), and Molecular_Function (GO:0003674).
- supplementary materials.

### Changed
- Revised the synonyms of object properties so that only semantically equivalent terms are retained.
- Corrected typographical errors in class and property labels.

### Removed
- Synonyms that were not semantically equivalent to their object properties
  (e.g., predictsRiskOf, mediatesRiskOf, hasLowerOddsOf, aRiskFactorFor).

## [v1.0] - 2026-05-21

Initial release, corresponding to the original submission.
- Archived on Zenodo: https://doi.org/10.5281/zenodo.20328264
- Included in this repository as archived_versions/BSO_AD_v1.0.owl.
