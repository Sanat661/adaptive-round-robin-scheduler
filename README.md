# ⚡ Adaptive Round Robin Scheduler

## 🚀 Overview

This project implements an **Enhanced Round Robin CPU Scheduling Algorithm** that dynamically adjusts the **time quantum** based on process behavior.

Unlike traditional Round Robin, this approach:
- 🔄 Reduces unnecessary context switching  
- ⚡ Improves response time  
- 📈 Enhances CPU efficiency  

---

## 🧠 Key Concept

Instead of using a fixed time quantum, this system calculates:

👉 **Adaptive Time Quantum = Median of Remaining Burst Times**

This ensures:
- Fair execution
- Better load balancing
- Stability in scheduling

---

## 🎯 Features

- ✅ Add/Delete processes dynamically  
- ✅ Step-by-step simulation  
- ✅ Auto-run execution mode  
- ✅ Dynamic time quantum calculation  
- ✅ Interactive Gantt chart  
- ✅ Execution logs  
- ✅ Performance metrics (WT, TAT)  

---

## 🖥️ Tech Stack

- **HTML** – Structure  
- **CSS** – UI Design  
- **JavaScript** – Logic & Simulation  

---

## 📊 Output Metrics

- Waiting Time  
- Turnaround Time  
- Completion Time  
- Average Performance Analysis  


---

## 🔁 How It Works

1. Processes enter Ready Queue  
2. System calculates dynamic quantum  
3. Process executes for quantum time  
4. Remaining processes are updated  
5. Cycle repeats until completion  

---

## 📂 Project Structure
