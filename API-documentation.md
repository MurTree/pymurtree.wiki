pymurtree is implemented as a thin Python wrapper around the main C++ MurTree application. The main functionality of MurTree is exposed in pymurtree via the OptimalDecisionTreeClassifier class. Utility functions to load training datasets and export the tree in text and dot formats are also included in the python package.

# OptimalDecisionTreeClassifier class

## Methods
- `constructor`: initialize the parameters of the model  
- `fit`: fit a decision tree classifier to the given training dataset
- `predict`: predict the labels for a set of features
- `score`: return the accuracy on the given test data and labels
- `depth`: return the depth of the tree
- `num_nodes`: return the number of nodes of the tree
- `export_text`: export the tree in text format
- `export_dot`: export the tree in DOT format

***

## `OptimalDecisionTreeClassifier (constructor)`
Constructs the object and initialized the model parameters.

<details>
<summary>Parameters</summary>

- **time: int, _default = 600_**  
  Maximum runtime given in seconds

- **max_depth: int, _default = 3_**
  Maximum allowed depth of the tree, where the depth is defined as the largest number of *decision/feature nodes* from the root to any leaf.  
  Depth greater than four is usually time consuming." 

- **max_num_nodes: int, _default = 7_**  
  Maximum number of decision/feature nodes allowed. Note that a tree with k feature nodes has k+1 leaf nodes.

- **sparse_coefficient: float, _default = 0.0_**  
  Assigns the penalty for using decision/feature nodes.  
  Large sparse coefficients will result in smaller trees.

- **verbose: bool, _default = True_**  
  Determines if the solver should print logging information to the standard output.

- **all_trees: bool, _default = True_**  
  Instructs the algorithm to compute trees using all allowed combinations of max-depth and max-num-nodes. Used to stress-test the algorithm.

- **incremental_frequency: bool, _default = True_**  
  Activate incremental frequency computation, which takes into account previously computed trees when recomputing the frequency.  
  In our experiments proved to be effective on all datasets.

- **similarity_lower_bound: bool, _default = True_**  
  Activate similarity-based lower bounding. Disabling this option may be better for some benchmarks, but on most of our tested datasets keeping this on was beneficial.

- **node_selection: int, _default = 0_**  
  Node selection strategy used to decide on whether the algorithm should examine the left or right child node first.  
  0 = dynamic  
  1 = post-order

- **feature_ordering: int, _default = 0_**  
  Feature ordering strategy used to determine the order in which features will be inspected in each node.  
  0 = in-order  
  1 = random  
  2 = gini  

- **random_seed: int, _default = 3_**  
  Random seed used only if the feature-ordering is set to random.  
  A seed of -1 assings the seed based on the current time.

- **cache_type: int, _default = 0_**  
  Cache type used to store computed subtrees. Needs to be determined experimentally.
  0 = dataset  
  1 = branch  
  2 = closure  
  'Dataset' is more powerful than 'branch' but may required more computational time.  
  'Closure' is experimental and typically slower than other options.

- **duplicate_factor: int, _default = 1_**   
  Duplicates the instances the given amount of times. Used for stress-testing the algorithm, not a practical parameter. 

</details>

<details>
<summary>Returns</summary>

- None

</details>

## `fit`
Build a decision tree classifier from the training set (x, y).

<details>
<summary>Parameters</summary>

- **x: numpyp.ndarray**  
The training features.

- **y: numpyp.ndarray**  
The class labels for the training features.

- **time: int, _default = 600_**  
  Maximum runtime given in seconds

- **time: int, _default = 600_**  
  Maximum runtime given in seconds

- **max_depth: int, _default = 3_**  
  Maximum allowed depth of the tree, where the depth is defined as the largest number of *decision/feature nodes* from the root to any leaf.  
  Depth greater than four is usually time consuming." 

- **max_num_nodes: int, _default = 7_**  
  Maximum number of decision/feature nodes allowed. Note that a tree with k feature nodes has k+1 leaf nodes.

- **sparse_coefficient: float, _default = 0.0_**  
  Assigns the penalty for using decision/feature nodes.  
  Large sparse coefficients will result in smaller trees.

- **verbose: bool, _default = True_**  
  Determines if the solver should print logging information to the standard output.

- **all_trees: bool, _default = True_**  
  Instructs the algorithm to compute trees using all allowed combinations of max-depth and max-num-nodes. Used to stress-test the algorithm.

- **incremental_frequency: bool, _default = True_**  
  Activate incremental frequency computation, which takes into account previously computed trees when recomputing the frequency.  
  In our experiments proved to be effective on all datasets.

- **similarity_lower_bound: bool, _default = True_**  
  Activate similarity-based lower bounding. Disabling this option may be better for some benchmarks, but on most of our tested datasets keeping this on was beneficial.

- **node_selection: int, _default = 0_**  
  Node selection strategy used to decide on whether the algorithm should examine the left or right child node first.  
  0 = dynamic  
  1 = post-order

- **feature_ordering: int, _default = 0_**  
  Feature ordering strategy used to determine the order in which features will be inspected in each node.  
  0 = in-order  
  1 = random  
  2 = gini  

- **random_seed: int, _default = 3_**  
  Random seed used only if the feature-ordering is set to random.  
  A seed of -1 assings the seed based on the current time.

- **cache_type: int, _default = 0_**  
  Cache type used to store computed subtrees. Needs to be determined experimentally.
  0 = dataset  
  1 = branch  
  2 = closure  
  'Dataset' is more powerful than 'branch' but may required more computational time.  
  'Closure' is experimental and typically slower than other options.

- **duplicate_factor: int, _default = 1_**   
  Duplicates the instances the given amount of times. Used for stress-testing the algorithm, not a practical parameter. 

</details>

<details>
<summary>Returns</summary>

- None

</details>


## `predict`
Predict the labels for a set of features

<details>
<summary>Parameters</summary>

- **x: numpy.ndarray**  
1D or 2D array with the set of features. Each row corresponds to an instance, and each column corresponds to a feature.

</details>

<details>
<summary>Returns</summary>

- **numpy.ndarray**  
1D array with the labels of the input features. The i-th element holds the label of the i-th instance in _x_.

</details>



