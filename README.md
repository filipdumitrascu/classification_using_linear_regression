# Numerical Methods for Machine Learning (Octave)

Three problems solved with numerical methods in **GNU Octave**, from a probability model of a maze
to a neural network trained from scratch.

> `fmincg.m`, the optimizer used in task 3, was provided; everything else is my implementation.

| Task | Folder | Topic |
|---|---|---|
| 1 | `markov-is-coming/` | a robot escaping a maze, modelled as a **Markov chain** |
| 2 | `linear-regression/` | **linear, ridge and lasso regression**, trained by **gradient descent** and by the **normal equation** |
| 3 | `mnist-101/` | a **neural network** with one hidden layer that recognizes handwritten digits (MNIST) |

## 1. Markov chain maze

- The maze is read from a file and turned into a graph: one state per cell, plus a **win** and a
  **lose** state at the exits.
- From the adjacency matrix, the **link matrix** gives the probability of moving from each state
  to each neighbour (a row-stochastic matrix).
- The probability of winning from every cell is the solution of a linear system, solved with the
  iterative **Jacobi method** up to a tolerance.
- A **greedy heuristic** then walks from the start cell, always to the unvisited neighbour with the
  highest probability of winning, and prints the path.

## 2. Linear regression

- Reads data sets from text and CSV files and **one-hot encodes** the text columns.
- **Cost functions:** plain linear regression (mean squared error), **ridge** (L2 penalty) and
  **lasso** (L1 penalty).
- **Training:** batch **gradient descent**, and the **normal equation** solved with the
  **conjugate gradient** method, after checking that the system's matrix is positive definite.

## 3. Neural network on MNIST

- Shuffles the data and splits it into a training and a test set.
- A fully connected network with **one hidden layer** and sigmoid activations; weights start at
  small random values.
- The cost function runs **forward propagation**, computes the regularized cross-entropy cost
  over one-hot labels, then **backpropagation** for the gradient.
- Training minimizes the cost with `fmincg`; prediction takes the most likely class for each image.

## Run

From each task's folder, in Octave:

```octave
run task-1.m     % or task-2.m / task-3.m
```
