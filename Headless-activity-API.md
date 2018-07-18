The idea of headless activities is to expose individual FROG activities to other systems. The current implementation is a prototype, and will change. 

# API
Currently there is no support for API keys or secrets, and no usage limitations etc. This will be introduced later. All APIs use POST requests. 

# List of activity types
`<FROGURL>/api/activityTypes` generates a JSON list of activity types installed, and some metadata (description etc). Example:

```js
{
  id: "ac-webrtc",
  type: "react-component",
  name: "WebRTC",
  description: "Video Conference",
  longDescription: "Video conference using WebRTC peer to peer configuration",
  runner_url: "/api/activityType/ac-webrtc",
  config_url: "/api/config/ac-webrtc"
}
```

# Configuration 

## Using FROG activity chooser remotely
If you want to embed the FROG activity chooser in an iFrame, you can use the URL `<FROGURL>/api/chooseActivity`. This will use iFrame messages to signal when an activity has been chosen. Currently this embed does not support previews. 

## Starting with an activity type
If you already know which activity type which should be configured, either as a result of using the embedded activity chooser, or querying the API and displaying a native selection menu, you can request the configuration for that specific activity with `<FROGURL>/api/config/<AC-NAME>`.

The currently selected config, as well as whether it is valid or not, is constantly sent to the parent app. It is the parent apps responsibility to store this information - no state is retained by FROG. An activity should never be launched if the config was not marked as valid.

# Running an activity
An activity is launched by a POST request to the  following URL: `<FROGURL>/api/activityType/<AC-NAME>.

The POST request should be formatted as a form (application/x-www-form-urlencoded), for example using the `react-post` library. The following fields are supported:

`clientId:` API user
`userId:` optional, just used for log messages
`userName:` optional, used for log messages, dashboards, etc.
`instanceId:` optional, but should usually be supplied, see below
`activityId:` optional, important if you have multiple activities of the same type, which should not share data/config
`readOnly:` no changes can be made to the data - useful for example for teacher viewing student contributions
`activityData`: supplying activityData to be merged into activity
`rawData`: supplying rawData to be used for the activity
`config:` config object which should be the output of configuring the activity

## Concept of instance and life-cycle
All FROG activities are back by reactive data structures (powered by ShareDB). All the students in the same instance will see and edit the same data. 

The actual (full) instanceId is concatenated from clientId, activityType, activityId, and instanceId. This means that you can have an instance (group1) in two different quizzes, with different data, as long as you supply unique activityIds for the two quizzes etc.

Reactive document initialisation is only done once for each full instanceId. The following fields should therefore be identical for all the launches of a single full instanceId (if you first initialise an instance with a certain reactive data, and then launch again with another configuration, the activity might crash). 

- `config`
- `activityData`
- `rawData`

activityData is a data structure that is merged into the activity using a the activity type's merge function. rawData is a snapshot of the underlying data, which is written directly to the ShareDB. If you are listening to the frog-data over postMessage, this is where you would send the data.

If you use both `readOnly` and `rawData`, it will simply use the activity type to display that data without loading any shareDB document etc. In that case, you still require `config`, but none of the other parameters are required or have any impact.

# Logs
While an activity is running, it emits log messages using iFrame communications. Currently these are in the internal FROG format, but in the future, we will probably use xAPI. These have the type `frog-log`.

While activities are running, they also constantly update the state of the activity through iFrame messaging. Raw data is always sent, this has the type `frog-data`. Some activities are also able to generate more meaningful state messages, which typically uses information from the config. These activities also emit `frog-data-transformed` messages. And example is the `ac-quiz` activity, the internal data format is meaningless without access to the config:

```
 {
  "justification": "",
  "form": {"0": 0},
  "coordinates": {"x": 0, "y": 0, "valid": false}
}
```

Therefore, the dataTransformed can be useful, it looks like this:
```
 {
  "questions": ["Laquelle de ces expressions est fausse?"],
  "answers": [
    "Pour une variable discrète, le nombre de valeurs possibles est dénombrable."
  ],
  "answersIndex": [0],
  "maxCorrect": 1,
  "coordinates": {"x": 0, "y": 0, "valid": false}
}
```

# Reference implementation
In `frogapi-test`, there is a demo application using create-react-app, which has no dependencies on FROG libraries. This implements both showing pre-configured FROG activities in an iFrame, and capturing log messages/activity state, but also configuring activities within the app. 
