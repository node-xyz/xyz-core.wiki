## An abstract list of aims in node-xyz-core

- [x] Basic message communication over HTTP 
- [x] message emission 
- [x] basic cli for creating / debuging a project
- [ ] adding a node on the fly ( which might lead to admission strategy implemented instead of static list of nodes in json file )
  - [ ] Gossip base communication between nodes
  - [ ] cluster event emission
- [ ] {DEBATABLE} path based address for nodes (perhaps not for nodes, instead for services since we don't want nodes to be parents of one another)
- [ ] xyz-runtime cli app to run / maintain each node 
  - [ ] node monitoring (cli/ui)