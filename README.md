# Power_plant
# Power Plant Energy Output Prediction

A neural network model to predict net hourly electrical energy output of a power plant based on operational parameters.

## Dataset

- **Records:** 9,568
- **Features:** 4 (AT, V, AP, RH)
- **Target:** PE (Energy Output)

| Feature | Description |
|---------|-------------|
| AT | Ambient Temperature |
| V | Exhaust Vacuum |
| AP | Ambient Pressure |
| RH | Relative Humidity |
## Model Architecture

- Activation: ReLU
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)

## Results

| Metric | Value |
|--------|-------|
| Training MSE | 19.29 |
| Testing MSE | 17.31 |
| R² Score | 0.94 |

## Requirements

- pandas
- numpy
- scikit-learn
- torch
- matplotlib

## How to Run

1. Install dependencies
2. Place `powerplant_data.csv` in the same directory
3. Run the Jupyter notebook

## Training

- 80/20 train-test split
- StandardScaler for feature normalization
- 100 epochs with batch size 32
- Best model saved as `best_model.pt`

## License

MIT
