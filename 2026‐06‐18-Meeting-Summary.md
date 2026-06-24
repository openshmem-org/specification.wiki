The meeting centers on reviewing and refining a paper about a proposed GPU‑aware auxiliary specification for OpenSHMEM, alongside ongoing work on the specification itself.

### 1. Purpose of the Paper
The paper aims to explain the rationale and historical context behind adding GPU support to OpenSHMEM. It is intended as a companion document to the future GPU auxiliary specification. Its goals include:

- Clarifying motivations for GPU support
- Describing differences among existing implementations (AMD, Intel, HPE, etc.)
- Establishing a tiered capability model
- Ensuring portability without imposing unnecessary implementation burden
- Avoiding premature inclusion of API details that belong in the specification, not the rationale paper

### 2. Summary of Technical Content Discussed

- Memory spaces between CPU and GPU, including symmetric memory handling
- Synchronization and visibility of memory updates (fences, barriers)
- GPU memory allocation strategies and message passing
- Discussion of cooperative groups, teams, and related abstractions
- A tier-based model in which:
    - Tier 0 = mandatory minimal GPU support
    - Tier 1 = optional device-centric operations
    - Tier 2 = advanced or future features (e.g., stream-triggered operations)

### 3. Review Status and Next Steps

- Intel and Sarissa Research have provided constructive reviews; most comments incorporated.
- Contributors emphasize needing to ensure the paper matches the evolving auxiliary specification draft (to avoid contradictions).
- The abstract and introduction need polishing to better reflect updated content.
- Formatting improvements (author list, spacing, page layout) are needed to keep the paper within the 15‑page limit.

### 4. Coordination Across Institutions

- Multiple organizations are involved: AMD, NVIDIA (potential future involvement), Intel, HPE, Cerissa, Georgia Tech, Texas Tech.
- The group discussed author lists, edit access, and ensuring correct institutional affiliations.
- A new AMD attendee introduced herself and expressed interest in contributing.

### 5. Specification Work (Parallel to the Paper)

- A draft GPU auxiliary specification exists and is being reviewed weekly (Fridays).
- Contributors will be added to the specification GitHub and meeting invites.
- The target timeline is aggressive: preview/spec announcement by Supercomputing (SC), with the paper published around November–December.

### 6. Outstanding Technical Topics

- Need to resolve what the default symmetric heap should be (GPU vs CPU memory).
- Confirm alignment between paper content and the specification’s naming conventions and semantics.

### 7. Closing Items

- Volunteers requested to revise:
    - The abstract/introduction
    - Paper–spec alignment
- Final call for comments, acknowledgments of contributors, and reminders about upcoming meetings.
