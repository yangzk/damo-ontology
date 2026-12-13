# DAMO: Data Analytics for Manufacturing Ontology

DAMO is a modular, lightweight OWL ontology for understanding manufacturing data.
It answers three questions about a manufacturing dataset: what the data describes
in the manufacturing system, what role each data element plays, and how the parts
of a dataset relate so that they can be queried as one. DAMO is designed to be
populated automatically by a language-model agent and to serve as the schema of a
Virtual Knowledge Graph over the original data sources.

## Modules

- **DAMO Core** — manufacturing entities: processes, resources, materials, sensors, and the relations between them.
- **DAMO Data** — data sources, datasets, data elements, and a closed set of data categories that link data to the entities it describes.
- **DAMO** — umbrella ontology importing both modules.

All terms share the namespace `https://w3id.org/damo#` (preferred prefix `damo`).
The permanent identifier of the ontology is https://w3id.org/damo.

## Standards alignment

DAMO terms are aligned by annotation with BFO (ISO/IEC 21838-2), SOSA/SSN,
ISA-95 (IEC 62264-1), DCAT 3, and CSVW, so the ontology loads without external
dependencies.

## Status

Version 1.0.0. The ontology files, SHACL shapes, and documentation will be
released here together with the accompanying paper.

## Citation

If you use DAMO, please cite it (see `CITATION.cff`).

## License

CC BY 4.0. See `LICENSE`.

## Acknowledgment

This work received a contribution from the Growthfund programme NXTGEN Hightech.
