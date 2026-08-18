# Gauss Elimination Solver | حل جاوس

An interactive web tool that solves systems of linear equations using Gauss Elimination (row reduction), with a full step-by-step breakdown of the process and a graph of the equations. Built with an Arabic (RTL) interface.

**Live demo:** https://apro900.github.io/Gauss-Elimination-solver/

## What It Does

- Lets you set the number of equations and unknowns, then build a coefficient matrix
- Solves the system using Gauss Elimination
- Displays every row operation step by step (row swaps, scaling, elimination) — not just the final answer
- Classifies the system's solution type: unique solution, infinite solutions, or no solution — based on the rank of the coefficient matrix vs. the augmented matrix
- Plots the equations on a graph (for 2-variable systems) and highlights the solution point when one exists
- Includes exact fraction arithmetic so results aren't rounded to decimals

## Tech Stack

- Plain **HTML, CSS, and JavaScript** — no frameworks or external libraries (aside from Google Fonts)
- Runs entirely in the browser, no backend required

## About This Project

This was built as a linear algebra course assignment. The assignment allowed — and in this case required — using AI tools to build it, since the class had no prior web development background. My role was directing what the tool should do (the math logic, the step-by-step display, the solution classification), testing it against different systems of equations, and refining the behavior; the implementation code itself was AI-generated.

I'm sharing it here as-is, with that context, rather than presenting it as hand-written code I don't yet have the background to write from scratch.

## How to Run

No installation needed — just open `index.html` in any browser. Or use the [live version](https://apro900.github.io/Gauss-Elimination-solver/).
