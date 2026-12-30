Applied Mathematics & Aerospace Engineering Projects

Welcome to my technical project portfolio. This repository showcases my work in Python programming, applied and computational mathematics, scientific modeling, and aerospace engineering.

As an undergraduate student interested in applied mathematics, space systems, and aerospace engineering, I use these projects to strengthen my programming abilities, apply mathematical concepts to real-world problems, and develop practical technical experience.

My projects focus on using computation and mathematical models to explore problems related to satellite systems, orbital mechanics, and space mission analysis.

Projects

1. Satellite Orbit Simulator

Status: Initial Version and Altitude Comparison Completed

Technologies: Python, NumPy, Matplotlib, Google Colab

A Python-based computational project that models the fundamental mechanics of a satellite orbiting Earth. The project applies mathematical equations from orbital mechanics to calculate important orbital characteristics based on satellite altitude.

Objectives:

Calculate satellite orbital radius using its altitude above Earth's surface.

Determine orbital velocity using Earth's gravitational parameter.

Calculate the time required to complete one orbital revolution.

Investigate how changing satellite altitude affects orbital velocity and period.

Apply mathematical equations through Python programming.

Visualize and compare orbital characteristics using graphs.

Mathematical Concepts:

Orbital Radius:

[
r=R_E+h
]

Orbital Velocity:

[
v=\sqrt{\frac{\mu}{r}}
]

Orbital Period:

[
T=2\pi\sqrt{\frac{r^3}{\mu}}
]

Where:

(r) = Orbital radius

(R_E) = Earth's mean radius

(h) = Satellite altitude

(\mu) = Earth's gravitational parameter

(v) = Orbital velocity

(T) = Orbital period

Simulation Parameters:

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

Completed Experiments:

I expanded the initial model to investigate how orbital characteristics change at different satellite altitudes.

The altitude comparison included:

300 km

400 km

500 km

600 km

800 km

Using Python and Matplotlib, I calculated and graphed orbital velocity and orbital period across these altitudes.

Key Findings:

Orbital velocity decreases as satellite altitude increases.

Orbital period increases as satellite altitude increases.

Satellites at different altitudes have different orbital characteristics.

Scientific Assumptions and Limitations:

The model uses a simplified two-body gravitational system and assumes:

The satellite follows a circular orbit.

Earth is treated as a spherical body.

Earth's gravitational parameter remains constant.

Atmospheric drag and other external disturbances are ignored.

2. Space Mission Trajectory Model

Status: In Progress

Technologies: Python, NumPy, Matplotlib, Google Colab

A computational mathematics project exploring the relationship between spacecraft velocity, travel distance, and mission travel time.

The initial model investigates simplified spacecraft travel between two celestial bodies using mathematical equations and Python calculations. The project uses an Earth-to-Mars example to examine how different spacecraft velocities affect estimated travel times.

Objectives:

Calculate spacecraft travel time using distance and velocity.

Compare travel times across different velocity scenarios.

Investigate the mathematical relationship between velocity and travel time.

Use Python to perform calculations and organize simulation results.

Visualize the relationship between spacecraft velocity and travel time.

Develop a foundation for more advanced trajectory modeling.

Mathematical Concepts:

The initial model uses the constant-velocity equation:

[
t=\frac{d}{v}
]

Where:

(t) = Travel time

(d) = Distance traveled

(v) = Constant spacecraft velocity

Initial Simulation Parameters:

Parameter

Value

Departure Body

Earth

Destination Body

Mars

Assumed Distance

300,000,000 km

Scenario 1 Velocity

20 km/s

Scenario 2 Velocity

25 km/s

Scenario 3 Velocity

30 km/s

Initial Results:

Velocity

Estimated Travel Time

20 km/s

173.61 days

25 km/s

138.89 days

30 km/s

115.74 days

Current Project Focus:

The initial calculations demonstrate how increasing spacecraft velocity reduces estimated travel time when distance remains constant.

The project is being developed to introduce additional mathematical and computational concepts, including:

Acceleration and changing velocity.

Derivatives and rates of change.

Numerical methods.

More advanced trajectory modeling.

Scientific Assumptions and Limitations:

The initial model assumes constant velocity and a fixed travel distance. It does not account for planetary motion, gravitational effects, orbital transfers, or spacecraft propulsion constraints. Therefore, its travel times are educational estimates rather than realistic mission predictions.

Technologies & Tools

Technology

Application

Python

Programming and computational modeling

NumPy

Numerical calculations and array operations

Matplotlib

Scientific graphs and data visualization

Google Colab

Development and execution environment

Git & GitHub

Version control and project documentation

Technical Skills Developed

Through these projects, I am developing experience in:

Python programming

Applied and computational mathematics

Mathematical modeling

Numerical calculations

Scientific data visualization

Orbital mechanics

Aerospace engineering fundamentals

Computational problem-solving

Research-oriented technical development

Academic & Career Interests

My technical interests include:

Applied and computational mathematics

Aerospace engineering

Space systems engineering

Satellite systems and orbital mechanics

Spacecraft trajectory analysis

Planetary science and exploration

Scientific computing

I am particularly interested in exploring how mathematics and computational methods can contribute to the design, analysis, and development of spacecraft and space missions.

About This Repository

This portfolio is a continuing record of my technical development as an undergraduate student. Each project is an opportunity to strengthen my mathematical foundation, improve my programming skills, and gain practical experience applying computational techniques to engineering and scientific problems.

Additional projects and improvements will be documented as they are developed.
