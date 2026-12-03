# GFM-Inverter — BESS Grid-Forming Fault Ride-Through

A single-page browser tool for assessing how well different battery sizes, inverter control technologies and line-interactive series reactors hold a customer's voltage during external grid faults, islanding and resynchronisation, and how much of an AI load's pulsing they keep off the utility. There is no build step and no server.

The current release is **`GFM-Inverter_RevN.html`**. `index.html` redirects to it, so the GitHub Pages root link always opens the current revision. Earlier revisions stay in the repository.

| Revision | Changes |
|---|---|
| A | First release |
| B | EMT (electromagnetic transient) solver alongside the RMS solver: three-phase instantaneous network with transformer saturation, current-zero interruption and an average-value inverter with inner current and voltage loops; waveform charts for customer voltage, BESS current and utility current |
| C | Typical transformer impedance and X/R for each case rating (IEEE C57.12.34 / C57.12.10 impedance, IEEE C37.010 X/R), with an option to enter nameplate values; Notes tab explaining the grid-forming technologies and every setting; no-BESS baseline run in both solvers for every scenario |
| D | Notes tab reorganised: general material first, then sub-tabs for droop, VSM, dVOC, grid-following and inner loops & limiting, each with a control block diagram (outer loop, virtual impedance, voltage and current loops, current limit, converter and filter, feedback paths) |
| E | "Plots to show" checkboxes on the Outputs tab to show or hide each chart (with Show all / Hide all); the choice is remembered in the browser and the PDF report includes only the charts shown |
| F | WECC REGFM_A1 (PNNL-35110) and REGFM_B1 (NREL/TP-5D00-90260) positive-sequence grid-forming models, run with the RMS solver only; their Notes sub-tabs come first and include the specification figures and Table 1 parameters; "Restore defaults" buttons for both models; the Inverter controls tab shows only the technologies used by a case; Notes explain which models are positive-sequence phasor and which run in EMT |
| N | Line-interactive example falls back to the generic GFM VSM when the EMT solver is selected (the WECC REGFM models are phasor-only). The stand-in cases are labelled in the results, and the status line notes the substitution |
| M | New cases default to REGFM_B1 (WECC VSM) inverter controls, and the line-interactive example uses REGFM_B1. The standard example keeps its droop / VSM / dVOC / GFL comparison |
| L | Circuit parameters tab reorganised into sub-tabs under the one-line diagram: transformer & output impedance, series reactor, pre-fault dispatch, EMS and the two EMT sections. The last sub-tab opened is remembered. The reactor X/R moved there from the Grid tab |
| K | <ul><li><b>Load model option "Entirely AI training load":</b> peak, idle %, period, time at peak, ramp, power factor, start time. It replaces the conventional P/Q; the ZIP shares still apply.</li>
<li><b>New charts:</b>
  <ul><li>grid active and reactive power delivered through the reactor;</li>
  <li>reactive power and power factor seen by the utility upstream of the reactor;</li>
  <li>customer load active power, reactive power and power factor.</li></ul></li>
<li><b>Other:</b>
  <ul><li>matching CSV columns;</li>
  <li>plot lines now break at gaps (dead bus, islanded utility);</li>
  <li>the line-interactive example uses the AI load model.</li></ul></li></ul> |
| J | Ride-through curve chart: tick boxes show or hide each curve (ITIC, SEMI F47, CBEMA 1977, fixed band) on its own. The first visit shows only the pass/fail criterion. The choice is remembered in the browser, and the PDF report draws the same curves |
| I | Outputs chart of customer voltage against ride-through curves (also in the PDF report). It plots each case's voltage–duration characteristic (longest continuous time below or above each voltage level, worst phase) on a log time axis against:<ul><li>ITIC;</li><li>SEMI F47;</li><li>the 1977 CBEMA curve (approximate);</li><li>the fixed band, when selected.</li></ul>The pass/fail criterion's prohibited region is shaded |
| H | Line-interactive BESS:
<ul><li>per-case series line reactor between the utility breaker and the customer bus (RMS and EMT);</li>
<li>AI load pulse event;</li>
<li>sync-check breaker close with active synchronising;</li>
<li>EMS smoothing, island frequency restoration and a hold-voltage (synchronous-condenser) pre-fault Q dispatch;</li>
<li>utility active power chart;</li>
<li>line-interactive results table (impedance split, load-pulse smoothing, utility ramp, reclose angle) in the tool, PDF and CSV;</li>
<li>reactor sizing figures on each case card;</li>
<li>"Load standard example", "Load line-interactive example" and "Undo example load" buttons on the BESS tab;</li>
<li>new Circuit parameters tab holding the transformer, pre-fault dispatch, EMS and EMT settings;</li>
<li>fault-location sliders on each fault event and under the one-line diagram, which now also appears on the Circuit parameters tab; all of them stay in step;</li>
<li>Notes sub-tab summarising the Rosendin BESSUPS and FlexGen filings.</li></ul>
With the new settings off, results match Rev G exactly |
| G | Resistances and X/R inputs can't be negative (fault R<sub>f</sub>, R<sub>e</sub>, R0/X0, X/R ≥ 0.1; fault location 0–100 %); the one-line diagram on the Grid tab shows the fault location as a percentage of the grid impedance from the POI and is repeated at the top of the Outputs tab; BESS power factor plot |

## System modelled

- **Utility source** – a Thevenin source defined by nominal voltage, available three-phase fault current, X/R ratio and zero-sequence ratios (X0/X1, R0/X0). The tool also shows the derived short-circuit MVA and single line-to-ground fault current.
- **Grid fault** – three-phase, single line-to-ground, line-to-line or double line-to-ground, with fault resistance, placed anywhere along the utility impedance (as a percentage of that impedance, measured from the customer bus), with a set duration.
- **Utility breaker** – opens to island the customer and can reclose, either straight away or on a sync check (angle, slip and voltage difference within limits).
- **Series line reactor** (optional, per case) – between the utility breaker and the customer bus, in % of the case's BESS rating, as three single-phase units (Z0 = Z1). This makes the case line-interactive. 0 % is a parallel BESS.
- **BESS** – connected through a YNd or Dyn transformer and an output (virtual) impedance, with a pre-fault P/Q dispatch.
- **Entirely AI customer load** (Customer load tab) – the whole load steps between idle and peak power each training period, with Q at a set power factor.
- **AI load pulses** – a trapezoidal 50 %-duty ΔP event with a set period and ramp, on top of the customer load.
- **EMS** – acts on the grid-forming power reference:
  - grid-power smoothing (low-pass grid target, per case);
  - island frequency restoration;
  - active synchronising before a sync-check close.
- **Customer load** – ZIP in the positive sequence with frequency sensitivity, constant impedance in the negative sequence, and no zero-sequence path.

## Inverter technologies

- **Grid-forming droop** – P–f and Q–V droop with a power-measurement filter.
- **Virtual synchronous machine (VSM)** – inertia, damping and droop.
- **Dispatchable virtual oscillator (dVOC)** – synchronisation gain η, voltage gain α and rotation κ.
- **WECC REGFM_A1** – the WECC droop grid-forming library model (PNNL-35110): P–f and Q–V droop with P and Q overload limiters and a transient current limit. Positive-sequence phasor model, RMS solver only.
- **WECC REGFM_B1** – the WECC virtual synchronous machine library model (NREL/TP-5D00-90260): swing equation with washout damping, PLL, voltage PI, steady-state current limiting with P/Q priority and a transient current limit. Positive-sequence phasor model, RMS solver only.
- **Grid-following baseline** – a PLL, a current-control lag, reactive-current fault ride-through K × (1 − V) with reactive priority, and IEEE 1547-style frequency and undervoltage trips.

Grid-forming inverters limit their highest phase current either by saturating the current reference or by adding an adaptive virtual impedance. In the negative sequence they either hold balanced voltage (and absorb negative-sequence current) or suppress it.

## Notes tab

The Notes tab explains grid-forming versus grid-following control and the settings common to every case, explains which models are positive-sequence phasor and which run in EMT, then has a sub-tab for each technology (REGFM_A1, REGFM_B1, droop, VSM, dVOC, grid-following) and for the inner loops and current limiting. Each sub-tab has a control block diagram, how the method works, its pros and cons, and its settings, with references.

## Study workflow

1. Define up to 8 battery cases, each with its own technology, MVA rating, MWh, initial state of charge, current limit and limiting options.
2. Choose or build a scenario on the Events tab: ride-through faults, islanding, reclosing, or customer load steps.
3. Every case runs against the same grid, load and events, in a background worker.
4. The Outputs tab overlays the cases:
   - customer voltage (worst phase), and the phase and sequence voltages for a selected case;
   - BESS frequency, current, P and Q;
   - utility current and state of charge.
5. With the no-BESS baseline on (default), the same scenario also runs with the battery, its transformer and its controls disconnected, shown in grey on the voltage and utility-current charts and as a row in the results table.
6. A ride-through-curve chart plots each case's worst-phase voltage against duration, with the ITIC, SEMI F47 and CBEMA 1977 envelopes drawn in.
7. With a reactor, an EMS, pulses or a sync-check close in the study, a line-interactive table reports:
   - the BESS share of a pulse step (impedance split);
   - load-pulse smoothing;
   - the fastest utility ramp;
   - when, and at what angle, the breaker reclosed.
8. A results table checks each case against the ITIC (CBEMA) curve, the SEMI F47 curve or a fixed voltage band, and reports whether it holds the customer voltage.

The charts support box zoom, event labels, per-series toggles, axis divisions and min/max labels.

## Project files and reports

- **Project info** – project name, client number, task number, document number and revision. Default file names are `<client>-<task>-calc-<document> Rev<revision> <project name> BESS fault ride-through study`.
- **Project files** – save as JSON or CSV, and open either format again. A project file holds every grid, case, control, load and event setting.
- **Reports** – export results to PDF (generated in the browser with jsPDF) or to CSV with all cases.

## Solvers

Choose the solver on the Outputs tab. Both run the same cases, events and ride-through check.

- **RMS phasor** – quasi-static sequence-network model, fast (a second or so for 5 cases).
- **EMT** – three-phase instantaneous model at a 10–50 µs step (a few seconds for 5 cases, run in parallel workers). It adds:
  - DC offset and the first-cycle response at fault inception (the inception angle follows the event time);
  - coupled source impedances, YNd/Dyn transformer units with magnetising saturation, a breaker that interrupts at current zero and fault arcs that clear at current zero;
  - an average-value inverter: voltage source behind an LC filter, proportional-resonant current loop (both sequences), capacitor-voltage loop tracking the internal voltage behind a virtual impedance, and the same droop, VSM, dVOC or PLL outer controls;
  - current limiting through a fast adaptive virtual impedance with an instantaneous clamp, so limiting has real dynamics and the first cycles can exceed the limit;
  - a DSOGI or raw-voltage SRF PLL for the grid-following baseline.

  EMT voltages and currents in the summary charts and the ride-through check are one-cycle sliding RMS values; three extra charts show the instantaneous waveforms. The results table adds the highest instantaneous BESS current. EMT CSV exports are thinned to at most 20,000 rows.

## Limitations

The RMS solver is a quasi-static phasor model using sequence networks:

- no electromagnetic or sub-cycle detail
- no DC offset, so currents are symmetrical RMS values
- network reactances held at nominal frequency
- inverter controls act on the positive sequence only

The EMT solver is an average-value model: no PWM switching ripple, and the inner-loop and filter parameters are typical values. Results near a ride-through boundary can differ between the two solvers, because EMT includes the first-cycle transient and finite-speed current limiting.

Default parameters are typical values; replace them with your equipment data before relying on results.
