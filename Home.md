# Welcome to the Smart_Energy_Monitoring wiki!
## Overview

Project Title: Smart Energy Monitoring for Indian Hospitals
Timeline: August 2010 – October 2010 (Part-Time)
Location: VIT University, Vellore, India

This project demonstrates a low-cost IoT-based system for monitoring and optimizing energy consumption in hospital wards. It focuses on reducing energy waste, minimizing peak load, and providing actionable insights through data logging and analysis.

## Objective

Monitor energy usage in real-time using Arduino CT sensors and RS‑485 communication.

Collect data to CSV for analysis.

Identify potential energy savings (~15%) in HVAC and lighting systems.

## Methodology

Hardware: Arduino Uno with CT sensors measuring current.

Communication: RS‑485 to a central PC.

Data Logging: CSV format, with optional MATLAB/Simulink simulations.

Analysis: Use Python for visualization and statistical analysis.

Modernization (2025): Added reproducibility via environment.yml/pyproject.toml and CI examples.

## Demo

Synthetic replay of RS‑485 data using mock payloads.

Python scripts generate plots of energy usage.

Metrics exported as CSV and PNG for verification.

## Repository Structure
Smart_Energy_Monitoring/
│── data/             # CSV input files
│── demo/             # Demo scripts & synthetic data
│── plots/            # Generated charts
│── rs485_logs/       # Logs from mock/simulated runs
│── src/              # Main Python scripts
│── tests/            # Pytest scripts for mock testing
│── environment.yml   # Conda environment
│── pyproject.toml    # Modern pinned dependencies
│── README.md

## Getting Started

Run in 3 commands:

conda env create -f environment.yml
conda activate smart-energy
python demo/demo_signal_pipeline.py

## Results

Visualized hourly energy consumption.

Identified 15% potential energy savings.

Generated reproducible metrics and charts.

## Notes

Original work done in 2010; modernization in 2025 focuses on reproducibility, documentation, and CI testing.

RS‑485 hardware required for actual runs; synthetic data used for CI/demo.

## Links

GitHub Repo: [Smart Energy Monitoring](https://github.com/Dineshkumarsammeta/Smart_Energy_Monitoring)

linkedin :[Sammeta Dinesh Kumar](www.linkedin.com/in/dineshsammeta)

Portfolio: [Sammeta Dinesh Kumar](https://dineshkumarsammeta.github.io/)# # ## 