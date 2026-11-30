# Embedded C, Memory Mechanics, Bitwise & CodePair Snippets Bible
**Target:** MathWorks EDG (Dual/Masters/PhD) — Embedded Systems  
**Study Time:** ~4–5 Hours (Day 1 Morning)

> **Interview Pro-Tip for Your Resume:** Your resume lists **Python, C, Java, Kotlin, SQL, Rust** (not C++). In the interview, proactively tell the panel: *"For systems and low-level programming I use C and Rust, and for data/ML pipelines I use Python."* That keeps low-level snippet questions cleanly in **C** (plus gives you bonus points when comparing C memory hazards to **Rust**!).

---

## PART 1: How a C Program Becomes Machine Code & Lives in RAM

### 1.1 The 4 Compilation Stages (`gcc -save-temps main.c`)
1. **Preprocessor (`cpp` -> `main.i`):** Expands `#include`, `#define` macros, strips comments, resolves `#ifdef` / header guards. **Zero C syntax/type checking happens here.**
2. **Compiler (`cc1` -> `main.s`):** Parses C AST, performs type checking & optimization (`-O2`), emits target **Assembly** code.
3. **Assembler (`as` -> `main.o`):** Translates assembly mnemonics into relocatable **machine code object file** (`.text`, `.data`, `.bss`, unresolved symbol table).
4. **Linker (`ld` -> `a.out` / `.elf`):** Combines multiple `.o` files and libraries, resolves `extern` symbol addresses using a **Linker Script** (on embedded MCUs, the linker script places `.text` in Flash ROM and `.data`/`.bss`/stack in SRAM!).

### 1.2 Memory Layout of a C Process / Firmware Image
```text
High Address  +-----------------------------------+
              | Command-line args & env vars      | (Linux OS; N/A on bare-metal)
              +-----------------------------------+
              | STACK (grows DOWNWARD v)          | Local vars, function args, saved PC/LR
              |         |                         | Fast O(1) LIFO, fixed limit -> Stack Overflow!
              |         v                         |
              |         ^                         |
              |         |                         |
              | HEAP  (grows UPWARD ^)            | malloc / calloc / realloc / free
              |                                   | Slow, non-deterministic, fragmentation risk!
              +-----------------------------------+
              | .bss  (Uninitialized Data)        | Global & `static` vars = 0 or uninitialized
              |                                   | Takes NO space in Flash image; zeroed by startup!
              +-----------------------------------+
              | .data (Initialized Read-Write)    | Global & `static` vars with non-zero init
              |                                   | Stored in Flash, copied to RAM at boot (`Reset_Handler`)!
              +-----------------------------------+
Low Address   | .text & .rodata (Code / Flash)    | Machine instructions, `const` globals, `"string literals"`
              +-----------------------------------+
```
> **Embedded Gold Nugget:** Why is `.data` stored in **both** Flash and SRAM on a microcontroller? Because SRAM loses data when power turns off! So initial values (e.g., `int gain = 42;`) live in Flash and startup code (`crt0` / `Reset_Handler`) copies `.data` from Flash to SRAM and zeroes `.bss` **before `main()` is even called!**

---

## PART 2: `volatile`, `const`, `static`, `extern` (100% Guaranteed Questions)

### 2.1 `volatile` — The #1 Embedded Keyword
- **What it does:** Tells the compiler that a variable's value **may change at any moment outside the visible C code flow**, so the compiler **MUST NOT** cache it in a CPU register, reorder its accesses across other `volatile` accesses, or optimize away "redundant" reads/writes.
- **3 Exact Places You MUST Use `volatile`:**
  1. **Memory-Mapped Peripheral Registers** (e.g., UART/SPI status register updated by silicon).
  2. **Global variables modified inside an Interrupt Service Routine (ISR)** and read in `main()`.
  3. **Variables shared across threads/cores in bare-metal polling loops** *(Note: `volatile` does **NOT** guarantee atomicity or memory barriers on multicore CPUs — you still need atomic operations or mutexes for race conditions!).*

#### Classic Optimization Bug Without `volatile`:
```c
bool data_ready = false; // BUG! Should be: volatile bool data_ready = false;

void UART_IRQHandler(void) {
    data_ready = true;   // Hardware interrupt sets flag asynchronously
}

int main(void) {
    while (!data_ready) {
        // Under -O2 optimization, compiler sees `data_ready` never changes inside loop!
        // It loads `data_ready` into register R0 ONCE before the loop -> INFINITE LOOP!
    }
    process_packet();
}
```

### 2.2 Can a Variable Be `const volatile`?
**YES!** Classic interview favorite:
- **Example:** A **read-only hardware status register** or hardware timer counter at address `0x4002C000`.
- `const` -> prevents **your C code** from accidentally writing to a read-only register (compile-time error).
- `volatile` -> forces the compiler to re-read the physical register address every single time because **hardware** updates it externally!
```c
// Read right-to-left: pStatus is a const pointer to a const volatile uint32_t
const volatile uint32_t * const pStatus = (const volatile uint32_t *)0x4002C000U;
```

### 2.3 Reading Any `const` Pointer Declaration (Spiral / Right-to-Left Rule)
| Declaration | Read Right-to-Left | Can `*p` change? | Can `p` point elsewhere? |
| :--- | :--- | :---: | :---: |
| `int *p;` | pointer to int | Yes | Yes |
| `const int *p;` *(same as `int const *p;`)* | pointer to `const int` | **No** | Yes |
| `int * const p;` | `const` pointer to `int` | Yes | **No** |
| `const int * const p;` | `const` pointer to `const int` | **No** | **No** |

### 2.4 Dual Meaning of `static` in C
1. **`static` inside a function (`static int count = 0;`):**
   - Lifetime = **entire program execution** (allocated in `.data` or `.bss`, NOT on the stack!).
   - Scope = still local to that function. Makes the function **non-reentrant** if modified!
2. **`static` at file/global scope (`static int state;` or `static void helper(void)`):**
   - Gives **internal linkage** — restricts visibility exclusively to the current `.c` translation unit (private module encapsulation in C; prevents linker symbol collisions!).

---

## PART 3: Struct Padding, Unions & Endianness

### 3.1 Struct Alignment & Padding (`sizeof` Trap)
CPUs fetch memory fastest when an $N$-byte primitive sits at an address divisible by $N$ (natural alignment).
```c
// Assume 32-bit or 64-bit CPU where sizeof(int)=4, sizeof(short)=2, sizeof(char)=1
struct BadLayout {
    char  a;   // 1 byte  + 3 bytes padding (so `b` starts at offset 4!)
    int   b;   // 4 bytes (offset 4..7)
    char  c;   // 1 byte  + 3 bytes tail padding (so struct array elements align to 4!)
};             // sizeof(struct BadLayout) == 12 bytes! (50% wasted RAM!)

struct GoodLayout {
    int   b;   // 4 bytes (offset 0..3)
    char  a;   // 1 byte  (offset 4)
    char  c;   // 1 byte  (offset 5) + 2 bytes tail padding
};             // sizeof(struct GoodLayout) == 8 bytes! (Order largest -> smallest!)
```
- **When do we use `#pragma pack(1)` or `__attribute__((packed))`?**
  When mapping a struct directly onto a **wire protocol frame** (CAN, UART, Ethernet header, binary file header) where zero padding bytes are allowed.
- **Why NOT pack every struct?**
  Unaligned memory accesses require multiple bus cycles (slower) and on strict architectures (like ARM Cortex-M0!) dereferencing an unaligned `int*` triggers a **HardFault crash**!

### 3.2 `struct` vs `union` & Endianness Check
- **`struct`:** Each member gets its own separate offset; `sizeof(struct) >= sum of members`.
- **`union`:** All members **share the exact same starting memory address**; `sizeof(union) == max member size` (rounded to alignment).

#### Store `0x12345678` at address `0x1000`:
- **Little-Endian (x86, ARM default, RISC-V):** Least Significant Byte (`0x78`) at **lowest** address:
  `[0x1000]=0x78, [0x1001]=0x56, [0x1002]=0x34, [0x1003]=0x12`
- **Big-Endian (Network Byte Order — TCP/IP):** Most Significant Byte (`0x12`) at **lowest** address:
  `[0x1000]=0x12, [0x1001]=0x34, [0x1002]=0x56, [0x1003]=0x78`

```c
#include <stdint.h>
#include <stdbool.h>

bool is_little_endian(void) {
    uint32_t x = 1U;
    return (*(uint8_t *)&x) == 1U;
}

uint32_t swap_endian_32(uint32_t v) {
    return ((v & 0x000000FFU) << 24) |
           ((v & 0x0000FF00U) << 8)  |
           ((v & 0x00FF0000U) >> 8)  |
           ((v & 0xFF000000U) >> 24);
}
```

---

## PART 4: Complete Bit Manipulation Cheat Sheet (Write Using `uint32_t` + `1U`!)
> **CRITICAL C TRAP:** Never write `1 << 31` on a signed 32-bit `int` — shifting into the sign bit of a signed `int` is **Undefined Behavior** in C! Always use unsigned `1U << k` or `UINT32_C(1) << k`!

```c
// 1. Set, Clear, Toggle, Read k-th bit (0-indexed)
#define BIT_SET(x, k)      ((x) |=  (1U << (k)))
#define BIT_CLEAR(x, k)    ((x) &= ~(1U << (k)))
#define BIT_TOGGLE(x, k)   ((x) ^=  (1U << (k)))
#define BIT_READ(x, k)     (((x) >> (k)) & 1U)

// 2. Check if x is a power of 2
bool is_power_of_two(uint32_t x) {
    return (x != 0U) && ((x & (x - 1U)) == 0U);
}

// 3. Count set bits — Brian Kernighan's O(set_bits) trick
int count_set_bits(uint32_t x) {
    int count = 0;
    while (x) {
        x &= (x - 1U); // Clears the lowest set 1-bit!
        count++;
    }
    return count;
}

// 4. Isolate rightmost set bit:  x & (~x + 1U)  [or x & -x]
// 5. Extract bits [high:low] inclusive (e.g., bits [7:4]):
uint32_t extract_bits(uint32_t x, unsigned high, unsigned low) {
    uint32_t width = high - low + 1U;
    uint32_t mask = (width == 32U) ? 0xFFFFFFFFU : ((1U << width) - 1U);
    return (x >> low) & mask;
}

// 6. Swap odd and even bits of 32-bit unsigned int in O(1)
uint32_t swap_odd_even_bits(uint32_t x) {
    return ((x & 0xAAAAAAAAU) >> 1) | ((x & 0x55555555U) << 1);
}

// 7. Reverse all 32 bits in O(1) divide-and-conquer (or simple 32-iter loop)
uint32_t reverse_bits(uint32_t x) {
    uint32_t res = 0;
    for (int i = 0; i < 32; i++) {
        res = (res << 1) | (x & 1U);
        x >>= 1;
    }
    return res;
}
```

---

## PART 5: Top 12 Tricky C Snippets Asked in MathWorks CodePair

### Snippet 1: Macro Side-Effects & Operator Precedence
```c
#define SQR(x) x * x
int a = 3;
printf("%d\n", SQR(a + 2)); // Expands to: 3 + 2 * 3 + 2 = 3 + 6 + 2 = 11 (NOT 25!)

#define SAFE_SQR(x) ((x) * (x))
int b = 3;
printf("%d\n", SAFE_SQR(b++)); // UNDEFINED BEHAVIOR! Expands to ((b++) * (b++))!
// Fix: Use `static inline int sqr(int x) { return x * x; }` -> type-safe & single eval!
```

### Snippet 2: Returning Address of Local Stack Variable (Dangling Pointer)
```c
char* get_greeting(void) {
    char buf[] = "Hello MathWorks"; // Allocated on STACK (copied from .rodata)
    return buf;                     // BUG! Stack frame destroyed on return -> Dangling ptr!
}
// Fix 1: `const char* get_greeting(void) { return "Hello MathWorks"; }` (.rodata lifetime)
// Fix 2: Pass caller-allocated buffer + size: `void get_greeting(char *buf, size_t n)`
```

### Snippet 3: String Literal Modification Segfault
```c
char *s1 = "MathWorks"; // Points directly to read-only `.rodata`!
char s2[] = "MathWorks"; // Copies 10 bytes (incl '\0') onto writable Stack!
s1[0] = 'm'; // CRASH (Segmentation Fault / Bus Fault)!
s2[0] = 'm'; // Valid!
```

### Snippet 4: `sizeof` Array Decay Trap
```c
void check(int arr[10]) {
    printf("%zu\n", sizeof(arr)); // Prints 8 on 64-bit (4 on 32-bit)! `arr` decayed to `int *`!
}
int main(void) {
    int a[10];
    printf("%zu\n", sizeof(a));   // Prints 40 (10 * 4 bytes)
    check(a);
}
```

### Snippet 5: Signed vs Unsigned Comparison Disaster (SUPER COMMON!)
```c
int x = -1;
unsigned int y = 1U;
if (x < y)
    printf("Less\n");
else
    printf("Greater!\n"); // PRINTS "Greater!" because `x` converts to 0xFFFFFFFFU (4294967295U)!
```

### Snippet 6: Unsigned Countdown Infinite Loop
```c
// BUG: `i` is unsigned, so after 0, `i--` wraps around to UINT32_MAX >= 0 -> INFINITE LOOP!
for (uint32_t i = 10; i >= 0; i--) { ... }
```

### Snippet 7: Pointer Arithmetic Scaling
```c
int arr[5] = {10, 20, 30, 40, 50};
int *p = arr;
printf("%d\n", *(p + 2));             // 30 (advances by 2 * sizeof(int) = 8 bytes!)
printf("%d\n", *(int *)((char *)p + 4)); // 20 (advances by 4 raw bytes = 1 int!)
printf("%td\n", &arr[4] - &arr[1]);   // 3 (pointer subtraction divides byte diff by sizeof(int)!)
```

### Snippet 8: `&arr` vs `arr` Pointer Type Difference
```c
int arr[5] = {1, 2, 3, 4, 5};
// `arr + 1`   advances by sizeof(int) = 4 bytes -> points to arr[1]
// `&arr + 1`  advances by sizeof(arr) = 20 bytes -> points ONE PAST the entire array!
int *ptr = (int *)(&arr + 1);
printf("%d, %d\n", *(arr + 1), *(ptr - 1)); // Prints: 2, 5
```

### Snippet 9: Array of Pointers vs Pointer to Array vs Function Pointer
```c
int *a[10];            // Array of 10 pointers to int
int (*b)[10];          // Single pointer to an array of 10 ints
int (*fn)(int, float); // Pointer to a function taking (int, float) and returning int
```

### Snippet 10: Memory Leak on `realloc` Failure
```c
// BAD: If realloc returns NULL, original `ptr` address is overwritten -> MEMORY LEAK!
ptr = realloc(ptr, new_size);

// GOOD:
void *tmp = realloc(ptr, new_size);
if (tmp != NULL) {
    ptr = tmp;
} else {
    // `ptr` is still valid; handle out-of-memory cleanly or free(ptr)
}
```

### Snippet 11: Short-Circuit + `sizeof` Unevaluated Expression
```c
int i = 5;
size_t s = sizeof(i++); // `sizeof` is evaluated at COMPILE TIME! `i++` NEVER executes!
printf("i = %d\n", i);  // Prints: i = 5 (NOT 6!)
```

### Snippet 12: Struct Bit-Fields Sign Trap
```c
struct Flags {
    int ready : 1;          // BUG! 1-bit SIGNED int holds values {0, -1}, NOT {0, 1}!
    unsigned int valid : 1; // GOOD: holds {0, 1}
};
```

---

## PART 6: Three Must-Know Low-Level C Implementations

### 6.1 ISR-Safe Ring Buffer (Circular Queue) — Embedded Classic!
Single-Producer (ISR) / Single-Consumer (Main Loop) ring buffer using power-of-2 size:
```c
#include <stdint.h>
#include <stdbool.h>

#define RB_SIZE 64U // Must be power of 2 so `& (RB_SIZE - 1U)` replaces slow `%`!

typedef struct {
    uint8_t buf[RB_SIZE];
    volatile uint32_t head; // Written ONLY by Producer (e.g. UART RX ISR)
    volatile uint32_t tail; // Written ONLY by Consumer (e.g. main loop)
} RingBuffer;

void rb_init(RingBuffer *rb) {
    rb->head = 0U;
    rb->tail = 0U;
}

bool rb_is_empty(const RingBuffer *rb) {
    return rb->head == rb->tail;
}

bool rb_is_full(const RingBuffer *rb) {
    return ((rb->head + 1U) & (RB_SIZE - 1U)) == rb->tail;
}

bool rb_push(RingBuffer *rb, uint8_t data) {
    uint32_t next_head = (rb->head + 1U) & (RB_SIZE - 1U);
    if (next_head == rb->tail) {
        return false; // Buffer full (drop or flag overrun)
    }
    rb->buf[rb->head] = data;
    // Note: On multicore/weakly-ordered ARM, add a data memory barrier (__DMB()) here!
    rb->head = next_head;
    return true;
}

bool rb_pop(RingBuffer *rb, uint8_t *out) {
    if (rb->head == rb->tail) {
        return false; // Buffer empty
    }
    *out = rb->buf[rb->tail];
    rb->tail = (rb->tail + 1U) & (RB_SIZE - 1U);
    return true;
}
```

### 6.2 Custom `memmove` (Safe Overlapping Copy vs `memcpy`)
```c
#include <stddef.h>
#include <stdint.h>

void *my_memmove(void *dest, const void *src, size_t n) {
    uint8_t *d = (uint8_t *)dest;
    const uint8_t *s = (const uint8_t *)src;
    if (d == s || n == 0) return dest;

    // If `dest` lies inside `[src, src + n)`, copying forward overwrites unread bytes!
    if (d > s && d < s + n) {
        for (size_t i = n; i > 0; i--) {
            d[i - 1] = s[i - 1]; // Copy BACKWARD!
        }
    } else {
        for (size_t i = 0; i < n; i++) {
            d[i] = s[i];         // Copy FORWARD!
        }
    }
    return dest;
}
```

### 6.3 Custom `aligned_malloc` & `aligned_free` (DMA / SIMD Buffer Favorite!)
```c
#include <stdlib.h>
#include <stdint.h>

// alignment must be a power of 2 (e.g., 16, 32, 64 bytes for cache line / DMA)
void *aligned_malloc(size_t size, size_t alignment) {
    size_t offset = (alignment - 1) + sizeof(void *);
    void *raw = malloc(size + offset);
    if (!raw) return NULL;

    // Advance past space for storing original `raw` pointer, then round down to alignment
    uintptr_t aligned = ((uintptr_t)raw + offset) & ~(uintptr_t)(alignment - 1);
    ((void **)aligned)[-1] = raw; // Store `raw` right behind returned aligned pointer!
    return (void *)aligned;
}

void aligned_free(void *aligned_ptr) {
    if (aligned_ptr) {
        free(((void **)aligned_ptr)[-1]);
    }
}
```

---

## PART 7: Your Secret Weapon — Rust vs Embedded C (60-Second Answer)
Since **Rust** is on your resume (`Mnemo`), if an interviewer asks *"Why do people talk about Rust for embedded systems compared to C?"*, give this crisp answer:
1. **Compile-time memory safety with zero GC:** Ownership + borrow checker (`&T` many readers XOR `&mut T` single writer) eliminates dangling pointers, double-free, and use-after-free at compile time with zero runtime overhead (`#![no_std]` runs on bare-metal Cortex-M!).
2. **Fearless concurrency:** `Send` and `Sync` traits prevent data races across threads/ISRs at compile time.
3. **Explicit unsafe boundaries:** Hardware register MMIO (`read_volatile`/`write_volatile`) and FFI are isolated inside small auditable `unsafe {}` blocks rather than polluting the whole codebase.
4. **Why C still dominates (and why MathWorks Embedded Coder / Polyspace matter):** Decades of certified ISO 26262 / DO-178C toolchains, MISRA-C compliance, vendor HALs, and formal verifiers like Polyspace make C the backbone of automotive/aerospace production code today.
