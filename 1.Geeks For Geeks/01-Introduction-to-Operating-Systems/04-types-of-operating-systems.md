# 1.4 Types of Operating Systems

> **In one line:** OS types differ by how many users and programs they serve, how many CPUs they use, and how strict their timing is.

## Simple idea

A bus, a taxi and an ambulance are all vehicles, but each one fits a different job.
Operating systems come in types for the same reason.

## Types

| Type | Main idea | Examples |
|---|---|---|
| [Batch](05-batch-operating-system.md) | Similar jobs run one after another, with no user | Payroll runs, IBM z/OS |
| [Multiprogramming](06-multiprogramming.md) | Many programs in memory; the CPU switches when one waits | IBM OS/360, UNIX |
| [Multitasking / time-sharing](07-multitasking-and-time-sharing.md) | Each task or user gets a short time slice | Unix, IBM VM/CMS |
| [Multiprocessing](08-multiprocessing-and-multiprocessors.md) | Two or more CPUs share one memory | Linux, macOS |
| [Distributed](09-distributed-and-network-os.md) | Many computers look like one | LOCUS, Amoeba |
| [Network](09-distributed-and-network-os.md) | A server shares files and printers | Windows Server, Novell NetWare |
| [Real-time](10-real-time-systems-and-rtos.md) | Must answer before a deadline | VxWorks, QNX, FreeRTOS |
| Mobile | Phones and tablets: touch, battery, sensors | Android, iOS, BlackBerry OS |

## Mobile operating systems

A **mobile OS** has special features for touch screens, small batteries, wireless links and sensors such as GPS and cameras.

- Good: easy touch use, huge app stores, many links (Wi-Fi, Bluetooth, mobile data).
- Bad: short battery life, malware and phishing, and **fragmentation** (mainly Android: so many phone models that apps are hard to test on all).

## Remember for exams

- One modern OS can belong to many types at once: Linux is multitasking, multi-user, multiprocessing and network-ready.

---

Source: [Types of Operating Systems](https://www.geeksforgeeks.org/operating-systems/types-of-operating-systems/), [Need and Functions of Operating Systems](https://www.geeksforgeeks.org/operating-systems/need-and-functions-of-operating-systems/)

Previous: [1.3 History of Operating Systems](03-history-of-operating-systems.md) | [Chapter 1 home](README.md) | Next: [1.5 Batch Operating System](05-batch-operating-system.md)
