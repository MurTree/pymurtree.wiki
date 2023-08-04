pymurtree is implemented as a thin Python wrapper around the main C++ MurTree application. The main functionality of MurTree is exposed in pymurtree via the OptimalDecisionTreeClassifier class. Utility functions to load training datasets and export the tree in text and dot formats are also included in the python package.

# OptimalDecisionTreeClassifier class

[OptimalDecisionTreeClassifier.py](https://github.com/MurTree/pymurtree/blob/main/src/pymurtree/OptimalDecisionTreeClassifier.py)

**Methods**
- `constructor`: initialize the parameters of the model  
- `fit`: fit a decision tree classifier to the given training dataset
- `predict`: predict the labels for a set of features
- `score`: return the accuracy on the given test data and labels
- `depth`: return the depth of the tree
- `num_nodes`: return the number of nodes of the tree
- `export_text`: export decision tree in text format
- `export_dot`: export decision tree in DOT format

## `constructor`
Construct the object and initialize the model parameters.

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

<details>
<summary>Example</summary>

```python
>>> import pymurtree
>>> import numpy

# Create training data
>>> x = numpy.array([[0, 1, 0, 1], [1, 0, 0, 1], [1, 1, 0, 0]])
>>> y = numpy.array([5, 5, 4])

# Build tree classifier
>>> model = pymurtree.OptimalDecisionTreeClassifier()
>>> model.fit(x, y)
```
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

<details>
<summary>Example</summary>

```python
>>> import pymurtree
>>> import numpy

# Create training data
>>> x = numpy.array([[0, 1, 0, 1], [1, 0, 0, 1], [1, 1, 0, 0]])
>>> y = numpy.array([5, 5, 4])

# Build tree classifier
>>> model = pymurtree.OptimalDecisionTreeClassifier()
>>> model.fit(x, y)

# Predict labels for a new set of features
>>> ft = numpy.array([[1, 1, 0, 1], [0, 0, 1, 1], [1, 0, 1, 0]])
>>> labels = model.predict(ft)
>>> print(labels)
>>> [5 5 4]
```
</details>



## `score`
Return the misclassification score of the tree.

<details>
<summary>Parameters</summary>

- None
</details>

<details>
<summary>Returns</summary>

- **int**  
  Misclassification score of the tree.

</details>

<details>
<summary>Example</summary>   

```python
>>> import pymurtree
>>> clf = pymurtree.OptimalDecisionTreeClassifier()
...
>>> clf.score()
>>> 112
```
</details>



## `depth`
Return the depth of the decision tree.

<details>
<summary>Parameters</summary>

- None
</details>

<details>
<summary>Returns</summary>

- **int**  
  The maximum depth of the tree.

</details>

<details>
<summary>Example</summary>

```python
>>> import pymurtree
>>> clf = pymurtree.OptimalDecisionTreeClassifier()
...
>>> clf.depth()
>>> 4
```
</details>



## `num_nodes`
Return the number of nodes in the tree.

<details>
<summary>Parameters</summary>

- None
</details>

<details>
<summary>Returns</summary>

- **int**  
  Number of nodes in the tree.
</details>

<details>
<summary>Example</summary>   

```python
>>> import pymurtree
>>> clf = pymurtree.OptimalDecisionTreeClassifier()
...
>>> clf.num_nodes()
>>> 15
```
</details>



## `export_text`
Create a text representation of all the rules in the decision tree. Text is written to a file if a file path is given, otherwise it is displayed on screen (standard ouput).

<details>
<summary>Parameters</summary>

- **filepath: str, _optional_**  
  Name of the output file. If None, the result is displayed in the standard output.  
</details>

<details>
<summary>Returns</summary>

- None
</details>

<details>
<summary>Example</summary>   

```python
import pymurtree
import numpy

# Create training data
x = numpy.array([[0, 1, 0, 1], [1, 0, 0, 1], [1, 1, 0, 0]]) # features
y = numpy.array([5, 5, 4]) # labels

# Build tree classifier
clf = pymurtree.OptimalDecisionTreeClassifier()
clf.fit(x, y)

# Export tree in text format
clf.export_text()
#|---feature #3 is present
#|   |---class: 5
#|---feature #3 is missing
#|   |---class: 4

# Save tree in tree.txt
clf.export_text("tree.txt")
```
</details>



## `export_dot`
Export the decision tree in DOT format.  
This function generates a [GraphViz](https://graphviz.org/) representation of the decision tree, which is then written to the specified file. Once exported, graphical renderings can be generated using the Graphviz library:

```bash
dot -Tpdf tree.dot -o tree.pdf    (PDF format)
dot -Tpng tree.dot -o tree.png    (PNG format)
```

<details>
<summary>Parameters</summary>

- **filepath: str, _optional_**  
  Name of the output file. If None, the result is written to _tree.dot_
</details>

<details>
<summary>Returns</summary>

- None
</details>

<details>
<summary>Example</summary>   

```python
import pymurtree
import numpy

# Create training data
x = numpy.array([[0, 1, 0, 1], [1, 0, 0, 1], [1, 1, 0, 0]]) # features
y = numpy.array([5, 5, 4]) # labels

# Build tree classifier
clf = pymurtree.OptimalDecisionTreeClassifier()
clf.fit(x, y)

# Export tree in DOT format
clf.export_dot()
```

```bash
# On the command line:

# Render tree in png format using Graphviz
dot -Tpng tree.dot -o tree.png
open tree.png
```
![tree](https://github.com/MurTree/pymurtree/assets/126678808/83b51792-636f-4c9d-88ef-90148b30bd9c)

</details>


# Utility functions

[readdata.py](https://github.com/MurTree/pymurtree/blob/main/src/pymurtree/readdata.py)

**Utility functions**
- `read_from_file`: read features and labels from file into a pandas dataframe
- `load_data`: read features and labels from file into a numpy array

## `read_from_file`

## `load_data`

