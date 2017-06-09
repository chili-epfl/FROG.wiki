## Introduction
Each student has a unique ID, and in the social structure, is always referred to through the ID. The social structure can be expressed in two ways, containing exactly the same information, studentFocused and groupingFocused.

## studentFocused
Each student can have a number of `grouping: attribute` pairs, for example the two students aa and bb could be described as follows (student-focused social structure):

```js
{ aa: { group: 1, role: 'chef', color: 'red' },
  bb: { group: 2, role: 'waiter' },
  cc: { role: 'waiter' } }
```

This social structure is an object which must follow the exact pattern above, where `studentId`, `grouping` and `attribute` are all strings, and the set of `grouping:attribute` pairs is an object. There is no requirement for an attribute to present for all students (see `color` above).

## groupingFocused
The other way of representing a social structure is a grouping-focused view, where each grouping has a number of `attribute:[student]` pairs. For example, the above social structure can also be represented as (grouping-focused social structure):

```js
{ group: { '1': [ 'aa ' ], '2': [ 'bb' ] },
  role: { chef: [ 'aa' ], waiter: [ 'bb', 'cc' ] },
  color: { red: 'aa' } }
```

## Helper functions
Below are some functions to manipulate social structures, and transform for one format to the other:

```js
import { focusStudent, focusRole, mergeSocialStructures, getGroupings, getAttributes } from 'frog-utils'

const studentFocusedStructure = focusStudent(groupingFocusedStructure)

const groupingFocusedStructure = focusGroup(studentFocusedStructure)

const newGroupingFocusedStructure = mergeSocialStructures(groupingFocusedStructure1, groupingFocusedStructure2)

const groupings: [string] = getGroupings(groupingFocusedStructure)

const attributes: [string] = getAttributes(groupingFocusedStructure, 'group')

```

The two functions `focusStudent` and `focusRole` are inverse. 

## Data flow
A [[social operator]] returns a single groupingFocused structure. The grouping keys produced shall be fixed at configuration time, so that the graph editor can ensure that the social structure matches what is required later in the data flow. If an operator or activity receives more than one social structure from more than one incoming operator, the social structures will be merged. The two social structures are not allowed to have overlapping grouping keys, and this will be enforced by the graph editor. 

Operators and activities receive a single groupingFocused social structure as part of their [[object]]s. 

## Primary grouping
Each activity on [[Plane 2]] requires a primary grouping. This grouping key must be present in the incoming social structure, which is enforced by the graph designer. The reactive data structure is specific to the students that share the same attribute of that primary grouping. For example, given the social structure above, if an activity had `role` as primary grouping, `aa` would be alone, whereas `bb` and `cc` would share a reactive data structure. Activities receive the other attributes for the members of its primary grouping, which can be used to customize the interaction based on roles (for example, someone could be designated author, and have write access, while all others have read access only). 

[[Product data]] for a [[Plane 2]] activity must be grouped by the same grouping key as the primary grouping of that activity, or for 'all' students. 