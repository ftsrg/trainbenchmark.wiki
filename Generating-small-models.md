If you wish to generate small models, the following settings are recommended:

```java
MAX_Segments = 1;
MAX_Routes = 2 * generatorConfig.getSize();
MAX_SwitchPositions = 10;
MAX_Sensors = 5;
```

This produces a model which is considerably smaller than the size 1 model, however, it still allows all basic queries and transformations to work properly.

For visualization purposes, you may use the following settings:

```java
MAX_Segments = 1;
MAX_Routes = 2 * generatorConfig.getSize();
MAX_SwitchPositions = 2;
MAX_Sensors = 2;
```

This is too small for queries, however, it only produces 12 nodes so it can be visualized as a graph.
