Intel provided feedback on the GPU-aware OpenSHMEM proposal and highlighted areas requiring clarification or correction. Discussion aimed at:

- aligning implementation details
- addressing semantic concerns, and
- planning next steps for incorporating Intel’s feedback into the draft specification.

### 1. Context Model Clarifications

- Intel SHMEM currently uses an implicit single communication context, unlike other implementations that support explicit context objects.
- Proposal should note that Intel SHMEM is a shared-style context model, with no communication isolation between contexts.
- Important to clarify how host-initiated vs. device-initiated communications interact, and explicitly warn about scenarios that can lead to deadlock if both share the same context.
- Discussion revealed some confusion around team inheritance and context separation, suggesting the proposal should document these interactions more clearly.

### 2. Streams vs. Queues (Section 2.3)

- SYCL queues and GPU streams behave similarly but are not identical; SYCL also supports out‑of‑order queues, enabling task graphs and more flexible scheduling.
- Intel asked whether the term stream in the proposal implicitly assumes in‑order semantics.
- Recommendation: explicitly distinguish between in‑order vs out‑of‑order queue behavior to avoid ambiguity.

### 3. Symmetric Heap Differences

- Intel SHMEM differs from OpenSHMEM defaults:
    - Only heap-allocated symmetric objects are remotely accessible.
    - Static and global variables are not remotely accessible in Intel’s model.
    - GPU symmetric heap is device-only accessible, not host-accessible.
- Intel recommends the proposal clarify these distinctions for cross‑implementation consistency.

### 4. Memory Management and SYCL Semantics (Section 4.2 & 4.4)

- SYCL provides automatic memory dependency tracking, allowing task graphs and more flexible ordering compared to CUDA/HIP.
- Intel will contribute text describing how Intel SHMEM relies on SYCL’s memory model differences.
- Suggested adding illustrations of how GPU-resident data must be synchronized before being consumed by SYCL kernels.

### 5. GPU-Initiated vs CPU-Initiated Collectives

- Intel highlighted concerns: certain combinations of CPU-initiated and GPU-initiated collectives can cause deadlock given Intel's current design.
- The specification should clearly document unsupported combinations to prevent user confusion.
- Discussion with Naveen clarified that the proposal intends for separate default contexts for CPU and GPU operations, but Intel SHMEM’s current implementation does not yet match this model.

### 6. Proxy Removal

Intel requested correction:
- Intel SHMEM no longer uses a proxy mechanism for GPU-initiated communication.
- Proposal text should remove or update references in Table 3.

### 7. Access to Proposal and Repo

- Intel requested access to the Overleaf source to directly annotate the draft.
- The team agreed; Mark will be added as the editor given license limits.
- Intel was also invited to access a repository containing source evidence for implementation comparisons.

### 8. Timeline and Next Steps

- Proposal revisions are needed within one week to meet the review schedule.
- A follow‑up meeting will be planned after incorporating Intel feedback.
- Team will circulate a written summary and slides of the meeting.

### Overall Themes

- Strong emphasis on clarifying semantics around contexts, memory models, stream/queue behavior, and cross-implementation compatibility.
- Intel’s feedback is generally supportive; alignment between SYCL and OpenSHMEM semantics is achievable but needs more explicit documentation in the auxiliary spec.
- Next steps revolve around specification edits and formalizing clarified behaviors.
