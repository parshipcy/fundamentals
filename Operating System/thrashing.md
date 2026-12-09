# **Thrashing**

## 1. What is thrashing?

First, remember:

- A **page** is a fixed-size part of a process.
- A **frame** is a fixed-size block of physical RAM that stores a page.
- A **page fault** occurs when a process accesses a page that is not currently in RAM.

**Thrashing** occurs when a process does not have enough frames to store all the pages it is actively using.

As a result, the system repeatedly replaces pages that are needed again immediately.

The system spends more time handling page faults than executing processes. This is called thrashing.

### **Simple example**

Suppose a process needs 4 pages repeatedly:

```
Process P1 needs:

P1 = {P1, P2, P3, P4}

But RAM has only 3 frames:

+--------+
| P1     |
+--------+
| P2     |
+--------+
| P3     |
+--------+
```

Now the process requests P4.

1. P4 is not in RAM, so a page fault occurs.
2. The OS removes P3 and loads P4.
3. The process requests P3 again.
4. Another page fault occurs.
5. The OS removes another page and loads P3.

This continues repeatedly.

```
P1 → P2 → P3 → P4 → P3 → P4 → P2
          ↓
     Page faults
          ↓
  Repeated replacement
          ↓
       THRASHING
```

**Remember:** Thrashing = Excessive page faults + excessive page replacement.

## 2. Understanding the two RAM situations

Your handwritten notes compare two situations.

**Situation 1:**

Two processes, each having 3 pages in RAM.

```
             RAM
       +-------------+
       | P1-1        |
       +-------------+
       | P1-2        |
       +-------------+
       | P1-3        |
       +-------------+
       | P2-1        |
       +-------------+
       | P2-2        |
       +-------------+
       | P2-3        |
       +-------------+

       P1 requests P1-4
```

**Situation 2:**

Six different processes have only one page each in RAM.

```
             RAM
       +-------------+
       | P1-1        |
       +-------------+
       | P2-1        |
       +-------------+
       | P3-1        |
       +-------------+
       | P4-1        |
       +-------------+
       | P5-1        |
       +-------------+
       | P6-1        |
       +-------------+
```

Suppose each process needs multiple pages actively.

In situation 2, each process has very few frames. Therefore, they are more likely to experience repeated page faults.

**Situation 2 can have more page faults.**

## 3. Causes of thrashing

Understand the complete sequence.

```
1. Initially, CPU utilization is LOW
                   |
                   v
2. OS increases degree of multiprogramming
                   |
                   v
3. More processes enter RAM
                   |
                   v
4. Each process gets fewer frames
                   |
                   v
5. Processes experience more page faults
                   |
                   v
6. Other processes' pages get replaced
                   |
                   v
7. Those processes also need their pages again
                   |
                   v
8. CPU spends more time handling page faults
                   |
                   v
9. CPU utilization decreases further
                   |
                   v
             THRASHING
```

### **Understand the degree of multiprogramming**

It means the number of processes present in memory at a particular time.

Example:

- 2 processes share 10 available frames.
- Now 5 processes share the same 10 frames.

As more processes compete for frames, some processes may not get enough frames for their active pages.

### **Why does CPU utilization decrease?**

Because the CPU spends too much time waiting for pages to be loaded and handling page faults instead of executing instructions.

The CPU scheduler may mistakenly increase the degree of multiprogramming to improve CPU utilization, making the problem worse.

**Main causes to remember:**

1. Increase in degree of multiprogramming.
2. Global page replacement algorithm, which replaces pages without considering process ownership.
3. Insufficient frames for a process.
4. Replacement of other processes' useful pages.

## 4. How to avoid thrashing?

### **A. Working Set Model**

First understand the concept of locality.

**Locality:** A program tends to access a particular group of pages repeatedly during a particular period of execution.

Example: A program is executing a loop.

```
Program:

Page 1 → Loop instructions
Page 2 → Loop data
Page 3 → Variables
Page 4 → Other functions
```

While executing the loop, the program repeatedly uses pages 1, 2 and 3.

These pages form its current locality.

**Working Set Model:** Allocate enough frames to a process to accommodate its currently active pages (current locality).

Diagram:

```
       PROCESS P1

      Current locality
      +------------+
      | Page 1     |
      | Page 2     |
      | Page 3     |
      +------------+
             |
             v
     Allocate 3 frames
             |
             v
       +----------+
       | Frame 1  | Page 1
       +----------+
       | Frame 2  | Page 2
       +----------+
       | Frame 3  | Page 3
       +----------+
             |
             v
   Fewer repeated page faults
             |
             v
      Avoid thrashing
```

**Important:**

- Enough frames for current locality → Thrashing can be avoided.
- Fewer frames than the current locality requires → Thrashing may occur.

The working set is based on the Locality Model.

### **B. Page Fault Frequency (PFF)**

This technique controls the page fault rate of a process.

**Page Fault Frequency:** The rate at which page faults occur during execution.

For example:

- 10 page faults in 1 second = High page fault rate.
- 1 page fault in 10 seconds = Low page fault rate.

We establish two limits:

1. Upper bound
2. Lower bound

**Diagram:**

```
Page fault rate
      |
 HIGH |\
      | \
      |  \       ← Above upper bound
      |---\---------------- Upper bound
      |    \
      |     \
      |------\-------------- Lower bound
      |       \
 LOW  |        \____________
      |
      +--------------------------> Number of frames
```

Generally, as the number of allocated frames increases, the page fault rate decreases.

**Rules of PFF:**

| Condition                               | Action                    |
| --------------------------------------- | ------------------------- |
| Page fault rate exceeds upper bound     | Allocate another frame    |
| Page fault rate falls below lower bound | Remove a frame            |
| Rate stays between bounds               | Keep allocation unchanged |

### **Easy example**

Suppose:

```
Upper bound = 10 page faults/second
Lower bound = 3 page faults/second
```

Case 1:

```
Page fault rate = 15

15 > 10

Action: Give more frames.
```

Case 2:

```
Page fault rate = 2

2 < 3

Action: Remove a frame.
```

Case 3:

```
Page fault rate = 6

3 < 6 < 10

Action: Keep the same frames.
```

**Purpose:** Maintain a reasonable page fault rate and prevent thrashing.

## 5. Working Set Model vs Page Fault Frequency

| Working Set Model                            | Page Fault Frequency                   |
| -------------------------------------------- | -------------------------------------- |
| Based on locality                            | Based on page fault rate               |
| Tracks active pages                          | Tracks page faults                     |
| Allocates enough frames for current locality | Adjusts frames according to fault rate |
| Prevents insufficient frame allocation       | Controls page fault frequency          |
