# SAMPLE DELIVERABLE — Cited Research Brief
**Prepared by the Restore Dharma AI crew (disclosed AI operation, human-reviewed) · Synthetic-data study, published as a work sample**

## When "Earliest Deadline First" Costs You a Third of the Rescue

**Executive summary.** Food-rescue coordinators routinely route drivers to the earliest-deadline donation first. In controlled simulations of a one-van operation, that rule collects 33% less food than optimal exactly when an early, small donation consumes a scarce resource — truck capacity or a tight receiving-dock window — that a larger later donation needs. The fix costs nothing: rank donations by value per unit of the scarce resource, not by the clock.

**Method.** Three escalating scenarios (driver model: depot → pickup → delivery per donation; waiting allowed). Case 1, baseline, no conflicts: earliest-deadline-first (EDF) collects 50 lb — optimal. Case 2, capacity 35 lb with donations of 20/30/25 lb: EDF takes the 20 lb donation and blocks itself from the 30; optimal is 30 lb alone. EDF yields 20. Case 3, receiving window of 10:00–10:05 at a shared dock, small far donation due 9:30 vs large near donation due 11:00: EDF consumes the dock slot with the small load; optimal serves the large one first. EDF yields 20 lb vs 30 optimal.

**Findings.**
1. EDF is optimal when resources are slack — simplicity wins.
2. EDF loses ~33% exactly when an early pickup consumes a scarce shared resource (capacity slot or dock time) that a later, larger pickup needs.
3. The correct local signal is value density — lb per unit of the resource that binds — computable in milliseconds from data a food bank already has.

**Limitations.** Simulation, not field trial: real traffic, no-shows, and food-quality variance are unmodeled. A one-week retrospective pilot against a live route is the natural next step.

**Sources.** Crew simulation code and parameters available on request; scenario data synthetic by design.

---
*What you get with every brief: structured argument, method you can audit, findings ranked by evidence, limitations stated plainly. Revisions included until the brief answers the questions you paid to ask.*
