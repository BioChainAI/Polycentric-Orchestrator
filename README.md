# biochain-polycentric-orchestrator

Separate network-facing Polycentric Orchestrator: admission gates, explicit calibration registry, clock checks, evidence history, exact TQF scene state and central manifold Mind’s Eye snapshot. Reference transport serves only loopback.

Integration: contracts are defined by the shared `biochain-shdccp-core` releases. This repository is designed to be split and versioned independently; currently all six roots share a developer umbrella workspace.

Tiles follow `SHDCCP-EINSTEIN-2`, layout 1 of the [twelve default kernel layouts](https://github.com/BioChainAI/SHD-CCP/blob/main/SHD-CCP_Kernel_Ontology/00_Ontology_Core/default_layouts.md), from `biochain-shdccp-core` 0.2: the Form ID sits at bits 60–63, by [SHD-CCP decision D1](https://github.com/BioChainAI/SHD-CCP/tree/main/decisions/D1-form-id-position). The handshake names that layout, and an event whose `protocol_id` is anything else, including the legacy `SHDCCP-EINSTEIN-1`, is rejected as `protocol_incompatible`: the bits of a tile cannot show which layout wrote them.

Reference command from workspace root: `python ../../run_demo.py`
