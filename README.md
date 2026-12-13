# Imitation Learning for Vision-Based Robot Control

A robot that learns to collect yellow "ducks" in simulated rooms by copying how a human drives it. It uses only its camera image, with no map and no memory. Course project, TU Delft.

<img src="images/imitation_learning.png" alt="Left: what the camera sees. Right: the simplified version the model gets" width="650">

## How it works

1. **Data:** a human drives the robot, and every camera image is saved with the chosen action: left, right or forward.
2. **Features:** each image becomes two small 15×20 maps. One shows where it is yellow, the other shows the edges.
3. **Model:** a Random Forest picks the next action from these maps.

## Results

- Tested live in the simulator, in a room that was never used for training.
- A Decision Tree, a Random Forest and a neural network (CNN) were compared. The Random Forest was the most accurate and the least sensitive to its settings.
- Main weakness: it relies mostly on the yellow color, so it would struggle in a yellow room or with ducks of another color.

## Run it

```bash
conda env create -f environment.yml
conda activate RO47002_FA
jupyter lab RO47002-final-assignment-2025.ipynb
```

Section 5.4 of the notebook is a demo that runs on its own. It loads the trained model (`model.pkl`) and tests it in the test room.

## Files

| File | What it is |
|---|---|
| `RO47002-final-assignment-2025.ipynb` | The whole project, step by step |
| `model.pkl` | The trained Random Forest |
| `demonstrations/` | The recorded human drives |
| `student_data_collection.py` | Records new human drives |
| `pickup_objects_ro47002.py` | The simulator, from the TU Delft course |
