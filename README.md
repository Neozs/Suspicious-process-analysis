# Linux Incident Response: suspicious-process-analysis

## 🛡️ Project Overview
This project demonstrates the ability to identify, investigate, and neutralize suspicious processes in a Linux environment (**WSL2/Ubuntu**). Using real-time monitoring tools like `htop` and static analysis with `ps`, I simulated a resource-exhaustion "threat" and followed standard Incident Response protocols to document and terminate it.

### 🛠️ Tools Used
*   **Environment:** Windows Subsystem for Linux (WSL2 - Ubuntu)
*   **Monitoring:** `htop` (Interactive Process Viewer)
*   **Forensics:** `ps` (Process Status), `/proc` filesystem
*   **Termination:** `kill` signals

---

## 🔍 Execution Steps

### Phase 1: Threat Simulation
To create a baseline for analysis, I initiated a background process that mimics a CPU-intensive malicious script:

**cat /dev/urandom > /dev/null &**

Which has created a process that consumes 98% of the CPU with a PID of 972.

### Phase 2: Real-Time Discovery (htop)
Using htop, I monitored system resources to find anomalies.

Action: Sorted by %CPU and entered Tree View (F5).

Finding: Identified a cat process consuming 98% CPU, which was not tied to any standard system service.

### Phase 3: Forensic Deep Dive (ps)
Once the PID (Process ID) was identified, I used ps to gather more data:

ps -fp 972

This revealed the UID, the Parent Process ID (PPID), and the exact command string used to launch the threat. I further verified the binary location using:

ls -l /proc/972/exe

### Phase 4: Neutralization
To stop the "attack" without crashing the system, I used the following sequence:

Suspend: kill -STOP 972 (to freeze the process for further memory analysis).

Terminate: kill -9 972 (to force-kill the process).

## 📈 Key Learning Outcomes

Resource Monitoring: Learned how to distinguish between legitimate system spikes and suspicious persistent behavior.

Process Hierarchy: Understood how parent/child relationships in the process tree can reveal how a script was executed (e.g., via a shell or a cron job).

Linux Filesystem: Leveraged the /proc directory to find the source of running executables.