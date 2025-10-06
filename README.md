# Geothermal Datathon

## Stage 1 - Fracture Planes Detection

We divided the problem into two possible solutions: a planar k-means clustering algorithm solved in 3D space, and a PCA reduction from 3 to 2 variables followed by k-means clustering.

### Planar k-means clustering (PKM)

The idea was to use 3D space with k-means clustering, but since k-means is based on distances to randomly distributed nodes, it tends to group points into proximity spheres.
Fractures are distributed as planes, so to honor this behavior we developed a planar k-means clustering with a gradient descent approach.

#### Steps:

1.	Create initial random nodes defined by X, Y, and Z coordinates.
2.	For each node, create random variables a, b, c and calculate d so that each plane passes through the corresponding node, according to the plane equation aX + bY + cZ + d = 0.
3.	Define the cluster assigned to each point based on the distance to the created planes.
4.	Calculate the loss function and the partial derivatives for every parameter.
5.	Update the parameters of the planes using the partial derivatives and a learning rate.
6.	Iterate steps 3–5 until the partial derivatives approach zero.

We implemented this solution for a dummy dataset with a single perfect plane created from a mathematical equation. The single plane was successfully adjusted. However, when applied to the full dataset, the algorithm did not converge — partial derivatives could not reach zero.

#### PKM Challenges and Thoughts

The PKM did not converge to a minimum loss. Increasing the number of iterations improved results but required excessive computation time. Increasing the learning rate caused instability. Possible improvements:
- More iterations (but higher computation time).
- Hyperparameter tuning — our learning rate was very low to maintain stability.
- Improve efficiency (the algorithm was coded in VBA inside Excel; a Python version could be faster).
- Implement stability functions for higher learning rates.
- Reconsider cluster reassignment frequency to avoid excessive recalculations.
- Detect and remove outliers that distort plane adjustments.

Despite convergence issues, this approach mimics fracture geometries and could be improved with more advanced mathematical methods.

### PCA & 2D k-means Clustering

We reduced the number of dimensions from three to two to improve clustering efficiency. PCA preserves spatial relationships so points close in space remain close in the 2D projection.

#### Steps:

1.	Reduce dimensions using PCA.
2.	Apply k-means clustering.
3.	Determine plane parameters a, b, c, and d for each cluster using aX + bY + cZ + d = 0.
4.	Visualize points and planes to confirm proper adjustment.
5.	Optimize the number of clusters.

#### Advantages:

1.	Flexibility to change the number of planes.
2.	Easy implementation (e.g., using KNIME).
3.	Improved classification compared to 3D k-means.
4.	Simplified visualization and data handling while maintaining spatial meaning.

#### Disadvantages:

1.	Indirect classification due to dimension reduction.
2.	Sensitivity to initial node placement.
3.	Some points poorly classified.
4.	Time-consuming PCA and cluster optimization.

## Stage 2 - Producer Well Placement

### Introduction

The goal is to determine the optimal location for the production well 16B(78)-32 in the EGS.
Using the interpreted fracture network and nominal well separation, we aim to maximize hydraulic connection and total surface area along these connections.
We developed a genetic algorithm in Python that generates random producer well candidates. Each well is evaluated based on its intersection with fracture planes and a fitness (loss) function. The algorithm evolves the population to maximize total fracture path distance.

#### Genetic Algorithm

A genetic algorithm (GA) is an optimization technique inspired by natural selection. It evolves a population of potential solutions to find the best one.

### Steps:

1.	Initialization: Generate an initial population of candidate wells, each defined by two 3D points (start and end).
2.	Evaluation: Assess each individual using an objective (fitness) function.
3.	Selection: Retain individuals with higher fitness using tournament selection.
4.	Genetic Operators:
    - Crossover: Combine coordinates from two parents at a random split point.
    - Mutation: Randomly alter two coordinates (±3 ft) in a selected individual.
5.	Replacement: New offspring replace the least fit individuals.
6.	Termination: Repeat until convergence or after a set number of generations.

Through multiple generations, the GA explores the solution space, converging toward an optimal well location.

Fitness Function

The algorithm calculates the water path distance between injector and producer:
1.	For each well, find intersections with fracture planes.
2.	For each intersected plane, measure the distance between injector and producer intersection points.
3.	Sum these distances — the result is the fitness value.

Maximizing this value maximizes rock–fluid contact time, improving heat exchange.

### Advantages of the Genetic Algorithm:

- Represents physical water flow behavior.
- Can incorporate complex hydraulic and thermal variables.
- Fully automated and efficient.
- Parameters easily optimized.
- Handles any number of fracture planes.
- Produces probabilistic, multi-solution outputs.

### Improvements:

- Modify the fitness function to include:
    - Water and heat flow representation.
    - Permeability variations near fracture tips.
    - Pressure drops due to longer flow paths.
    - Secondary fracture plane interactions.
- Consider power balance by dividing injection power by extracted power to assess system efficiency.
