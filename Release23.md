# Guava Release 23.0: Release Notes

  * 23.0-rc1 was released on July 25, 2017.

(See [[ReleaseHistory]].)

## API documentation

Java 8:

  * [guava](http://google.github.io/guava/releases/23.0-rc1/api/docs/)
  * [guava-testlib](http://www.javadoc.io/doc/com.google.guava/guava-testlib/23.0-rc1)

Android / Java 7:

  * [guava](http://google.github.io/guava/releases/23.0-rc1-android/api/docs/)
  * [guava-testlib](http://www.javadoc.io/doc/com.google.guava/guava-testlib/23.0-rc1-android)

## Using Guava in your project

|                      | **Guava**                     | **Guava (Android)**                   | **Guava (GWT)**                   |
|:---------------------|:------------------------------|:--------------------------------------|:----------------------------------|
| **Maven Identifier** | [com.google.guava:guava:23.0-rc1] | [com.google.guava:guava:23.0-rc1-android] | [com.google.guava:guava-gwt:23.0-rc1] |
| **Jar**              | [guava-23.0-rc1.jar]              | [guava-23.0-rc1-android.jar]              | [guava-gwt-23.0-rc1.jar]              |
| **Javadoc**          | [guava-23.0-rc1-javadoc.jar]      | [guava-23.0-rc1-android-javadoc.jar]      | [guava-gwt-23.0-rc1-javadoc.jar]      |
| **Sources**          | [guava-23.0-rc1-sources.jar]      | [guava-23.0-rc1-android-sources.jar]      | [guava-gwt-23.0-rc1-sources.jar]      |

See [[UseGuavaInYourBuild]] for help integrating Guava into your build environment.

[com.google.guava:guava:23.0-rc1]: http://search.maven.org/#artifactdetails%7Ccom.google.guava%7Cguava%7C23.0-rc1%7Cbundle
[com.google.guava:guava:23.0-rc1-android]: http://search.maven.org/#artifactdetails%7Ccom.google.guava%7Cguava%7C23.0-rc1-android%7Cbundle
[com.google.guava:guava-gwt:23.0-rc1]: http://search.maven.org/#artifactdetails%7Ccom.google.guava%7Cguava-gwt%7C23.0-rc1%7Cbundle
[guava-23.0-rc1.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava/23.0-rc1/guava-23.0-rc1.jar
[guava-23.0-rc1-android.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava/23.0-rc1-android/guava-23.0-rc1-android.jar
[guava-gwt-23.0-rc1.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava-gwt/23.0-rc1/guava-gwt-23.0-rc1.jar
[guava-23.0-rc1-javadoc.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava/23.0-rc1/guava-23.0-rc1-javadoc.jar
[guava-23.0-rc1-android-javadoc.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava/23.0-rc1-android/guava-23.0-rc1-android-javadoc.jar
[guava-gwt-23.0-rc1-javadoc.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava-gwt/23.0-rc1/guava-gwt-23.0-rc1-javadoc.jar
[guava-23.0-rc1-sources.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava/23.0-rc1/guava-23.0-rc1-sources.jar
[guava-23.0-rc1-android-sources.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava/23.0-rc1-android/guava-23.0-rc1-android-sources.jar
[guava-gwt-23.0-rc1-sources.jar]: http://search.maven.org/remotecontent?filepath=com/google/guava/guava-gwt/23.0-rc1/guava-gwt-23.0-rc1-sources.jar

## API Changes

- Java 8: [Full JDiff Report](http://google.github.io/guava/releases/23.0-rc1/api/diffs/) of changes since release 22.0.
- Android: [Full JDiff Report](http://google.github.io/guava/releases/23.0-rc1-android/api/diffs/) of changes since release 22.0.

## Significant API additions and changes

### common.collect

- `ContiguousSet`: new convenience methods for closed or closed-open sets of `Integer`s or `Long`s
- `Set<Set<E>> Sets.combinations(Set<E> set, int size)`: returns all subsets of the given set that have the given size

### common.graph

- New types: `SuccessorsFunction`/`PredecessorsFunction`
  - These interfaces are each supertypes of `Graph`/`ValueGraph`/`Network`. They have a few purposes:
    - scaffolding for migrating the capabilities of `GraphTraverser`/`TreeTraverser` into `common.graph`
    - facilitating users using their own graph data structures (when they don’t need the full `common.graph` API)
- New methods on `Network` for the case when there is known to be at most one edge connecting two nodes
  - `java.util.Optional<E> edgeConnecting(N nodeU, N nodeV)`: Java 8 version only
  - `E edgeConnectingOrNull(N nodeU, N nodeV)`: all versions
- New method for `Graph`/`ValueGraph`/`Network`
  - `boolean hasEdgeConnecting(N nodeU, N nodeV)`: this is the preferred mechanism for determining whether there is an edge that connects two nodes
- Changes to methods for accessing edge values in `ValueGraph`
  - old method: `V edgeValue(N nodeU, N nodeV)`, throws `IllegalArgumentException` if no such edge exists
  - new method (Java 8 only): `java.util.Optional<V> edgeValue(N nodeU, N nodeV)`, returns `Optional.empty()` if no such edge exists
  - (no change to `@Nullable V edgeValueOrDefault(N nodeU, N nodeV, @Nullable V defaultValue)`) (Java 7 & 8)

### common.hash

- `BloomFilter`
  - is now thread-safe
  - added `Collector`s for creating a `BloomFilter` from the contents of a `Stream`
- `PrimitiveSink`, `Hasher` and `HashFunction`: methods added to all for putting/hashing `ByteBuffer`s

### common.util.concurrent

- New type: `FluentFuture`
  - A `ListenableFuture` that supports fluent chains of operations
- `AbstractFuture` has been retrofitted to extend the new `FluentFuture` type. If you subclass `AbstractFuture` to add fluent methods like `transform()`, this may break you. If so, please [report the problem](https://github.com/google/guava/issues).
- `Futures`: new methods `scheduleAsync(AsyncCallable, long, TimeUnit, ScheduledExecutorService)` and `submitAsync(AsyncCallable, Executor)`