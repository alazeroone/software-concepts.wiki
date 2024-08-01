### [Paging](./Operating-Systems/Memory-Management/Paging)

Paging is a memory management scheme that eliminates the need for contiguous allocation of physical memory, thus minimizing fragmentation and utilizing memory efficiently.

#### Key Concepts

1. **Pages and Frames**:
   - **Pages**: Fixed-size blocks of virtual memory.
   - **Frames**: Fixed-size blocks of physical memory.

2. **Page Table**:
   - **Definition**: A data structure used by the operating system to keep track of the mapping between virtual pages and physical frames.
   - **Entry**: Each entry in the page table stores the corresponding frame number and additional status bits (e.g., valid/invalid, dirty bit).

3. **Page Fault**:
   - **Definition**: An event that occurs when a process tries to access a page that is not currently mapped to physical memory.
   - **Handling**: The operating system must fetch the page from secondary storage (disk) and update the page table.

#### Page Replacement Algorithms

1. **FIFO (First-In-First-Out)**:
   - **Definition**: Replaces the oldest page in memory.
   - **Pros**: Simple to implement.
   - **Cons**: May replace frequently used pages.

2. **LRU (Least Recently Used)**:
   - **Definition**: Replaces the page that has not been used for the longest period.
   - **Pros**: Reduces the chance of replacing frequently used pages.
   - **Cons**: More complex and requires additional hardware support.

3. **Optimal**:
   - **Definition**: Replaces the page that will not be used for the longest period in the future (theoretical).
   - **Pros**: Provides the best performance.
   - **Cons**: Not implementable in practice, as it requires future knowledge.

#### Example of Paging

**Address Translation**:
```text
Virtual Address: 0x1234ABCD
Page Number: 0x1234
Offset: 0xABCD

Page Table:
Virtual Page  Physical Frame
0x1234        0x5678

Physical Address: 0x5678ABCD
```

**Handling a Page Fault**:
1. Process requests a page.
2. Page fault occurs if the page is not in memory.
3. The operating system locates the page on disk.
4. The page is loaded into a free frame in memory.
5. The page table is updated.
6. The process continues execution.

---

Paging is a crucial technique in modern operating systems for managing memory efficiently. By breaking memory into pages and frames, paging minimizes fragmentation and allows processes to utilize physical memory more effectively.