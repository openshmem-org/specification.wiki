Naveen
Manju
Anshuman
Bob C
Dave
Jeff Hammond
Khaled
Michael
Min Si
Thomas Naughton
Swaroop
Tony
Jim
Wasiur Rahman


MPI and SHMEM interoperability
Min Si - Shared slides for Interoperability with other programming models
Challenges:
- Minimum changes from the user side to make MPI + SHMEM working
- Define Undefined behavior
Existing Runtime Designs:
- Standalone OpenSHMEM SOS
- Runtime supporting both MPI and OpenSHMEM Cray/HPE
- SHMEM over MPI
HPE Model
- only MPI_COMM_WORLD rank is the same as SHMEM PE
- do not allow OpenSHMEM between MPI worlds
- memory model: allow SHEAP to be used by MPI, MPI_Alloc_mem() by SHMEM
- completion semantics: shmem_quiet() doesn't flush MPI operations?
- ordering initialize and finalize operations between SHMEM and MPI
- same questionable operations on THREAD_SAFETY
SOS Model
- PMIx handles the ordering for init and finalize
- Using MPI process manager as SHMEM process manager
Resource cleanup - manual progress related discussions
Runtime progress sharing for resource cleanup
Trigger progress in the other runtime progress engine - separate operations
Common keys which can be used on Open MPI - Alex developed a separate library
OSHMPI
No impact on the operations issued by the other side (i.e different RMA windows)

Final thoughts:
MPI dynamic process - not supported
Atomicity, ordering, and completion of mixed MPI/SHMEM RMA and atomics - nothing is guaranted

Scope of the ticket:
No need for semantic interoperability
Just make the runtimes work separately
MPI_RANK_REORDERING
PE/Rank translation with the topology-aware mapping

Manju plan: NVSHMEM and MPI - NVSHMEM on-node and MPI across node
NExt Step: not optimizations just the initial working

PE-accessible/PE-address PE-accessible
Team specific changes

shmem_ctx_quiet_local
Ticket #234
local completion on non-blocking operation
waiting in the merge request handle
manju - local completion seems to be useful for small messages and not large messages
infiniband - local vs remote completion - local allows buffer reuse
ugni - local completion vs global completion - do you have similar semantics?
get_nbi will be similar to shmem_quiet
put_nbi will be different

