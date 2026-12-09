# Storm Drain Lab

A browser game about designing a stormwater drainage system. Size the pipes so runoff from a storm flows to the outlet without flooding the street.

## Running the game

Open storm-drain-lab.html in any modern browser. No installation or internet connection is needed.

## How to play

1. Choose a level. Each one describes a street, its inlets, its slope, and its rainfall.
2. Click a pipe in the profile view to inspect it. The panel shows how much water the pipe carries and the capacity of each pipe size.
3. Choose a size for the selected pipe. Green sizes can carry the flow, and red sizes cannot.
4. Watch the status line for pipes under capacity. Keep the total cost within the budget.
5. Press Run storm to watch the rain fall and the water move through the pipes. Any overflow is reported by pipe number.

Stars depend on cost. Three stars need a passing design that costs no more than 92% of the budget.

## How the design works

Each pipe carries the runoff from every inlet upstream of it, so pipes near the outlet carry the most water. The game calculates:

- Runoff from each inlet using the rational method: Q = C × i × A ÷ 360, where Q is in cubic metres per second, i is rainfall in mm/h, and A is catchment area in hectares.
- Pipe capacity using Manning's equation for a circular pipe flowing full, with roughness n = 0.013: Q = (1/n) × A × R^(2/3) × √S.

## Pipe sizes

| Size   | Price per metre |
|--------|-----------------|
| 300 mm | ₹2,200          |
| 375 mm | ₹2,800          |
| 450 mm | ₹3,500          |
| 600 mm | ₹5,200          |
| 750 mm | ₹7,000          |
| 900 mm | ₹9,500          |
| 1050 mm | ₹11,500        |

## Levels

1. Quiet street: 5 inlets, 40 m spacing, 1.0% slope, budget ₹8,00,000.
2. Market road: 7 inlets, 35 m spacing, 0.6% slope, budget ₹15,20,000.
3. Flood-prone junction: 8 inlets, 30 m spacing, 0.4% slope, budget ₹22,00,000.

## Notes

- Pipe colour shows the state of each pipe: green is under 80% of capacity, amber is between 80% and 100%, and red is over capacity.
- The profile view shows a fixed cover depth of 1.5 m for all pipes. Real pipe depth, manholes, and connection details are not modelled.
- Progress (stars) is kept only for the current session.
