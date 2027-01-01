# Operating Systems --- Complete Study Notes

**Chapters covered:**\
1. Introduction to Operating Systems\
2. CPU Scheduling

**Source:** Organized from the two lecture slide decks supplied for this
course. Explanations are rewritten in simpler English to make the
concepts easier to understand. Technical terms are retained for exams.

------------------------------------------------------------------------

# Chapter 1: Introduction to Operating Systems

## 1. What Is an Operating System?

### Definition

An **Operating System (OS)** is system software that acts as an
intermediary between the user and computer hardware. It manages computer
resources and provides an environment in which application programs can
run.

### Understand it in simple language

A computer contains physical components such as a CPU, RAM, storage
devices, a keyboard, and a monitor. These components do not understand
ordinary human instructions.

For example, when you double-click a picture:

1.  You ask an application to open the picture.
2.  The application requests the required file from the operating
    system.
3.  The OS finds the file on the storage device.
4.  The OS arranges for the required data to be loaded into memory.
5.  The application displays the picture.

You do not need to tell the storage device how to locate the file or
tell the memory hardware where to put every byte. The OS manages those
details.

**In simple words:** The operating system is the main software manager
that helps applications use the computer's hardware.

### Examples of operating systems

-   Microsoft Windows
-   GNU/Linux distributions
-   macOS
-   Android
-   iOS

### Important points

-   An OS is **system software**, not an ordinary application.
-   It acts as an intermediary between users/applications and hardware.
-   It manages CPU time, memory, storage, and input/output devices.
-   It provides services that applications use.

### Exam-ready answer

An Operating System is system software that acts as an intermediary
between users and computer hardware. It manages hardware resources and
provides a convenient and efficient environment for executing
application programs.

------------------------------------------------------------------------

## 2. Goals of an Operating System

The lecture slides identify three main goals.

### 2.1 Execute user programs and make problem-solving easier

The OS provides the services required to load and execute application
programs.

**Example:** When you open a web browser, the OS loads the program into
memory, schedules its execution, and helps it use the network and
display.

### 2.2 Make the computer convenient to use

Users should not need to understand complicated hardware operations.

**Example:** To save a document, you choose **Save**. You do not need to
manually select physical disk sectors and write the bytes to them.

### 2.3 Use computer hardware efficiently

Computer resources are limited. The OS manages them so that they are
used effectively.

**Example:** If several applications need CPU time, the OS schedules
them so that they can make progress.

### Summary table

  -----------------------------------------------------------------------
  Goal                    Meaning                 Example
  ----------------------- ----------------------- -----------------------
  Execute programs        Help applications run   Opening a browser

  Convenience             Hide hardware           Saving a file through
                          complexity              an application

  Efficiency              Use resources           Sharing CPU time among
                          effectively             processes
  -----------------------------------------------------------------------

**Remember:** The three goals are program execution, convenience, and
efficient hardware use.

------------------------------------------------------------------------

## 3. Operating System as an Extended Machine

### Definition

An OS acts as an **extended machine** by hiding complicated hardware
details and providing simpler operations for users and application
programs.

### What does that mean?

Imagine that you want to read a file from a storage device.

Without an OS, a program might need to deal directly with hardware
details, such as device commands, storage locations, and controller
operations.

With an OS, the program can request a file using a simpler operation.
The OS handles the lower-level work.

The OS makes the computer easier to use by presenting a simpler
interface over the physical hardware.

### Abstraction

**Abstraction** means hiding unnecessary implementation details and
showing only the useful operations.

**Example --- files:**

-   The user sees a file with a name, such as `notes.txt`.
-   The user does not need to know which physical storage sectors
    contain its data.
-   The OS manages the actual storage details.

A file is therefore a useful abstraction over the more complicated
process of storing and retrieving data.

### Key points

-   The OS hides hardware complexity.
-   It provides simpler interfaces and services.
-   Applications can work with abstractions instead of controlling
    hardware directly.
-   A file is an example of an abstraction.

**Exam point:** Explain the term *abstraction* and give the file
example.

------------------------------------------------------------------------

## 4. Four Components of a Computer System

A computer system can be understood as four components or layers.

### 4.1 Hardware

The physical parts of the computer.

Examples: - CPU - Main memory (RAM) - Storage devices - Keyboard, mouse,
monitor, and other I/O devices

### 4.2 Operating System

The OS manages the hardware and coordinates how programs use the
resources.

### 4.3 Application Programs

Applications use the services provided by the OS to perform tasks for
users.

Examples: - Web browsers - Word processors - Media players - Games

### 4.4 Users

Users are people or other systems that interact with the computer and
its applications.

### Layer diagram

``` text
+---------------------------+
|           Users           |
+---------------------------+
             |
             v
+---------------------------+
|    Application Programs   |
+---------------------------+
             |
             v
+---------------------------+
|     Operating System      |
+---------------------------+
             |
             v
+---------------------------+
|         Hardware          |
+---------------------------+
```

### How the layers work together

A user interacts with an application. The application requests services
from the OS. The OS manages the hardware to provide those services.

**Exam point:** Be able to draw and explain the four layers.

------------------------------------------------------------------------

## 5. Operating System as a Resource Allocator and Control Program

The lecture defines an OS in two important ways.

### 5.1 OS as a Resource Allocator

A **resource allocator** decides how the computer's limited resources
are distributed among programs and users.

Common resources include:

-   CPU time
-   Main memory (RAM)
-   Disk space
-   Input/output devices, such as printers and keyboards

### Why is resource allocation necessary?

Suppose three applications are running and all need CPU time. The CPU
cannot execute all their instructions at exactly the same instant on a
single CPU core. The OS decides which process gets CPU time and when.

**Printer example:** If two applications request the printer, the OS
manages access to the device so their jobs do not interfere with one
another.

### 5.2 OS as a Control Program

A **control program** supervises the execution of programs and the
operation of I/O devices.

It helps ensure that programs execute correctly and that resources are
used in a controlled way.

**Example:** When an application requests access to a file or device,
the OS controls how that request is handled.

### Difference

  -----------------------------------------------------------------------
  Resource allocator                  Control program
  ----------------------------------- -----------------------------------
  Decides how resources are shared    Supervises program execution and
                                      I/O operations

  Focuses on allocation               Focuses on control and coordination

  Example: sharing CPU time           Example: controlling access to a
                                      device
  -----------------------------------------------------------------------

**Exam point:** Define both terms and provide an example of each.

------------------------------------------------------------------------

## 6. The Kernel

### Definition

The **kernel** is the core part of an operating system. It is loaded
during startup, remains in main memory while the system runs, and
manages essential system operations.

### Understand it simply

Think of the OS as a complete organization. The kernel is its central
operating part: it handles essential work that allows the system to
function.

The kernel operates with special privileges and is kept in protected
memory so ordinary applications cannot freely overwrite it.

### Main responsibilities

The slides identify these responsibilities:

1.  **Memory management:** Manages the use of main memory.
2.  **Process and task management:** Manages processes and their
    execution.
3.  **Disk management:** Handles essential storage-management
    operations.
4.  **Hardware interaction:** Provides the connection between hardware
    and application software.

### Kernel versus Operating System

The kernel is not necessarily the entire OS. It is the core component.
Other parts of an operating system may include user interfaces, system
utilities, libraries, and applications.

**Exam point:** The kernel is the core of the OS; do not describe the
kernel and the entire OS as exactly the same thing.

------------------------------------------------------------------------

## 7. Computer Startup and Booting

### What is booting?

**Booting** is the process of starting a computer and loading its
operating system.

The lecture also uses the terms **bootstrap** and **bootstrapping** for
the startup process.

### What is the Bootstrap Program?

The **bootstrap program** is the initial program that runs when the
computer is powered on or restarted. It starts the process of loading
the operating system.

The slides state that it is typically stored in ROM or EPROM and is
generally known as firmware.

### Booting process

``` text
Computer is powered on or restarted
                 |
                 v
       Bootstrap program runs
                 |
                 v
       System initialization
                 |
                 v
       OS kernel is loaded
          into main memory
                 |
                 v
        Kernel starts executing
                 |
                 v
          OS becomes ready
```

### Important terms

-   **ROM:** Read-Only Memory.
-   **EPROM:** Erasable Programmable Read-Only Memory.
-   **Firmware:** Software stored in hardware-related non-volatile
    memory that helps control or initialize a device.
-   **Kernel:** The core of the operating system.

### Exam point

The bootstrap program is responsible for initializing the system and
loading the OS kernel. The lecture identifies ROM/EPROM as typical
storage for the bootstrap program.

------------------------------------------------------------------------

## 8. Operating-System Operation: Dual-Mode Operation

### Why does an OS need protection?

An operating system manages important resources, including memory and
hardware devices. If every application could directly access everything,
a faulty or malicious program could damage the system or interfere with
other programs.

To provide protection, operating systems use different execution modes.

### Definition

**Dual-mode operation** is a protection mechanism that separates
execution into two modes:

1.  User mode
2.  Kernel mode

### 8.1 User Mode

User mode is the restricted mode in which ordinary applications run.

A program in user mode cannot directly execute privileged instructions
or freely access protected system memory and hardware.

**Example:** A text editor runs as an ordinary application in user mode.
If it needs to read a file, it requests the service from the OS.

### 8.2 Kernel Mode

Kernel mode is the privileged mode in which the kernel runs.

It has access to privileged CPU instructions and the system resources
required to manage the computer.

**Example:** The kernel handles a system call that requests a file
operation.

### Comparison

  -----------------------------------------------------------------------
  Feature                 User Mode               Kernel Mode
  ----------------------- ----------------------- -----------------------
  Privilege               Limited                 High

  Typical code            Ordinary applications   Operating-system kernel

  Privileged instructions Not allowed             Allowed

  Hardware access         Through OS services     Direct privileged
                                                  control is available

  Main purpose            Run applications with   Manage and control the
                          restrictions            system
  -----------------------------------------------------------------------

### Why are two modes needed?

-   To protect the OS from application errors.
-   To prevent ordinary programs from freely changing critical system
    memory.
-   To limit unauthorized access to hardware and sensitive resources.
-   To improve system stability and security.

### What if everything ran in kernel mode?

A bug in an ordinary application could potentially damage critical
system data or crash the whole system. Dual-mode operation helps limit
that risk.

**Exam point:** Explain both modes and why the separation is necessary.

------------------------------------------------------------------------

## 9. System Calls

### Definition

A **system call** is a controlled way for an application program to
request a service from the operating-system kernel.

### Why are system calls needed?

Ordinary applications run in user mode and cannot directly perform every
privileged operation.

When an application needs an OS service, it makes a system call.

Examples of requested services include:

-   Opening or reading a file
-   Creating a process
-   Accessing certain device services
-   Communicating with the operating system

### Example: Opening a file

Suppose an application wants to open `notes.txt`.

1.  The application requests that the file be opened.
2.  It invokes the relevant system-call interface.
3.  The CPU transfers control to the kernel through the system-call
    mechanism.
4.  The kernel performs the requested operation.
5.  The result is returned to the application.
6.  The application continues in user mode.

### Basic flow

``` text
       USER MODE
+----------------------+
|   Application        |
|   requests a service |
+----------------------+
           |
           | System call
           v
       KERNEL MODE
+----------------------+
| Kernel handles the   |
| requested operation  |
+----------------------+
           |
           | Return result
           v
       USER MODE
+----------------------+
| Application          |
| continues execution  |
+----------------------+
```

### Important distinction

A system call is not simply an ordinary function call. It uses a
controlled mechanism to enter the kernel and request a privileged OS
service.

**Exam point:** Define system calls and explain the user-mode to
kernel-mode transition.

------------------------------------------------------------------------

## 10. Transition from User Mode to Kernel Mode

This section explains how the system-call mechanism reaches the correct
kernel service.

### System-call dispatch table

A **system-call dispatch table** is a kernel data structure that
associates system-call numbers with the kernel functions that implement
those calls.

Think of it like an index:

-   Each system call has an assigned number.
-   The kernel uses that number to identify the requested service.
-   The corresponding kernel implementation is invoked.

### Examples from the slides

-   **Linux:** `sys_call_table`
-   **Windows:** SSDT (System Service Descriptor Table)

The exact internal implementation can differ across OS versions and
architectures. For this course, remember the names and the basic mapping
idea.

### Linux example: `open()` and `openat()`

The lecture shows that the C library's `open()` interface can use
`openat()` internally.

Simplified representation:

``` c
int open(const char *pathname, int flags, mode_t mode)
{
    return openat(AT_FDCWD, pathname, flags, mode);
}
```

The `openat()` wrapper then invokes the system-call interface:

``` c
syscall(__NR_openat, dirfd, pathname, flags, mode);
```

The lecture gives this example:

``` c
#define __NR_openat 257
```

Here, `__NR_openat` represents the system-call number used in the
example. The value is architecture- and system-version-dependent; do not
assume that this number is universal.

### What happens conceptually?

``` text
Application calls open()
          |
          v
Library uses openat()
          |
          v
System-call interface is invoked
          |
          v
CPU enters kernel mode
          |
          v
Kernel identifies the requested system call
          |
          v
Kernel performs the operation
          |
          v
Result returns to the application
```

### Windows: SSDT

**SSDT** stands for **System Service Descriptor Table**.

It is a Windows kernel data structure involved in mapping system-service
numbers to their corresponding kernel implementations.

### Exam points

-   Linux name in the slides: `sys_call_table`.
-   Windows name in the slides: SSDT.
-   A dispatch table maps system-call numbers to kernel service
    implementations.
-   A system call provides a controlled route into the kernel.

------------------------------------------------------------------------

## 11. Operating-System Architecture: Monolithic and Modular Designs

### 11.1 Monolithic Kernel

**Definition:** A monolithic kernel is an architecture in which major
operating-system services run together in kernel space.

In this design, services such as process management, memory management,
and device drivers can operate within the same privileged kernel
environment.

### Understand it simply

Imagine putting many services into one large program. They work together
inside the same privileged area.

### Drawbacks identified in the lecture

1.  **Large kernel size:** The kernel can become very large because many
    services are included.
2.  **Maintainability difficulty:** Changing or fixing components can be
    more difficult.
3.  **Failure impact:** A serious fault in a kernel component can bring
    down the whole operating system.

### 11.2 Modular Architecture

A **modular architecture** organizes the kernel into a core and separate
modules that can be loaded or unloaded as needed.

For example, a system may load a device-driver module when the relevant
hardware support is required.

### Advantages

-   Easier maintenance.
-   A relevant module can be loaded or unloaded without rebuilding the
    entire kernel in many cases.
-   Unneeded modules can be left out.
-   The kernel can be adapted for different platforms.

The slides mention Windows, Linux, and Android in connection with
modular approaches.

### Comparison

  -----------------------------------------------------------------------
  Monolithic design                   Modular design
  ----------------------------------- -----------------------------------
  Major services are together in the  Kernel has a core and separate
  kernel                              modules

  Can become large                    Components can be organized
                                      separately

  Changes may be harder to manage     Modules can be maintained
                                      independently

  A kernel fault can affect the whole Modularity improves organization,
  system                              but a faulty kernel module can
                                      still crash the system
  -----------------------------------------------------------------------

**Important clarification:** A modular kernel is not automatically a
microkernel. A module may still execute in kernel mode.

------------------------------------------------------------------------

## 12. Microkernels

### Definition

A **microkernel** is a kernel design that keeps only essential
operating-system functions inside the kernel. Many other services run
separately in user space.

### Main idea

Keep the kernel as small and simple as possible.

### Functions kept inside the microkernel

The lecture lists:

1.  CPU scheduling
2.  Inter-process communication (IPC)
3.  Basic memory management
4.  Low-level hardware access

### Services moved to user space

The lecture identifies these examples:

-   File systems
-   Device drivers
-   Network stack

These services can run as separate user-space servers.

### How do the components communicate?

The kernel and user-space servers communicate through **message
passing**, using **Inter-Process Communication (IPC)**.

### Simple architecture diagram

``` text
             Applications
                  |
                  v
       +----------------------+
       |  User-space Servers  |
       |                      |
       | File System          |
       | Device Drivers       |
       | Network Stack        |
       +----------------------+
                  |
             Message Passing
                  |
                  v
       +----------------------+
       |     Microkernel      |
       |                      |
       | CPU Scheduling       |
       | IPC                  |
       | Basic Memory Mgmt.   |
       | Low-level Hardware   |
       +----------------------+
                  |
                  v
               Hardware
```

### Advantages

-   Small kernel design.
-   Better separation between services.
-   A failure in a user-space service may be isolated from the kernel,
    depending on the design.

### Disadvantage

Communication between separate services can require additional message
passing and context switches, which may introduce performance overhead.

### Comparison: Monolithic Kernel vs Microkernel

  -----------------------------------------------------------------------
  Monolithic kernel                   Microkernel
  ----------------------------------- -----------------------------------
  Many OS services run in kernel      Only essential services run in
  space                               kernel space

  Services can communicate through    Separate services communicate
  direct internal calls               through IPC

  Often less communication overhead   Message passing can add overhead
  between kernel services             

  A kernel-service fault can crash    User-space service failures can be
  the system                          better isolated
  -----------------------------------------------------------------------

**Exam point:** Memorize the four essential microkernel functions and
the three services moved to user space.

------------------------------------------------------------------------

## 13. Virtual Machines and Hypervisors

### What is a Virtual Machine?

A **Virtual Machine (VM)** is a software-created computer environment
that behaves like a physical computer.

A VM can run its own operating system and applications while sharing the
underlying physical hardware with other virtual machines.

### What is a Hypervisor?

A **hypervisor** is software that creates and manages virtual machines.
It allocates physical resources, such as CPU, memory, and storage, to
VMs.

There are two main types in the lecture.

### 13.1 Type 1 Hypervisor --- Bare-Metal

A Type 1 hypervisor runs directly on the physical computer hardware.

It does not need a general-purpose host operating system underneath it.

**Examples from the slides:**

-   VMware ESXi
-   Hyper-V
-   KVM
-   Oracle VM for SPARC

**Common use:** Servers and data centers.

### 13.2 Type 2 Hypervisor --- Hosted

A Type 2 hypervisor runs as an application on top of an existing host
operating system.

**Examples from the slides:**

-   Oracle VirtualBox
-   VMware Workstation
-   VMware Fusion
-   Parallels

**Common use:** Personal computers, testing, development, and learning.

### Architecture diagrams

**Type 1:**

``` text
+---------------------------+
|       Virtual Machines    |
+---------------------------+
|      Type 1 Hypervisor    |
+---------------------------+
|       Physical Hardware   |
+---------------------------+
```

**Type 2:**

``` text
+---------------------------+
|       Virtual Machines    |
+---------------------------+
|      Type 2 Hypervisor    |
+---------------------------+
|        Host OS            |
+---------------------------+
|       Physical Hardware   |
+---------------------------+
```

### Comparison

  Feature       Type 1                     Type 2
  ------------- -------------------------- --------------------------------
  Also called   Bare-metal                 Hosted
  Runs on       Physical hardware          Host operating system
  Typical use   Servers and data centers   Desktop and development use
  Examples      ESXi, Hyper-V, KVM         VirtualBox, VMware Workstation

### Why use virtualization?

-   Run different operating systems on one physical machine.
-   Test software in separate environments.
-   Use hardware resources more flexibly.
-   Isolate workloads from one another.

**Exam point:** The most important difference is where the hypervisor
runs.

------------------------------------------------------------------------

## 14. Virtual Desktop Infrastructure (VDI)

### Definition

**Virtual Desktop Infrastructure (VDI)** is a technology in which
desktop environments are hosted on centralized servers and accessed
remotely by users.

### Understand it simply

Normally, a desktop operating system runs on your own computer.

With VDI, the desktop environment runs as a virtual machine on a central
server. You connect to it over a network using another device.

### Main features

**1. Centralized management**

Desktop environments are hosted on virtual machines in a central server
or cloud environment. Administrators can manage them centrally.

**2. Remote access**

Users can access their desktops from devices such as:

-   Thin clients
-   PCs
-   Tablets
-   Other supported devices

### Types of VDI

#### Persistent VDI

Each user receives a desktop environment that retains their personal
settings and data.

**Example:** A user logs out today and returns tomorrow to find their
desktop settings and files still there.

#### Non-Persistent VDI

Users receive a standard desktop environment that resets after logout.

**Example:** A computer lab provides the same clean desktop to each
user. Changes made during a session are discarded when the session ends.

### Comparison

  -----------------------------------------------------------------------
  Persistent VDI                      Non-Persistent VDI
  ----------------------------------- -----------------------------------
  User settings and data are retained Desktop resets after logout

  Personalized environment            Standard or generic environment

  Useful when users need their own    Useful for task-based or shared
  environment                         environments
  -----------------------------------------------------------------------

**Exam point:** The main difference is whether the user's desktop state
is retained after logout.

------------------------------------------------------------------------

## 15. Cloud Computing

### Definition

**Cloud computing** delivers computing services---such as servers,
storage, databases, networking, and software---over the Internet.

### Understand it simply

Instead of owning and maintaining every computing resource yourself, you
can use resources provided by a cloud service provider over the
Internet.

**Example:** You can store files in Google Drive and access them from
different devices without keeping the only copy on one computer.

### Examples of providers and services from the lecture

-   Amazon Web Services (AWS)
-   Microsoft Azure
-   Google Cloud Platform
-   Google Drive
-   Dropbox

### Benefits of cloud computing

#### 1. Cost Efficiency

Users can pay for the resources they use instead of purchasing and
maintaining all the required infrastructure themselves.

#### 2. Scalability

Computing resources can be increased or decreased according to demand.

**Example:** An online store can use more computing resources during a
busy sales period.

#### 3. Accessibility

Users can access cloud services and data over the Internet from
different locations and devices.

#### 4. Reliability

Cloud services can provide backup, disaster recovery, and high
availability.

### Summary table

  Benefit           Meaning
  ----------------- -----------------------------------------
  Cost efficiency   Pay for the resources used
  Scalability       Increase or decrease resources
  Accessibility     Access services over the Internet
  Reliability       Support backup and service availability

**Exam point:** Be able to define cloud computing and explain all four
benefits.

------------------------------------------------------------------------

# Chapter 1 --- Quick Revision

## Important definitions

  -----------------------------------------------------------------------
  Term                                Short meaning
  ----------------------------------- -----------------------------------
  Operating System                    System software between
                                      users/applications and hardware

  Abstraction                         Hiding implementation details
                                      behind a simpler interface

  Kernel                              Core part of the OS

  Booting                             Starting the computer and loading
                                      the OS

  Bootstrap program                   Initial program that starts the
                                      OS-loading process

  User mode                           Restricted execution mode for
                                      ordinary applications

  Kernel mode                         Privileged execution mode

  System call                         Controlled request for a kernel
                                      service

  Monolithic kernel                   Many OS services run together in
                                      kernel space

  Microkernel                         Minimal kernel containing only
                                      essential functions

  Hypervisor                          Software that creates and manages
                                      VMs

  VDI                                 Centrally hosted desktops accessed
                                      remotely

  Cloud computing                     Delivery of computing services over
                                      the Internet
  -----------------------------------------------------------------------

## Important comparisons

1.  User mode vs Kernel mode
2.  Resource allocator vs Control program
3.  Monolithic kernel vs Modular architecture
4.  Monolithic kernel vs Microkernel
5.  Type 1 vs Type 2 hypervisor
6.  Persistent VDI vs Non-Persistent VDI

## Chapter 1 self-test

1.  What is an operating system? Explain its three main goals.
2.  What does it mean to say that an OS is an extended machine?
3.  Explain abstraction with the example of a file.
4.  Draw and explain the four components of a computer system.
5.  Explain the OS as a resource allocator and as a control program.
6.  What is a kernel? Mention its responsibilities.
7.  What is booting? Explain the role of the bootstrap program.
8.  Why do operating systems use dual-mode operation?
9.  Differentiate between user mode and kernel mode.
10. What is a system call? Explain the basic transition from user mode
    to kernel mode.
11. What are `sys_call_table` and SSDT?
12. Explain monolithic and modular kernel architectures.
13. What is a microkernel? Which services run inside and outside it?
14. Differentiate between Type 1 and Type 2 hypervisors.
15. Explain persistent and non-persistent VDI.
16. Define cloud computing and explain its four benefits.

------------------------------------------------------------------------

# Chapter 2: CPU Scheduling

## 1. Introduction to CPU Scheduling

### Definition

**CPU Scheduling** is the process of selecting a process from the ready
queue and allocating the CPU to it for execution.

### Understand it simply

Imagine that several programs are ready to run:

-   A browser
-   A music player
-   A text editor
-   A file manager

They all need CPU time. The operating system must decide which process
gets the CPU next.

That decision is called **CPU scheduling**.

### Why is CPU scheduling important?

A computer often has many processes ready to execute. CPU scheduling
helps the OS share CPU time among them and keep the system responsive.

### Important terms

-   **Process:** A program in execution.
-   **CPU burst:** A period during which a process executes on the CPU.
-   **Ready queue:** The collection of processes waiting for CPU time.
-   **Scheduler:** The OS component that selects the next process.

------------------------------------------------------------------------

## 2. Ready Queue

### Definition

The **ready queue** is a data structure that holds processes that are in
main memory, are ready to execute, and are waiting for CPU time.

### How does it work?

1.  A process is created.
2.  When it is ready to execute, it enters the ready queue.
3.  The CPU scheduler selects a process from the queue.
4.  The selected process gets the CPU.
5.  If it is preempted before finishing, it can return to the ready
    queue.
6.  The order of selection depends on the scheduling algorithm.

### Simple diagram

``` text
             Processes ready to run
                       |
                       v
              +----------------+
              |   Ready Queue  |
              +----------------+
                       |
                       v
              +----------------+
              | CPU Scheduler  |
              +----------------+
                       |
                       v
              +----------------+
              |      CPU       |
              +----------------+
```

### Important point

The ready queue does not mean that all its processes are executing. They
are ready to execute but are waiting for CPU time.

------------------------------------------------------------------------

## 3. CPU Scheduling Criteria

Scheduling algorithms are evaluated using several criteria.

The general goals are:

-   **Maximize** CPU utilization.
-   **Maximize** throughput.
-   **Minimize** turnaround time.
-   **Minimize** waiting time.
-   **Minimize** response time.

### 3.1 CPU Utilization

**Definition:** The percentage of time the CPU is busy doing useful
work.

The goal is to keep the CPU as busy as possible.

### 3.2 Throughput

**Definition:** The number of processes completed per unit of time.

**Example:** If a system completes 10 processes in one second, its
throughput is 10 processes per second.

### 3.3 Turnaround Time

**Definition:** The total time from a process's arrival/submission until
its completion.

Formula:

\[ TAT = Completion Time - Arrival Time \]

### 3.4 Waiting Time

**Definition:** The total time a process spends waiting in the ready
queue.

For a simple scheduling problem in which a process has one CPU burst:

\[ WT = TAT - Burst Time \]

### 3.5 Response Time

**Definition:** The time from a process's arrival until it first gets
the CPU and produces its first response.

\[ RT = First Start Time - Arrival Time \]

**Important:** Response time is not the time required to finish the
process.

### Summary

  Criterion         Meaning                                 Goal
  ----------------- --------------------------------------- ----------
  CPU utilization   How much time CPU is busy               Maximize
  Throughput        Processes completed per unit time       Maximize
  Turnaround time   Arrival to completion                   Minimize
  Waiting time      Time waiting in ready queue             Minimize
  Response time     Arrival to first CPU service/response   Minimize

------------------------------------------------------------------------

## 4. Types of CPU Scheduling

There are two basic types.

### 4.1 Non-Preemptive Scheduling

In **non-preemptive scheduling**, once a process gets the CPU, it keeps
the CPU until it finishes its CPU burst or voluntarily gives up the CPU.

The scheduler does not forcibly take the CPU away simply because another
process arrives.

**Example:** FCFS and the usual non-preemptive version of SJF.

### 4.2 Preemptive Scheduling

In **preemptive scheduling**, the OS can interrupt a running process and
give the CPU to another process.

This may happen when a higher-priority process arrives or when a time
quantum expires.

**Example:** Round Robin and Shortest Remaining Time Next.

### Comparison

  -----------------------------------------------------------------------
  Non-preemptive                      Preemptive
  ----------------------------------- -----------------------------------
  Running process is not forcibly     Running process can be interrupted
  interrupted by the scheduler        

  Simpler control                     More scheduling decisions

  A long process can delay others     Can improve responsiveness

  Example: FCFS                       Example: Round Robin
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Context Switching

### Definition

**Context switching** is the process of saving the state of the
currently running process and restoring the state of another process so
that the CPU can switch between them.

### What is a context?

A process's context is the information needed to pause it and later
continue its execution correctly.

It can include:

-   CPU registers
-   Program Counter (PC)
-   Stack Pointer (SP)
-   Memory-management information
-   Other process execution state

### What is a PCB?

**PCB** stands for **Process Control Block**.

It is an OS data structure that stores information about a process,
including information needed to manage and resume it.

### Steps of context switching

1.  The OS interrupts or stops the currently running process.
2.  It saves the process's CPU state, such as registers and the Program
    Counter, in its PCB.
3.  The OS selects another process.
4.  It restores that process's saved state from its PCB.
5.  The CPU continues executing the selected process.

### Diagram

``` text
       Process P1 is running
                |
                v
       Save P1's context
          into P1's PCB
                |
                v
       Select process P2
                |
                v
       Load P2's context
          from P2's PCB
                |
                v
        Process P2 runs
```

### Important point

Context switching is necessary for multitasking, but it creates overhead
because the CPU spends time saving and restoring process states instead
of executing application instructions.

------------------------------------------------------------------------

## 6. Dispatcher and Dispatch Latency

### What is a Dispatcher?

The **dispatcher** is the OS module that gives control of the CPU to the
process selected by the CPU scheduler.

### Main functions

The lecture identifies three functions:

1.  **Context switching:** Switches from the old process to the selected
    process.
2.  **Switching to user mode:** Changes to user mode when appropriate
    for the selected process.
3.  **Jumping to the correct location:** Transfers control to the proper
    instruction in the selected program.

### What is Dispatch Latency?

**Dispatch latency** is the time required by the dispatcher to stop one
process and start another.

The dispatcher should be fast because its work occurs during process
switching.

### Difference between scheduler and dispatcher

  Scheduler                       Dispatcher
  ------------------------------- ---------------------------------------
  Selects the next process        Gives the CPU to the selected process
  Makes the scheduling decision   Carries out the handover
  Decides who runs next           Starts the selected process

**Remember:** Scheduler selects; dispatcher hands over the CPU.

------------------------------------------------------------------------

# CPU Scheduling Algorithms

## 7. First-Come, First-Served (FCFS)

### Definition

**First-Come, First-Served (FCFS)** is a non-preemptive CPU scheduling
algorithm in which the process that arrives first gets the CPU first.

It follows the order of arrival, similar to people waiting in a line.

### How it works

1.  Processes enter the ready queue.
2.  The process that arrived first is selected.
3.  It runs until its CPU burst finishes.
4.  The next process in arrival order gets the CPU.

### Advantages

-   Simple to understand.
-   Easy to implement.
-   Fair in terms of arrival order.

### Disadvantages

-   A long process can make short processes wait for a long time.
-   Average waiting time can be high.
-   Can cause the convoy effect.

### What is the Convoy Effect?

The **convoy effect** occurs when a long CPU-bound process holds the CPU
while many shorter processes wait behind it.

It is like several small vehicles being stuck behind one very slow
truck.

### FCFS Numerical Example 1

Given:

  Process     Burst Time
  --------- ------------
  P1               24 ms
  P2                3 ms
  P3                3 ms

Assume all processes arrive at time 0 and the order is P1, P2, P3.

#### Step 1: Draw the Gantt chart

``` text
       P1                  P2    P3
0 ----------------------- 24 --- 27 --- 30
```

#### Step 2: Calculate waiting time

Waiting time is the time a process waits before it starts.

-   P1 starts at 0: WT = 0
-   P2 starts at 24: WT = 24
-   P3 starts at 27: WT = 27

#### Step 3: Calculate average waiting time

\[ AWT = `\frac{0+24+27}{3}`{=tex} \]

\[ AWT = `\frac{51}{3}`{=tex} = 17 ms \]

#### What if the order is P2, P3, P1?

``` text
   P2    P3                  P1
0 --- 3 --- 6 --------------- 30
```

Waiting times:

-   P2 = 0
-   P3 = 3
-   P1 = 6

\[ AWT = `\frac{0+3+6}{3}`{=tex} = 3 ms \]

**Conclusion:** The total CPU work is the same, but the order of
execution changes the average waiting time.

### FCFS Numerical Example 2 --- Different Arrival Times

Given:

  Process     Burst Time   Arrival Time
  --------- ------------ --------------
  P0                   5              0
  P1                   3              1
  P2                   8              2
  P3                   6              3

#### Step 1: Determine execution order

FCFS follows arrival order:

P0 → P1 → P2 → P3

#### Step 2: Draw the Gantt chart

``` text
       P0      P1          P2          P3
0 ----- 5 ----- 8 -------- 16 -------- 22
```

#### Step 3: Calculate waiting time

For FCFS:

\[ WT = Start Time - Arrival Time \]

  Process     Arrival   Start   Waiting Time
  --------- --------- ------- --------------
  P0                0       0              0
  P1                1       5              4
  P2                2       8              6
  P3                3      16             13

#### Step 4: Calculate average waiting time

\[ AWT = `\frac{0+4+6+13}{4}`{=tex} \]

\[ AWT = `\frac{23}{4}`{=tex} = 5.75 ms \]

### Turnaround Time relationship

For a process with one CPU burst and no other relevant waiting
components:

\[ TAT = WT + Burst Time \]

For the first FCFS example:

Average burst time:

\[ `\frac{24+3+3}{3}`{=tex}=10 ms \]

Average turnaround time:

\[ ATT = 17+10 = 27 ms \]

------------------------------------------------------------------------

## 8. Shortest-Job-First (SJF)

### Definition

**Shortest-Job-First (SJF)** is a scheduling algorithm that selects the
ready process with the smallest CPU burst time.

The usual SJF algorithm is non-preemptive.

### Understand it simply

Imagine four tasks:

-   Task A needs 8 minutes.
-   Task B needs 3 minutes.
-   Task C needs 6 minutes.
-   Task D needs 2 minutes.

If you always select the shortest available task first, the small tasks
finish quickly.

### How it works

1.  Check the processes currently in the ready queue.
2.  Compare their CPU burst times.
3.  Select the process with the smallest burst time.
4.  Run it until its CPU burst finishes.
5.  Repeat for the remaining ready processes.

### Numerical Example

Given:

  Process     Burst Time
  --------- ------------
  P1                   6
  P2                   8
  P3                   7
  P4                   3

Assume all processes arrive at time 0.

#### Step 1: Arrange in ascending burst-time order

P4 (3) → P1 (6) → P3 (7) → P2 (8)

#### Step 2: Draw the Gantt chart

``` text
 P4       P1          P3             P2
0 --- 3 --- 9 -------- 16 ----------- 24
```

#### Step 3: Calculate waiting time

  Process     Start Time   Waiting Time
  --------- ------------ --------------
  P4                   0              0
  P1                   3              3
  P3                   9              9
  P2                  16             16

#### Step 4: Calculate average waiting time

\[ AWT = `\frac{0+3+9+16}{4}`{=tex} \]

\[ AWT = `\frac{28}{4}`{=tex} = 7 ms \]

The lecture compares this with an average waiting time of 10.25 ms for
FCFS using the same processes.

### Advantages

-   Produces a low average waiting time when burst times are known and
    all relevant jobs are available.
-   Short jobs finish quickly.

### Disadvantages

-   The next CPU burst must be known or estimated.
-   Long processes may suffer starvation if shorter processes keep
    arriving.

### Important point

SJF is optimal for minimizing average waiting time under the standard
assumptions when the relevant burst times are known.

------------------------------------------------------------------------

## 9. Shortest Remaining Time Next (SRTN)

### Definition

**Shortest Remaining Time Next (SRTN)** is the preemptive version of
SJF.

It selects the process with the shortest remaining CPU burst time.

### Difference from SJF

-   SJF compares the total burst times of ready processes and normally
    does not interrupt a running process.
-   SRTN compares the remaining time of the running process with the
    burst time of a newly arrived process.
-   If a newly arrived process has a shorter required time than the
    running process's remaining time, the running process can be
    preempted.

### Example

Suppose:

-   P1 starts at time 0 and needs 10 ms.
-   P2 arrives at time 3 and needs 2 ms.

At time 3, P1 has 7 ms remaining. P2 needs only 2 ms.

Since P2 has the shorter remaining requirement, SRTN can interrupt P1
and run P2.

### Key points

-   SRTN is preemptive.
-   It compares remaining CPU time.
-   It needs burst-time information or estimates.
-   Long processes can experience starvation.

------------------------------------------------------------------------

## 10. Estimating CPU Burst Time

### Why do we need to estimate CPU burst time?

SJF and SRTN need information about how long a process will use the CPU.

However, the OS usually cannot know the exact length of a process's next
CPU burst in advance.

Therefore, it can estimate the next burst using the process's previous
CPU-burst history.

### Exponential averaging

A common technique is **exponential averaging**.

The prediction is calculated using:

\[ `\tau`{=tex}\_{n+1} = `\alpha `{=tex}t_n +
(1-`\alpha`{=tex})`\tau`{=tex}\_n \]

Where:

-   (`\tau`{=tex}\_{n+1}) = predicted next CPU burst
-   (t_n) = actual length of the most recent CPU burst
-   (`\tau`{=tex}\_n) = previous predicted burst
-   (`\alpha`{=tex}) = a value between 0 and 1

### Understand the formula

The new prediction combines:

-   The most recent actual burst.
-   The previous prediction.

The value of (`\alpha`{=tex}) determines how much importance is given to
the latest burst.

**Note:** The supplied slides show the topic of CPU-burst estimation but
do not provide a complete numerical example. The formula above is
standard OS background to help explain the concept; use any specific
values or method given by your teacher in class.

------------------------------------------------------------------------

## 11. Priority Scheduling and Aging

### Definition

**Priority Scheduling** selects the ready process with the highest
priority.

The lecture uses the convention that a higher numerical value means a
higher priority, with 0 as the lowest possible priority.

**Important:** Other operating systems or textbooks may use the opposite
numerical convention. Follow the convention specified in the question.

### Example from the lecture

  Process     Burst Time   Priority   Arrival Time
  --------- ------------ ---------- --------------
  P1                  10          3              1
  P2                  12          1              0
  P3                  12          4              3
  P4                  12          5              6
  P5                  23          2              2

Under the lecture's convention, priority 5 is higher than priority 4.

### SJF and Priority Scheduling

SJF can be understood as a special form of priority scheduling in which
the priority is based on the predicted next CPU burst: a shorter
predicted burst receives higher priority.

### Problem: Starvation

**Starvation** occurs when a process waits for a very long time because
other processes keep being selected ahead of it.

In priority scheduling, low-priority processes may never get CPU time if
higher-priority processes continually arrive.

### Solution: Aging

**Aging** is a technique that gradually increases the priority of a
process as it waits.

This helps prevent starvation.

### Example

The lecture gives an example of a process with priority 127 whose
priority is increased by 1 every 15 minutes. Under the lecture's
numbering example, it takes a little over 32 hours to reach priority 0.

### Important points

-   Priority scheduling can be preemptive or non-preemptive.
-   A process is selected according to priority.
-   Starvation is a major problem.
-   Aging helps prevent starvation.

------------------------------------------------------------------------

## 12. Completely Fair Scheduler (CFS)

### What is CFS?

The **Completely Fair Scheduler (CFS)** is a Linux CPU scheduling design
discussed in the lecture.

Its goal is to distribute CPU time fairly among runnable tasks.

### How does it work according to the lecture?

Unlike classic Round Robin, which uses a fixed time quantum, the lecture
describes CFS as dynamically adjusting the amount of CPU time given to
tasks.

-   When only a few tasks are running, each can receive a larger time
    slice.
-   When more tasks compete, each receives a smaller time slice.
-   The lecture gives approximate examples of 10--20 ms for a small
    number of tasks and a minimum granularity around 1 ms.

### Why is this useful?

It allows CPU time to be shared among tasks while avoiding extremely
tiny time slices.

### Important note

The slides present a simplified description of CFS. Modern Linux
versions have evolved beyond the original CFS design, so treat the
numerical values as lecture examples rather than universal constants for
every Linux system.

------------------------------------------------------------------------

## 13. Weighted Round Robin

### Definition

**Weighted Round Robin** is a variation of Round Robin in which each
task receives a weight. The weight determines its relative share of CPU
time or another resource.

The lecture's worked example converts priority values into weights and
then calculates a value called `vruntime`.

### Step 1: Convert priority into weight

The lecture gives a weight multiplier of 15.

\[ Weight = Priority `\times 15`{=tex} \]

Given:

  PID     Priority   Weight
  ----- ---------- --------
  1              8      120
  2              9      135
  3              6       90
  4              6       90
  5             10      150

Example for P1:

\[ Weight = 8 `\times 15`{=tex} = 120 \]

### Step 2: Calculate total weight

\[ Total Weight = 120+135+90+90+150 \]

\[ Total Weight = 585 \]

### Step 3: Calculate the lecture's scaled `vruntime`

The slide uses a scaling value of 50:

\[ vruntime = `\frac{Weight}{Total\ Weight}`{=tex}`\times 50`{=tex} \]

For P1:

\[ vruntime = `\frac{120}{585}`{=tex}`\times 50`{=tex} \]

\[ vruntime `\approx 10.256`{=tex} \]

The slide rounds this to 10.

### Values from the lecture

  PID     Burst   Weight   Raw value   Rounded
  ----- ------- -------- ----------- ---------
  1          20      120       10.26        10
  2          20      135       11.54        12
  3          30       90        7.69         8
  4          20       90        7.69         8
  5          34      150       12.82        13

### Important clarification

The lecture's calculation is a simplified classroom model. In actual
Linux CFS, virtual runtime is calculated using the amount of execution
time and a task's weight relative to a reference weight. It is not
generally calculated by dividing a task's weight by the sum of all
weights and multiplying by 50.

### Results shown in the lecture's worked example

  Metric                         Value
  ------------------------- ----------
  Average Turnaround Time     78.60 ms
  Average Waiting Time        53.80 ms
  Average Response Time       14.00 ms
  Total Execution Time          124 ms

The slide also provides this process table:

  PID     AT   CT   ST    FT    TT   WT   RT
  ----- ---- ---- ---- ----- ----- ---- ----
  P1       0   20    0    32    32   12    0
  P2       6   20   10    69    63   43    4
  P3      15   30   32   124   109   79   17
  P4      17   20   40   110    93   73   23
  P5      22   34   48   118    96   62   26

**Abbreviations:** AT = Arrival Time, CT = CPU/Burst Time, ST = Start
Time, FT = Finish Time, TT = Turnaround Time, WT = Waiting Time, RT =
Response Time.

**Caution:** The supplied slide's table and timeline appear to contain
inconsistencies. For example, some listed start/finish values do not
align with the displayed execution sequence. Treat the figures above as
values copied from the lecture, not as a fully verified solution. Ask
your teacher for the corrected worked example before memorizing its
final averages.

------------------------------------------------------------------------

## 14. Standard Round Robin (RR)

### Definition

**Round Robin (RR)** is a preemptive CPU scheduling algorithm in which
each ready process receives the CPU for a limited period called a **time
quantum**.

If a process does not finish within its quantum, it is interrupted and
placed at the back of the ready queue.

### What is a Time Quantum?

A **time quantum** is the maximum amount of CPU time a process can
receive in one turn before the scheduler gives another ready process a
chance.

### How Round Robin works

1.  The scheduler selects the first process in the ready queue.
2.  The process runs for one time quantum or until it finishes,
    whichever happens first.
3.  If it finishes, it leaves the system.
4.  If it does not finish, it goes to the back of the ready queue.
5.  The scheduler selects the next process.
6.  The cycle repeats until all processes finish.

### Simple example

Suppose:

-   P1 needs 5 ms.
-   P2 needs 3 ms.
-   P3 needs 4 ms.
-   All arrive at time 0.
-   Time quantum = 2 ms.

#### Step-by-step execution

-   P1 runs from 0 to 2; remaining time = 3.
-   P2 runs from 2 to 4; remaining time = 1.
-   P3 runs from 4 to 6; remaining time = 2.
-   P1 runs from 6 to 8; remaining time = 1.
-   P2 runs from 8 to 9 and finishes.
-   P3 runs from 9 to 11 and finishes.
-   P1 runs from 11 to 12 and finishes.

#### Gantt chart

``` text
 P1    P2    P3    P1   P2  P3   P1
0 --- 2 --- 4 --- 6 --- 8 --- 9 --- 11 --- 12
```

### Advantages

-   Gives each ready process a turn.
-   Suitable for time-sharing systems.
-   Provides good responsiveness when the quantum is chosen
    appropriately.
-   Avoids a process holding the CPU indefinitely.

### Disadvantages

-   Very small quantum values can cause frequent context switches.
-   Very large quantum values make RR behave more like FCFS.
-   Performance depends on the choice of time quantum.

### Time Quantum in Windows --- Lecture Notes

The lecture states that Windows scheduling is priority-based and
preemptive, with Round Robin-like time sharing among threads at the same
priority.

It gives a typical quantum range of 20--120 ms and identifies these
factors:

-   Process/thread priority class.
-   Foreground responsiveness versus background performance settings.
-   Number of CPUs or cores.

Treat the numerical range as a lecture reference, not a fixed rule for
every Windows version and configuration.

------------------------------------------------------------------------

## 15. Multilevel Queue Scheduling

### Definition

**Multilevel Queue Scheduling** divides the ready queue into multiple
separate queues based on process type or other classification.

Each queue can use its own scheduling algorithm.

### Understand it simply

Imagine a hospital with separate lines:

-   Emergency patients
-   Regular patients
-   Routine appointments

The groups are separated, and the hospital has rules for deciding which
group receives attention first.

An OS can similarly separate processes into different queues.

### Example

A system might have:

-   Interactive process queue
-   Batch process queue
-   System process queue

Each queue can use a different scheduling policy.

### Important points

-   Processes are assigned to separate queues.
-   Each queue can have its own scheduling algorithm.
-   Scheduling is also needed between the queues.
-   The queues may be organized by fixed priority or by sharing CPU
    time.

**Exam point:** The defining feature is that processes are placed into
separate queues according to their category.

------------------------------------------------------------------------

## 16. Multilevel Feedback Queue Scheduling (MLFQ)

### Definition

**Multilevel Feedback Queue Scheduling (MLFQ)** uses multiple ready
queues and allows processes to move between queues according to their
observed behavior.

### How is it different from Multilevel Queue Scheduling?

In ordinary Multilevel Queue Scheduling, a process is assigned to a
queue and generally stays there.

In MLFQ, a process can move between queues. Its priority can change
based on how it uses the CPU.

### How does MLFQ work?

The lecture describes these general ideas:

1.  Multiple queues are maintained at different priority levels.
2.  Interactive tasks that use short CPU bursts are favored in
    higher-priority queues.
3.  CPU-heavy processes can be demoted to lower-priority queues.
4.  The scheduler selects processes according to the queue priorities
    and their scheduling rules.

### Why favor interactive tasks?

Interactive applications need to respond quickly to user actions.

For example, when you type into a text editor, you expect the screen to
respond quickly. A CPU-heavy background task should not make the text
editor feel unresponsive.

### Problems and design questions

The lecture identifies two important questions:

1.  **Queue design:** How many queues should exist, and what time
    quantum should each use?
2.  **Starvation:** Could a process remain in a low-priority queue for
    too long?

### Comparison: Multilevel Queue vs MLFQ

  -----------------------------------------------------------------------
  Multilevel Queue                    Multilevel Feedback Queue
  ----------------------------------- -----------------------------------
  Processes are separated into queues Processes are separated into queues

  Processes generally stay in their   Processes can move between queues
  assigned queue                      

  Queue assignment is generally fixed Priority can change based on
                                      behavior

  Less adaptive                       More adaptive
  -----------------------------------------------------------------------

**Exam point:** The key phrase for MLFQ is that processes can move
between queues based on their behavior.

------------------------------------------------------------------------

# Chapter 2 --- Formula Sheet

## Scheduling formulas

### 1. Turnaround Time

\[ TAT = Completion Time - Arrival Time \]

### 2. Waiting Time

For a single CPU burst:

\[ WT = TAT - Burst Time \]

For a process in a simple non-preemptive schedule:

\[ WT = Start Time - Arrival Time \]

For preemptive scheduling, calculate the total time spent waiting in the
ready queue.

### 3. Response Time

\[ RT = First Start Time - Arrival Time \]

### 4. Average Waiting Time

\[ AWT = `\frac{\sum WT}{Number\ of\ Processes}`{=tex} \]

### 5. Average Turnaround Time

\[ ATT = `\frac{\sum TAT}{Number\ of\ Processes}`{=tex} \]

### 6. Average Response Time

\[ ART = `\frac{\sum RT}{Number\ of\ Processes}`{=tex} \]

### 7. Turnaround Time relationship

For a simple single-burst case:

\[ TAT = WT + Burst Time \]

### 8. Exponential burst prediction

\[ `\tau`{=tex}\_{n+1} = `\alpha `{=tex}t_n +
(1-`\alpha`{=tex})`\tau`{=tex}\_n \]

------------------------------------------------------------------------

# Chapter 2 --- Algorithm Comparison

  -----------------------------------------------------------------------
  Algorithm         Preemptive?       Main selection    Main concern
                                      rule              
  ----------------- ----------------- ----------------- -----------------
  FCFS              No                Earliest arrival  Convoy effect
                                      first             

  SJF               No                Shortest CPU      Burst prediction;
                                      burst             starvation

  SRTN              Yes               Shortest          Burst prediction;
                                      remaining time    starvation

  Priority          Either            Highest priority  Starvation

  Round Robin       Yes               Circular order    Quantum selection
                                      with a time       and
                                      quantum           context-switch
                                                        overhead

  CFS (lecture      Preemptive        Fair distribution Scheduling
  model)            scheduling design of CPU time       implementation
                                                        and workload

  Multilevel Queue  Depends on queue  Separate queues   Fixed queue
                    policies          by category       assignment and
                                                        queue priority

  MLFQ              Typically         Multiple queues   Queue design and
                    preemptive        with movement     starvation
                                      based on behavior 
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Chapter 2 --- Important Abbreviations

  Abbreviation   Full form
  -------------- ------------------------------
  CPU            Central Processing Unit
  OS             Operating System
  PCB            Process Control Block
  PC             Program Counter
  SP             Stack Pointer
  FCFS           First-Come, First-Served
  SJF            Shortest-Job-First
  SRTN           Shortest Remaining Time Next
  RR             Round Robin
  CFS            Completely Fair Scheduler
  MLFQ           Multilevel Feedback Queue
  AT             Arrival Time
  CT             CPU/Burst Time
  ST             Start Time
  FT             Finish Time
  TAT / TT       Turnaround Time
  WT             Waiting Time
  RT             Response Time

# Chapter 2 --- Self-Test

## Conceptual questions

1.  What is CPU scheduling, and why is it necessary?
2.  What is a ready queue?
3.  Explain the five CPU scheduling criteria.
4.  Differentiate between preemptive and non-preemptive scheduling.
5.  What is context switching? Explain its steps.
6.  What is a PCB?
7.  What is a dispatcher?
8.  Define dispatch latency.
9.  Explain the convoy effect in FCFS.
10. What is SJF? Why is it useful?
11. Differentiate between SJF and SRTN.
12. Why is CPU burst time estimated?
13. What is starvation in priority scheduling?
14. How does aging prevent starvation?
15. Explain the basic idea of CFS as described in the lecture.
16. What is the purpose of weights in Weighted Round Robin?
17. What is a time quantum in Round Robin?
18. How does the time quantum affect Round Robin performance?
19. Differentiate between Multilevel Queue and MLFQ scheduling.

## Numerical practice

1.  Solve an FCFS problem using arrival time and burst time. Draw the
    Gantt chart and calculate WT and TAT.
2.  Solve an SJF problem where all processes arrive at time 0.
3.  Solve an SRTN problem where a shorter process arrives while another
    process is running.
4.  Solve a Priority Scheduling problem using the priority convention
    stated in the question.
5.  Solve a Round Robin problem using a given time quantum.
6.  Calculate a new predicted CPU burst using exponential averaging.
7.  Work through the teacher's Weighted Round Robin example and verify
    its timeline and averages.

------------------------------------------------------------------------

# Final Revision Advice

For this chapter set, pay special attention to:

-   Definitions and differences in Chapter 1.
-   User mode, kernel mode, system calls, and kernel architectures.
-   Type 1 versus Type 2 hypervisors.
-   Scheduling criteria and their formulas.
-   Gantt-chart construction.
-   FCFS, SJF, SRTN, Priority, and Round Robin numerical problems.
-   Starvation, aging, context switching, and dispatch latency.
-   Multilevel Queue versus Multilevel Feedback Queue.

**Study tip:** First understand what each algorithm does. Then practice
drawing its Gantt chart. Finally, calculate waiting time, turnaround
time, and response time. Do not memorize a numerical answer without
understanding how its timeline was produced.
