Criterion is a benchmarking library that facilitates cross-language comparisons of persistent data structures, supporting Scala's immutable collections, Clojure's built-in data structures, and several collections libraries in the Java ecosystem.

The following introduction describes how to use Criterion for comparing the performance of the currently developed [collection-strawman](https://github.com/scala/collection-strawman) against the Scala 2.12 baseline and how performance compares to the state-of-the-art Java libraries that feature persistent collections. 

# Basis Usage

The benchmarks are built with the command `mvn clean package`. The top-level of the folder includes a bash script named `runStrawman.sh` that executes JMH microbenchmarks for evaluation the execution time of individual operations, as well as custom written JMH profiler for measuring the memory footprint of collections instances. (Measuring the memory footprint is not natively supported in the vanilla release of JMH.)

The bash scripts require a single boolean parameter:
* `./runStrawman.sh false` will execute the benchmarks with the current default data structure, whereas
* `./runStrawman.sh  true` will change the default data structures in `collection-strawman` to [Capsule's persistent data structures](https://github.com/usethesource/capsule).

The scripts can be configured to run with various data structure `size`s and various libraries by modifying the `valueFactoryFactory` parameter. Currently supported parameter are `VF_SCALA`, `VF_SCALA_STRAWMAN`, `VF_CHAMP`, `VF_CHAMP_SPECIALIZED`, `VF_DEXX`, `VF_VAVR`, `VF_PAGURO`, `VF_CLOJURE`, and `VF_PCOLLECTIONS`.

E.g., exercising the memory footprints of all libraries for hash-sets of size 8, 2048 and 1048576 elements yields the following results:

```
./runStrawman.sh false
```
```
Benchmark            (size)  (valueFactoryFactory)            Score  Units

HashSet.footprint         8      VF_SCALA_STRAWMAN          312.000  bytes
HashSet.footprint         8               VF_SCALA          312.000  bytes
HashSet.footprint         8   VF_CHAMP_SPECIALIZED           72.000  bytes
HashSet.footprint         8               VF_CHAMP          112.000  bytes
HashSet.footprint         8                VF_DEXX          136.000  bytes
HashSet.footprint         8                VF_VAVR          280.000  bytes
HashSet.footprint         8              VF_PAGURO          216.000  bytes
HashSet.footprint         8             VF_CLOJURE          192.000  bytes
HashSet.footprint         8        VF_PCOLLECTIONS          968.000  bytes

HashSet.footprint      2048      VF_SCALA_STRAWMAN        89352.000  bytes
HashSet.footprint      2048               VF_SCALA        89352.000  bytes
HashSet.footprint      2048   VF_CHAMP_SPECIALIZED        24408.000  bytes
HashSet.footprint      2048               VF_CHAMP        51224.000  bytes
HashSet.footprint      2048                VF_DEXX        40216.000  bytes
HashSet.footprint      2048                VF_VAVR        89632.000  bytes
HashSet.footprint      2048              VF_PAGURO        71144.000  bytes
HashSet.footprint      2048             VF_CLOJURE        75320.000  bytes
HashSet.footprint      2048        VF_PCOLLECTIONS       196808.000  bytes

HashSet.footprint   1048576      VF_SCALA_STRAWMAN     44101544.000  bytes
HashSet.footprint   1048576               VF_SCALA     44101544.000  bytes
HashSet.footprint   1048576   VF_CHAMP_SPECIALIZED     12212136.000  bytes
HashSet.footprint   1048576               VF_CHAMP     24148120.000  bytes
HashSet.footprint   1048576                VF_DEXX     18938760.000  bytes
HashSet.footprint   1048576                VF_VAVR     45374768.000  bytes
HashSet.footprint   1048576              VF_PAGURO     49382416.000  bytes
HashSet.footprint   1048576             VF_CLOJURE     52857696.000  bytes
HashSet.footprint   1048576        VF_PCOLLECTIONS    100651400.000  bytes
```

