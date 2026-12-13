# Imitation Learning for Vision-Based Robot Control

<img src="images/imitation_learning.png" alt="Left: what the camera sees. Right: the simplified version the model gets" width="650">

## Overview
This project implements an **imitation learning** approach for controlling a mobile robot using **visual input only**.  
A robot learns a policy that maps **RGB camera observations** to discrete control actions by imitating **human demonstrations**.

The task is formulated as a **supervised multi-class classification problem**, where each observation is classified into one of three actions:
- Turn left
- Turn right
- Move forward

The learned policies are evaluated both **offline** using classification metrics and **online** in a simulator to assess their real-time control performance and generalization to unseen environments.

---

## Problem Setup
- **Input:** RGB image of the robot’s surroundings  
- **Output:** Discrete action `{0: left, 1: right, 2: forward}`  
- **Learning paradigm:** Imitation Learning (Learning from Demonstrations)  
- **Environment:** Simulated robotic environment with multiple rooms  
- **Evaluation:** Classification metrics + simulation reward and success rate  

The robot must successfully navigate environments and collect objects using only its last visual observation, without memory or planning.

---

## Key Concepts
- Imitation Learning
- Supervised Classification
- Feature Engineering from Images
- Model Comparison (Classical ML vs Neural Networks)
- Policy Evaluation in Simulation
- Generalization to Unseen Environments

---

## Feature Engineering
The raw RGB observations are transformed into compact, environment-invariant representations:
- Conversion from **RGB to HSV**
- **Color-based masking** to isolate task-relevant objects
- **Spatial downsampling (max pooling)** to reduce dimensionality while preserving spatial structure

This approach reduces noise from the environment while retaining information needed for decision making, such as object position and distance.

---

## Models Evaluated
At least two types of models are compared:
- **Classical machine learning models** (e.g. Decision Trees, Random Forests)
- **Neural networks** (e.g. Convolutional Neural Networks)

Models are evaluated using:
- Macro F1-score (primary metric)
- Confusion matrices
- Bias–variance considerations
- Runtime performance during simulation

---

## Evaluation in Simulation
Trained classifiers are wrapped into **policy functions** and deployed in a simulator:
- Policies are tested over multiple randomized runs
- Performance is measured using:
  - Average reward
  - Success rate
- A separate environment is kept strictly for **final evaluation** to test generalization

---
