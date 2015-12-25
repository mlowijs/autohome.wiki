## Type
"http"

## Properties
| Name | Required | Description |
| ---- | -------- | ----------- |
| direction | yes | The direction of value flow. Only "in" is supported. |
| interval | yes | Interval (in seconds) between HTTP GET calls to the specified URL. |
| transform | no | Function to call which will transform the data returned from calling the URL to the value to set on the thing. Only argument is `data`.  |
| url | yes | The URL to call to get the data from. |