Source: https://medium.com/@Ibraheemcisse/copy-on-write-why-linux-process-creation-is-lightning-fast-90cf08644504, https://unix.stackexchange.com/questions/610473/how-does-copy-on-write-work-in-private-area, https://wizardzines.com/comics/copy-on-write/, https://grasp.study/courses/8441fd9b-864d-4d60-9d91-8eb08594eb60/modules/7f501b55-2b51-4e3c-946f-635eb5e8d6d8/lessons/9c19841c-ce47-4ac5-bd57-6cfa78f0035d

A naive implementation of `fork()` would be brutally straightforward:

1. The kernel allocates a completely new set of physical memory pages for the child.
2. It then painstakingly copies the entire contents of the parent's address spacem, every page of code, data, stack, and heap to the child's new pages.

This approach works, but it's incredibly inefficient for two main reasons:

- **It's slow:** Copying potentially gigabytes of memory is a time-consuming operation that burns CPU cycles and saturates memory bandwidth.
- **It's often wasteful:** The most common use of `fork()` is to immediately call `exec()` in the child process. `exec()` replaces the child's entire address space with a new program. This means all the data that was just meticulously copied is thrown away moments later.

## Copy-on-Write

![](../assets/Pasted%20image%2020270102131912.png)

Copy-on-Write (COW) is a memory management technique where forked processes share the same memory pages until one of them tries to modify the data.

When fork() creates a child process, Linux does not copy the memory immediately. Instead, both parent and child point to the same physical memory pages. The kernel marks these pages as read-only and shared.

Only when one process tries to write to a shared page does the kernel make an actual copy.
So basically, we copy on write.


Without COW, the fork plus exec pattern would be expensive:

-> Here is what would happen without COW: Your bash shell uses 10MB of memory. You run a script. Fork copies all 10MB to create the child. The child immediately calls exec and replaces itself with your 1MB script. Result: You just wasted time copying 10MB that got thrown away instantly.

-> Here is what actually happens with COW: Your bash shell uses 10MB of memory. You run a script. Fork makes parent and child share the 10MB with no copying. The child immediately calls exec and replaces itself with your 1MB script. Result: No memory was copied. Process creation is nearly instant.

![](../assets/Pasted%20image%2020270102131646.png)


### How it works

The core idea behind Copy-on-Write is to be lazy. Instead of copying the entire address space immediately, the kernel defers the copy until it's absolutely necessary.

When `fork()` is called with CoW:

1. The kernel creates a new process and a new page table for the child.
2. Instead of allocating new physical memory, it copies the parent's page table entries (PTEs) into the child's page table.
3. Both parent and child now have virtual address spaces that map to the **exact same physical pages** of memory. No data is copied.
4. The kernel then does something clever: it marks these shared pages as **read-only** in both processes' page tables.

From this point on, if both processes only _read_ from memory, they can share the same physical pages indefinitely without any issues. The actual "copy" only happens when one of them attempts to _write_.


Let's walk through the sequence of events when a write occurs:

1. **Write Attempt:** A process (say, the child) tries to execute an instruction that writes to memory (e.g., `mov [rax], rbx`). This could be modifying a variable on the stack or in the heap.
2. **Page Fault:** The CPU's MMU checks the child's page table to translate the virtual address. It finds the PTE for the target page but sees that the **write permission bit is disabled**. This triggers a page fault exception, and control is transferred to the kernel.
3. **Kernel Intervention:** The kernel's page fault handler takes over. It inspects the cause of the fault and sees that while the PTE was read-only, the underlying memory region for this process is meant to be writable. It identifies this as a CoW fault.
4. **The "Copy":** The handler now performs the delayed copy:
    - It allocates a new physical page frame.
    - It copies the contents of the original (shared) page to this new page.
    - It updates the child's PTE to point to the new page and, critically, sets the **write permission bit to enabled**.
5. **Resume Execution:** The kernel returns control to the child process. The CPU re-executes the faulting write instruction. This time, the MMU finds a valid, writable PTE, the translation succeeds, and the write completes on the child's private copy of the page.

This entire sequence is completely transparent to the user-space application.

![](../assets/Pasted%20image%2020270102132422.png)


To test this is actually true:

Check memory usage of your shell:

```bash
ps -o pid,vsz,rss,cmd -p $$  
    PID    VSZ   RSS CMD  
  49738  11264  5576 bash
```

This shows **VSZ** of **11264** **KB** (**virtual** **memory** **size**) and RSS of **5576** **KB** (actual physical memory in use).

Fork a process:

```bash
bash -c "sleep 60" &  
[1] 49751  
CHILD_PID=$!
```


Check child memory:

```sh
ps -o pid,vsz,rss,cmd -p $CHILD_PID  
    PID    VSZ   RSS CMD  
  49751   8288  2048 sleep 60
```

The child (**PID** **49751**) shows much lower RSS at **2048** **KB** even though it started as a copy of bash.

