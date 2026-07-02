# Maze Game with Reinforcement Learning

This project implements a Maze Game environment and demonstrates Reinforcement Learning (RL) techniques in Python to solve the maze.

---

## **Project Overview**

The Maze Game is an interactive grid-based environment where an agent learns to navigate from a starting point to the goal while avoiding obstacles. Reinforcement Learning algorithms are employed to train the agent to make optimal decisions at each step.

---

## **Features**

- **Maze Environment**: Grid-based maze with walls and a target.
- **Reinforcement Learning Agent**: Implemented using Q-Learning.
- **Visualization**: Real-time visualization of the agent's learning process.
- **Performance Tracking**: Tracks the agent's rewards and steps during training.

---

## **Tech Stack**

- **Python**: Core programming language.
- **NumPy**: For numerical operations.
- **Matplotlib**: For visualizing the learning process.
- **Pygame**: For rendering the maze environment.

---

## **Installation Instructions**

1. **Clone the Repository:**
   ```bash
   git clone https://gitlab.com/Chitti333/maze-rl.git
   ```
2. **Navigate to the Project Directory:**
   ```bash
   cd maze-rl
   ```
3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## **How to Run the Project**

```bash
python maze_rl.py
```

---

## **Project Structure**

```
maze-rl/
│
├── maze_rl.py          # Main RL implementation
├── environment.py      # Maze environment code
├── q_learning.py       # Q-Learning algorithm
├── utils.py            # Helper functions
├── requirements.txt    # Dependencies
└── README.md           # Project documentation
```

---

## **Reinforcement Learning Algorithm**

- **Q-Learning**: Model-free RL algorithm to find the best action for each state by maximizing cumulative rewards.
- **Reward System**:
  - Positive reward for reaching the goal.
  - Negative reward for hitting walls.
  - Small penalty for each step to encourage shorter paths.

---

## **Demo**



---

## **Future Improvements**

- Implement Deep Q-Learning (DQN).
- Add more complex mazes.
- Introduce different RL algorithms.

---

## **Contributors**

- **Chitti333** – [GitLab Profile](https://gitlab.com/Chitti333)

---
