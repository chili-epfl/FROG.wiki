This page describes what to do in order to change the way to configure an activity or an operator.

# Ac/Op configuration:
 
Any activity or operator has:
- a configuration that is stored in the elements of the MongoDB collection activities and operators as `data` as an object. 
- a configuration version number stored in the same elements as `configVersion` as an integer.

The goal of versioning is to automatize the conversion of configurations when you change the configuration format.

# Modifying a configuration:


# Adding a versioning function: