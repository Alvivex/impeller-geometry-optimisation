# Impeller Geometry Optimization

A neural network-based system that finds optimal parameters for impeller designs with the objective of maximizing efficiency and performance.

## Overview

This project leverages machine learning to optimize impeller geometry, automating the design process that traditionally requires extensive computational fluid dynamics (CFD) simulations and manual iteration. The neural network learns the relationship between design parameters and performance metrics, enabling rapid exploration of the design space.

## Features

- **Neural Network Optimization**: Uses deep learning to predict impeller performance based on geometric parameters
- **Automated Design Search**: Efficiently explores design parameters to maximize efficiency and performance
- **Parameter Tuning**: Finds optimal configurations across multiple design variables
- **Performance Prediction**: Estimates efficiency metrics without running full CFD simulations

## Project Structure

The project is organized as Jupyter notebooks for interactive development and analysis:

- Exploratory data analysis
- Model training and validation
- Parameter optimization
- Results visualization and evaluation

## Requirements

- Python 3.7+
- TensorFlow/Keras or PyTorch (check notebooks for specific version)
- NumPy
- Pandas
- Matplotlib/Seaborn
- Jupyter Notebook

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Alvivex/impeller-geometry-optimisation.git
cd impeller-geometry-optimisation
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

## Usage

Open the notebooks in Jupyter and run cells sequentially. Each notebook is self-contained and documents the optimization workflow.

## Data

The project uses impeller design parameters and corresponding performance metrics. Details about data format and sources are documented within the notebooks.

## Model Architecture

The neural network is trained to predict impeller performance metrics based on geometric input parameters. The model facilitates rapid optimization by providing instant performance predictions.

## Results

The optimization process identifies design configurations that maximize efficiency while meeting performance constraints. Results are visualized within the notebooks.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for improvements and bug fixes.

## License

[Add appropriate license information here]

## Author

Alvivex

## Acknowledgments

- Inspired by advanced impeller design optimization techniques
- Built with modern machine learning frameworks

---

For questions or inquiries, please open an issue on the repository.
