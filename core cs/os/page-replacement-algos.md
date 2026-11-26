# Page Replacement Algorithms

## 1. What is Page Replacement?

First, understand two terms:

**Page:** A small fixed-size block of a process stored in virtual memory.

**Frame:** A fixed-size block in physical RAM where a page is loaded. One page occupies one frame.

**Page Fault:** When a process tries to access a page that is not currently present in RAM, a page fault occurs. The OS must bring that page from secondary storage (swap space) into RAM.

```
         PROCESS
            |
            v
      Requests Page 5
            |
            v
     Is Page 5 in RAM?
        /         \
      YES          NO
       |            |
       v            v
   Page Hit     Page Fault
                    |
                    v
             OS loads page
              from disk
                    |
                    v
               Free frame?
                /      \
              YES       NO
               |         |
               v         v
             Load    Page Replacement
                     Algorithm selects
                     a page to remove
```

**Important:**

- If a free frame is available, the OS simply loads the required page.
- If all frames are occupied, the OS must remove an existing page and bring in the new page.
- The algorithm that decides which page to remove is called a **Page Replacement Algorithm**.

**Main objective: Minimize the number of page faults.**

## 2. Types of Page Replacement Algorithms

There are four main types:

1. FIFO (First In First Out)
2. Optimal Page Replacement
3. LRU (Least Recently Used)
4. Counting-Based Page Replacement (LFU and MFU)

## 3. FIFO (First In First Out)

**Definition:** The page that entered RAM first will be replaced first.

Think of a queue:

- First page entered = First page removed.
- It does not matter how frequently a page is used.

### **Diagram**

```
Incoming pages:
    1 -> 2 -> 3 -> 4

3 Frames:

[ 1 ] [ 2 ] [ 3 ]

Now page 4 arrives.

Page 1 entered first, so remove it.

[ 4 ] [ 2 ] [ 3 ]
  ^
 Replaced
```

### **Example**

Suppose we have 3 frames and the reference string is:

```
7  0  1  2  0  3
```

A reference string is simply the sequence of pages requested by a process.

| Page requested | Frame 1 | Frame 2 | Frame 3 | Result |
| -------------- | ------- | ------- | ------- | ------ |
| 7              | 7       | -       | -       | Fault  |
| 0              | 7       | 0       | -       | Fault  |
| 1              | 7       | 0       | 1       | Fault  |
| 2              | 2       | 0       | 1       | Fault  |
| 0              | 2       | 0       | 1       | Hit    |
| 3              | 2       | 3       | 1       | Fault  |

**Total page faults = 5**

Notice that when page 2 arrived, page 7 was removed because it was the oldest page.

### **Advantages**

- Very easy to understand.
- Easy to implement.

### **Disadvantages**

FIFO does not always give good performance.

For example:

- An old initialization page might never be used again. Replacing it is a good decision.
- But an old page might contain a frequently used variable. Removing it can cause another page fault very soon.

Therefore, FIFO does not consider how frequently or recently a page is used.

## 4. Belady's Anomaly

**Definition:** Belady's Anomaly is a strange behaviour of FIFO where increasing the number of frames can sometimes increase the number of page faults.

Normally, we expect:

```
More frames = Fewer page faults
```

But FIFO can violate this expectation.

### **Example**

Reference string:

```
1  2  3  4  1  2  5  1  2  3  4  5
```

Using FIFO:

| Number of frames | Page faults |
| ---------------- | ----------- |
| 2                | 12          |
| 3                | 9           |
| 4                | 10          |
| 5                | 5           |
| 6                | 5           |

Important observation

When frames increase from 3 to 4, page faults also increase from 9 to 10!

This is called **Belady's Anomaly**.

### **Diagram**

```
Page
Faults
  |
12| *
  |
10|             *
  |
 9|      *
  |
 5|                  *    *
  |
  +-------------------------
     2    3    4    5    6
          Number of Frames
```

**Remember:**

- FIFO: Belady's Anomaly can occur.
- LRU: Belady's Anomaly does not occur.
- Optimal: Belady's Anomaly does not occur.

## 5. Optimal Page Replacement (OPR)

**Definition:** Replace the page that will not be used for the longest time in the future.

In simple words:

Look at future page requests and remove the page whose next use is farthest away.

### **Advantages**

1. Produces the minimum possible page faults.
2. Gives the best theoretical performance among page replacement algorithms.

### **Disadvantages**

It is almost impossible to implement practically because the OS would need to know which pages will be requested in the future.

## 6. LRU (Least Recently Used)

**Definition:** Replace the page that has not been used for the longest time in the past.

Unlike Optimal, which checks the future, LRU checks past usage.

Think of it this way:

- Recently used page = Keep it.
- Not used for a long time = Replace it.

LRU assumes that pages used recently are likely to be used again soon.

### **Diagram**

Suppose 3 frames contain:

```
[ 1 ] [ 2 ] [ 3 ]
```

The page request sequence was:

```
1 -> 2 -> 3 -> 1
```

Now page 4 arrives.

Page 1 was used recently.

Page 2 was last used before page 3 and page 1.

Therefore, page 2 is the least recently used.

```
Before:             After:

[ 1 ]               [ 1 ]
[ 2 ]               [ 4 ]
[ 3 ]               [ 3 ]
```

Page 2 gets replaced.

### **Advantages**

- Generally performs better than FIFO.
- Does not suffer from Belady's Anomaly.
- Uses past information rather than requiring future knowledge.

### **Disadvantages**

- More complex to implement than FIFO.
- Needs to track when pages are accessed.

### **Two ways to implement LRU**

**A. Counter-Based Method**

- Maintain a time field with each page table entry.
- Update its timestamp whenever the page is referenced.
- Replace the page having the smallest (oldest) timestamp.

Example:

| Page | Last used time |
| ---- | -------------- |
| 1    | 10             |
| 2    | 5              |
| 3    | 15             |

Page 2 has the smallest timestamp (5).

Therefore, replace page 2.

**B. Stack-Based Method**

Maintain a stack of page numbers.

- Most recently used page stays at the top.
- Least recently used page stays at the bottom.
- Whenever a page is accessed, remove it from its current position and push it to the top.
- Replace the bottom page when a new page needs space.

### **Diagram**

```
          TOP
           |
           3    <- Most recently used
           |
           1
           |
           2    <- Least recently used
           |
         BOTTOM
```

A **Doubly Linked List** can be used because entries may need to be removed from the middle of the stack.

## 7. Counting-Based Page Replacement

In this method, we maintain a counter for each page.

The counter stores how many times a page has been referenced.

There are two types:

### A. LFU (Least Frequently Used)

**Definition:** Replace the page that has been used the fewest number of times.

Example:

| Page | Reference count |
| ---- | --------------- |
| 1    | 10              |
| 2    | 5               |
| 3    | 2               |

Page 3 has the lowest count.

Therefore, page 3 will be replaced.

```
Page 1 -> 10 times
Page 2 ->  5 times
Page 3 ->  2 times

LFU -> Replace Page 3
```

### B. MFU (Most Frequently Used)

**Definition:** Replace the page that has been used the maximum number of times.

Example:

| Page | Reference count |
| ---- | --------------- |
| 1    | 10              |
| 2    | 5               |
| 3    | 2               |

Page 1 has the highest count.

Therefore, MFU replaces page 1.

**Logic behind MFU:** A page with a small reference count might have been brought into memory recently and may not yet have been used much. A page with a high count might have already served most of its purpose.

Neither LFU nor MFU is commonly used.

## 8. Quick Comparison Table

| Algorithm | Replacement basis       | Future knowledge needed? | Belady's anomaly       |
| --------- | ----------------------- | ------------------------ | ---------------------- |
| FIFO      | Oldest page             | No                       | Yes                    |
| Optimal   | Farthest future use     | Yes                      | No                     |
| LRU       | Least recent use        | No                       | No                     |
| LFU       | Lowest reference count  | No                       |                        |
| MFU       | Highest reference count | No                       |                        |
