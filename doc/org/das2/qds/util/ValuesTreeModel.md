# org.das2.qds.util.ValuesTreeModelprovides a TreeModel representation of the dataset's properties.
ValuesTreeModel( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds )


ValuesTreeModel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> prefix, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds )


***
<a name="valuesTreeNode"></a>
# valuesTreeNode
valuesTreeNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> prefix, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/MutableTreeNode.html">javax.swing.tree.MutableTreeNode</a> aroot, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> sizeLimit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/MutableTreeNode.html">javax.swing.tree.MutableTreeNode</a>

return a tree node for the values of a dataset.

### Parameters:
prefix - prefix added to the each node, e.g. "value("
<br>aroot - the parent to which the nodes are added.
<br>ds - the dataset to represent.
<br>sizeLimit - the number of nodes to represent, e.g. 20, and ellipses (...) will represent the values not shown.

### Returns:
the node (aroot) is returned.

<a href="https://github.com/autoplot/dev/search?q=valuesTreeNode&unscoped_q=valuesTreeNode">[search for examples]</a>

***
<a name="valuesTreeNode2"></a>
# valuesTreeNode2
valuesTreeNode2( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> prefix, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeNode.html">javax.swing.tree.TreeNode</a> parent, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeNode.html">javax.swing.tree.TreeNode</a>

The valuesTreeNode implementation that uses MutableTreeNodes cannot scale to very large datasets, since all
 nodes are created immediately.  This implementation only queries the dataset as children are opened, and
 should eventually allow for exploration of any dataset.  This is not used right now in the metadata
 tab of Autoplot because the root node of the tree is a MutableTreeNode and all children must therefore
 be MutableTreeNodes.

### Parameters:
prefix - string prefix, a number of spaces to indent
<br>parent - the parent node
<br>ds - the dataset source of the values.

### Returns:
the tree node

<a href="https://github.com/autoplot/dev/search?q=valuesTreeNode2&unscoped_q=valuesTreeNode2">[search for examples]</a>

