# 10.11 Quizzes and Practice Links

GfG practice comes in two kinds: topic-wise MCQ quizzes and GATE previous-year questions (PYQs).

- Operating systems is about 10-12% of the GATE CSE paper. From GATE 2021 to GATE 2025, OS gave about 9-12 marks (3-5 questions) each year.
- Most questions were easy to moderate (2023 was the hardest), and they are usually direct. So practise PYQs on the high-weightage topics: CPU scheduling, memory management, disk scheduling.

## Topic-wise Quizzes

| Quiz | Good for | Take it after |
|---|---|---|
| [CPU Scheduling quiz](https://www.geeksforgeeks.org/quizzes/cpu-scheduling-gq/) | Gantt charts, average WT/TAT, properties of each algorithm | [Chapter 2](../02-Process-Management-and-CPU-Scheduling/README.md) |
| [Process Synchronization quiz](https://www.geeksforgeeks.org/quizzes/process-synchronization-gq/) (called "Process Management" on the GATE and quiz-corner pages) | Semaphore tracing, critical-section code, `fork()` counting | [Chapter 3](../03-Process-Synchronization-and-IPC/README.md) |
| [Deadlock quiz](https://www.geeksforgeeks.org/quizzes/deadlock-gq/) | Coffman conditions, Banker's algorithm, minimum resources | [Chapter 4](../04-Deadlocks/README.md) |
| [Threads quiz](https://www.geeksforgeeks.org/quizzes/threads-in-operating-systems/) | What threads share, user vs kernel threads, models | [Chapter 5](../05-Threads-and-Multithreading/README.md) |
| [Memory Management quiz](https://www.geeksforgeeks.org/quizzes/memory-management-gq/) | Paging sums, TLB, fragmentation, page replacement | Chapters [6](../06-Memory-Management/README.md) and [7](../07-Virtual-Memory-and-Page-Replacement/README.md) |
| [Input Output Systems quiz](https://www.geeksforgeeks.org/quizzes/iinput-output-systems-gq/) | Disk scheduling, disk timing, file allocation, DMA | [Chapter 8](../08-File-Systems-Disk-and-IO/README.md) |
| [UNIX quiz](https://www.geeksforgeeks.org/quizzes/unix-gq/) | UNIX questions from the quiz corner's OS part | Chapters 2 and 8 |
| [50 Operating System MCQs](https://www.geeksforgeeks.org/quizzes/50-operating-system-mcqs-with-answers/) | One mixed test over the whole subject | Chapter 10 |

## GATE and Revision Pages

| Page | Good for |
|---|---|
| [Operating Systems - GATE CSE Previous Year Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-gate-questions/) | The hub for OS PYQs: weightage by year, links to the quizzes above, and 16 question sets that show the year of each question |
| [GATE CSE Previous Year Question Papers](https://www.geeksforgeeks.org/gate/original-gate-previous-year-question-papers-cse-and-it-gq/) | Full papers by year (25+ years, with official answer keys) for timed mock exams |
| [Topic wise multiple choice questions in computer science (Quiz Corner)](https://www.geeksforgeeks.org/interview-experiences/quiz-corner-gq/) | MCQs for all CS subjects. Its "Operating Systems Mock Tests" part links the Process Management, Memory Management, Input Output Systems, UNIX, CPU Scheduling and Deadlock quizzes. Its "GATE Mock Tests" part has full GATE CS papers from 2000 to 2016 |
| [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/) | Revision in one sitting before an exam ([10.1](01-last-minute-notes-chapters-1-to-4.md) and [10.2](02-last-minute-notes-chapters-5-to-9.md) cover all of it) |
| [Operating System Interview Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-interview-questions/) | Oral and interview practice ([10.5](05-interview-questions-basics-processes-threads.md) to [10.8](08-interview-questions-files-disks-and-io.md) answer every question) |

**GATE OS question sets:** [Set 1, 2, 3](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-3/), [Set 4](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-4/), [Set 5](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-5/), [Set 6](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-6/), [Set 7](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-7/), [Set 8](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-8/), [Set 9](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-9/). More sets: [Set 10](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-10/), [Set 11](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-11/), [Set 12](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-12/), [Set 13](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-13/), [Set 14](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-14/), [Set 15](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-15/), [Set 16](https://www.geeksforgeeks.org/operating-systems/operating-systems-set-16/).

## Suggested Order

1. Finish a chapter and its practice questions.
2. The same day, take that chapter's quiz without a timer. Write down every mistake and its reason.
3. When Chapters 1-8 are done, work through GATE sets 1-16 with a timer (about two sets per sitting).
4. Take the 50 OS MCQs as a mixed test. Re-read the chapters behind your wrong answers.
5. Solve the OS questions of one or two full GATE papers under exam timing.
6. The day before the exam, read the Last Minute Notes together with [10.1](01-last-minute-notes-chapters-1-to-4.md) to [10.4](04-formula-sheet-memory-disks-and-files.md).
7. Before an interview, go through the interview questions page and [10.5](05-interview-questions-basics-processes-threads.md) to [10.8](08-interview-questions-files-disks-and-io.md), answering aloud.

---

Source: [Operating Systems - GATE CSE Previous Year Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-gate-questions/), [Topic wise multiple choice questions in computer science](https://www.geeksforgeeks.org/interview-experiences/quiz-corner-gq/), [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/), [Operating System Interview Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-interview-questions/)

Previous: [10.10 Solved Problems: Memory, Disks and Files](10-solved-problems-memory-disks-files.md) | [Chapter 10 home](README.md) | Next: [10.12 Study Plan](12-study-plan.md)
