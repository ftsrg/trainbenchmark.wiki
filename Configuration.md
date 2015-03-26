### Configuration

A typical configuration JSON file is shown below:
```
{
  "MAVEN_OPTS": {
    "Xmx": "512m",
    "XX:MaxPermSize": "256m"
  },
  "JAVA_OPTS": {
    "xmx": "2g",
    "maxPermSize": "256m"
  },
  "Arguments": {
    "Generator": "--format rdfxml",
    "Benchmark": ""
  },
  "IterationCount": 10,
  "MinSize": 1,
  "MaxSize": 8,
  "ModificationMethod": "constant",
  "ModificationConstant": 10,
  "Queries": [
    "RouteSensor",
    "SignalNeighbor"
  ],
  "Scenarios": [
    "User"
  ],
  "Series": 1,
  "Tools": [
    "allegro"
  ],
  "UniqueConfigurations": [
    {
      "Tool": "sesame",
      "MinSize": 1,
      "MaxSize": 3,
      "Queries": [
        "PosLength"
      ],
      "Scenarios": [
        "User",
        "Repair"
      ]
    }
  ]
}
```

Two important different parts exist of a configuration: one with the default parameters, and another one with the unique parameters.

#### Default parameters
* Maven and Java opts: Memory related parameters for the Maven build tool and the Java Virtual Machine. The metrics' dimensions are key sensitive and the usual abbreviations can be used (g, m).
* Benchmark and Generation arguments: It is possible to give extra arguments as strings. Constraints are not defined for these parameters.
* IterationCount: Represents the maximum execution number of re-check and edit phases. Cannot be negative or zero.
* MinSize and MaxSize: The size of the generated models. Must be positive and MinSize cannot be lower than MaxSize.
* ModificationMethod: Can be `constant` or `resultSet`. Affects the number of modified elements during the benchmark measurement.
* ModificationConstant: In the case of constant method represents the exact number of modified elements.
* Queries: The benchmark case. More than one can be given as an array. Possible parameters: `PosLength`, `RouteSensor`, `SwitchSensor`, `SemaphoreNeighbor`, `SwitchSet`, `ConnectedSegments`.
* Scenarios: An array, can be `User`, `Repair`, `Batch`. Affect the entire workflow of the Train Benchmark.
* Series: Cannot be negative or zero. The same benchmark measurement process will be repeated with the same configuration as many times as specified by the Series parameter.
* Tools: The certain tools on which the measurements will be executed. More than one parameter can be given as an array. The possible parameters: `allegro`, `drools5`, `drools6`, `emfincquery`, `java`, `jena`, `memsql`, `mysql`, `neo4j`, `sesame`, `virtuoso`

#### Unique parameters

It is feasible to add unique configurations for each tool. The represented parameters above can be used like `MinSize`, `MaxSize`, `Scenarios`, `Queries` furthermore unique `Benchmark` argument can be given. Exactly the same constraints exist for these parameters as in the case of the default configuration. One exceptional element is the `Tool` key which represents only one certain tool and does not behave as a container like in the other case. Note that the `UniqueConfigurations` key is an array which contains JSON objects like the represented one above. Rule of thumb is that the unique configuration parameters always override the default ones for the certain tool.

#### Examples

```
{
  "MAVEN_OPTS": {
    "Xmx": "512m",
    "XX:MaxPermSize": "256m"
  },
  "JAVA_OPTS": {
    "xmx": "2g",
    "maxPermSize": "256m"
  },
  "Arguments": {
    "Generator": "--format rdfxml",
    "Benchmark": "-inferencing"
  },
  "IterationCount": 10,
  "MinSize": 1,
  "MaxSize": 32,
  "ModificationMethod": "constant",
  "ModificationConstant": 10,
  "Queries": [
    "RouteSensor",
    "SignalNeighbor"
  ],
  "Scenarios": [
    "User"
  ],
  "Series": 1,
  "Tools": [
    "sesame", "allegro"
  ],
  "UniqueConfigurations": [
    {
      "Tool": "sesame",
      "Benchmark": "-inferencing",
      "MinSize": 1,
      "MaxSize": 16,
      "Queries": [
        "PosLength"
      ],
      "Scenarios": [
        "User",
        "Repair"
      ]
    }
  ]
}
```
* Build: 
  * Core, RDF generator, sesame, allegro
* Generate: 
  * RDF model User, size 1-32
  * RDF model Repair, size 1-16

Multiple generation and build processes are prevented.
* Measure: 
  * Sesame:User,**Repair**,**PosLength**,1-**16**
  * Allegro: User, RouteSensor, SignalNeighbor, 1-32

Some unique parameters can be avoided.
```
{
  "MAVEN_OPTS": {
    "Xmx": "512m",
    "XX:MaxPermSize": "256m"
  },
  "JAVA_OPTS": {
    "xmx": "2g",
    "maxPermSize": "256m"
  },
  "Arguments": {
    "Generator": "",
    "Benchmark": ""
  },
  "IterationCount": 10,
  "MinSize": 1,
  "MaxSize": 32,
  "ModificationMethod": "constant",
  "ModificationConstant": 10,
  "Queries": [
    "RouteSensor",
    "SignalNeighbor"
  ],
  "Scenarios": [
    "User"
  ],
  "Series": 1,
  "Tools": [
    "sesame", "allegro"
  ],
  "UniqueConfigurations": [
    {
      "Tool": "sesame",
      "MinSize": 1,
      "Queries": [
        "PosLength"
      ]
    }
  ]
}
```

* Build: 
  * Core, RDF generator, sesame, allegro
* Generate: 
  * RDF model User, size 1-32
  * RDF model Repair, size 1-**32**
* Measure: 
  * Sesame:User,PosLength,1-**32**
  * Allegro: User, RouteSensor, SignalNeighbor, 1-32

Note that only one obligatory unique parameter exists, which is the `Tool` key. Naturally that is also imaginable to run the benchmark without any unique configuration, therefore the `UniqueConfigurations` array can be empty without any problem.