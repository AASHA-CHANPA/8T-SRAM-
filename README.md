6T and 8T SRAM Cell Design and Analysis in Cadence Virtuoso

This project focuses on the design, simulation, and comparative analysis of conventional 6T SRAM and read-decoupled 8T SRAM bitcells using Cadence Virtuoso. The objective was to evaluate memory-cell stability, read robustness, and noise margins under different operating conditions.

The work includes schematic design, transient simulations, Butterfly Curve analysis, and N-Curve characterization to quantify cell stability.

A. Design Methodology:-

1) Cell Ratio Analysis

Read stability was analyzed using Cell Ratio (CR):-

CR = (W/L)*PullDown / (W/L)*Access

Simulation results showed: Minimum CR ≈ 1.4
to ensure: V_bump < V_trip

2)  Pull-Up Ratio Analysis

Write ability was analyzed using Pull-Up Ratio (PR):-

PR = (W/L)*Access / (W/L)*PullUp

Simulation results showed: Maximum PR ≈ 1.3
to ensure: successful write operations.

B. Stability Analysis

1) Butterfly Curve Analysis

- Hold SNM (HSNM)
- Read SNM (RSNM)
- Write SNM (WSNM)

The 8T SRAM exhibited an undistorted butterfly curve due to complete read-port isolation.

2) N-Curve Analysis

- Static Voltage Noise Margin (SVNM)
- Static Current Noise Margin (SINM)
- Write Trip Voltage (WTV)
- Write Trip Current (WTI)



Results:-

1) The isolated read port completely eliminated read disturbance.

RSNM improved from: 284.13 mV to 630.4 mV

 RSNM improved by approximately 121%

2) Current Noise Immunity

SINM improved from: 245.45 µA to 547.8 µA

SINM improved by approximately 123%

This demonstrates that the 8T SRAM is robust not only against voltage noise but also against current-induced disturbances.












