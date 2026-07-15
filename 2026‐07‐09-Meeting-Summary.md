### 1. Purpose of the Discussion
The group met to discuss a technical issue regarding context and QP (queue pair) mapping in OpenSHMEM implementations, specifically in the context of GPU and CPU systems where saturating network bandwidth often requires multiple QPs.
The conversation aimed to:

- Clarify the problem.
- Determine whether any changes should be introduced into the current spec.
- Understand whether exposing QPs to users or controlling them via context-level settings is desirable.

### 2. Key Technical Problem
Several NIC architectures (Broadcom, Pensando, etc.) cannot saturate bandwidth with a single QP, even for large messages. To fully utilize bandwidth, multiple QPs targeting the same endpoint are required.
This introduces complications:

- Loss of implicit NIC ordering across multiple QPs.
- More expensive fences, since they must synchronize multiple QPs instead of one.
- Applications often rely on default contexts; requiring multiple contexts is not always ergonomic or feasible.

### 3. Main Points Raised

## Context vs. QP Abstraction
- Contexts today aggregate multiple QPs, typically one per endpoint.
- Exposing QPs directly may give users more control over ordering and performance but complicates the API.
- Some participants argue that contexts already serve as a manageable abstraction that maps well onto QPs if enhanced with additional configuration.
## Ordering Semantics
- If multiple QPs are hidden underneath a context, ordering guarantees (especially around fence/quiet) become more complex and potentially expensive.
- Some workloads do not require heavy ordering; others depend heavily on cheap fence semantics.
## Possible Interface Approaches
# A. Expose QPs directly to users (similar to NVSHMEM)
- Pros:
	- User gains explicit control over bandwidth saturation and ordering behavior.
- Cons:
	- Users must understand low‑level hardware details.
	- Diverging implementations across vendors.
# B. Keep abstraction at the context level but allow additional configuration
- Proposed mechanisms:
	- A context creation flag indicating single-QP vs multi-QP mapping to each PE.
	- Possibly define policies (e.g., round‑robin, number of QPs per context).
	- Maintain fence semantics cleanly when needed but allow performance-oriented multi-QP usage.
- This approach was viewed as simpler and less disruptive.

### 4. Vendor Perspectives

- NVIDIA’s representative noted that QP APIs historically came from customer demand; the team has no strong stance and will discuss internally.
- AMD participants emphasized the need for clarity on how many QPs map per endpoint and how ordering can be preserved or delegated.

### 5. Examples & Use Cases Discussed

Applications with few threads issuing communication may need multiple QPs per context to saturate bandwidth.
Applications with many threads may prefer one QP per thread/context to maintain cheaper fence semantics.
Some NICs require multiple QPs even for large messages, making automatic slicing or parallel injection relevant.
Multi-threaded producers vs single-threaded producers of large messages prompt different API design needs.

### 6. Consensus & Next Steps

- No immediate change to the spec will be drafted.
- Participants will think through the implications further, especially around:
	- Whether contexts alone suffice.
	- Whether exposing QPs is necessary or harmful.
	- How flags or modes could deliver needed flexibility.
- NVIDIA will revisit internally and provide additional insights in a future meeting.

### 7. Closing

- Final minutes were open for additional agenda items; none were raised.
- The group agreed that the camera‑ready document currently looks solid.
- Meeting adjourned early
