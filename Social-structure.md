Each student has a unique ID, and in the social structure, is always referred to through the ID. Each student can have a number of `grouping: attribute` pairs, for example the two students aa and bb could be described as follows: 

`{ aa: { group: 1, role: 'chef', color: 'red' }, bb: { group: 2, role: 'waiter' }, cc: { role: 'waiter' }}`

This social structure is an object which must follow the exact pattern above, where `studentId`, `grouping` and `attribute` are all strings, and the set of `grouping:attribute` pairs is an object. There is no requirement for an attribute to present for all students (see `color` above).

The other way of representing a social structure is a grouping-focused view, where each grouping has a number of `attribute:[student]` pairs. For example, the above social structure can also be represented as:

`{ group: { 1: [ 'aa '], 2: [ 'bb' ] }, role: { 'chef': [ 'aa' ], 'waiter': [ 'bb', 'cc' ] }, color: { 'red': [ 'aa' ] }}`