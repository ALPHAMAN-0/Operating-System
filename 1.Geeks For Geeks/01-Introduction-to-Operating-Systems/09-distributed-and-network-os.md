# 1.9 Distributed and Network Operating Systems

> **In one line:** A **distributed operating system** makes many networked computers look like one; a **network operating system (NOS)** lets separate computers share a server.

## Simple idea

Distributed OS: a company has offices in many cities, but you call one number and never know which office answers.
Network OS: shops in a mall each run themselves, but they borrow from one shared storeroom.

## Distributed operating system

- Its computers (**nodes**) each have their own CPU and memory. There is no shared memory and no common clock; nodes talk only by messages.
- Main benefit: **remote access**. You use files and programs on other machines as if they were your own.
- Parts: workstations, terminals, a file server, a database (DB) server, compute nodes and the network.
- Models: client-server, peer-to-peer (P2P), middleware, three-tier and N-tier. Middleware hides the network and offers **remote procedure calls (RPC)** (run a function on another machine). It joins **heterogeneous** (different) systems.
- Three-tier means a **presentation tier** (screens), a **logic tier** (app servers) and a **data tier** (databases).
- Uses: **cloud computing platforms** (AWS, Azure, GCP), IoT, distributed databases, CDNs, HPC and **distributed file systems** (HDFS, GFS, CephFS). Examples: LOCUS, MICROS, Amoeba, Mach.
- Good: one failure does not stop the rest; easy to grow. Bad: a network failure stops it; no standard way to build it; costly.
- Design issues: network delays, no common clock (event order is unclear), control spread over nodes, and security. An attacker may pretend to be a real user (**masquerading**); defences are passwords, **One-Time Passwords (OTP)** and encryption.

## Network operating system

- A **network OS** runs on a server. It manages users, groups, security, and shared files and printers.
- Each computer keeps its own OS, and users know which machine holds what. So a NOS is **loosely coupled**.
- Good: central control and easy growth. Bad: costly servers, and everything depends on the server.
- Examples: Windows Server, UNIX, Linux, Mac OS X Server, Novell NetWare.

## Network OS vs distributed OS

| Point | Network OS | Distributed OS |
|---|---|---|
| Goal | Share resources between separate computers | Make many computers look like one |
| User's view | Users see where things are | The location is hidden |
| OS on each node | Its own, maybe different, OS | The same distributed OS everywhere |
| Fault tolerance | The server is a single point of failure | High: work moves to other nodes |
| Examples | Windows Server, Novell NetWare | LOCUS, Amoeba, Mach |

## Remember for exams

- **Distributed OS** = many computers, one system image, no shared memory, no common clock.

---

Source: [What is a Distributed Operating System?](https://www.geeksforgeeks.org/operating-systems/what-is-a-distributed-operating-system/), [Types of Operating Systems](https://www.geeksforgeeks.org/operating-systems/types-of-operating-systems/), [Need and Functions of Operating Systems](https://www.geeksforgeeks.org/operating-systems/need-and-functions-of-operating-systems/)

Previous: [1.8 Multiprocessing and Multiprocessors](08-multiprocessing-and-multiprocessors.md) | [Chapter 1 home](README.md) | Next: [1.10 Real-Time Systems and RTOS](10-real-time-systems-and-rtos.md)
