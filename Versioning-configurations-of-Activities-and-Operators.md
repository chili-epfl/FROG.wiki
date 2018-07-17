This page describes what to do in order to correctly change the way to configure an activity or an operator: the goal of versioning is to automatize the conversion of configurations when you change the configuration format.

# Ac/Op configuration:
 
Any activity or operator has:
- a configuration that is stored in the elements of the MongoDB collection activities and operators as `data` as an object. 
- a configuration version number stored in the same elements as `configVersion` as an integer.

# Modifying a configuration
You can change the configuration of an activity xyz in the file `ac/ac-xyz/src/index.js` or `ac/ac-xyz/src/config.js`. When you do so, all activities that where configured using the previous version will be broken, and the same goes for the operators. 
To avoid this, 2 modifications are in order:

## Update the version of the configuration

Simply increment the field `configVersion` in `ac/ac-xyz/src/index.js` or `op/op-xyz/src/index.js` 

## Implement an upgrade function:

The file `ac/ac-xyz/src/index.js` or `op/op-xyz/src/index.js` export by default a field called `upgradeFunctions` that contains the various functions used for the conversion of configuration formats.

1/ If the field is not specified in the `export default`