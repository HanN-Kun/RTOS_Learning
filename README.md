# RTOS_Learning

A hands-on learning log for **FreeRTOS**, built one small project at a time.

The goal is to understand how an RTOS really behaves, not only to call its functions. Each level adds a few new concepts, and the behavior is checked both on the board and on a trace timeline in **Percepio View**. Most projects run on STM32. A few mid-level ESP32 projects are planned for the end.

## Hardware

- **Board:** NUCLEO-F446RE (STM32F446RE), ESP32 planned for Level 6
- **Toolchain:** STM32CubeMX and STM32CubeIDE, HAL drivers
- **RTOS:** FreeRTOS, using the native API
- **Tracing:** Percepio TraceRecorder and Percepio View, over the on-board ST-LINK
- **Language:** C
- **Parts used so far:** one external LED, a 330 Ω resistor, breadboard, jumper wires, the on-board LED (LD2) and button (B1)

## Roadmap

| Level | Topic | Status |
|---|---|---|
| 0 | Setup: two tasks and tracing | Done |
| 1 | Task priority and preemption | Done |
| 2 | Queues and interrupts | Planned |
| 3 | Mutex and priority inversion | Planned |
| 4 | Semaphores, task notifications, event groups, software timers | Planned |
| 5 | STM32 final project: stepper motor controller | Planned |
| 6 | ESP32 projects | Planned |

## Level 0: Setup

Folder: [`Level-0_Setup`](Level-0_Setup)

| Project | What it does | Concepts |
|---|---|---|
| [`Two_Tasks_SystemView`](Level-0_Setup/Two_Tasks_SystemView) | Blinks two LEDs at different speeds, each from its own task | Task creation, blocking delays, idle task, task deletion, tracing |

The folder name comes from the first plan to use SegGER SystemView. The project uses Percepio View instead.

| Task | Action | Period |
|---|---|---|
| `Slow` | Toggles LD2 | 1000 ms |
| `Fast` | Toggles the external LED | 200 ms |

Both tasks have the same priority. The CubeMX `defaultTask` deletes itself at startup to keep the trace clean.

### Wiring

| Part | Board pin | Notes |
|---|---|---|
| LD2 | PA5 | On-board LED |
| External LED | PB0 (A3) | Through a 330 Ω resistor, short leg to GND |

### What the trace shows

- `Fast` wakes every 200 ms, as configured.
- One run of `Fast` takes about 0.09 ms in the trace.
- CPU load stays below 0.5%.

![Level 0 overview](Images/Image-1.png)

*About 10 seconds of execution.*

![Level 0 startup](Images/Image-2.png)

*Startup: `defaultTask` deletes itself, the other tasks run one after another, then the CPU goes idle.*

![Level 0 ready state](Images/Image-3.png)

*Several tasks wake at the same time. Only one can run, so the others wait in the ready state (hatched).*

## Level 1: Priority and preemption

Folder: [`Level-1_Tasks`](Level-1_Tasks)

| Project | What it does | Concepts |
|---|---|---|
| [`Led_Switch_Priority`](Level-1_Tasks/Led_Switch_Priority) | The on-board button changes a task's priority while the program runs | Priorities, preemption, ready state, `vTaskPrioritySet`, busy-waiting |

| Task | Action | Priority |
|---|---|---|
| `Fast` | Toggles the external LED every 100 ms | 2 |
| `Work` | Busy-waits for 1 s with LD2 on, then sleeps for 2 s | 1, or 3 while B1 is held |
| `Switch` | Reads B1 every 50 ms and sets the priority of `Work` | 4 |

`Work` uses `HAL_Delay` on purpose. It keeps the CPU busy, which makes the effect of priority visible. In a real application, a task should wait with a blocking call such as `vTaskDelay`.

### Wiring

The external LED is wired as in Level 0. The button is B1 on the board (PC13, active low), so no extra wiring is needed.

### Behavior

| Situation | Result |
|---|---|
| B1 released | `Fast` preempts `Work`, and the external LED keeps blinking |
| B1 held | `Work` outranks `Fast`, and the external LED freezes while LD2 is on |
| B1 released during `Work` | `Fast` runs again right away |

### What the trace shows

![Switch and Fast](Images/Image-4.png)

*Idle period: `Switch` and `Fast` run briefly and go back to sleep.*

![Short task runs](Images/Image-5.png)

*`TzCtrl` is the recorder's own control task.*

![Fast blocked by Work](Images/Image-6.png)

*After B1 is pressed, `Fast` is ready but cannot run (hatched area) until `Work` goes to sleep.*

![Switch preempts Work](Images/Image-7.png)

*`Switch` has the highest priority. It interrupts `Work`, reads the button, and `Work` resumes.*

The CPU load reaches 100% while `Work` is running.

## How to build and flash a project

1. Install STM32CubeMX and STM32CubeIDE.
2. In CubeIDE, use **File > Import > Existing Projects into Workspace** and select one project folder.
3. If the `TraceRecorder` folder is missing in the Project Explorer, link it again with **New > Folder > Advanced > Link to alternate location**.
4. Build the project and run it on the board.

## How to record a trace

1. Start a debug session and press **Resume**.
2. Let the program run for a few seconds, then press **Suspend**.
3. In the Debugger Console, run:
   ```
   dump binary value trace.bin *RecorderDataPtr
   ```
4. Open the file in Percepio View with **File > Open**.

The recorder keeps data in a ring buffer in RAM, so a trace holds only the most recent part of the run.

## Repository layout

```
RTOS_Learning/
├── README.md
├── .gitignore
├── Images/
├── Level-0_Setup/
│   └── Two_Tasks_SystemView/
└── Level-1_Tasks/
    └── Led_Switch_Priority/
```

Build output and local editor files are excluded through `.gitignore`. TraceRecorder is Percepio's library and keeps its own license inside each `TraceRecorder` folder.
