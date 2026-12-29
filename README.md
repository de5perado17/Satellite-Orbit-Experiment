# Satellite-Orbit-Experiment
A Python-based satellite orbit simulation using mathematical models of circular orbital mechanics.

Project Overview

The Satellite Orbit Simulator is a beginner-level aerospace and computational mathematics project developed using Python. The project explores how satellites orbit Earth by applying fundamental orbital mechanics equations and computational methods.

The simulator calculates satellite orbital radius, orbital velocity, and orbital period based on a specified altitude above Earth's surface.

The purpose of this project is to explore the relationship between mathematics, programming, and aerospace engineering while developing practical computational skills.

Project Objectives: 

Calculate satellite orbital radius based on altitude.

Determine orbital velocity using Earth's gravitational parameter.

Calculate the time required for a satellite to complete one orbit.

Explore how changes in satellite altitude affect orbital characteristics.

Apply mathematical equations through Python programming.

Mathematical Concepts: 

The simulator uses three fundamental orbital mechanics equations.

1. Orbital Radius

Calculates the distance between Earth's center and the satellite.

[
r = R_E + h
]

2. Orbital Velocity

Calculates the velocity required to maintain a circular orbit.

[
v = \sqrt{\frac{\mu}{r}}
]

3. Orbital Period

Calculates the time required to complete one orbital revolution.

[
T = 2\pi\sqrt{\frac{r^3}{\mu}}
]

Where:

(r) = Orbital radius

(R_E) = Earth's mean radius

(h) = Satellite altitude

(\mu) = Earth's gravitational parameter

(v) = Orbital velocity

(T) = Orbital period

Technologies Used

Python – Primary programming language.

NumPy – Numerical calculations and array operations.

Matplotlib – Data visualization and orbital plotting.

Google Colab – Development and execution environment.

Project Features

User-defined satellite altitude.

Automatic orbital radius calculation.

Orbital velocity calculations.

Orbital period calculations.

Circular orbit visualization.

Comparison of orbital characteristics at different altitudes.

Simulation Parameters

The initial simulation uses the following values:

Parameter

Value

Earth's Mean Radius

6,371,000 m

Earth's Gravitational Parameter

3.986004418 × 10¹⁴ m³/s²

Initial Satellite Altitude

400 km

Orbital Model

Circular Orbit

Scientific Assumptions and Limitations

This project uses a simplified two-body gravitational model and assumes:

The satellite follows a circular orbit.

Earth is treated as a spherical body.

Earth's gravitational parameter remains constant.

Atmospheric drag and other external disturbances are ignored.

These assumptions allow the project to focus on fundamental orbital mechanics calculations.

Future Improvements

Potential improvements include:

Implementing elliptical orbit simulations.

Modeling multiple satellites simultaneously.

Adding interactive orbital visualizations.

Investigating orbital perturbations.

Incorporating atmospheric drag into more advanced models.

Developing satellite ground-track visualizations.

Skills Developed

Through this project, I developed foundational experience in:

Python programming.

Applied mathematics.

Computational problem-solving.

Orbital mechanics.

Scientific data visualization.

Mathematical modeling.

Author

An undergraduate student interested in applied and computational mathematics, aerospace engineering, satellite systems, and space exploration.

Project Status: Initial Version Completed

This project represents an ongoing exploration of computational mathematics and its applications to aerospace engineering.
