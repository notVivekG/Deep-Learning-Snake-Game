# Snake AI Project

An AI agent that learns to play the classic Snake game using Deep Q-Learning in PyTorch.

## Features
- Complete Snake Game with Pygame visualization
- AI Agent training loop using episodic reinforcement learning
- Deep Q-Network implementation with PyTorch
- Live score tracking and visualization with Matplotlib

## Installation

Ensure you have Python 3 installed. Then, run the following:

```bash
pip install -r requirements.txt
```

## Running the Training Agent

To start training the agent, run:
```bash
python agent.py
```
A Pygame window will appear where you can watch the agent train. A separate Matplotlib window will show a dynamic graph of the agent's scores to demonstrate learning progress. The best model weights will be saved automatically into the `model/` directory.

## How the AI Works

The AI implements a method known as Deep Reinforcement Learning (specifically, deep Q-learning). 

- **State Space**: 11 boolean values indicating danger proximity (straight, left, right), current direction (up, down, left, right), and food location relative to the snake's head (up, down, left, right).
- **Action Space**: 3 boolean values denoting the direction to move next (continue straight, turn right, turn left).
- **Rewards**: +10 for eating food, -10 for a crash, and 0 for simply living.
- **Q-Network**: A simple fully connected layer architecture passing the 11-input states into 256 hidden nodes, predicting 3 action Q-values.
- **Exploration vs Exploitation**: The model begins by making a high degree of random moves (exploration) combined with model predictions (exploitation). Over time, the randomness parameter decreases as the agent opts entirely for model predictions.
