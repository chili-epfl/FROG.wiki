It might happen at some point that the structure of graphs needs to be changed, like if an activity need to change its name or that a connection could be defined in another way, as from on object to two objects. Versioning the graph is here so that when this is done, previous graphs do not crash.

# Graph version:

The current graph version number is exported in `/frog/imports/ui/GraphEditor/versionUpgrades.js` as `GraphCurrentVersion`. When the graph structure is modified, this number needs to be incremented.

# Graph object upgrade functions:


# Graph Mongo upgrade functions:
