# Getting Started with Graphs

The simplest interface is [`Graph`].  It defines the low-level operators
for dealing with node-to-node relationships, such as `successors(node)`,
`adjacentNodes(node)`, and `inDegree(node)`.  Its nodes are first-class unique
objects--you can think of them as analogous to `Map` keys into the `Graph` data
structures--so you can (for example) create a `Graph<BuildTarget>` that
represents the dependencies between `BuildTarget` entities.  If you only care
about edges as anonymous connections between nodes, with no identity or
properties of their own, then you should use this type.

[`ValueGraph`] is a subtype of [`Graph`] that associates arbitrary values
with edges, similar to the values in a `Map`.  If you want a graph with edge
weights or labels that may or may not be unique, you should use this type.

[`Network`] has all the node operators that [`Graph`] has, and adds first-class
(unique) edge objects, so you can (for example) create a
`Network<Webpage, Link>` that represents the relationships between web pages as
mediated by specific hyperlinks.  [`Network`] augments [`Graph`] with additional
methods to work with edges as well as node-to-edge relationships, such as
`outEdges(node)`, `incidentNodes(edge)`, and `edgesConnecting(nodeU, nodeV)`.
Because it has edge objects that can be used as keys (just as the node objects
can), it natively supports parallel edges (multigraphs).

Each of these types has a corresponding `Mutable*` subtype: [`MutableGraph`],
[`MutableValueGraph`], and [`MutableNetwork`].  These subtypes define the
mutation methods: `addNode`, `addEdge`, `removeNode`, and `removeEdge`.
Generally speaking, if your code only examines or traverses a graph and does not
mutate it, it should operate on [`Graph`], [`ValueGraph`], or [`Network`] rather
than their mutable subtypes.


We'll walk through the basics of building mutable and immutable graphs with
different properties. To learn how to work with a graph once it's been created,
see the Javadoc.

A couple of observations to start with:

*   The built-in implementations do not rely on the
    node/edge classes that you provide to provide any behavior at all; they're
    just used as keys to internal data structures.
    (This also means that nodes/edges may be shared among graph instances.)
*   Graphs can have directed or undirected edges, but not both.
*   These interfaces do not include methods for mutating graphs/networks; more
    on this below.

## Building a mutable instance

Each type ([`Graph`], [`ValueGraph`] and [`Network`]) has a corresponding
`Mutable*` subtype (e.g., [`MutableGraph`]) that includes method signatures for
adding and removing nodes and edges.

Each of these types also has a corresponding `*Builder` class (e.g.,
[`NetworkBuilder`]) that creates and returns an instance of the corresponding
`Mutable*` type, with constraints and properties specified by the builder.
This is how the built-in `common.graph` implementations are constructed.

If you're used to the Java Collections Framework, in which the top-level
interfaces include mutation methods, you may find this a little odd.
The idea is basically one of defensive programming: if your code does not
need to mutate an object, then you should ideally work with an interface that
does not allow you to mutate it.  On the other hand, if your code does need to
mutate an object, it's helpful for your code to have to call attention to that
fact by working with a type that labels itself "Mutable".

Example for [`Graph`]:

```java
MutableGraph<Integer> graph = GraphBuilder.directed().build();
graph.addNode(1);
graph.putEdge(2, 3);  // also adds nodes 2 and 3 if not already present

Set<Integer> successorsOfTwo = graph.successors(2); // returns {3}

graph.putEdge(2, 3);  // no effect; Graph does not support parallel edges
```

Example for [`ValueGraph`]:

```java
MutableValueGraph<Integer, Double> weightedGraph = ValueGraphBuilder.directed().build();
weightedGraph.addNode(1);
weightedGraph.putEdgeValue(2, 3, 1.5);  // also adds nodes 2 and 3 if not already present
weightedGraph.putEdgeValue(3, 5, 1.5);  // edge values (like Map values) need not be unique
...
weightedGraph.putEdgeValue(2, 3, 2.0);  // updates the value for (2,3) to 2.0
```

Example for [`Network`]:

```java
MutableNetwork<Integer, String> network = NetworkBuilder.directed().build();
network.addNode(1);
network.addEdge("2->3", 2, 3);  // also adds nodes 2 and 3 if not already present

Set<Integer> successorsOfTwo = network.successors(2);  // returns {3}
Set<String> outEdgesOfTwo = network.outEdges(2);   // returns {"2->3"}

network.addEdge("2->3 too", 2, 3);  // throws; Network disallows parallel edges
                                    // by default
network.addEdge("2->3", 2, 3);  // no effect; this edge is already present
                                // and connecting these nodes in this order

Set<String> inEdgesOfFour = network.inEdges(4); // throws; node not in graph
```

A few notes about the built-in mutable implementations:

*   They cannot be directly instantiated, by design.
*   They allow you to add an edge whose incident nodes have not previously been
    added to the graph. If they're not already present, they're silently added
    to the graph.
*   Calls that either ask for undefined state (e.g., properties of a node/edge
    that is not in the graph) or attempt an illegal operation (e.g., adding a
    parallel edge if they're not allowed) will throw an exception (generally
    `IllegalArgumentException`).
*   The Set-returning query methods (e.g., `successors()`) return unmodifiable
    views of the graph. That is, the Sets returned cannot be modified, but
    updates to the internal state of the graph will be reflected in the Set.
    (If you plan to iterate over its elements while the graph is being modified,
    you should first create a defensive copy of the Set.)

## Building an immutable graph

[`ImmutableGraph`] and [`ImmutableNetwork`] are public final implementations of
[`Graph`] and [`Network`] that are are analogous to the Guava `ImmutableSet`,
`ImmutableList`, `ImmutableMap`, etc.: once constructed, they cannot be
modified, and they use efficient immutable data structures internally.  An
important distinction: because [`ImmutableGraph`] and [`ImmutableNetwork`] do
not extend the `Mutable` subtypes, they also don't have mutation method
signatures, so they don't need to throw `UnsupportedOperationException`.
An immutable graph is constructed by making a copy of an existing graph; if the
passed in graph is already immutable, this is a no-op.

```java
ImmutableGraph<Integer> immutableGraph = ImmutableGraph.copyOf(graph);

ImmutableNetwork<Integer, String> immutableNetwork =
    ImmutableNetwork.copyof(network);
```

The `Immutable*` classes, when used as a return type for a method, provide a
useful guarantee to the caller that neither the caller nor the provider can
modify the returned object.  (The `Graph` and `Network` methods don't provide
such a guarantee, because they could be `Mutable*` instances assigned to such
a type that could be typecast to `Mutable*`.)

## Specifying graph properties with the `*Builder`s

[`GraphBuilder`] provides options to specify graph properties for the graph
instances that it builds. The default properties are:

*   self-loops (an edge which connects a node to itself) are allowed

([`Graph`] does not have a notion of parallel edges at all, so any
attempt to add one will have no effect, as in the example above.)

Similarly, [`NetworkBuilder`] provides options for the instances it builds; by
default, these properties are:

*   self-loops (an edge which connects a node to itself) are not allowed
*   parallel edges are not allowed

Each property has a corresponding query method in the [`Graph`]/[`Network`]
class.

```java
MutableNetwork<Integer, String> network =
    NetworkBuilder.directed().allowsParallelEdges(true).build();
network.addEdge("1->2", 1, 2);
network.addEdge("1->2 too", 1, 2);
```

## Node and edge objects

In all graph types, nodes must always be unique in the context of a graph,
although a node object may be used in any number of graphs; in this way they are
similar to `Map` keys.  The semantics of the node objects themselves are
irrelevant to the graph types; they are only required to be able to function as
keys into the graph's internal representations.  That is, a node class must have
appropriate (and consistent) implementations of `equals()` and `hashCode()`.

In a [`Graph`], edges are entirely anonymous, and are effectively the same
as the pair of their incident endpoints.

In a [`ValueGraph`], edges are still identified with their endpoints, but map to
an associated value, which may be an arbitrary object.  This is useful for
cases such as graphs with weighted or labeled edges, where the edges should
each have an associated value, but the values (as with `Map` values) need not
be unique.

In a [`Network`], edges must, like nodes, also be unique in the context of a
graph, and they may be used in any number of `Network`s.  This also makes it
easy for `Network`s to support parallel edges.


[`Graph`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/Graph.html
[`MutableGraph`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/MutableGraph.html
[`ValueGraph`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/ValueGraph.html
[`Network`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/Network.html
[`MutableNetwork`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/MutableNetwork.html
[`Graphs`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/Graphs.html
[`GraphBuilder`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/GraphBuilder.html
[`NetworkBuilder`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/NetworkBuilder.html
[`ImmutableGraph`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/ImmutableGraph.html
[`ImmutableNetwork`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/graph/ImmutableNetwork.html