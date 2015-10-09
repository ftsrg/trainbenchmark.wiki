### Graph

Use the Neoclipse application (<https://github.com/neo4j-contrib/neoclipse/>) in the `neo4j-gen` directory produced by the graph generator. Follow the guide to build Neoclipse with Maven.

### RDF

#### Dependencies

```bash
sudo apt-get install -y rapper graphviz
```

#### Visualization script

```bash
MODEL=railway-repair-1
rapper -i turtle $MODEL.ttl -o dot | dot -Tpdf > $MODEL.pdf
```

You may use `fdp`, `neato`, `twopi` or `circo` instead of `dot`.