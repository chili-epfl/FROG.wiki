## Structure
An activity package is an npm package which exports one or more activity types conforming to the ActivityPackageT specification. Each activity package carries with it its own metadata, configuration specification, activity runner, and possibly a dashboard. Activity packages should live in `./ac/`, and have an id and a directory name starting with `ac-`. 

## Add package to FROG
To make FROG aware of an activity package, it needs to be added to `./frog/package.json`, as well as to `./frog/imports/activityTypes.js`. This is done automatically by the `createPackage.js` script.

## Type definition
The type definition of an activity type is as follows. 

```js
export type ActivityPackageT = {
  id: string,
  type: 'react-component',
  meta: {
    name: string,
    shortDesc: string,
    description: string,
    exampleData: Array<any>
  },
  config: Object,
  configUI?: Object,
  dataStructure?: any,
  validateConfig?: validateConfigFnT[],
  mergeFunction?: (dataUnitStructT, Object) => void,
  ActivityRunner: ReactComponent<ActivityRunnerT>,
  dashboard?: {
    Viewer: ReactComponent<any>,
    mergeLog: (data: any, dataFn: Object, log: any) => void,
    initData: any
  }
};
```

This type definition should be explicitly imported into the `index.js` of an activity package, and used on the default export. Here is an example:

```js
export default ({
  id: 'ac-video',
  type: 'react-component',
  meta,
  config,
  ActivityRunner,
  Dashboard: null,
  dataStructure,
  mergeFunction
}: ActivityPackageT);
```

This means that the shape of all the required or optional objects and functions are automatically checked, and ensures that you will find out if the central API changes in the future.

## Metadata
All activity types have a unique id (`id`), which should be the same as the package directory name, and the package name in package.json (except in the case of a single activity package exporting several activity types). 

The only currently supported `type` is 'react-component'.

The `meta` object contains the `name`, which will be shown in the graph editor and preview interface, a `shortDesc` and `description`, which will be shown in the activity picker in the graph editor, as well as an `exampleData` object. 

Example data is used in the preview functionality (and might in the future be used for automatic testing). The structure should be for each array item, a title (shown in the preview picker), a config object, and a data object. For example from `ac-chat`:

```js
const meta = {
  name: 'Chat',
  shortDesc: 'Chat component',
  description: 'Persistent text chat',
  exampleData: [
    {
      title: 'Empty chat',
      config: { title: 'Example chat' },
      data: []
    },
    {
      title: 'Chat with some messages',
      config: { title: 'Example chat' },
      data: [
        { id: '1', msg: 'This is the first message', user: 'Ole' },
        {
          id: '2',
          msg: "I don't agree, but we can discuss it",
          user: 'Petter'
        }
      ]
    }
  ]
};
```