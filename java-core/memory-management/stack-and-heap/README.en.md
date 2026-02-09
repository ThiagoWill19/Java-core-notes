🇺🇸 English | [🇧🇷 Português](README.pt-br.md)

# Stack vs Heap in Java: understanding memory beyond “it works”

When talking about Java, **stack** and **heap** come up all the time — in interviews, production issues, performance discussions, and GC topics.  
Even so, many developers use these concepts without truly understanding **how memory is organized** and **why it matters**.

---

## 📌 Quick overview

- **Stack** → execution memory, per thread
- **Heap** → object memory, shared
- **References** → the bridge between stack and heap

Understanding this helps avoid subtle bugs and leads to better design decisions.

---

## 🧠 What is the Stack?

The stack is a memory region **reserved for storing local data such as primitive values and object references**. Using a LIFO structure (Last In, First Out), the stack grows and shrinks as methods are called and returned.

Main characteristics:
- Each thread has its own stack
- LIFO structure (Last In, First Out)
- Stores:
  - local variables
  - method parameters
  - object references
- Automatic allocation and deallocation
- Very fast

Example:

```java
void method() {
    int x = 10;
}
```

In this case:
- `x` is a local variable
- it exists only during the method execution
- it is automatically removed at the end

---

## 🧠 What is the Heap?

The heap is the memory region where objects live. **An object remains in the heap as long as there is an accessible reference pointing to it**. An object may have multiple references pointing to it. When an object is no longer referenced, it becomes eligible for the Garbage Collector to reclaim its memory.

Main characteristics:
- Shared across all threads
- Stores object instances and arrays
- Managed by the Garbage Collector
- Object lifetime is non-deterministic

Example:

```java
Person p = new Person();
```

Here:
- the `Person` object is created in the **heap**
- the variable `p` is just a **reference**

---

## 🔗 Stack and Heap together: the role of references

This is a **fundamental point**:

```java
Person p = new Person();
```

- `p` → reference stored on the **stack**
- `new Person()` → object created in the **heap**

The stack **never stores the object itself**, only the reference to its location in the heap.

This detail explains:
- how GC works
- parameter passing
- object aliasing

---

## ⚖️ Direct comparison

| Stack | Heap |
|------|------|
| Per thread | Shared |
| Local variables | Objects |
| Short-lived | Indefinite lifetime |
| Very fast | More expensive |
| No GC | Managed by GC |

---

- Objects live in the **heap**
- The stack is cleaned automatically
- `StackOverflowError` occurs due to **excessive recursive calls**
- `OutOfMemoryError` usually involves the **heap**

---

## 🚨 StackOverflowError vs OutOfMemoryError

### StackOverflowError
- Excessive call stack growth
- Unbounded recursion
- Stack size too small

### OutOfMemoryError
- Heap exhaustion
- Object retention
- Memory leaks

They are **different problems**, with different causes.

---

## 🎯 Why this matters in practice

- Writing more predictable code
- Analyzing performance issues
- Reading logs and stack traces
- Understanding garbage collection
- Concurrency and thread safety

This is the foundation for understanding:
- object lifecycle
- weak references
- escape analysis
- JVM tuning

---

>> by: Thiago Pompeu
