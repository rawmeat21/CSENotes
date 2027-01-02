
```c
#include <stdio.h>  
#include <stdlib.h>  
#include <stdint.h>  
  
struct demo{  
  uint16_t x;  
  uint8_t  y;  
  uint16_t z;  
};  
  
int main() {  
  struct demo *s1=(struct demo*)malloc(sizeof(struct demo));  
  s1->x=5;  
  printf("size of x in bytes:%zu\n",sizeof(s1->x));  
  s1->y=2;  
  printf("size of x in bytes:%zu\n",sizeof(s1->y));  
  s1->z=7;  
  printf("size of x in bytes:%zu\n",sizeof(s1->z));  
  
  printf("size of struct in bytes:%zu",sizeof(struct demo));  
  
  return 0;  
}
```

Output:

![](../assets/Pasted%20image%2020270101190304.png)

The expected size is 5 bytes, but the real size is 6 bytes. Why?

## **Natural Alignment**

Alignment refers to the requirement that data be stored at memory addresses that are multiples of their size. 

For example, a variable of type `uint16_t` (2-byte type) should ideally start at an even memory address which will be a multiple of their size. 

This is achieved using struct padding.

## **Structure Padding**

Padding is extra unused space (unused bytes) added by the compiler between structure members to ensure proper alignment of structure members in the memory.


The question is why do we even need all this?

## **Memory Access Granularity**

Your computer’s processor does not read from and write to memory in byte-sized chunks. Instead, it accesses memory in two, four, eight, 16 or even 32-byte chunks depending on the system architecture i.e 32 bit or 64 bit systems. 

We call the size in which a processor accesses memory its _memory access granularity_.

![](../assets/Pasted%20image%2020270101190828.png)

General programmers see memory as an array of single bytes.

![](../assets/Pasted%20image%2020270101190838.png)

Processors see memory as word sized chunks.


So, aligning data ensures that the processor can fetch the required data in the **fewest number of memory accesses**, improving performance and sometimes avoiding issues with certain processors that don’t handle unaligned accesses well.

This is explained with the following example:

We want to - **_first read four bytes from address 0 into the processor’s register. Then read four bytes from address 1 into the same register._**

![](../assets/Pasted%20image%2020270101191432.png)

How many memory accesses are required?

If you think that a total of 8 operations will be required, you would be right, but not really. This is because you have assumed that the CPU will fetch 1 byte at a time, ie, it has 1 byte granularity. 

Let's look at 2 other cases:

**Granularity = 2:**

![](../assets/Pasted%20image%2020270101192655.png)

To get bytes 0-3, 2 memory accesses are needed (just count the number of chunks).

To get bytes 1-4, 3 memory accesses are needed. 

Total = 5

**Granularity = 4:**

![](../assets/Pasted%20image%2020270101192848.png)

To get bytes 0-3, 1 memory accesse is needed.

To get bytes 1-4, 2 memory accesses are needed. 

Total = 3

Note: In a 4-byte granularity processor 0,4,8… are aligned addresses whereas 1,2,5… are unaligned address.


## **Relation Between Granularity And Alignment**

Granularity -> Tells us how the CPU fetches the memory i.e. in 4-byte chunks etc.

Alignment -> Tells us where the data should be stored so the CPU can fetch it efficiently.

If these two match, there will be a faster memory access.

![](../assets/Pasted%20image%2020270101193036.png)

This is how processors handle unaligned memory access.

The above is a tedious task, so a lot of earlier processors didn’t like being given to start from an unaligned address. 

So, what the modern-day compiler does is, it performs padding in our struct to ensure that the variables would reside at suitable addresses, so that our work is done in minimal memory accesses. 

(Now few processors do allow us to keep our memory addresses unaligned using various methods but for now let us consider the ideal case).


So alignment & padding are done in such a way by the compiler that if we have a variable of datatype `uint32_t` it must start at an address which is a multiple of 4 so that it is properly aligned to the 4 byte boundary, and in the case of a variable of datatype `uint64_t` it must start at an address which is a multiple of 8 as 64 bits is 8 bytes , so as it is properly aligned to the 8 byte boundary.

By byte boundary, it is meant the variable must start at an address which is a multiple of 4 or 8 depending on the byte size of the datatype.

By this concept, on any processor no matter it’s granularity, we can get the optimal memory accesses, hence taking maximum advantage of the underlying hardware architecture.

By aligning data according to the processor’s granularity, the compiler ensures efficient memory access and optimal performance.


## Padding and alignment in code

```c
#include <stdio.h>  
#include <stdlib.h>  
#include <stdint.h>  
  
struct demo{  
  uint8_t x;  
  uint32_t  y;  
  uint8_t z;  
};  
  
int main() {  
  struct demo *s1=(struct demo*)malloc(sizeof(struct demo));  
  s1->x=5;  
  printf("size of x in bytes:%zu\n",sizeof(s1->x));  
  s1->y=2;  
  printf("size of x in bytes:%zu\n",sizeof(s1->y));  
  s1->z=7;  
  printf("size of x in bytes:%zu\n",sizeof(s1->z));  
  
  printf("size of struct in bytes:%zu",sizeof(struct demo));  
  
  return 0;  
}
```

![](../assets/Pasted%20image%2020270101193528.png)

Behind the scenes, this looks like:

![](../assets/Pasted%20image%2020270101193551.png)

(The last padding has size 3, not 4)

The alignment of a struct in C is based on the alignment requirement of its largest member. 

After uint8_t which is of 1 byte, we are at an unaligned memory address for an uint32_t datatype, so we perform padding or add 3 padded bytes to ensure uint32_t starts at an aligned offset and it is aligned to the 4-byte boundary. Similarly, then we add char which is of 1-byte uint8_t.

source: https://medium.com/@haadimdwork/c-struct-padding-and-alignment-85b2011d1f5a

