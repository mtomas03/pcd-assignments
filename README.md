# Concurrent and Distributed Programming (PCD) Course 2025/2026

Portfolio repository containing all four assignments developed for the **Concurrent and Distributed Programming** course at the University of Bologna (Cesena Campus).

## Assignments Overview

| # | Project | Core Paradigms & Technologies | Repository |
| --- | --- | --- | --- |
| **01** | **Poool Game** | Java Multithreading (Platform Threads, Custom Monitors), Executor Framework, JPF Model Checking, Petri Nets | [`1st-assignment-pcd`](https://github.com/mtomas03/1st-assignment-pcd) |
| **02** | **FSStat** | Asynchronous Event-Loops, Reactive Programming (RxJava), Java Virtual Threads | [`2nd-assignment-pcd`](https://github.com/mtomas03/2nd-assignment-pcd) |
| **03** | **Smart Home Alarm & Odds-and-Evens** | Actor Model (Apache Pekko), Synchronous Message Passing & Channels (Go) | [`3rd-assignment-pcd`](https://github.com/mtomas03/3rd-assignment-pcd) |
| **04** | **Distributed Systems** | Clustered Actors, Java RMI | [`4th-assignment-pcd`](https://github.com/mtomas03/4th-assignment-pcd) |

## Detailed Breakdown

### 1. [Assignment #1 - Poool game](https://github.com/mtomas03/1st-assignment-pcd)

A concurrent 2D physics-based billiards simulation featuring thousands of bouncing balls, elastic collisions, friction and asynchronous human/bot players.

* **Implementations:**
  * Multi-threaded architecture using **Java platform threads** and custom-built **monitors**.
  * Task-based architecture leveraging the **Java Executor Framework**.
* **Analysis & Verification:** Includes **Petri Net** behavioral modeling, multicore speedup benchmarks against a sequential baseline and formal verification via **Java Pathfinder (JPF)**.

### 2. [Assignment #2 - FSStat](https://github.com/mtomas03/2nd-assignment-pcd)

An asynchronous directory-traversal library (`FSStatLib`) and GUI application that recursively computes file counts and size-band distributions in real time.

* **Implementations:**
  * Event-loop asynchronous model using **Eclipse Vertx**.
  * Reactive streams implementation using **RxJava**.
  * Lightweight concurrency using **Java Virtual Threads**.
* **Features:** Supports dynamic progress updates and on-demand cancellation of active directory scans.

### 3. [Assignment #3 - Message passing systems](https://github.com/mtomas03/3rd-assignment-pcd)

Two distinct projects exploring asynchronous and synchronous message-passing paradigms without shared memory:

* **Exercise 1 - Smart Home Alarm System:** Asynchronous actor-based system built with **Apache Pekko**.
* **Exercise 2 - Odds-and-Evens Tournament:** Concurrent elimination bracket for $N = 2^m$ players implemented in **Go** using goroutines and channels.

### 4. [Assignment #4 - Distributed programming](https://github.com/mtomas03/4th-assignment-pcd)

Distributed architectures covering clustered actors, remote procedure calls, and middleware coordination:

* **Exercise 1 - Clustered Smart Home Alarm System:** Distributed extension of the alarm system across multiple nodes.
* **Exercise 2 - Distributed Tic-Tac-Toe:** Multiplayer game lobby and session management built with **Java RMI**.

---

## How to Clone

Because this repository links each assignment as a Git submodule, use the `--recursive` flag to fetch all sub-projects automatically:

```bash
git clone --recursive https://github.com/mtomas03/pcd-assignments
```
