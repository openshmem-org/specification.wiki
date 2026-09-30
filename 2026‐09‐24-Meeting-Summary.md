This meeting served as an "office hours"-style deep dive into the proposed formal API-level memory model for OpenSHMEM, ahead of the upcoming vote. John Alsop led the session, aiming to help attendees understand the PR, answer questions, and surface any concerns before the two‑week amendment window closes.

# Key Objectives

- Provide clarification on the PR text and any changes since the prior reading.
- Ensure organizations have enough time to identify issues before voting.
- Walk through the formal memory model and how it integrates with C11 semantics.
- Highlight two main semantic adjustments under consideration.

# Major Technical Topics

## Need for Formalized Ordering in SHMEM

- SHMEM currently contains ambiguities around what API calls order relative to others.
- This is especially important for GPUs due to cache flush/invalidate semantics.

## Overview of the Proposed Memory Model

- Builds on C11’s axiomatic framework.
- Introduces SHMEM-specific relations:
- Implicit Local Visibility (ILV), Local Completion Order (LCO),
- Remote Delivery Order (RDO), Remote Completion Order (RCO),
- and API-Synchronizes-With.
- Defines “observable accesses” for operations like put, get, collectives.
- Multi‑PE operations (e.g., barriers, broadcasts) are treated as fused events to provide cross-PE ordering.

## Semantics of Loads vs. Stores in Fences

- The existing SHMEM spec guarantees fence ordering for stores, not loads.
- The PR proposes formally adding load ordering to fences so common communication patterns (e.g., load → fence → signal → wait-until → put) behave correctly.
- This is viewed as a necessary tightening rather than an implementation‑breaking change.
- This addition was previously raised by HPE and discussed with NVIDIA; both appear satisfied with the proposed resolution.

## Collective Operation Ordering (Broadcast Concern)

- Current SHMEM spec orders accesses to data touched by collectives, but not unrelated data.
- The PR’s formal model implies additional ordering due to the transitivity of happens‑before.
- Discussion explored whether this could lead to overly strict ordering and whether a “relaxed broadcast” might eventually be necessary.
- Ultimately, consensus is that the current approach is acceptable for the first formalized version.

## Implementation and Performance Implications

- Intent is not to introduce new constraints beyond what programmers already assume or what implementations already provide.
- Ordering of loads is not expected to introduce meaningful performance overhead, given constraints of existing CPU/GPU memory models.

# Status and Next Steps

- Most feedback so far relates to clarifying text, fixing minor errors, and tightening definitions.
- The only major semantic addition is ordering of loads in fences.
- John will:
	- Push minor amendments to the PR.
	- Add public links to formal models (Fabian’s repository).
	- Reach out to orgs (especially HPE) to ensure alignment before the vote.
- Attendees were encouraged to file additional concerns directly on the PR.

# Overall Consensus

Participants appeared broadly comfortable with the proposed direction—especially for a first-step formalization—while leaving room for future extensions or relaxed variants of operations when underlying models support them.
