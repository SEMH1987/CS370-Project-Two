# CS 370 Project Two: Treasure Maze Pirate Agent
## Project Summary
In this project, I trained a Deep Q-Learning reinforcement learning agent to navigate a maze and reach a treasure located in the bottom-right corner. 

* **Given Code:** The provided starter scaffold included the core environment setup (TreasureMaze.py), the memory buffer structure (GameExperience.py), the basic neural network architecture using Keras, visualization utility functions (show and play_game), and helper methods for state observation.
  
* **Code Created:** I implemented the full qtrain reinforcement learning loop. This involved setting up target network updates, configuring the epsilon-greedy exploration strategy and decay rate, implementing experience replay storage and mini-batch training, and adding valid action masking to prioritize legal moves. I also updated the play_game loop and reset logic to correctly test, evaluate, and display the pirate's solved path from various starting coordinates.
---
## Computer Science Reflection
### What do computer scientists do and why does it matter?
Computer scientists translate complex, real-world problems into structured computational models. In reinforcement learning, that means taking an abstract goal, like finding a target in an environment—and converting it into states, valid action spaces, and reward matrices. Building functional software matters because it automates decision-making processes, optimizes resource routes, and provides reliable solutions to problems that are too dynamic or large for manual rule-writing.

### How do I approach a problem as a computer scientist?
I approach problems through incremental development, systematic testing, and trial-and-error debugging. When training an agent, you cannot just write code and expect it to work on the first try. You have to inspect state inputs, monitor loss and win rates, and adjust hyperparameters like epsilon decay or target model update frequencies when training stalls. Breaking logic down into small, verifiable pieces makes it much easier to locate where an algorithm is getting stuck or making bad decisions.

### What are my ethical responsibilities to the end user and the organization?
My responsibility is to build software that is safe, reliable, and operates within explicit boundaries. AI models can easily pick up unwanted behaviors or fail unexpectedly when encountering edge cases. It is super important to implement things like hard constraints and override controls, rather than trusting a machine learning model blindly with autonomous decisions. Protecting user data, maintaining transparency about how a system functions, and verifying that code performs correctly under real-world conditions are core ethical duties.
