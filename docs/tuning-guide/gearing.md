[![Project Touge choriso's Tuning Bible](banner.png)](README.md)

# Gearing and gearbox

## In short

Gearing decides which rpm the engine is at in each corner and on each straight. The choice of gearbox (mass; with a manual clutch the shift time does not depend on the box) and the overall ratio are a medium-sized lever, about a second on a North lap ◐. Fine-tuning the gear steps is a small lever, under 0.5 s ◐. Tire diameter changes the overall ratio, so changing tire size always needs an FD correction ●.

Markers: ● confirmed in game or in the game code, ◐ from Touge's simulation model or inferred, not tested in the game, ○ real-car theory.

## How the game calculates it

1. Wheel torque = engine torque × gear × FD, and speed = rpm / (gear × FD) × tire radius ●.
2. The tire radius comes from its size: diameter = rim × 25.4 + 2 × width × profile / 100 (mm) ●. A larger diameter lengthens every gear by the same proportion.
3. The gearbox upgrade level (gearbox_1…6) multiplies FD by 0.98 / 0.95 / 0.92 / 0.90 / 0.87 / 0.84. At levels 3–6 every gear and the FD get a slider with a step of ×1.04 / 1.05 / 1.08 / 1.08, and the slider has 20 ticks per step ●.
4. Gearboxes can be swapped between all cars ●. Gearboxes have their own mass and shift delay ●:

| Gearbox (game name) | Gears | Mass | Shift delay |
| --- | --- | --- | --- |
| T50S (transmission_t50) | 6 | 35 kg | 0.25 s |
| T50 (transmission_t40) | 5 | 39 kg | 0.35 s |
| T60 (transmission_t40a) | 6 | 50 kg | 0.35 s |
| T70 (transmission_t50a) | 7 | 55 kg | 0.28 s |
| Cars' own 8-speeds (e.g. Lexus RC F, Alfa Giulia GTAm, M2 G87) | 8 | 50 kg | 0.3–0.5 s |
| Cars' own 6-speeds | 6 | 50 kg | 0.3–0.5 s |

## When you raise it

| Change | Expect | Too much | Experience |
| --- | --- | --- | --- |
| FD up (shorter) | Better acceleration in every gear, and more shifts. | Top gear runs out mid-straight and the car hits the limiter. | ◐ On a heavy sports car a shorter final drive (3.98 → 4.14) saved about 1 s. |
| Wider or taller tire | Diameter grows and every gear gets longer. | The car feels lazy out of corners. | ◐ Integra 285/40: +0.9 s; same with FD corrected −1.4 s; profile chosen so the diameter stays the same: −8.4 s. |
| Lower profile | Diameter shrinks and the gears get shorter. | Same as FD too high. | ◐ Correct FD = old FD × new diameter / old diameter, so only the tire changes. |
| Longer top gear | Top speed rises. | The gear goes unused and the other gears spread apart. | ● Size the top gear to the route's real top speed (North about 250 km/h) so every gear is used. |

## How it interacts and setup order

1. **Gearbox first.** The T50S won with every build, mostly because of its low mass (35 vs 50 kg) and short shift delay ◐. Gearbox mass costs about 0.04–0.07 s per kg on a North lap, so 15 kg is roughly 0.6–1.0 s ◐. The 8-speeds and the T70 were 1–3 s slower than the T50S even with every ratio searched to the route's top speed ◐, so the 8-speed advantage does not show in class C3 on North Touge v2.
2. **Top gear to the route's top speed.** Every gear in use, and top gear runs out just above the route's top speed ●.
   Touge's generated gearing ends top gear in a route-specific limiter band: 255–260 km/h on North Touge, Full Touge Run, Lighthouse Run and Touge Loop, 236–240 km/h on Fujiwara Run, and no band on Sunset Speedway ◐.
3. **Gear steps.** Sets proven good in the game are progressive: the lowest steps may stretch to 1.55, steps 3→4 and 4→5 at most about 1.30, and the last at most 1.35 ◐. An even 1.34 on every step made the upper gear steps too long ●.
4. **FD last**, to suit the engine curve. A wide power band tolerates a wider gearbox: on the Mini the 5-speed T50 was as good as the T50S in the model ◐.

| Factor | How it relates to gearing |
| --- | --- |
| Engine curve | A narrow power band needs close ratios so the engine is still in the band after a shift. |
| Tire size | Diameter multiplies every ratio. Keep the driven axle's diameter within ±2 % or correct FD. |
| Tire width | Width does not move the wheel's centre line. Only spacers and offset change track width ●. |
| Shift time | A short shift time favours close ratios and a long one wider ratios. In the game's physics the effect of shift time was too small to measure ◐. |

## Symptoms

| Phase | Symptom | Adjustment |
| --- | --- | --- |
| Straight | Top gear runs out before braking | FD down or longer top gear |
| Straight | Top gear is never used | FD up or shorter top gear |
| Exit | After a shift the engine drops below the power band | Close up that step (≤ 1.30) |
| Exit | The limiter arrives just before braking | Lengthen this gear or shift up earlier |
| All | The car feels lazy after new tires | Diameter grew: correct FD |
| All | An engine swap did not bring the expected gain | Search FD again for the new curve. For example, a final drive moved from 4.52 to 4.35 after an engine swap was 2.1 s faster in the game ●. |

## Final tip

Pick a light gearbox (T50S), size the top gear to the route's top speed and correct FD every time the tire size changes. Only then fine-tune the steps.

## Not yet confirmed and sources

- The model shifts by hand in a fixed 0.04 s with every gearbox, a value inside the range player runs support; the exact shift time is not confirmed ◐.
- The wide spread the model favoured (short first, long sixth) did not show up in the game, so it is not recommended ◐.
- Sources: Touge's gearing calculator and a search over 130 gearboxes on North Touge in C3.

---

← [Engine](engine.md) · [Contents](README.md) · [Glossary](glossary.md) →

<sub>Project Touge is an unofficial fan-made tool for CarX Street. It is not a CarX Technologies product.</sub>
