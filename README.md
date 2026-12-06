# 1D Motion Simulator

**Computational Physics SLA (Stage 3): Python Simulation of 1D Motion**
Shah & Anchor Kutchhi Engineering College | Electronic and Computer Science (ECS) – 2 / B

## Team

| Name | PRN | Roll No. |
|---|---|---|
| Sanvi Manjrekar | 126BTEC1050 | 54 |
| Shreshtha Mishra | 126BTEC1157 | 56 |
| Krutayan Pandey | 126BTEC1031 | 57 |
| Sachpreet Singh | 126BTEC1145 | 59 |

## Live demo

https://krutayan.github.io/1d-motion-simulator/

## About

A web version of our SLA-1 and SLA-2 Python program. It simulates a ball thrown vertically upward (no air resistance, constant gravity) using the explicit Euler time-step method, and compares the result with the exact kinematic equations.

## Features

- Inputs: launch speed, time step (dt) and gravity (Earth, Moon, Mars, Jupiter or custom)
- Results: maximum height, time of flight, landing velocity and number of steps, each shown next to the exact value
- Position-time and velocity-time graphs (simulated vs exact)
- Comparison of launch speeds 10, 20 and 30 m/s
- Error vs time step, as a graph and a table

## Physics used

- Position: y(t) = ut − ½gt²
- Velocity: v(t) = u − gt
- Time of flight: T = 2u/g
- Maximum height: H = u²/(2g)

Euler update at each step: `y = y + v·dt`, `v = v − g·dt`, `t = t + dt`, repeated until the position would become negative.

## How to run

Open `index.html` in any browser (internet is needed to load the Chart.js library). No installation is required.

## Built with

HTML, CSS, JavaScript and [Chart.js](https://www.chartjs.org/)
