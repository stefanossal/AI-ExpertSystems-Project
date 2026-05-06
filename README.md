# AI and ExpertSystems - Project

# 🧠 Cannibals & Missionaries Problem (Prolog)

This project is an implementation of the classic **Cannibals and Missionaries problem** using the **Prolog programming language**, developed for the course *Artificial Intelligence and Expert Systems*.

The goal is to safely move all cannibals and missionaries from the left side of the river to the right side without violating the safety constraints.

---

## 📌 Problem Description

Initially:
- 3 Cannibals
- 3 Missionaries
- All are on the **left side** of the river

### 🎯 Goal:
Move everyone to the **right side (0,0)** safely.

### ⚠️ Constraint:
At any point, cannibals must never outnumber missionaries on either side (unless missionaries are 0 on that side).

---

## 🧩 Program Structure

The program is divided into 5 main parts:

### 1. 🚀 Main Control
- Entry point of the program
- Executed using the `start` command
- Initializes the problem with:
  - Left side: (3 Cannibals, 3 Missionaries)
  - Right side: (0 Cannibals, 0 Missionaries)
- Triggers the recursive search for a solution

---

### 2. 🧱 Base Case
- Defines the goal state
- When reached, the solution is found
- Receives the final `MoveList` from recursion
- Stops further recursive calls

---

### 3. 🔁 Recursive Search
- Core logic of the solution
- Explores valid moves step by step
- Filters only legal transitions
- Builds the `MoveList` containing the solution path
- Produces output step-by-step

---

### 4. 🚢 Move Commands
Defines all possible valid moves of the boat between river sides.

Variables:
- **A** → Cannibals on the left side
- **B** → Missionaries on the left side
- **C** → Cannibals on the right side
- **D** → Missionaries on the right side

These rules define how characters can move while respecting constraints.

---

### 5. ⚖️ Legal Move Check
- Ensures that no invalid state is generated
- A move is considered **legal (true)** when:
  - Missionaries are never outnumbered by cannibals on either side
- Prevents unsafe or impossible states during recursion

---

## ▶️ How to Run

Using a Prolog interpreter (e.g. SWI-Prolog):

```prolog
start.
