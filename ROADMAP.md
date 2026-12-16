# Roadmap
1. Requirements, license and architecture baseline.
2. Rust workspace, package creation/opening, stable identity, version checks and CLI; tests for invalid manifests and existing destinations.
3. SQLite graph, provenance, immutable objects, deduplication and bounded compression; tests for corruption and rollback.
4. Authenticated encryption, safe export/import and policy enforcement; adversarial tests.
5. Ingestion and hybrid inference interfaces, provider disclosure controls.
6. Temporal identity, affect, truth-seeking, sleep and controlled evolution.
7. Collaboration and native clients.
Gate each milestone on reviewed diff and passing applicable CI. No private production data until encryption and transfer validation.
