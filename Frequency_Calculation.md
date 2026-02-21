# 🧮 Frequency Calculation in Verilog

Generating a clock in Verilog requires converting a desired frequency into a delay value. Since a clock toggles every half cycle, we calculate the half-period and use it in the delay statement.

Understanding this conversion is essential for writing accurate simulation code.

---

# 1️⃣ Basic Relationship Between Frequency and Period

The fundamental relationship is:

Period = 1 / Frequency

Since a clock toggles every half period:

Half Period (Delay) = 1 / (2 × Frequency)

This half-period value is what we use after the `#` delay operator in Verilog.

---

# 2️⃣ Important: Role of `timescale`

The value written after `#` depends on the **time unit** defined in:
`timescale time_unit / time_precision

Example:
Here:
- Time unit = 1ns
- So `#1` means 1 nanosecond

If timescale changes, the delay value must be recalculated accordingly.

---

# 3️⃣ Practical Formula (Easy Method)

If your timescale is:
`timescale 1ns/1ps


Then you can use these shortcut formulas:

### 🔹 If Frequency is in MHz:

Delay = 500 / Frequency(MHz)

Example:

For 100 MHz:

Delay = 500 / 100 = 5

```verilog
always #5 clk = ~clk;
```

🔹 If Frequency is in GHz:

Delay = 0.5 / Frequency(GHz)

Example:

For 1 GHz:

Delay = 0.5 / 1 = 0.5

```verilog
always #0.5 clk = ~clk;
```

🔹 If Frequency is in kHz:

Delay = 500000 / Frequency(kHz)

Example:

For 50 kHz:

Delay = 500000 / 50 = 10000

```verilog
always #10000 clk = ~clk;
```

# 4️⃣ General Formula (Works for Any Timescale)

Delay = 1 / (2 × Frequency × Time_Unit)

Where:

Frequency is in Hz

Time_Unit is expressed in seconds

Example:

If:

timescale 1ps/1ps

Time_Unit = 1ps = 10⁻¹² seconds

You must convert properly before calculating delay.
---

# 5️⃣ Example: 750 MHz with timescale 1ns/1ps

Using MHz shortcut:

Delay = 500 / 750
Delay = 0.6667

```verilog
always #0.6667 clk = ~clk;
```

# 6️⃣ Key Notes

Fractional delays are allowed in simulation.

Ensure time precision supports required decimal accuracy.

Always verify timescale before calculating delay.

Incorrect timescale leads to wrong frequency generation.