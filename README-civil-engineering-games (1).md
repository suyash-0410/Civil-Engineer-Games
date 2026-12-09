# Civil Engineering Games

A collection of three browser-based games that teach core civil engineering ideas through hands-on design and testing.

## Games included

1. Truss Lab (truss-lab.html): build bridge trusses from joints and members, then apply a load to see which members are in tension, which are in compression, and whether the structure holds.
2. Concrete Mix Lab (concrete-mix-lab.html): adjust water content and the water-cement ratio to meet the strength, workability, and cost requirements for each construction site.
3. Storm Drain Lab (storm-drain-lab.html): size the pipes of a street drainage system so storm runoff flows to the outlet without flooding, while keeping costs within budget.

## Running the games

Open any HTML file in a modern browser. Each game is a single self-contained file, so no installation, server, or internet connection is needed.

## Files

- truss-lab.html
- concrete-mix-lab.html
- storm-drain-lab.html
- README-truss-lab.md (game guide)
- README-concrete-mix-lab.md (game guide)
- README-storm-drain-lab.md (game guide)
- README-civil-engineering-games.md (this file)

## What the games teach

Truss Lab covers:
- Tension and compression in structural members
- Why triangulation keeps a structure stable
- How bending in a longer span increases the forces in chord members
- The trade-off between member capacity and cost

Concrete Mix Lab covers:
- The relationship between water-cement ratio and strength (Abrams' law)
- Workability and slump
- Cement content limits and their effect on cost
- Matching a mix to a site's exposure and performance needs

Storm Drain Lab covers:
- Runoff estimation with the rational method (Q = C × i × A ÷ 360)
- Pipe capacity under full flow using Manning's equation
- How flow accumulates downstream and why pipes must grow toward the outlet
- Balancing hydraulic capacity against construction cost

## Design approach

All three games use immediate feedback. Each level sets requirements, the player makes a design change, and the result appears straight away. Levels get harder by adding loads, exposure, or storm intensity, and each one focuses attention on a single concept.

## Limitations

- Truss Lab uses a linear static solver. For statically indeterminate designs, member forces are approximate, and self-weight, buckling, and connections are not modelled.
- Concrete Mix Lab uses a simplified teaching model. Strength, slump, and cost are estimates and are not substitutes for real mix design standards.
- Storm Drain Lab assumes a fixed pipe cover depth, a single roughness value, and uniform runoff per inlet. Manholes and connection losses are not modelled.
- Budgets, prices, and capacities are tuned for play, not for design codes or real market rates.
- Progress (stars) is kept only for the current session.

## Intended audience

Civil engineering students and anyone curious about how structures, materials, and water systems work.
