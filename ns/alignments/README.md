# ns/alignments/ — mappings to external vocabularies

`owl:equivalentClass` / `owl:equivalentProperty` alignments (SKOS mapping properties, `skos:exactMatch`/`skos:closeMatch`, are for concepts only, which is why the class matches moved to `owl:equivalentClass` and every inexact class or property match to `rdfs:seeAlso` plus a note on 2026-12-06) between platform terms and external vocabularies (first target: the SDG indicators vocabulary in skos_SDG). Kept here so mappings are not scattered into the vocabularies themselves.

[`hed-hashgraph.ttl`](hed-hashgraph.ttl) maps II's legacy `hed:` namespace to the Hashgraph Ontology — the interpretation key for existing data that references `hed:` URIs.
