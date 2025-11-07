# Ant Colony Optimization for Traveling Salesman Problem (TSP)

A comprehensive implementation of the Ant Colony Optimization (ACO) algorithm to solve the Traveling Salesman Problem using Python and Jupyter Notebook.

## 📋 Overview

The Traveling Salesman Problem (TSP) is a classic optimization problem where a salesman must visit a set of cities exactly once and return to the starting city, minimizing the total distance traveled. This project implements the Ant Colony Optimization algorithm, a nature-inspired metaheuristic that simulates the foraging behavior of ants to find near-optimal solutions.

## 🐜 How Ant Colony Optimization Works

ACO is inspired by the way real ants find the shortest path between their nest and food sources:

1. **Pheromone Trails**: Ants deposit pheromones on paths they take
2. **Probabilistic Selection**: Other ants are more likely to follow paths with stronger pheromone trails
3. **Evaporation**: Pheromone trails evaporate over time, preventing convergence to suboptimal solutions
4. **Reinforcement**: Shorter paths accumulate more pheromone as ants complete them faster

### Algorithm Steps

1. **Initialization**: Set up pheromone trails uniformly across all edges
2. **Solution Construction**: Each ant builds a complete tour by probabilistically selecting cities based on:
   - Pheromone intensity (τ)
   - Distance heuristic (η = 1/distance)
3. **Pheromone Update**: 
   - Evaporate existing pheromones
   - Deposit new pheromones on edges used, inversely proportional to tour length
4. **Iteration**: Repeat until convergence or maximum iterations reached

## 🚀 Features

- **Complete ACO Implementation**: Full implementation with customizable parameters
- **City Generation**: Random city generation with configurable number of cities
- **Distance Matrix Calculation**: Euclidean distance computation between all cities
- **Visualization**: 
  - Path visualization showing the best solution
  - Convergence history plot
  - Parameter comparison charts
- **Performance Analysis**:
  - Parameter sensitivity testing (number of ants, evaporation rate)
  - Comparison with greedy nearest neighbor algorithm
- **Progress Tracking**: Real-time best distance updates during execution

## 📊 Key Parameters

| Parameter | Symbol | Description | Typical Range |
|-----------|--------|-------------|---------------|
| **Alpha (α)** | α | Pheromone importance factor | 0.5 - 2.0 |
| **Beta (β)** | β | Distance importance factor | 1.0 - 5.0 |
| **Evaporation Rate** | ρ | Rate at which pheromone evaporates | 0.1 - 0.9 |
| **Number of Ants** | m | Size of ant colony | 10 - 50 |
| **Iterations** | n | Number of algorithm iterations | 50 - 200 |
| **Q** | Q | Pheromone deposit factor | 1 - 100 |

### Parameter Effects

- **Higher α**: Ants follow pheromone trails more strongly (exploitation)
- **Higher β**: Ants prefer shorter distances more (greedy behavior)
- **Higher evaporation**: More exploration, slower convergence
- **More ants**: Better exploration but slower computation
- **More iterations**: Better solutions but longer runtime

## 📁 Project Structure

```
Ant_Colony_Algorithm_for_TSP/
├── ACP_Execution.ipynb    # Main Jupyter notebook with ACO implementation
├── README.md              # This file
└── LICENSE                # License information
```

## 🔧 Requirements

```python
numpy
matplotlib
```

Install dependencies:
```bash
pip install numpy matplotlib
```

## 💻 Usage

1. **Open the Jupyter Notebook**:
   ```bash
   jupyter notebook ACP_Execution.ipynb
   ```

2. **Run the cells sequentially**:
   - Import libraries
   - Define the ACO class
   - Generate cities and distance matrix
   - Run the optimization
   - Visualize results

3. **Customize parameters** in the ACO initialization:
   ```python
   aco = AntColonyOptimizer(
       distances=distances,
       n_ants=20,              # Number of ants
       n_iterations=100,        # Number of iterations
       alpha=1.0,               # Pheromone importance
       beta=2.0,                # Distance importance
       evaporation_rate=0.5,    # Evaporation rate
       q=100                    # Pheromone deposit factor
   )
   ```

## 📈 Example Results

The notebook includes:

1. **Best Path Visualization**: Shows the optimal route found by ACO
2. **Convergence Plot**: Displays how the solution improves over iterations
3. **Parameter Analysis**: Compares performance with different settings
4. **Algorithm Comparison**: Shows improvement over greedy nearest neighbor approach

Typical improvements over greedy algorithms: **5-20%** reduction in total distance

## 🧪 Experiments Included

The notebook contains several experiments:

1. **Basic ACO Execution**: Run ACO with default parameters
2. **Ant Count Analysis**: Test how the number of ants affects solution quality
3. **Evaporation Rate Analysis**: Examine the impact of pheromone evaporation
4. **Greedy Comparison**: Compare ACO with nearest neighbor heuristic

## 🎯 Advantages of ACO

- ✅ **Near-optimal solutions**: Finds high-quality solutions for complex problems
- ✅ **Parallelizable**: Multiple ants work independently
- ✅ **Flexible**: Easy to adapt to other optimization problems
- ✅ **Balanced**: Natural trade-off between exploration and exploitation
- ✅ **No gradient needed**: Works with discrete and combinatorial problems

## 📚 Applications Beyond TSP

ACO can be applied to many optimization problems:

- Vehicle routing
- Network routing
- Scheduling problems
- Graph coloring
- Protein folding
- Supply chain optimization

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Improve documentation
- Add new experiments

## 📝 License

See the [LICENSE](LICENSE) file for details.

## 📖 References

- Dorigo, M., & Stützle, T. (2004). *Ant Colony Optimization*. MIT Press.
- Dorigo, M., & Gambardella, L. M. (1997). Ant colony system: a cooperative learning approach to the traveling salesman problem. *IEEE Transactions on Evolutionary Computation*, 1(1), 53-66.

## 👨‍💻 Author

Created for educational purposes to demonstrate nature-inspired optimization algorithms.

---

**Note**: This implementation is designed for learning and experimentation. For production use with very large problem instances, consider more optimized implementations or specialized TSP solvers.
