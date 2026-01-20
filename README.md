# Traffic Light Controller using Verilog HDL

This project implements a **Finite State Machine (FSM) based Traffic Light Controller** using Verilog HDL.  
It simulates a standard traffic light sequence: **RED → GREEN → YELLOW → RED**.

---

## 📁 Project Folder Structure

Traffic_Light_Controller/
│
├── rtl/
│ └── traffic_light.v # Verilog RTL module
│
├── tb/
│ └── traffic_light_tb.v # Testbench for simulation
│
├── waves/
│ └── traffic.vcd # Waveform file generated during simulation
│
└── README.md # Project documentation

---

## 🧠 Project Description

- Implements sequential state transitions using FSM:
  - RED → GREEN → YELLOW → RED
- Supports clk and rst signals
- Outputs: red, yellow, green`
- Beginner-friendly RTL and testbench design for learning digital design concepts

---

## ⚡ How to Execute

### Step 1: Compile Verilog
Open terminal in the project folder and run:

bash
iverilog -o traffic_sim rtl/traffic_light.v tb/traffic_light_tb.v

### Step 2: Run Simulation
vvp traffic_sim

### Step 3: View Waveforms
gtkwave waves/traffic.vcd


Observe red, green, and yellow outputs changing sequentially.

You can zoom and navigate in GTKWave to analyze state transitions.

🔹 Expected Output

The traffic light states will cycle as follows:

State	red	yellow	green
RED	1	0	0
GREEN	0	0	1
YELLOW	0	1	0
RED	1	0	0

The waveform (traffic.vcd) will show these outputs toggling with each clock cycle after reset.

🔹 Tools Used

Verilog HDL for RTL design

Icarus Verilog for compilation and simulation

GTKWave for waveform analysis

VS Code (optional) as IDE

## 👨‍💻 Author
**Yash Mewade**  

## 📜 License
This project is for learning and academic purposes.