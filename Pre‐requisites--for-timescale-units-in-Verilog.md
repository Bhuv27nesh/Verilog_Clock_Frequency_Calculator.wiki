# ⏱ TIMESCALE PREREQUISITES IN VERILOG

Before generating clocks in Verilog, it is important to understand **timescale** and the order of time units.  

The timescale in Verilog is defined as:
```verilog
`timescale <time_unit> / <time_precision>
```

- **Time Unit** → defines the base unit for all delays (`#` values)  
- **Time Precision** → defines the resolution of simulation  

---

## 🔹 Common Time Units (from largest to smallest)

| Symbol | Full Name        | Value in Seconds |
|--------|------------------|----------------|
| 1s     | second           | 1              |
| 100ms  | hundred ms       | 1e-1           |
| 10ms   | ten ms           | 1e-2           |
| 1ms    | one ms           | 1e-3           |
| 100µs  | hundred microsec | 1e-4           |
| 10µs   | ten microsec     | 1e-5           |
| 1µs    | microsecond      | 1e-6           |
| 100ns  | hundred nanosec  | 1e-7           |
| 10ns   | ten nanosec      | 1e-8           |
| 1ns    | nanosecond       | 1e-9           |
| 100ps  | hundred picosec  | 1e-10          |
| 10ps   | ten picosec      | 1e-11          |
| 1ps    | picosecond       | 1e-12          |

---

## 🔹 Key Points

1. **Time Unit must be ≥ Time Precision**  
   - Simulator will throw errors or give wrong delays if precision is higher than unit.

2. **Choose unit based on target frequency**  
   - For MHz clocks → ns  
   - For GHz clocks → ps  
   - For kHz clocks → µs or ms  

3. **Delay calculation depends on time unit**  
   - Delay in `#` = half-period ÷ time unit  

---