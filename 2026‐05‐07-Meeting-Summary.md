The discussion focuses on formalizing memory‑ordering semantics in OpenSHMEM, specifically how to correctly order:

- normal memory accesses (regular loads/stores), and
- observable accesses (effects of SHMEM operations such as puts, gets, and atomics).

### Core problem

Certain common communication patterns require guaranteeing that a normal access completes before (or after) a SHMEM remote operation. The group evaluates three ways to define these guarantees in the specification.

## 1. Current approach (in the PR)

- Ordering between normal and observable accesses is established only through SHMEM operations:
	- release‑like ordering via shmem_fence
	- acquire‑like ordering via blocking synchronization (wait_until)
- This keeps all ordering logic inside the SHMEM implementation and avoids relying on PL (programming‑language) fences.
- Downside: Existing spec states that fences order only stores, not loads, which breaks important patterns (e.g., ensuring a load completes before a remote put).
	- The speaker proposes updating the spec to make fences order both loads and stores.

## 2. Allow PL‑level fences to establish ordering

Using programming‑language fences—rather than SHMEM fences—to order normal ↔ observable accesses is attractive, but has serious drawbacks:

- Requires tight coordination between PL semantics and SHMEM semantics.
- On GPUs or heterogeneous systems, the correct fence scope may vary (system vs agent vs device scope).
	- A spec‑mandated system‑scope fence would be too conservative, hurting performance.
- PL fences only help on the “release” side; they cannot reliably order operations that are still in flight (e.g., a non‑blocking remote access). Overall, this option is asymmetric and may be unintuitive.

## 3. Future direction: Add explicit acquire/release semantics to SHMEM synchronizing ops

- SHMEM operations like atomic_set, wait_until, and shmem_fence could accept memory‑order parameters similar to C/C++ atomics.
- This would allow fine‑grained, efficient ordering tuned to each backend (CPU, GPU, NIC).
- It offers both performance benefits and conceptual clarity.
- But it introduces more changes to the spec and some complexity in defining default semantics.

## Additional notes

- Participants discuss why the existing spec omitted load ordering; the consensus: likely historical minimalism rather than a principled reason.
- Group leans toward updating the spec so that SHMEM fences order both stores and loads, ensuring correctness in common communication patterns.
- The speaker plans to propose this change as part of the current PR.
