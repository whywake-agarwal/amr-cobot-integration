# Multi-Robot Workcell: Cobot + AMR Integration with Node-RED

A fully automated pick-and-place workflow across three industrial robots: two Techman collaborative arms and a Freight 100 autonomous mobile robot (AMR). Node-RED, running on a Raspberry Pi, coordinates them over **Modbus TCP** and **HTTP webhooks**. One button press on a dashboard runs the whole cycle with no human in the loop.

▶ **Demo:** [`media/demo.mp4`](media/demo.mp4)

| | |
|---|---|
| ![Daisy loading the cart](docs/images/daisy-loading-cart.jpg) | ![AMR transporting the cart](docs/images/amr-transporting-cart.jpg) |

**Context:** IE 574 Industrial Robotics & Flexible Assembly, Purdue University, Spring 2026.

## The task
A cup travels between two cobot stations on a cart carried by the AMR:

1. **Daisy (TM-12S)** picks a cup from the table and places it on the cart.
2. **Jerry (Freight 100 AMR)** picks up the cart and drives it to Rosie's station.
3. **Rosie (TM-12)** picks a magnet with a vacuum gripper and drops it into the cup.
4. **Jerry** drives the cart back to Daisy's station.
5. **Daisy** picks the cup off the cart and places it back on the table.

The three robots come from two vendors, are programmed in three different tools, and share no common controller. The project's work is making them behave as one cell.

## System architecture
| Component | Role | Programmed in | Interface to Node-RED |
|---|---|---|---|
| **Node-RED** (Raspberry Pi) | Integration controller and operator dashboard | Node-RED flows | — |
| **TM-12S "Daisy"** | Cup load and unload, RGx_200 electric gripper, wrist camera | TM Flow | Modbus TCP: set project, check mode, play, poll status |
| **TM-12 "Rosie"** | Vacuum pick of the magnet into the cup, D2VG10 vacuum gripper | TM Flow | Modbus TCP: set project, check mode, play, poll status |
| **Freight 100 "Jerry"** | Cart pickup, transport and drop-off | FetchCore (cloud) | HTTP trigger requests with bearer token; arrival webhooks back to Node-RED |

![System workflow](docs/images/system-workflow.png)

### Control sequence (15 handshakes)
Node-RED runs the cycle as an event-driven sequence. Each step starts only when the previous robot confirms it has finished:

```
Dashboard "Start Operation"
 └─► Modbus: Daisy runs D1 (load cup) ──► Daisy finished (Modbus poll)
 └─► HTTP:   FetchCore trigger daisy_done ──► Jerry picks up cart, drives to Rosie
 └─► Webhook "Reached Rosie" ──► Modbus: Rosie runs R1 (fill cup) ──► Rosie finished
 └─► HTTP:   FetchCore trigger rosie_done ──► Jerry returns, drops cart at Daisy
 └─► Webhook "Reached Daisy" ──► Modbus: Daisy runs D2 (unload cup) ──► Daisy finished
 └─► HTTP:   FetchCore trigger daisy_done_2 ──► Jerry returns to START/STOP ──► cycle complete
```

## Node-RED integration layer
There are three flows: **Load Cup (Daisy)**, **Fill Cup (Rosie)** and **Unload Cup (Daisy)**. They share one stage pattern, so each robot step looks the same to the controller:

| Stage | What it does |
|---|---|
| **1. Trigger** | Dashboard inject (first flow) or an `http in` endpoint that FetchCore's webhook calls when the AMR arrives |
| **2. Set active project** | Translate the TM Flow project name and write it to the active-project register over Modbus |
| **3. Check Auto/Remote mode** | Read the mode register and halt the sequence if the arm is not under remote control |
| **4. Run** | Write the *Play* command over Modbus |
| **5. Set speed** | After a 2 s settle, write the project speed register |
| **6. Wait for finish** | Poll *Is project running?* once per second and loop until the program ends |
| **7. Call the AMR** | Clear the payload and send an authenticated HTTP request to the FetchCore trigger URL (e.g. *Go to Rosie*, *Go to Dock*, *Go Home*) |

The flows started from a course-provided template; the boxes marked "fill in" in the screenshots are the parts completed for this cell: Modbus addresses and function codes, project translation, polling logic, FetchCore trigger URLs and token authentication.

| | |
|---|---|
| ![Node-RED flow 1](docs/images/nodered-flow1-load-cup.png) **Flow 1:** load cup (Daisy) | ![Node-RED flow 2](docs/images/nodered-flow2-fill-cup.png) **Flow 2:** fill cup (Rosie) |
| ![Node-RED flow 3](docs/images/nodered-flow3-unload-cup.png) **Flow 3:** unload cup (Daisy) | |

## Cobot programs (TM Flow)
**Rosie R1: vacuum pick with fault branches.**
`Start → P1 → P2 → P3 → P4 → VACUUM GRIP`. The grip node branches three ways:
- *Detected:* retreat `P3 → P2`, move over the cup `P6 → P7`, **RELEASE**, then `P6 → P1 → Stop`.
- *Not detected* and *Error* exit to dedicated stop tabs, so a missed pick never moves an empty gripper over the cup.
The release node also branches on *Ok* and *Error*.

**Daisy D1: vision-referenced cart placement.**
`Start → P1 → open gripper → P2 → P3 → GRIP → P4 → P5 → Vision "Cart"`. The vision node finds a landmark on the cart and reports *Pass* or *Fail*. The place points `P6/P7` are taught **relative to the vision base**, so the cup lands correctly even though the AMR never parks the cart in exactly the same spot. **D2**, the unload program, also starts by locating the cart with vision (*Found* / *Miss*) and branches on *Detected* / *Not detected* / *Error* at the grip, the same fault handling as Rosie.

| | |
|---|---|
| ![Rosie pipeline](docs/images/rosie-pipeline-r1.png) **Rosie R1** | ![Daisy pipeline](docs/images/daisy-pipeline-d1.png) **Daisy D1** |
| ![Daisy unload pipeline](docs/images/daisy-pipeline-d2.jpeg) **Daisy D2** | |

## AMR workflow (FetchCore)
Jerry runs a single FetchCore action group, started by the first HTTP trigger:

1. Go to the START/STOP position and **wait for trigger** `daisy_done`.
2. Waypoint `wp_1`, **pick up the cart** at *Daisy cart pos*, waypoint `wp_2`, drive to `rosie_pos`.
3. **Send webhook** *Reached Rosie* and wait for `rosie_done`.
4. `wp_1`, **drop off the cart** at *Daisy cart pos*, send webhook *Reached Daisy*.
5. Wait for `daisy_done_2` and return to START/STOP.

Intermediate waypoints keep the AMR on a predictable path through the lab's narrow aisles between the machine tools.

| | |
|---|---|
| ![FetchCore workflow](docs/images/fetchcore-workflow.png) **Action group** with triggers and webhooks | ![FetchCore map](docs/images/fetchcore-map.png) **Lab map** with stations and waypoints |

## Lessons learned
- **Test integration early.** Every robot ran its own program correctly long before the full cycle worked end to end.
- **Webhooks are unreliable.** Lost or late HTTP callbacks stalled the cycle. A production system needs network health checks and a fallback channel.
- **Vision thresholds need tuning on site.** Lab lighting meant the landmark-matching thresholds had to be relaxed to detect the cart reliably.
- **Budget time for debugging.** Going from robots that each work alone to one integrated workflow took the most troubleshooting time.

## Repository layout
```
docs/
  images/   Workflow diagram, TM Flow and Node-RED screenshots, FetchCore setup, video stills
media/
  demo.mp4  Full end-to-end run
```
