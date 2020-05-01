**Triangle count**

Compute the number of triangles passing through each vertex.
The algorithm is relatively straightforward and can be computed in three steps:

* Compute the set of neighbors for each vertex
* For each edge compute the intersection of the sets and send the count to both vertices.
* Compute the sum at each vertex and divide by two since each triangle is counted twice.

**Shortest path**

In graph theory, the shortest path problem is the problem of finding a path between two vertices (or nodes) in a graph such that the sum of the weights of its constituent edges is minimized.

The problem of finding the shortest path between two intersections on a road map may be modeled as a special case of the shortest path problem in graphs, where the vertices correspond to intersections and the edges correspond to road segments, each weighted by the length of the segment.


**PageRank**

PageRank (PR) is an algorithm used by Google Search to rank web pages in their search engine results. PageRank was named after Larry Page,[1] one of the founders of Google. PageRank is a way of measuring the importance of website pages. 

PageRank is a link analysis algorithm and it assigns a numerical weighting to each element of a hyperlinked set of documents, such as the World Wide Web, with the purpose of "measuring" its relative importance within the set. The algorithm may be applied to any collection of entities with reciprocal quotations and references.

LBA

Each node in the network is initially assigned to its own community. At every superstep, nodes send their community affiliation to all neighbors and update their state to the mode community affiliation of incoming messages.

LPA is a standard community detection algorithm for graphs. It is very inexpensive computationally, although (1) convergence is not guaranteed and (2) one can end up with trivial solutions (all nodes are identified into a single community).

Label propagation is a semi-supervised machine learning algorithm that assigns labels to previously unlabeled data points. At the start of the algorithm, a (generally small) subset of the data points have labels (or classifications). These labels are propagated to the unlabeled points throughout the course of the algorithm.

This algorithm is mainly used for Community detection. In our data set, the stations connected with each other forms a community. Stations having the same label do belong to same community.


BFS Algorithm

Breadth-first search (BFS) finds the shortest path(s) from one vertex (or a set of vertices) to another vertex (or a set of vertices). The beginning and end vertices are specified as Spark DataFrame expressions.

Breadth-first search (BFS) is an algorithm for traversing or searching tree or graph data structures. It starts at the tree root (or some arbitrary node of a graph, sometimes referred to as a 'search key'), and explores all of the neighbor nodes at the present depth prior to moving on to the nodes at the next depth level.

References
https://spark.apache.org/docs/2.2.1/api/java/org/apache/spark/graphx/lib/TriangleCount.html
https://en.wikipedia.org/wiki/PageRank
https://en.wikipedia.org/wiki/Shortest_path_problem
https://en.wikipedia.org/wiki/Label_propagation_algorithm
https://en.wikipedia.org/wiki/Breadth-first_search
