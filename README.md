# Kapitza's Pendulum

A rigid pendulum normally falls when you turn it upside down. If its pivot
vibrates up and down fast enough, it stays upright, with no feedback or control.
This project simulates that effect in Python and compares it with theory.

![Stability map](stability_map.png)

Each dot is one simulation: **blue** stays upright, **red** falls.
The black curve is the theoretical limit.

## Result

For small, fast vibrations, theory predicts that the pendulum stays upright when

$$A\,\omega > \sqrt{2gL}$$

where A is the vibration amplitude, ω its angular frequency and L the length.
The simulation agrees with this in **321 of 322** cases.

The exception is A = 0.30 m, ω = 15 rad/s, right at the limit (14.8 rad/s).
There the vibration is no longer small (30% of the length), so the formula is
less accurate. The starting tilt also matters: starting at 3.1 rad instead of
3.0, the pendulum stays up for the full 10 s.

## Method

- Rigid, massless rod with L = 1 m, g = 9.8 m/s², no friction
- Starts at rest at 3.0 rad (π is exactly upright)
- Semi-implicit Euler integration, 0.001 s time step, 10 s per run
- Counted as fallen if it moves more than 1.5 rad away from vertical

## Files

- `simple_pendulum.ipynb`: simple pendulum, the starting point
- `kapitza_pendulum.ipynb`: vibrating pivot and stability map

## Next steps

- Animation of the pendulum
- Friction
- Tabletop experiment to compare with the simulation
