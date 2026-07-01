### 1. Discussion on GPU/CPU Memory Models and Synchronization

- Participants debated how the auxiliary GPU specification treats CPU and GPU memory. Current thinking assumes discrete memory domains, not a unified memory model.
- Larry raised concerns about context sharing, fencing, and synchronization between host and GPU. He noted that:
    - The host generally cannot force GPU kernel completion except by waiting.
    - Shared contexts between host and device seem infeasible due to asynchrony.
- Oscar and others acknowledged the issue and noted it needs clearer documentation in the draft specification.

### 2. Atomics Across Memory Domains

- Larry argued that cross-domain atomic operations (host-initiated atomics on GPU memory) are unrealistic because no existing hardware supports them.
- Discussion covered:
    - Unified memory definitions (virtual mappings with migration vs. direct mappings).
    - PCIe limitations (32‑bit load/store atomics available, modifying atomics not supported).
    - Vendor differences (e.g., Grace Hopper systems not PCIe‑based).
- Group consensus: Don’t attempt to require cross-domain atomics except in limited cases like put_signal, which already has special treatment.

### 3. Capability Discovery vs. Compile-Time Checks

- Larry recommended relying on compile-time / JIT-time capability checks rather than runtime checks, to avoid penalizing performance.
- The group discussed what discovery logic is feasible and how fallbacks should behave.

### 4. Future Hardware (Gen6, CXL, SXL, etc.)

- Steve asked whether next-generation hardware might remove current limitations.
- Some participants had limited visibility (several no longer at Intel).
- CXL was mentioned to support atomics, but the impact on SHMEM remains uncertain.

### 5. Paper and Vendor Feedback

- Oscar and Steve discussed incorporating contributions from former collaborators now at NVIDIA.
- Alex (now at NVIDIA) cannot formally commit but may review for accuracy.
- Team wants NVIDIA eyes on the rationale paper to ensure correctness and avoid misinformation.

### 6. China’s New Top Supercomputer

- A brief aside noted a recent announcement: China claims the new #1 supercomputer, ~20% faster than El Capitan, using CPUs only.
- Some participants offered to provide more info if needed.

### 7. Action Items Regarding Spec Issues

- Larry will review his issue comments for consistency.
- Oscar will bring today's concerns to the next auxiliary meeting and review all GitHub tickets.

### 8. Working Group Agenda-Setting Procedures

- Recap of the existing process:
    - Agenda proposals via mailing list, direct email, or Slack.
    - Cutoff is end of Tuesday (treated as “anywhere on Earth”).
    - Agenda posted on the wiki; meeting may be canceled if empty.
    - AI‑generated summaries go to the wiki afterward.
- Feedback:
    - Wiki is acceptable to most participants; some cannot access Slack at work.
    - Suggestion: resend/update the official calendar invite with wiki links for convenience.
- Consensus: current policy stands, with minor improvements like updating the invite.

### 9. Closing

- Group agreed to the plan for tomorrow's meeting and wrapped up.
