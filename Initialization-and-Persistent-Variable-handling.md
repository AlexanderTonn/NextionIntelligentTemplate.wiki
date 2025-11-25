# Table of Contents:

[1. Introduction](#1-Introduction) 

[2. Step 1](#2-step-1--initialization-of-the-sd-structure-timer-1)

[2.1 Directory Checks](#21-directory-checks-and-creation)

[2.2 Initialization of wear & Teat table](#22-initialization-of-wear--tear-table)

[2.3 Creation of the persistent variable file](#23-creation-of-the-persistent-variable-file)

[2.4 Transition to Step 2](#24-transition-to-step-2)

[3. Step 2](#3-step-2--reading-persistent-variables-timer-2)

[3.1 Sequential Parsing](#31-sequential-parsing)

[3.2 Timeout Handling](#32-timeout-handling) 

[3.3 Completion of Step 2](#33-completion-of-step-2) 

[4. Step 3](#4-step-3--finalization-and-page-switch-timer-3) 

[5. Summary](#5-summary)

## 1. Introduction
This module implements a three‑stage initialization and loading routine for persistent variables stored on the SD card of a Nextion Intelligent Series HMI panel.  
The goal is to ensure that configuration values, counters, calibration parameters, and maintenance data remain available across reboots.

The routine is executed on the **Splash Screen**, where:
- A **console text field (`console.txt`)** displays progress and error messages  
- A **progress bar (`bar.val`)** visualizes loading status  

The initialization is divided into three timers:

| Timer | Function | Triggered By |
|-------|----------|--------------|
| **Timer 1 (tmStep1)** | Create directory structure, check files, write defaults | On start |
| **Timer 2 (tmStep2)** | Read persistent variables and load them into system memory | Timer 1 |
| **Timer 3 (tmStep3)** | Finalize loading and switch to the main page | Timer 2 |

This structure ensures encapsulated, sequential, and non-blocking execution.

---

## 2. STEP 1 – Initialization of the SD Structure (Timer 1)

Timer 1 checks and prepares the filesystem on the SD card.

> [!NOTE]  
> The msg/ and the maint/ directory are for the message and wear&Tear handling which will be described in a separate page. These to directories are not necessary for the persistent variable handling, because the .txt file is located in the root path

### 2.1 Directory Checks and Creation
The system verifies the existence of:

- `sd0/msg/`
- `sd0/maint/`

If a directory is missing, it is created (`newdir`).  
Status messages are written to `console.txt`, and `bar.val` is updated:

- After ensuring `msg/`: **bar = 20**
- After creating `maint/` and setting up Wear&Tear records: **bar = 40**

### 2.2 Initialization of Wear & Tear Table
If `sd0/maint/` is new, a predictive maintenance table is populated with initial values, including:

- Membrane life counters (1–4)
- Solenoid valve counters (Fresh/Back/Conc)
- Relay counters (RL1–RL5)



### 2.3 Creation of the Persistent Variable File
Timer 1 checks for the existence of:

```
sd0/retVar.txt
```

If not found:

1. The file is created via `newfile`.
2. All default variable records (0–30) are written, including:
   - Cleaning parameters  
   - Temperature limits  
   - Brightness and baudrate  
   - Calibration data  
   - Maintenance counters  

The progress bar increases gradually during the write operations:
- End of Step 1: **bar = 60**

### 2.4 Transition to Step 2
When Step 1 is complete:
- The file is closed  
- `tmStep1.en = 0`  
- `tmStep2.en = 1`  

---

## 3. STEP 2 – Reading Persistent Variables (Timer 2)

Timer 2 loads all stored variables from `retVar.txt` into Nextion system variables.

### 3.1 Sequential Parsing
A search index (`findID.txt`) defines the current variable ID (0–30).  
For each ID:

1. Find the matching record in the file  
2. Locate the next "=" character  
3. Read the value after "=" into `fileRead.txt`  
4. Convert with `covx` and assign to the corresponding Nextion variable  
5. Advance to the next ID  

This provides a **robust, line-by-line parser** independent of variable ordering.

### 3.2 Timeout Handling
To detect stalled reads:

- If `findID` does not change, `ticks` increments
- At `ticks == 2` or `ticks == 4`:  
  → `console.txt += "ERR: Read timeout..."`

Failsafe trigger:
- If loading is incomplete after 6 timeouts, Step 3 is activated

### 3.3 Completion of Step 2
When ID **30** is processed:

- `"All variables loaded..."` is written to console  
- `mcu.retVarSuccess.val = 1`  
- Timer 2 disables itself  
- Timer 3 is activated  

---

## 4. STEP 3 – Finalization and Page Switch (Timer 3)

Timer 3 completes the sequence:

1. Set progress bar to **100%**
2. Output `"Loading finished..."`
3. Delay shortly
4. Switch to the main page (`page 0`)

At this point, all persistent variables are available to the system.

---

## 5. Summary

This multi‑step bootloader provides:

- ✔ Automatic creation of SD directory structure  
- ✔ Self‑healing retentive variable file with default values  
- ✔ Predictive‑maintenance data initialization  
- ✔ Reliable variable parser with timeout protection  
- ✔ Real‑time progress feedback via console + progress bar  
- ✔ Clean modularization using three chained timers  


