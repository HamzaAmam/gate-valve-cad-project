# Gate Valve Design and Analysis

University of South Carolina, Spring 2026 · Creo Parametric · Team of five, led by Hamza Amam

A full gate valve built in Creo Parametric: every part modeled and drawn, assembled, checked in open and closed positions, analyzed for stress and heat, and the handwheel 3D-printed. The goal was a valve that moves from fully open to fully closed in one turn of the handwheel.

![Final assembly](images/gate-valve-assembly.jpg)

## What I did

- Led the five-person team and completed most of the modeling and analysis.
- Modeled the valve body, gate, handwheel, screws and nuts using revolves, patterns and helical sweeps for the threads.
- Made dimensioned engineering drawings for every part.
- Built a 43-component assembly (body, gate, handwheel, 16 nuts, 24 bolts) with pin and coincident constraints.
- Checked the open and closed gate positions with section views.
- Ran static stress studies on the stainless steel body, the gate (open and closed) and the ABS handwheel. The handwheel spokes came out as the weakest region.
- Ran a thermal study of hot fluid moving through the valve body.
- 3D-printed the handwheel on a Bambu Lab X1E, tuning temperature and speed so the spokes printed cleanly.

## Section views

![Section views, gate open and closed](images/gate-valve-section.jpg)

## Static analysis of the valve body

![Displacement plot of the valve body](images/gate-valve-static.jpg)

Stainless steel body, ends fixed, fluid pressure on the inner walls plus gravity. **Max displacement: 6.08 × 10⁻⁴ mm**, at the top of the bonnet.

## Thermal analysis of the valve body

![Temperature plot of the valve body](images/gate-valve-thermal.jpg)

Steady-state study with hot fluid on the inner surface. **Temperature range: 28.0 °C to 29.4 °C**, hottest at the bore and falling off toward the flanges and bonnet.

## 3D-printed handwheel

![3D-printed handwheel](images/gate-valve-print.jpg)

## Files

- [`Gate_Valve_Final_Project.pdf`](Gate_Valve_Final_Project.pdf): the full project presentation, with each part's modeling steps, drawings, analyses and assembly.

More of my work: [hamzaamam.com](https://hamzaamam.com)
