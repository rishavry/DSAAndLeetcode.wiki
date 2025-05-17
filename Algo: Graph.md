* A <b>graph algorithm</b> is a one that deals with <b>answering questions that involve graphs</b>.

* There are <b>6 significant</b> graph algorithms: <b>Dijkstra, Kruskal, Prim, Floyd-Warshall, Bellman-Ford, and Kahn’s Algorithm for Topological Sorting</b>.

* The <b>Minimum Spanning Tree(MST)</b> of a graph is the tree that <b>spans all the nodes of a weighted graph</b> and whose <b>sum of edge-weights is minimized</b>.

### Dijkstra's Algorithm

* <b>Dijkstra's algorithm</b> is an algorithm used to <b>find the shortest distance</b> between a node and another node in the <b>same graph</b>, and <b>works only when</b> all the <b>edge-weights are positive</b>.

### Kruskal's Algorithm

* <b>Kruskal's algorithm</b> is <b>greedy algorithm</b> used to <b>find the MST</b> of a graph. It involves always selecting the <b>minimum-cost edge</b> that <b>doesn't result in a cycle</b>.

### Prim's Algorithm

* <b>Prim's algorithm</b> is another <b>greedy algorithm used to find the MST</b> of a graph. It involves selecting the <b>minimum cost edge</b>, then the <b>minimum cost-edge</b> that is <b>linked to that without forming a cycle</b>, and so on.

### Floyd-Warshall's Algorithm

* <b>Floyd-Warshall's algorithm</b> is a <b>dynamic-programming algorithm</b> used to find the <b>shortest distances</b> between <b>each pair of nodes</b> of a graph. It works for both <b>positive and negative weights</b>.

### Bellman-Ford's Algorithm

* <b>Bellman-Ford's algorithm</b> is an algorithm used to achieve the <b>same purpose as Djikstra's algorithm</b>, but works for both <b>positive and negative edge-weights</b>. It can also be used to <b>detect negative cycles</b>, however if there is <b>any negative cycle</b>, the <b>shortest-distance calculation</b> will <b>not work</b>.

### Kahn’s Algorithm for Topological Sorting

* <b>Kahn’s algorithm for topological sorting</b> is an algorithm used to get a <b>topological sorting</b> of a graph. For these graphs, <b>each node is a dependency</b> that needs to be fulfilled <b>before moving onto its children</b>. A <b>topological sorting</b> is the list of <b>all the nodes of the graph</b> in <b>any ordering</b> that meets all the <b>node-dependency requirements</b>.