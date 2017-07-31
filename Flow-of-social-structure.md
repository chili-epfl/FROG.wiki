A social structure can only be created by a social operator, the output of which might be one or more attributes. Typically the attribute names can only be determined after knowing the config, and thus has to be the result of a function with config as an argument.

An operator can accept one or more attributes as inputs. A user needs to choose which inputs to do what with - perhaps through a special form of a form selector. 

An activity can also ask for specific attributes, but only if these are needed within a single instance. See above for selection.

The graph checker needs to validate that all required attributes are still available, connections might be broken, etc. 