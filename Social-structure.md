## Introduction
FROG is a social learning system, with activities happening on three [[social planes]], where we often want to put students into different groups, distribute different data to different students, or give some students different interfaces from other students. A naive approach would be to have a simple mapping between student and group, however we often require more complex mappings. An example is a jigsaw-script, where the student is simultaneously member of group 3, but also of an expert group of earthquake engineers. Another example is where a student is a member of group 3, but within group 3 has a specific role. 

To express this, we use a set of attributeKeys and attributeValues. In team-based activities, one attributeKey is used as grouping variable, meaning that an instance of the activity is created for each attributeValue matching that attributeKey. (In this way, one could have one discussion activity grouped by the `group` attributeKey, and a second grouped by the `role` attribute key). Activities also receive the social structure of their instance members, and can configure functionality based on it. Finally, product is mapped to social attributes, allowing activities to display specific information, or behave in different ways, depending on incoming data or configuration.

There is no such thing as a global social structure, rather, social structures are created by social operators, and passed to activities, or to other social operators, which can modify the structures (for example rotate the groups), and pass them on. All operators and activities receive social structures, but only social operators can produce/modify them.

Each student has a unique ID, and in the social structure, is always referred to through the ID. The social structure can be expressed in two ways, containing exactly the same information, socialStructure and studentStructure.

## studentStructure
Each student can have a number of `attributeKey: attributeValue` pairs. 

```js
export type studentStructureT = {
  [studentId: string]: { [attributeKey: string | number]: string | number }
};
```

For example, the two students `aa` and `bb` could be described as follows:

```js
{ aa: { group: 1, role: 'chef', color: 'red' },
  bb: { group: 2, role: 'waiter' },
  cc: { role: 'waiter' } }
```
There is no requirement for an attribute to present for all students (see `color` above).

## socialStructure
The other way of representing a social structure focuses on attributeKeys and attributeValues, where each `attributeKey` has a number of `attributeValue: [studentId]` pairs. 

```js
export type socialStructureT = {
  [attributeKey: string | number]: {
    [attributeValue: string | number]: string[]
  }
};
```

For example, the above studentStructure can also be represented as a socialStructure:

```js
{ group: { '1': [ 'aa ' ], '2': [ 'bb' ] },
  role: { chef: [ 'aa' ], waiter: [ 'bb', 'cc' ] },
  color: { red: ['aa'] } }
```

## Helper functions
Below are some functions to manipulate social structures, and transform from one format to the other (all exported from `frog-utils`):

```js
function focusStudent(struct: socialStructureT): studentStructureT

function focusAttribute(struct: studentStructureT): socialStructureT

function mergeSocialStructures(socialStructureT[]): socialStructureT

function getAttributeKeys(struct: socialStructureT): (string | number)[]

function getAttributeValues(struct: socialStructureT): (string | number)[]
```

The two functions `focusStudent` and `focusAttribute` are inverse. 

## Data flow
A [[social operator]] returns a single socialStructure. The attributeKeys produced shall be fixed at configuration time, so that the graph editor can ensure that the social structure matches what is required later in the data flow. If an operator or activity receives more than one social structure from more than one incoming operator, the social structures will be merged. The two social structures are not allowed to have overlapping attributeKeys, and this will be enforced by the graph editor. 

Operators and activities receive a single socialStructure as part of their [[object]]s. 

## Grouping attributeKey
Each activity on [[Plane 2]] requires a grouping attributeKey. This grouping key must be present in the incoming socialStructure, which is enforced by the graph designer. The reactive data structure is specific to the students that share the same attribute of that grouping. For example, given the social structure above, if an activity had `role` as grouping, `aa` would be alone, whereas `bb` and `cc` would share a reactive data structure. Activities receive the other attributes for the members of its grouping, which can be used to customize the interaction (for example, someone could be designated author, and have write access, while all others have read access only). 

[[Product data]] for a [[Plane 2]] activity must be mapped to the same attributeKey as the grouping of that activity, or for 'all' students. 
