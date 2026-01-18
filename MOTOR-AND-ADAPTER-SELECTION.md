# 7.1 MOTOR SIZING CALCULATIONS
###  X AXIS MOTOR CALCULATION
# Motor Torque Calculations (0.066 kg Load)

## Assumptions

| Parameter | Value |
|-----------|-------|
| Total moving mass (m) | 0.066 kg |
| Acceleration due to gravity (g) | 9.81 m/s² |
| Coefficient of friction (μ) | 0.13 |
| Effective screw radius for X & Y (r) | 0.004 m |
| Effective radius for Z-axis (rz) | 0.04 m |
| Factor of Safety (FOS) | 1.5 |
| Motor used | 30 RPM DC motor |

---

## Common Step (All Axes)

Convert mass to force:

F = m × g = 0.066 × 9.81 = 0.647 N

---

# X-AXIS CALCULATION

**Friction Force:**

F_f = μ × F = 0.13 × 0.647 = 0.084 N

**Torque before FOS:**

T = F_f × r = 0.084 × 0.004 = 0.000336 N·m

**Convert to N-mm:**

0.000336 × 1000 = 0.336 N-mm

**Total Torque (with FOS = 1.5):**

T_total = 0.336 × 1.5 = 0.504 N-mm

Required torque for X-axis = 0.504 N-mm

---

# Y-AXIS CALCULATION

Same load and same method as X-axis:

F_f = 0.084 N  
T = 0.336 N-mm  
T_total = 0.504 N-mm  

Required torque for Y-axis = 0.504 N-mm

---

# Z-AXIS CALCULATION (Lifting Case)

Here the motor must lift the full weight directly.

Lifting force:

F = 0.647 N

Torque required:

T = F × rz = 0.647 × 0.04 = 0.0259 N·m

Convert to N-cm:

0.0259 × 100 = 2.59 N-cm

Convert to N-mm:

2.59 × 10 = 25.9 N-mm

Required torque for Z-axis = 2.59 N-cm (25.9 N-mm)

---

## Final Summary

| Axis | Required Torque | Conclusion |
|------|----------------|------------|
| X | 0.504 N-mm | Easily achievable |
| Y | 0.504 N-mm | Easily achievable |
| Z | 2.59 N-cm | Achievable with a small geared 30 RPM DC motor |

---

## Conclusion

For a 0.066 kg load, a single 30 RPM geared DC motor is sufficient for all three axes. The highest torque requirement occurs in the Z-axis at 2.59 N-cm.


###  ADAPTER SELECTION:
ADAPTER SELECTION:
POWER VALUE = 12 × 1 × 1.2 = 14.4 W

BASED ON THE POWER VALUE CALCULATIONS, A 12V–2A ADAPTER IS SUITABLE TO RUN THE 12V DC MOTOR SAFELY AND EFFICIENTLY.