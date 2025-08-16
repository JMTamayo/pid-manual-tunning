# PID Manual Tuning

A Python project demonstrating manual PID (Proportional-Integral-Derivative) controller tuning using the Ziegler-Nichols method for a first-order system with time delay.

## Overview

This project implements PID controller parameter tuning for a system that controls LED intensity to achieve desired luminosity levels. The implementation uses the Ziegler-Nichols tuning method, which is a classical approach for determining initial PID parameters based on system step response characteristics.

## Features

- **Ziegler-Nichols Tuning Method**: Automated calculation of PID parameters (Kp, Ti, Td)
- **System Identification**: Analysis of step response data to extract system parameters
- **Transfer Function Modeling**: Creation of mathematical models using the Python Control library
- **Data Visualization**: Comprehensive plotting of system responses and control signals
- **Real Data Analysis**: Works with actual experimental data from LED-luminosity system

## System Description

The project analyzes a control system where:
- **Input**: LED intensity (control signal)
- **Output**: Luminosity (measured in lux)
- **System Type**: First-order system with time delay
- **Control Method**: PID controller

## Mathematical Background

### System Parameters
- **GAMMA (γ)**: System gain - the ratio of output change to input change
- **TAU (τ)**: Time constant - time to reach 63.2% of final value
- **THETA (θ)**: Time delay - dead time before system responds

### PID Parameters (Ziegler-Nichols Method)
- **Kp**: Proportional gain = 1.2 × τ/θ
- **Ti**: Integral time = 2 × τ  
- **Td**: Derivative time = 0.5 × τ

### Transfer Function
The system is modeled as:
```
G(s) = γ × e^(-θs) / (τs + 1)
```

## Requirements

- Python 3.13+
- JupyterLab 4.4.6+
- Control library 0.10.2+
- NumPy 2.3.2+
- Pandas 2.3.1+
- Matplotlib 3.10.5+

## Installation

1. Clone the repository:
```bash
git clone https://github.com/JMTamayo/pid-manual-tunning.git
cd pid-manual-tunning
```

2. Create and activate a virtual environment:
```bash
uv venv
```

3. Install dependencies:
```bash
uv sync
```

## Data Format

The project expects CSV data with the following columns:
- `time_ms`: Time in milliseconds
- `led_intensity`: LED intensity control signal (0.0 to 1.0)
- `luminosity_lux`: Measured luminosity in lux

## Project Structure

```
pid-manual-tunning/
├── README.md                 # This file
├── pid-manual-tunning.ipynb # Main Jupyter notebook
├── pyproject.toml           # Project configuration
├── uv.lock                  # Dependency lock file
└── data/                    # Data directory
   └── unit_step_response.csv # Sample step response data
```

## Development

### Code Quality
The project uses Ruff for code formatting and linting:
```bash
uv run ruff check .
uv run ruff format .
```

### Adding Dependencies
Add new dependencies to `pyproject.toml` and update the environment:
```bash
uv add <package-name>
```

## Results

The notebook demonstrates:
1. **System Identification**: Extracting τ = 6.37 ms and θ = 0.5 ms from experimental data
2. **PID Parameters**: Kp = 15.29, Ti = 12.74 ms, Td = 3.19 ms
3. **System Simulation**: Comparison of actual vs. simulated responses
4. **Control Performance**: Analysis of PID controller effectiveness

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Ensure code passes linting checks
5. Submit a pull request
