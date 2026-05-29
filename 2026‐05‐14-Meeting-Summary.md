- John reviewed the updates he made to the memory‑model–related specification since the last reading. Most changes were formatting updates, clarifications to observable access and relations, and a clearer separation of read‑modify‑write atomicity from operation‑level behavior.

- A key point reiterated was that programming‑language–level acquire/release semantics do not establish ordering between normal memory accesses and “observable” / remote / SHMEM‑level atomic operations. Ordering between these kinds of operations requires an API‑level fence, quiet, or barrier.

- Updates were made to fences, barriers, and quiet operations so that they explicitly order both loads and stores (previously only stores were ordered). John noted that some specification text already implied this, but the documents needed to be explicit.

- The group discussed a context option that currently allows disabling store ordering. John questioned whether load ordering should be similarly configurable. The tentative direction was to keep backward compatibility by keeping the name but expanding its semantics so that disabling store ordering would also disable load ordering.

- A recurring challenge noted was that people often conflate ordering with completion. The group expects this to cause confusion in future spec discussions. They suggested that while the written specification seems reasonably clear, verbal explanations during a spec reading may need repeated reminders.

- John raised a concern about the spec’s phrase “remote memory updates,” since an example included shmem_get_nbi, which does not actually update remote memory. The group agreed this could be a mistake and worth correcting or at least flagging during future discussions.

- No additional major concerns were raised. The group agreed the discussion was complete, and the meeting ended early.
