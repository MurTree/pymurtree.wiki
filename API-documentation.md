# pymurtree API

pymurtree is implemented as a thin Python wrapper around the main C++ MurTree application. The main functionality of MurTree is exposed in pymurtree via the OptimalDecisionTreeClassifier class. Utility functions to load training datasets and export the tree in text and dot formats are also included in the python package.

## OptimalDecisionTreeClassifier class

### Methods
- `constructor`: initialize the parameters of the model  
- `fit`: fit a decision tree classifier to the given training datset
- `predict`: predict the labels for a set of features
- `score`: return the accuracy on the given test data and labels
- `depth`: return the depth of the tree
- `num_nodes`: return the number of nodes of the tree
- `export_text`: export the tree in text format
- `export_dot`: export the tree in DOT format

***

### `OptimalDecisionTreeClassifier (constructor)`

**Parameters**

| Name | Type | Default  | Description  |
|:-----|:----:|:--------:|:-------------|
| time | int  | 600      | maximum runtime in seconds |
| max_depth | int | 3 | maximum allowed depth of the tree |
| max_num_nodes | int | 7 | maximum number of decision/feature nodes allowed |
| sparse_coefficient | float | 0.0 | penalty for using decision/feature nodes (large sparse coefficients will result in smaller trees) |
| verbose | bool | True | print logging information to the standard output |
| all_trees | bool | True | -- |
| incremental_frequency | bool | True | -- |
| similarity_lower_bound | bool | True | -- |
| node_selection | int | 0 | -- |
| feature_ordering | int | 0 | -- |
| random_seed | int | 3 | -- |
| cache_type | int | 0 | -- |
| duplicate_factor | int | 1 | -- |

***

### `OptimalDecisionTreeClassifier (constructor)`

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

- **random_seed: int, _default = 3_**  

- **cache_type: int, _default = 0_**  

- **duplicate_factor: int, _default = 1_**  
</details>

<details>
<summary>Returns</summary>
- None
</details>


## load_data function

The load_data utlity function provides a 

