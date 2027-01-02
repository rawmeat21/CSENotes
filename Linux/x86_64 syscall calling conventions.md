On **x86_64 (Linux / System V AMD64 ABI)**, system calls are invoked using the `syscall` instruction with the syscall number in **`rax`**, the return value placed back into **`rax`**, and up to six arguments passed in **`rdi`, `rsi`, `rdx`, `r10`, `r8`, and `r9`**.

Register Mapping:

| Purpose            | Register | Notes                                                                   |
| ------------------ | -------- | ----------------------------------------------------------------------- |
| **Syscall Number** | `rax`    | Identifies the kernel function (e.g., `1` for `write`, `60` for `exit`) |
| **Argument 1**     | `rdi`    | First parameter                                                         |
| **Argument 2**     | `rsi`    | Second parameter                                                        |
| **Argument 3**     | `rdx`    | Third parameter                                                         |
| **Argument 4**     | `r10`    | **Replaces `rcx`** used in standard user-space function calls           |
| **Argument 5**     | `r8`     | Fifth parameter                                                         |
| **Argument 6**     | `r9`     | Sixth parameter                                                         |
| **Return Value**   | `rax`    | Values between `-4095` and `-1` indicate a negated `errno` error code   |

The `syscall` CPU instruction overwrites `rcx` (with the return instruction pointer `rip`, basicallt the return address (where to resume in Ring 3)) and `r11` (with `rflags`), which is why `r10` is used for the fourth argument instead of `rcx`.


### `errno`

When a syscall finishes, `rax` simply holds a single integer return value.

The Linux kernel does not know what `errno` is. It only returns a single signed 64-bit number in `rax`:

- **`0` or positive (`>= 0`):** Success (e.g., `sys_write` returns the number of bytes written; `sys_open` returns a file descriptor like `3`).
- **`-4095` to `-1`:** Failure. The kernel negates a standard error constant (like `EPERM = 13`) and puts **`-13`** directly into `rax`.



In C, a function like `read()` or `open()` can only return one value, and C programmers expect `-1` on failure plus a separate `errno` variable telling them _why_ it failed.

When you call `open()` in C, the `libc` wrapper runs assembly right after `syscall` that translates `rax` for you:

```nasm
syscall                     ; Kernel puts raw result (e.g., -13) into rax
cmp rax, -4095              ; Check if rax is between -4095 and -1
jae .error                  ; (Unsigned comparison: values >= -4095 are negative error codes)
ret                         ; Success! Return positive rax directly to C caller

.error:
neg rax                     ; Flip -13 to +13 (EPERM)
mov [rel errno], eax        ; Store +13 into the C global variable 'errno'
mov rax, -1                 ; Return generic -1 to the C caller
ret
```
