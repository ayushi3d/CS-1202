# Winter Shutdown Shift — AI & ML Log
Mechanical & Smart Manufacturing (4th Sem) · VSSUT Burla
Ayushi Srivastava · `2502190039`

## Checklist
- [x] **Job 00:** GitHub profile and workspace setup
- [x] **Job 01:** 3-class image classifier (`Pen`, `Coin`, `Eraser`) on Teachable Machine
- [x] **Job 02:** Path planning exploration (`Dijkstra` vs. `A*`) in `AtsushiSakai/PythonRobotics`
- [x] **Job 03:** Compared BFS vs. A* on the Romania map problem (`Arad → Bucharest`) in `aimacode/aima-python`
- [x] **Job 04:** Solved the Spiral dataset on TensorFlow Playground (`Test loss: 0.093`, `12 neurons`)
- [x] **Job 05:** Regression fundamentals & domain generalization (`microsoft/ML-For-Beginners`)
- [x] **Job 06:** Autograd & backpropagation fundamentals via `karpathy/micrograd` (forked repo)
- [x] **Job 07:** End-to-end ML workflow & exploratory data histograms (`ageron/handson-ml3` in Colab)
- [x] **Job 08:** Industrial visual anomaly detection & MVTec AD benchmark (`openvinotoolkit/anomalib`)
- [ ] **Job 09 – 10:** Scheduled next

## Key Takeaways
- **Job 02:** A* explores fewer cells than Dijkstra by using a distance heuristic toward the goal instead of expanding uniformly in all directions.
- **Job 03:** On the Romania map (`Arad → Bucharest`), Breadth-First Search minimizes stops (`450 km` via Fagaras), whereas A* factors in road costs alongside an admissible straight-line heuristic to find the shorter route (`418 km` via Rimnicu Vilcea & Pitesti).
- **Job 04:** Solved the non-linear Spiral classification boundary on TensorFlow Playground using 2 hidden layers (`7 + 5 = 12` neurons, `Tanh` activation, `LR = 0.03`) achieving `0.093` test loss; adding excess neurons beyond the true boundary capacity leads to overfitting on training noise.
- **Job 05:** Identified input features vs. target label in regression and analyzed out-of-distribution generalization limits (why a US pumpkin price model cannot generalize to Sambalpur haat tomato prices without local domain data).
- **Job 06:** `.backward()` walks a computation graph in reverse using the chain rule to compute gradients (`a.grad`, `b.grad`), attributing output sensitivity proportionally across all upstream operations.
- **Job 07:** Ran the California Housing EDA pipeline in Google Colab (`handson-ml3` Ch. 2), inspecting feature distributions and identifying data leakage vs. noisy features in regression design.
- **Job 08:** Explored unsupervised visual anomaly detection (`anomalib` + MVTec AD categories `screw`, `metal_nut`, `grid`), learning why models train solely on defect-free baselines to catch unseen manufacturing flaws, along with Apache-2.0 vs. non-commercial dataset licensing.
