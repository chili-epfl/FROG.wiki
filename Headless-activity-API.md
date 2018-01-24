Note that this functionality is dependent on #769 getting merged.

The idea of headless activities is to expose individual FROG activities to other systems. The current implementation is a prototype, and will change. 

# API
Currently there is no support for API keys or secrets, and no usage limitations etc. This will be introduced later. All APIs use GET requests with parameters in the URL for easier prototyping, this will change to POST requests, possibly LTI compliant, in the future. 

# List of activity types
<FROGURL>/api/activityTypes generates a JSON list of activity types installed, and some metadata (description etc). Example:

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

## In FROG
To experiment, one can configure an activity in the graph editor, and click on the link icon in the side panel, which will copy a fully configured URL to the clipboard. 

## Using FROG activity chooser remotely
If you want to embed the FROG activity chooser in an iFrame, you can use the URL <FROGURL>/api/activityChooser. This will use iFrame messages to signal when an activity has been chosen. Currently this embed does not support previews. 

## Starting with an activity type
If you already know which activity type which should be configured, either as a result of using the embedded activity chooser, or querying the API and displaying a native selection menu, you can request the configuration for that specific activity with <FROGURL/api/config/<ac-name>.

The currently selected config, as well as whether it is valid or not, is constantly sent to the parent app. It is the parent apps responsibility to store this information - no state is retained by FROG. An activity should never be launched if the config was not marked as valid.

# Running an activity

