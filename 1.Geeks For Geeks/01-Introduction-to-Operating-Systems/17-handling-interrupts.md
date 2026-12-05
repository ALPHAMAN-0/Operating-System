# 1.17 Handling Interrupts

> **In one line:** The CPU saves its work, finds the handler in the **Interrupt Vector Table (IVT)**, runs it, then restores its work.

## Simple idea

You are reading a book when the phone rings.
You put in a bookmark (save), answer the call (the handler), then go back to the same page (restore).

## Handling an interrupt

1. **Detect**: the CPU checks for interrupts at the end of each instruction.
2. **Acknowledge**: it tells the device "I heard you".
3. **Save**: it saves the program counter and the registers.
4. **Find**: it looks up the ISR address in the IVT (on x86 it is called the Interrupt Descriptor Table).
5. **Run** the ISR in kernel mode.
6. **Restore** the saved state and **return** to the program.

## Handling several devices

- **Polling**: the CPU checks each device in a fixed order. It is simple but wastes time.
- **Vectored interrupts**: the device sends its own code, the **interrupt vector**, so the CPU jumps straight to its ISR.
- **Nesting with priorities**: during an ISR, only higher-priority devices may interrupt. The current priority sits in the **Processor Status (PS) register**.
- **Daisy chaining**: devices stand in a line; the one closest to the CPU has the highest priority.
- **Interrupt priority schemes**: fixed priority, dynamic priority, vectored, priority masking (block lower ones), round-robin (equal ones take turns).

## Interrupt latency

**Interrupt latency** is the delay from the interrupt to the start of its ISR.

```text
Interrupt Latency = time to finish the current instruction (or interrupts-off part)
                    + time to save the context + time to find the ISR
```

Example: 6 microseconds left with interrupts off + 1.5 to save + 0.5 to find = **8 microseconds**. A device that needs service within 5 microseconds would lose data.

## Triggering methods

- **Level-triggered**: the line stays active until the device is served. If it is not cleared, the interrupt repeats.
- **Edge-triggered**: a quick change (a rising or falling edge) is caught by a latch. A short pulse could be missed without it.

## Interrupts vs polling

| Point | Interrupts | Polling |
|---|---|---|
| Who acts | The device tells the CPU | The CPU keeps asking the device |
| CPU time | Free until the event | Wasted on checks |
| Best when events are | Rare | Very frequent |

Benefits of interrupts: quick reaction, no busy waiting (the CPU can rest), and the timer interrupt makes multitasking possible.

## Remember for exams

- Save the context, look up the IVT, run the ISR, restore, return.

---

Source: [Interrupt In Operating System](https://www.geeksforgeeks.org/operating-systems/interrupts/), [Multitasking Operating System](https://www.geeksforgeeks.org/operating-systems/multitasking-operating-system/), [Time Sharing Operating System](https://www.geeksforgeeks.org/operating-systems/time-sharing-operating-system/)

Previous: [1.16 Interrupts and Their Types](16-interrupts.md) | [Chapter 1 home](README.md) | Next: [1.18 Booting: What Happens When You Turn On the Computer](18-booting.md)
