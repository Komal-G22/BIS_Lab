# 🧬 Bio-Inspired Systems – Optimization Algorithms

A collection of seven bio-inspired optimization algorithms implemented as part of the **Bio-Inspired Systems (BIS)** course. This repository contains pseudocode and algorithmic implementations based on natural phenomena such as animal behaviour, swarm intelligence, cellular systems, and biological evolution.

The project explores how nature-inspired computational techniques can be used to solve optimization problems by finding efficient and optimal solutions.

## 📌 About the Project

Bio-Inspired Computing is a field of computational intelligence that takes inspiration from biological systems and natural processes to develop problem-solving techniques.

This project covers seven important optimization algorithms, each inspired by a different natural phenomenon. These algorithms use different strategies such as population-based search, collective intelligence, evolutionary operations, and neighbourhood-based updates to find the best possible solutions.

## 📚 Algorithms Covered

| No. | Algorithm | Inspiration |
|---|---|---|
| 1 | Cuckoo Search Algorithm (CSA) | Cuckoo bird's egg-laying behaviour |
| 2 | Parallel Cellular Algorithm (PCA) | Cellular systems and neighbourhood interactions |
| 3 | Grey Wolf Optimizer (GWO) | Grey wolf hunting behaviour and hierarchy |
| 4 | Ant Colony Optimization (ACO) | Ants' pheromone-based pathfinding |
| 5 | Particle Swarm Optimization (PSO) | Bird flocking and fish schooling |
| 6 | Genetic Algorithm (GA) | Natural selection and biological evolution |
| 7 | Gene Expression Programming (GEP) | Gene expression and genetic programming |

---

## 🔍 Algorithm Descriptions

### 1. Cuckoo Search Algorithm (CSA)
Inspired by the brood parasitism behaviour of cuckoo birds.

- Initializes random nests representing possible solutions.
- Generates new solutions using Levy Flight.
- Replaces inferior solutions with better ones.
- Abandons a fraction of poor nests and explores new solutions.
- Returns the best solution found.

**Key Concepts:** Levy Flight, Nest Selection, Abandonment Probability.

### 2. Parallel Cellular Algorithm (PCA)
Based on cellular systems where each cell updates its value using information from neighbouring cells.

- Initializes a random grid.
- Retrieves neighbouring cells from the old grid.
- Calculates new cell values using the average of neighbours.
- Updates all cells in parallel.
- Evaluates solutions and maintains the best result.

**Key Concepts:** Cellular Grid, Neighbourhood, Parallel Processing, Average-Based Update.

### 3. Grey Wolf Optimizer (GWO)
Inspired by the social hierarchy and hunting mechanism of grey wolves.

The algorithm uses four levels of hierarchy:

- **Alpha:** Best solution.
- **Beta:** Second-best solution.
- **Delta:** Third-best solution.
- **Omega:** Remaining solutions.

Other wolves update their positions by following the three leading wolves.

**Key Concepts:** Alpha, Beta, Delta, Position Update, Hunting Behaviour.

### 4. Ant Colony Optimization (ACO)
Inspired by how ants find paths using pheromone trails.

- Initializes pheromone values.
- Each ant constructs a possible solution.
- Calculates the probability of selecting the next component.
- Evaluates completed solutions.
- Updates pheromone values based on solution quality.
- Returns the best solution.

**Key Concepts:** Pheromone, Heuristic Information, Probability, Evaporation.

### 5. Particle Swarm Optimization (PSO)
Inspired by the collective movement of birds and fish.

Each particle represents a possible solution and moves through the search space using:

- **Position (x):** Current location.
- **Velocity (v):** Movement direction and speed.
- **Personal Best (pbest):** Best solution found by an individual particle.
- **Global Best (gbest):** Best solution found by the entire swarm.

Particles continuously update their velocity and position to find better solutions.

**Key Concepts:** Swarm Intelligence, Velocity Update, Position Update, pbest, gbest.

### 6. Genetic Algorithm (GA)
Inspired by natural selection and genetic evolution.

- Initializes a population of random chromosomes.
- Evaluates the fitness of each chromosome.
- Selects parents based on fitness.
- Performs crossover to generate offspring.
- Applies mutation to introduce random changes.
- Creates a new population and updates the best solution.

**Key Concepts:** Population, Chromosomes, Fitness, Selection, Crossover, Mutation.

### 7. Gene Expression Programming (GEP)
A genetic programming approach in which chromosomes are decoded into expression trees.

- Defines function and terminal sets.
- Initializes valid chromosomes.
- Decodes chromosomes into expression trees.
- Evaluates the expressions using the objective function.
- Selects chromosomes based on fitness.
- Applies mutation, transposition, and recombination.
- Returns the decoded best chromosome.

**Key Concepts:** Chromosome, Head, Tail, Expression Tree, Decoding, Mutation, Transposition, Recombination.

---

## ⚙️ General Optimization Concepts

The algorithms use a common optimization framework:

- **Objective Function:** The function whose value needs to be optimized.
- **Minimization:** Finding the lowest possible value.
- **Maximization:** Finding the highest possible value.
- **Population:** A collection of possible solutions.
- **Fitness:** A measure of solution quality.
- **Iteration:** One repetition of the optimization process.
- **Best Solution:** The most effective solution found so far.

The objective function determines whether a lower or higher value is considered better.

## 📂 Repository Structure

```text
Bio-Inspired-Systems/
│
├── README.md
│
├── CSA/
│   └── cuckoo_search
│
├── PCA/
│   └── parallel_cellular_algorithm
│
├── GWO/
│   └── grey_wolf_optimizer
│
├── ACO/
│   └── ant_colony_optimization
│
├── PSO/
│   └── particle_swarm_optimization
│
├── GA/
│   └── genetic_algorithm
│
└── GEP/
    └── gene_expression_programming
```

*Note: The directory structure is a suggested organization. Adjust filenames and extensions according to the actual files uploaded to the repository.*

## 🎯 Learning Objectives

- Understand the fundamentals of bio-inspired computing.
- Study nature-inspired optimization techniques.
- Understand population-based and swarm-based algorithms.
- Learn how different algorithms generate and improve solutions.
- Explore evolutionary operations such as selection, crossover, and mutation.
- Understand the role of objective functions and fitness evaluation.
- Compare different approaches to optimization problems.

## 🎓 Course Information

- **Subject:** Bio-Inspired Systems (BIS)
- **Project Type:** Academic / Laboratory Programs
- **Topic:** Nature-Inspired Optimization Algorithms
- **Algorithms Covered:** 7

## 👩‍💻 Author

**Student Project – Bio-Inspired Systems**

## 📜 Disclaimer

This repository is intended for academic learning and educational purposes. The algorithms are presented as part of the Bio-Inspired Systems course to understand the working principles of nature-inspired optimization techniques.

---

⭐ If you find this repository useful for learning bio-inspired optimization algorithms, consider giving it a star!
