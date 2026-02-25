🇺🇸 English | [🇧🇷 Português](README.pt-br.md)

# Garbage Collector in Java: understanding how the JVM manages memory

Java's Garbage Collector (GC) is an automatic memory management mechanism. It removes the need for developers to manually allocate and free memory. Its job is to keep enough available memory for the application to run safely, but under the hood that requires several non-trivial strategies.

Before diving deeper, it helps to remember the problem of manual memory management. In languages such as C and C++, developers control memory directly with mechanisms like `malloc/free` (C) or `new/delete` (C++). That control can provide high performance, but also increases the risk of memory leaks, dangling pointers, and instability.

In Java, GC handles that work automatically, reducing low-level memory errors and increasing productivity and code safety through dynamic allocation and cleanup.

## Let's go a bit deeper

Java has multiple runtime memory regions. The two most discussed are **stack** and **heap**. For garbage collection, the most relevant one is the **heap**. If you want a complete view of stack and heap, I covered it here: [Stack vs Heap in Java: understanding memory beyond "it works"](/java-core/memory-management/stack-and-heap/README.en.md).

Whenever you create an object in Java, it is allocated in the heap. Since heap memory is finite, the JVM must reclaim memory from objects that are no longer needed.

As long as an object is reachable through a reference, it is considered alive. When it loses reachability, it becomes eligible for GC.

Keeping unreachable structures in memory would eventually exhaust the heap, so GC runs periodically to identify and reclaim unreachable objects. This helps avoid `OutOfMemoryError` caused by unnecessary memory retention.

## How does GC know whether an object is still referenced?

The JVM starts from **GC Roots**, which are the initial references used to discover reachable objects. Everything reachable from these roots is considered alive; what is not reachable becomes garbage.

Common root categories:
- local variables on stacks
- method parameters
- static fields
- JNI references
- active threads

At a high level, GC repeatedly performs reachability analysis and reclaims objects that are no longer reachable.

## Heap areas

For efficiency, the heap is usually divided into two main logical areas:

- **Young Generation** (`Eden`, `Survivor S0/S1`) for new objects
- **Old Generation** for long-lived objects

Objects are usually created in Eden first. If they survive enough GC cycles, they are promoted to Old Generation.

Most objects die young (the **generational hypothesis**). Because of that, the JVM collects Young Generation more frequently, where collection tends to be faster and cheaper.

Objects that survive multiple young-generation cycles are promoted to Old Generation, where collections are less frequent but typically more expensive.

## Minor GC and Full GC

**Minor GC** runs only in Young Generation and happens more often.

**Full GC** involves the whole heap (Young + Old). It is much less frequent, usually when Old Generation is close to capacity. It also tends to be significantly more expensive. Frequent Full GC is usually a sign of design or tuning issues.

> During some collection phases, the JVM may pause application threads to keep reachability analysis consistent (Stop-The-World). In low-latency systems this can cause noticeable response-time spikes.

## GC collectors

Java provides different collectors, each optimized for specific priorities:

- **Serial GC** - simplest collector
- **Parallel GC** - throughput-oriented
- **G1 GC** - current default in modern JVMs
- **ZGC** - extremely low-latency focus

---
> *GC improves productivity, but it does not eliminate poor design choices. Structures that keep unnecessary references can still cause memory retention.*

> by: Thiago Pompeu
