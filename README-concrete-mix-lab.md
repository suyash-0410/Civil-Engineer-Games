# Concrete Mix Lab

A browser game about designing concrete mixes. Adjust the water content and water-cement ratio to meet the strength, workability, and cost requirements for each construction site.

## Running the game

Open concrete-mix-lab.html in any modern browser. No installation or internet connection is needed.

## How to play

1. Choose a level. Each one describes a site, such as a house footing, a marine pier, or a bridge deck.
2. Move the two sliders: water content and water-cement ratio.
3. Watch the requirements checklist and meters. Green means the requirement is met.
4. Press Break test cube to see whether the cube cracks at the predicted strength.
5. Press Submit mix to check every requirement. Meeting all of them clears the level.

Stars depend on cost and strength margin. Three stars need a cost at or below 90% of the budget and a strength at least 10% above the target.

## Requirements

- Strength: at least the level's target in MPa.
- Water-cement ratio: no higher than the level's limit.
- Slump: within the range for the site.
- Cement: between 280 and 480 kg/m³.
- Cost: no more than the budget per cubic metre.

## Levels

1. Strip footing: 25 MPa target, budget ₹3200 per m³.
2. Marine pier: 35 MPa target, water-cement ratio at most 0.45, budget ₹3800 per m³.
3. Bridge deck: 40 MPa target, water-cement ratio at most 0.42, budget ₹4400 per m³.

## Note

The game uses a simplified teaching model: strength from Abrams' law, and rough estimates for slump and cost. It shows the trade-offs in concrete design but is not a substitute for real mix design standards.
