# CPU execution and operating systems

These expanded study notes use illustrative examples, not verified Baochip driver APIs. See the [course index](README.md) and official references.

## 5. Registers, stack and heap
Registers are small storage locations inside the CPU. The ALU performs arithmetic on them. A pointer is an address; dereferencing it requests a memory operation. The stack is used for saved registers, return state and some local variables. The heap is managed by an allocator.

```c
int add(int a, int b) { return a + b; }
```

Under the RISC-V ABI the arguments can arrive in a0 and a1 and the result in a0. An optimized leaf function may need no stack frame. Never return a pointer to a local object whose lifetime has ended.

## 6. Privilege and system calls
Machine mode is the most privileged standard RISC-V mode; supervisor and user modes restrict operations. An application requests a kernel operation through a system call, which causes a trap. The kernel checks the request, performs the operation if permitted and returns.

```mermaid
flowchart TD
 App[User application] -->|system call| Kernel[Kernel]
 Kernel -->|validated operation| Hardware
 Kernel -->|return| App
```

Xous is a microkernel: services can run outside the kernel and communicate through IPC. This resembles microservices on one chip, but isolation depends on actual mappings and permissions. Rust unsafe cannot bypass hardware privilege.

## 7. Virtual memory
A virtual address is translated through page tables to physical memory. A TLB caches translations. Page permissions control read, write and execution. A missing or forbidden mapping causes a fault.

| Process | Virtual address | Illustrative physical page |
|---|---|---|
| Snake | 0x1000 | A |
| Wallet | 0x1000 | B |

Same pointer value, different memory. Shared memory is possible when explicitly mapped. Baochip's advertised Sv39 support on a 32-bit CPU is unusual; consult its specific implementation rather than assuming standard RV64 Sv39 behavior.

## 8. Scheduling and concurrency
A context switch saves one execution context and restores another. A single CPU can alternate between processes so quickly they appear concurrent. A thread is an execution context, while a process normally owns an address space.

A race example: two threads both read counter=10, both compute 11, both write 11. The expected result was 12. A mutex protects the whole read-modify-write sequence; an appropriate atomic operation can also solve this particular problem.

For BaoBAB, do not hold a shared lock while waiting seconds for e-ink refresh. Use a bounded request queue and explicit completion. A signer should own an immutable transaction snapshot, not a mutable shared buffer.

### Lab
On paper, interleave the three steps of counter++ for two threads. Then serialize the operations and compare. Next draw two virtual-to-physical mappings and explain why one application cannot simply dereference another application's pointer.

### Review answers
- A stack frame is not mandatory for every function.
- Unsafe Rust is not privileged execution.
- The MMU enforces mapped permissions.
- A mutex must cover the whole operation to avoid lost updates.
